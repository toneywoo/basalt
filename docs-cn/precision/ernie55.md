# ERNIE-5.5-Flash 精度

> 译自 [docs/precision/ernie55.md](../../docs/precision/ernie55.md)｜基线 commit `d5f512f9f`（2026-12-30 随上游 main 重译）｜2026-12-12 译｜[索引与约定](../INDEX.md)

ERNIE-5.5-Flash 在哪里舍入以及它的输出如何比较。指南：[ERNIE-5.5-Flash](../models/ernie55.md)。
方法：[质量套件](quality-suite.md)。

## 摘要

- **包的来源与 BF16 参考：** `.basalt` 包转换百度的官方 `baidu/ERNIE-5.5-Flash-Preview` 发布
  （原生 `MXFP4` 被路由专家 + 128×128 块状 `FP8` 稠密投影）。百度还发布
  `baidu/ERNIE-5.5-Flash-Preview-BF16`（约 560 GB），所以在放得下约 560 GB BF16 检查点的机器上可以做真正的 BF16 质量套件参考。
- **被路由专家逐位是发布的位。** 全部 42 个 MoE 层 × 512 个专家（top-10 路由 + 1 共享）保留
  发布的 MXFP4 E2M1 码与 UE8M0 规模不变（`GGML_TYPE_MXFP4 = 39`、每 32 值 17 字节）。
- **CPU 与 GPU MXFP4 奇偶：** 多行 AVX2 / AVX-VNNI（`vpdpbusd`）CPU MXFP4 kernel 与标量 `ggml_vec_dot_mxfp4_q8_0` 逐位相同（`memcmp == 0`），
  跨 `nt = 1..8`（含 SiTU-GLU `4.0 / 25.0`），由
  `native_expert_parity --mxfp4` 验证。
- **HCA Q-RMSNorm：** 每个 HCA 层（37/43）与每个 DSpark 层（3/3）在交错 RoPE 之前应用无权重按 head 的 Q RMSNorm
  （`head_dim = 512`、`eps = 1e-6`），与上游 `vllm` 一致。
- **KV 缓存（`--kv fp8` 对 `--kv fp16`）：** 16 GB RTX 5070 Ti 上 `65,536` 上下文时 `fp8` 省 `0.26 GiB` 显存（GPU 0 上 +42
  个专家槽）；`262,144` 上下文时 `fp8` 给显存专家层级留 `3.40 GiB`（每层 13/512 个专家），而
  `fp16` 超出 16 GB GPU 0 显存。
- **有损路由标志：** `--route-tail-skip 9` 把解码吞吐提高 `+7%` 到 `+16%`（丢掉全部被路由
  条目的 `3.2%`），`--route-tail-skip 8` 提高 `+18%` 到 `+27%`（丢 `7.1%`），`--route-prior 0.05` 提高 `+11%` 到 `+32%`。

## 权重

每次转换舍入都是确定性的并运行一次，在 [`checkpoint_ernie55.py`](../../tools/convert/checkpoint_ernie55.py)
与 [`dspark_ernie55_attach.py`](../../tools/convert/dspark_ernie55_attach.py)（[模型文件](../model-file/ernie55.md)）里：

| 张量 | 存为什么 | 来自发布 |
| --- | --- | --- |
| 被路由专家（层 1 到 42、每层 512） | MXFP4（`type 39`：每 32 值一个 UE8M0 规模 + 16 个 split-half E2M1 字节） | 逐位 |
| 稠密投影（HCA、MLA-DSA、稠密 MLP 层 0、共享专家、潜变量 down/up） | Q8_0 | 128×128 块状 FP8 反量化为 F32、按 ggml 的参考 Q8_0 舍入舍入一次 |
| `token_embd.weight`、`output.weight` | BF16（`token_embd` 在 RAM 中 mmap） | 按存储（`output.weight` 加载时在 GPU 上舍入为 Q8_0） |
| HCA 压缩器（`kv`、`gate`）与 MLA-DSA 索引器（`wk`、`weights_proj`、`flash_gate`） | BF16 | 按存储 |
| 范数、mHC 混合器/偏置/规模、折叠的 VHA PostMix（`I + V @ U^T`）、注意力 sink、压缩器 APE、分裂特征路由器、路由器偏置与规模、multimax head 参数 | F32 | 按存储（或 BF16 加宽为 F32；路由器加载时在 GPU 上打包为 BF16） |
| DSpark 草稿器（`model.mtp.*`） | MXFP4 专家 + Q8_0 投影 + BF16 `markov_w1` + F32 范数/mHC/路由器 | 仅草稿：不能改变已验证的输出 |

## 每个阶段在哪里舍入

| 阶段 | 格式 | 算术 |
| --- | --- | --- |
| 被路由专家（解码、GPU 0 与 peer GPU） | MXFP4（`type 39`）或 STQ `PAIR1` / EXL3（`v8`） | MXFP4：`q8_1`（`native_mmvq` / `iq_kernels`）；STQ/EXL3：主卡与 peer 卡上的 `exl3_expert_grouped_v8`、F32 累加、SiTU-GLU softcap `4.0 / 25.0` |
| 被路由专家（解码、CPU 上的 RAM） | MXFP4（`type 39`）或 STQ `PAIR1` / EXL3（`v8`） | MXFP4：AVX2 / AVX-VNNI 的 `q8_0`（`mxfp4_avx2*`）；STQ/EXL3：`stq_pair_avx2` / `avx2_vnni` / `avx512` / `neon`、F32 求和、SiTU-GLU `4.0 / 25.0` |
| 被路由专家（提示词分块） | MXFP4（`type 39`）或 STQ `PAIR1` / EXL3（`v8`） | MXFP4：`q8_1` Tensor-Core MMQ（`prefill::mmq::Context`）与 `PeerShare`；STQ/EXL3：融合的 `exl3_expert_grouped`（每专家 `<= 24` 行）或重叠的 FP16 反量化 + cuBLAS FP16 GEMM（每专家 `> 24` 行），主卡与 `StqPeerPrefill`、F32 累加 |
| Q8_0 稠密投影与输出 head | Q8_0 | 解码：`q8_1` MMVQ（PDL 融合）；提示词：Q8_0 MMQ / cuBLAS、F32 logits |
| 路由器 | GPU 上的 BF16 权重（文件中 F32） | F32 logits + 偏置、双调 top-10 选择（平局取更低的专家 id、经奇偶检查） |
| mHC 残差、范数、VHA PostMix | F32 | F32 |
| HCA 注意力（37 层） | `--kv fp8`（默认）或 `--kv fp16` | F32 QK 分数（无权重按 head Q-RMSNorm + 交错 RoPE）、softmax 与加权和；128-token 块经学习的压缩器压缩 |
| MLA-DSA 注意力与闪电索引器（6 层） | `--kv fp8`（默认：FP8 潜变量 + MXFP4 索引器 K）或 `--kv fp16` | 提示词索引器：64-head BF16 Tensor-Core 打分 + 确定性 warp-ballot 256 桶 FP32 基数 top-K；MLA 注意力：FP16 批量 `W_UK` / `W_UV` + F32 softmax/累加 |

## 注意力缓存

- **`--kv fp8`（默认）：**
  - HCA 压缩 KV（37 层、每 128 token 一个条目）：448 个 E4M3 nope 值 + 7× F32 组规模（每 64 值）+
    64 个 BF16 RoPE 值 = 每压缩行 604 字节垫补到 608 字节（跨 37 层约 `185 B / pos`）。
  - MLA-DSA 潜变量 KV（6 层）：512 个 E4M3 值 + 4× F32 规模 + 64 个 BF16 RoPE 通道（656 字节）加 128 维 MXFP4
    索引器 K（68 字节）= 跨 6 层 `4,344 B / pos`。
  - 总计：约 `4.5 KB / pos`（`262,144` 上下文时约 `1.13 GiB`）。
- **`--kv fp16`：**
  - 未舍入的 FP16 HCA 压缩行（跨 37 层 `296 B / pos`）与 FP16 MLA-DSA 潜变量 + 索引器 K（跨 6 层
    `8,448 B / pos`）。
  - 总计：约 `8.7 KB / pos`（`262,144` 上下文时约 `2.18 GiB`）。

### 测到的显存与配对输出（`--kv fp8` 对 `--kv fp16`）

在 2× RTX 5070 Ti（各 16 GB、`--gpu 0,1 --gpu-mode peer --ram-reserve-mib 24576 --pool-workers 20 --peer-reserve-mib 350`）上测得：

| 上下文 | `--kv` | GPU 0 显存专家层级 | 主卡副本 | 备注 |
| --- | --- | ---: | ---: | --- |
| `65,536` | `fp16`（`--spec 0`） | `4.71 GiB` | 每层 `18 / 512`（`756` 槽） | `8.50 GiB` 稠密 |
| `65,536` | `fp8`（`--spec 0`） | `4.97 GiB` | 每层 `19 / 512`（`798` 槽） | 对 `fp16` `+0.26 GiB`（`+42` 槽） |
| `65,536` | `fp8`（`--spec 8`） | `4.18 GiB` | 每层 `16 / 512`（`672` 槽） | 含 GPU 0 上 `0.60 GiB` 的 DSpark |
| `262,144` | `fp8`（`--spec 8`） | `3.40 GiB` | 每层 `13 / 512`（`546` 槽） | 放得进 16 GB GPU 0（`fp16` 在 262K 超出 16 GB GPU 0） |

配对贪心输出（`--max-context 65536 --expert-cache 672 --spec 0`、每夹具 `256` token、`temperature=0`）：

| 夹具 | 首 token 相同 | 相同前缀 | `\|dlogp\|` 在 token 0 | 平均 `\|dlogp\|`（前缀） | 最大 `\|dlogp\|`（前缀） |
| --- | --- | ---: | ---: | ---: | ---: |
| `struct` | 是 | `256 / 256` | `0.000000` | `0.000000` | `0.000010` |
| `prose` | 是 | `58 / 256` | `0.048457` | `0.011537` | `0.437116` |
| `conv` | 是 | `17 / 256` | `0.009635` | `0.003593` | `0.046308` |

## 草稿

DSpark（默认 `--spec 8`、每窗口至多 7 个投机 token）提议由主模型的
解码窗口路径验证的候选 token。在相等的初始专家预算下（`--expert-cache 672`、`--kv fp8`、`--max-context 65536`），贪心 `struct`
在 `--spec 0` 与 `--spec 8` 之间匹配 `256 / 256`（`mean |dlogp| = 0.000000`、`max = 0.000009`）。在启用动态层级晋升
与每窗口 GPU-1 peer RAM 取用的多轮运行上，GPU `q8_1` MMVQ 与 CPU `q8_0` AVX-VNNI 路径
累加得略有不同（专家在 GPU 与 CPU 之间移动时对数概率漂移约 `1e-3` 到 `1e-2`），它可以翻转
开放式夹具上的近平局 token（`conv`：前缀 `17 / 256`、`mean |dlogp| = 0.003445`）。

## 有损路由标志

ERNIE-5.5 接上两个选装的解码路由标志（[质量](quality.md#有损路由标志)），默认关且在
提示词与 DSpark 草稿期间不活动：

- `--route-tail-skip [R]`：跳过排名 `R` 或更低的未缓存 RAM 专家（top-10 中 `R` 取 `1..9`；裸标志 = `9`）。
- `--route-prior [LAMBDA]`：在 top-10 选择期间给 GPU 驻留专家偏置 `+LAMBDA`、同时保留路由器自己的
  权重（裸标志 = `0.05`）。

在 2× RTX 5070 Ti 上以 `basalt-bench -t conv,struct,prose` 测得（`300 W`、`--gpu 0,1 --gpu-mode peer --kv fp8 --ram-reserve-mib 24576 --pool-workers 20 --peer-reserve-mib 350`）：

| 设置 | `tg conv` | `tg struct` | `tg prose` | CPU 查找 | 丢掉的被路由条目 |
| --- | ---: | ---: | ---: | ---: | --- |
| 无损（默认） | `37 t/s`（`69.0%`、`1.51`） | `88 t/s`（`99.4%`、`6.20`） | `45 t/s`（`62.8%`、`1.50`） | `29–42%` | `0%` |
| `--route-tail-skip 9` | `43 t/s`（`+16%`） | `97 t/s`（`+10%`） | `48 t/s`（`+7%`） | `26.6%` | 未缓存的 `14.6%`（全部的 `3.2%`） |
| `--route-tail-skip 8` | `47 t/s`（`+27%`） | `104 t/s`（`+18%`） | `53 t/s`（`+18%`） | `23.7%` | 未缓存的 `30.6%`（全部的 `7.1%`） |
| `--route-prior 0.05` | `49 t/s`（`+32%`） | `110 t/s`（`+25%`） | `50 t/s`（`+11%`） | `20.6%` | 无（偏置 GPU 持有的专家） |

## Prefill 对解码与缓存提示词恢复

对提示词分块（`> 8` 行），ERNIE-5.5 使用批量 Tensor-Core 路径（BF16 tile 的闪电索引器、FP16 预吸收 MLA 与
加宽的 F32 SGEMM 路由器）而非解码窗口路径（`<= 8` 行：`fast128` 索引器、吸收的 `Q8_0` MLA、BF16 GEMV
路由器）。kernel 级奇偶在 `ernie55_kernels_parity` 里直接检查：

- 提示词 SGEMM 路由器对解码 BF16 GEMV 路由器：相对 L2 误差 `8.1e-8`。
- FP16 预吸收 MLA 对解码 `dsa_mla_attention`：相对 L2 误差 `3.2e-4`（`--kv fp8` 与 `--kv fp16` 都是）。
- BF16 tile 闪电索引器对 `fast128`（64 head、MXFP4）：相对 L2 误差 `4.2e-4`。

端到端的缓存提示词恢复对完整重算（`tests/program/prompt_cache_resume_drift_test.py`、超过 128-token HCA 压缩比
与 `2,048 + 128` MLA-DSA top-K 门槛两者的 `2,765`-token 共享前缀、覆盖
`<= 8`-token 解码恢复与 `> 8`-token prefill 恢复两者的 5 个后缀、贪心 `temperature=0`、`--spec 0`）：

| `--kv` | 复用前缀 | 首 token 匹配 | 匹配的贪心前缀 | 平均 `\|dlogp\|`（token 0） | 最大 `\|dlogp\|`（token 0） |
| --- | ---: | ---: | ---: | ---: | ---: |
| `fp8`（默认） | `2,765` | `5 / 5` | `73 / 80`（4/5 个完整 `16/16`） | `0.132` | `0.386` |
| `fp16` | `2,765` | `4 / 5` | `50 / 80` | `0.238` | `0.746` |

因为 ERNIE-5.5 在 42 个 MoE 层的 512 个专家上路由 top-10，批量 prefill 与
恢复解码之间的小浮点差异偶尔可以在近平局 token 上翻转一个边界专家、同时保持高的首 token 一致率。

## STQ-Trellis（`PAIR1` v8）包

`ERNIE-5.5-Flash-Preview-STQ-2.750bpw-v2.basalt`（`108.51 GiB` / `116,512,631,166` 字节、被路由专家 `87.12 GiB`、SHA-256 `6f4fa6a396f35b3d137a8767a243ed8d4d66f2b22af51ecbcd068aa041adf0dd`）直接从纯 BF16（`baidu/ERNIE-5.5-Flash-Preview-BF16`）把全部 42 个 MoE 层 × 512 个被路由专家量化为按专家的混合速率 STQ-Trellis `PAIR1`（平均 `2.750 bpw`），对着 `ERNIE-5.5-Flash-Preview-MXFP4.basalt`（`155.27 GiB`）把包缩小 `46.8 GiB`（`-30.1%`），同时逐位保留 `gguf` 稠密主干、3 段 `DSpark` 草稿器与分词器。

- **关于对 `MXFP4` 参考地板的 KLD 的重要说明：** 因为 Basalt 无法把约 `560 GB` 的纯 BF16 检查点直接加载为 KLD 参考（`jesdga/basalt-kld-bases` 里不存在 `ernie55-bf16-base.kld`），ERNIE-5.5 的 KLD 目前只能对着 4 位的 `ERNIE-5.5-Flash-Preview-MXFP4.basalt` 包打分。因为 STQ 专家直接从纯 `BF16` 而非从 `MXFP4` 量化，固有的 `BF16 <-> MXFP4` 分歧给每个原始 KLD 值加了一个不可避免的基线地板（即使无损的 BF16 原件对着 `MXFP4` 也会显示可观的 KLD 地板）。要没有参考噪声的客观图景，请考虑**无参考的 WikiText-2 `PPL-Ratio`（`1.0903×`、`+0.0864` Nats）**，连同下面的多领域 Top-1 一致率与中位 KLD。

下面的全部测量都在 `ERNIE-5.5-Flash-Preview-STQ-2.750bpw-v2.basalt` 上以 `--kv fp16` 与 `0%` NVMe 溢出（`21,504 / 21,504` 专家）运行：

| 套件 | 范围 | 关键无参考 / 一致指标 | 对 `MXFP4` 参考的原始 KLD\* |
| --- | --- | --- | --- |
| WikiText-2 `KLD-100`（`--kld 100 --kld-t 1`） | `100` 块（`25,500` 行） | **`PPL-Ratio = 1.0903×`**（`2.5508 ± 0.0333` 对 `MXFP4 2.3396`、`+0.0864` Nats） | `mean 0.3782`（`med 0.0300`、`p99 4.138`）、`Top-1 = 83.77%` |
| 多领域质量套件（`--quality-max-context 16384 --quality-role assistant --quality-boot 2000`） | `36/36` 条对话（`13,075` 助手行） | **`Top-1 = 93.58% ± 0.70%`**、**`med KLD = 0.000016`**、`PPL-Ratio = 1.1560 ± 0.0278` | `mean 0.1502 ± 0.0249`（`p90 0.183`、`p95 0.776`、`p99 3.356`） |
| 长生成稳定性与 DSpark | 多轮编码（`4,774` 与 `7,047` 生成 tok）+ `basalt-bench` | **`0` 次严重退化循环**（`finish=stop`）、**`99.40%` DSpark `struct` 接受**（`7.55` tok/趟） | — |

\* 包含不可避免的 `BF16 <-> MXFP4` 参考地板。对着相同的 `MXFP4` 参考与被取代的实验性 `v1`（`2.500 bpw`）包相比，`2.750bpw-v2` 把原始 WikiText-2 `KLD-100` 降低 `-26.0%`（`0.5111 -> 0.3782`）、把多领域平均 KLD 降低 `-12.3%`（`0.1712 -> 0.1502`）、把中位 KLD 降低 `-35.7%`（`0.000025 -> 0.000016`）、并把多领域 Top-1 提高 `+0.64 pp`（`92.94% -> 93.58%`）。

## 参考与验证

- **kernel 与 CPU 奇偶（`-DWERROR=ON`）：**
  - `ernie55_kernels_parity`：**0 失败**（HCA Q-RMSNorm、GQA HCA、并行 `hca_compress`、64-head fast128 与 BF16 Tensor-Core
    闪电索引器、确定性基数 top-K、MLA-DSA 与 FP8/FP16 预吸收 MLA、提示词 SGEMM 对解码 BF16 路由器、mHC、
    SiTU-GLU、STQ 提示词辅助 `gather_f32_to_f16` / `cast_f32_to_f16` / `gather_f16` / `situ_glu_interleaved_f16`、PDL 融合
    解码 kernel、双调路由器）。
  - `ernie55_dspark_parity`：**7/7 通过**。
  - `ernie55_pack_test` 与 `ernie55_pretok_test`：**0 失败**（严格的必需键验证、硬编码的 kernel 维度检查、
    共享 `cache_layout.hpp` 跨距、精确 BF16 路由器检查、v8 按专家 STQ `PAIR1` 解析、码本隔离、STQ peer
    预填充拆分规划器检查）。
  - `stq_pair1_parity`（CPU）与 `exl3_gpu_parity`（GPU）：**0 失败**（PAIR1 + SiTU-GLU `4.0 / 25.0` 逐位精确的 `native_gu_rows`
    与 `exl3_expert_grouped` / `exl3_expert_grouped_v8` 奇偶）。
  - `native_expert_parity --mxfp4`：**0 失败**（跨 `nt = 1..8` 逐位 `memcmp == 0`、AVX2 与 AVX-VNNI）。
  - `prompt_cache_resume_drift_test.py`：**通过**（短与长后缀上的缓存恢复对完整重算）。
  - `conversation_store_test` 与 `conversation_cache_test`：**通过**（混合 HCA `ratio=128` + DSA 多块往返；15,307 项检查）。
- **BF16 质量套件参考：**
  - 未打分：它需要对 `baidu/ERNIE-5.5-Flash-Preview-BF16`（约 560 GB）在放得下它的机器上运行一次。