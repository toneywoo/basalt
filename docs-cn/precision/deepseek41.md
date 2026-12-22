# DeepSeek-V4.1-Flash 精度

> 译自 [docs/precision/deepseek41.md](../../docs/precision/deepseek41.md)｜基线 commit `c9873e392`（2026-12-22 随上游 main 重译）｜2026-12-12 译｜[索引与约定](../INDEX.md)

DeepSeek 在哪里舍入以及它的输出如何比较。指南：[DeepSeek](../models/deepseek41.md)。
方法：[质量套件](quality-suite.md)（首选）。本页上的 KLD、PPL 与 top-1 数字是用 [wikitext KLD](quality.md#wikitext-kld) 测的。

测试设置：400 W 的 RTX 5090 配 180 W 的 RTX 5060 Ti、121 GiB 的 RAM。几何：隐藏 5120、40 层、
384 个被路由专家（top-6）外加一个共享、128-token 窗口、两级 top-512 索引器，与两层上的 Engram 表。

## 摘要

- **放置决定舍入。** 一个 GPU 专家与一个 CPU 专家差一层被路由输出的约 1%，所以不同的 RAM
  层级尺寸可以改变文本。固定内存预算上的固定提示词精确重复。
- **草稿不改变输出。** 放置固定时，验证窗口的每一行逐位等于普通解码的。
- **对 BF16：** 发布的包打分 KLD 0.2779、top-1 83.88%（[表](#对-bf16-参考)）。

## 每个阶段在哪里舍入

| 阶段 | 格式 | 算术 |
|---|---|---|
| 被路由专家（UD-IQ1_M） | IQ1_S、IQ2_XXS 或 IQ2_XS 的 gate/up；IQ1_S、IQ2_XXS、IQ2_S 或 IQ2_XS 的 down | q8_1 激活（GPU）、Q8_K（CPU）；fp32 规模 |
| 被路由专家（UD-Q2_K_XL） | IQ2_XXS、IQ2_XS、IQ2_S 或 IQ3_XXS 的 gate/up；IQ2_XXS、IQ3_XXS、IQ3_S 或 MXFP4 的 down | q8_1 激活（GPU）、Q8_K（CPU；MXFP4：Q8_0）；fp32 规模 |
| 被路由专家（STQ PAIR1、布局 v8） | 16x16 Hadamard-128 旋转的 PAIR1 trellis tile（类型 192..212、1.50 到 4.00 bpw） | fp32 激活、fp16x2 码本解码与 fp32 累加（GPU）、带符号 15 位（`q15`）Hadamard-128 旋转激活、纯整数对解码（在标量、AVX2、AVX2-VNNI 与 AVX-512 间逐位精确）、fp16 反量化与 fp16 GEMM（提示词）；fp32 中钳制的 SwiGLU |
| 注意力与共享专家投影 | Q6_K、Q5_K 或 Q8_0 | q8_1（解码）；fp16 块规模 int8 mma（提示词） |
| Engram 表 | IQ4_NL、Q5_K、Q6_K、MXFP4 或 MXFP8、每行 256 值 | 在主机上反量化为 fp32 |
| 压缩器与索引器投影 | BF16 | fp32 激活与累加 |
| 范数、路由器、hyper-connection | F32 | fp32 |
| 窗口行（最近 128 个潜变量） | E4M3、每 32 值一个 2 的幂规模（`--kv fp16`：fp16） | 解码为 fp16；fp16 张量核 MMA 按 32 维 / 16 键 tile 刷到 fp32、fp32 softmax 与合并（对 fp32 约 3e-4 相对 RMS） |
| 压缩的行 | E2M1、每 16 值一个 E4M3 规模（`--kv fp16`：fp16） | 解码为 fp16；fp16 张量核 MMA 按 32 维 / 16 键 tile 刷到 fp32、fp32 softmax 与合并（对 fp32 约 3e-4 相对 RMS） |
| 索引器键与 query | E2M1、每 32 值一个 2 的幂规模（`--kv fp16`：fp16 键、fp32 query） | fp32 分数 |
| 输出 head | Q6_K | q8_1 激活、fp32 logits；head 卡上全部专家驻 GPU 且有富余显存空间时，贪心与窄 `top_k <= 64` 解码（以及 DSpark）用两级校验 head（`q6k_vhead`：2 位代理筛选 top-256 候选、精确 `Q6_K` `native_mmvq` 对候选重打分、在目标 top 候选上与全量 `native_mmvq` 一致；DSpark 中 `q6k_vhead` 跑在 `dspark_markov_bias` 之前，所以 Markov 偏置若会把某个 token 抬出原始 top-64、提案可能不同，而目标校验仍无损）；宽采样、logit 偏置、惩罚或 `--diag-logits` 直接跑全量精确 `native_mmvq`，并在 `resample_row`、`row_logprobs` 或 `copy_logits` 之前惰性重算 |

NVFP4 包在四行上不同：被路由专家 NVFP4（E2M1 码、每 16 值一个 E4M3 规模、每矩阵一个 FP32 规模；
GPU 上 q8_1 激活、CPU 上 Q8_0）、注意力与共享专家投影为 NVIDIA FP8 值的 Q8_0、Engram
表 MXFP4（E2M1 码、每 32 值一个 2 的幂规模）、输出 head Q8_0。它没有对着 BF16 打分。

各阶段之间的所有激活都是 fp32。解码 kernel 的输出不依赖多少 token 分享它的启动（逐位）。

默认 `--kv fp8` 时，注意力缓存按模型的参考那样舍入（`act_quant`、`fp4_act_quant`；代码是 Project Maya 的、经
Strata）并保留码与规模：每位置 920 字节而非 fp16 的 3,200。一个码乘它的规模正是
舍入后的值，所以缓存持有的就是舍入值的 fp16 副本会持有的、除了低于 fp16 范围的值。
logits 逐位等于一个把这些舍入值留在 fp16 缓存里的构建（贪心、钉住的放置、两卡与一卡、
200 token 的散文与结构化输出、一个 16,384-token 提示词）。`--kv fp16` 保留未舍入的值。

## 专家与放置

- **层级舍入不同。** 一个 GPU 专家与 CPU 上的同一专家差一层被路由输出的约 1%（q8_1 与 Q8_K
  舍入激活不同）。所以哪些专家驻留可以改变一个 token。
  在 GB10 上，冷的 SSD 读取可以从暂存环在 CPU 上跑、直到专家合格获得 GPU 准入。
  在 Flash 1017 UD-IQ1_M 上带自动放置，这把对 BF16 的平均 KLD 从 0.279737 变到 0.280268
  （配对差 +0.000531 ± 0.000772）、top-1 一致 +0.0314 ± 0.0983 百分点。
  这些是 FP8 KV 与投机关下 100 个 WikiText-2 块上的配对标准误
  （[测量与修订](https://github.com/jesdga95/basalt/pull/2293)）。
- **可重复。** 放置只在 token 边界移动并跟随路由。固定内存预算上的固定提示词精确重复。
  不同的 RAM 层级尺寸可以改变文本。
- **钳制的 SwiGLU**（被路由与共享）：gate 封顶、up 钳制到 ±limit、fp32 中的 `silu(gate) * up`。
- **STQ `v8` GPU 模式：** 在单 GPU、双 GPU `--gpu-mode split` 与多 GPU `--gpu-mode peer`（含 `-DPEER_ADA=ON`）上支持。对等解码跑与主卡相同的 `exl3_expert_grouped_v8` 浮点激活 kernel（每专家逐位一致）；对等 prefill 跑相同的融合 kernel（`<= 24` 行）与 FP16 反量化 + GEMM kernel（`> 24` 行），处理对等驻留与速率均衡的 RAM 专家，与单卡 prefill 的差异在 FP16 GEMM 舍入之内。

## 提示词路径

提示词分块运行 MMQ 乘积（q8_1、int8 mma、fp32 累加）。对着解码它们改变数值：

| 部分 | 变化 |
|---|---|
| 提示词分块里的被路由专家 | 不同的 int8 归约次序 |
| 共享专家 | 每层约 1e-3 |
| 注意力投影 | 每层约 2e-3 相对 RMS |
| 压缩的行 | 与解码同样的打包行（随机输入上逐位）；选中的 id 相同 |
| 稀疏注意力 | 解码行上的 fp16 张量核（fp16 中精确）、对 fp32 相对 RMS 2.1e-4；逐位与 token 数无关 |
| 路由器 logits | 大于等于 256 token 分块的 `f32_rows_dot` tile 化 FP32 kernel（对双精度参考最大绝对差 1.6e-5；10 块 KLD 0.25891 对 0.26042、PPL 1.8583 对 1.8688）；对 llama.cpp 批量路径相对 RMS 3.5e-4 |

有第二块卡时，每层的专家在卡之间分裂、两者都在 MMQ 上。一个专家对同样的启动在任一卡上给出同样的位，但 MMQ 的 stream-k 拆分依赖多少专家分享一次启动，所以在启动之间移动专家移动
任一卡上的舍入。最后一个提示词行的 KL、两卡、400 W + 180 W、RAM 层级钉住：

| 提示词 | 跨卡分裂对主卡的启动 | 主卡启动减半对整体 |
|---|---:|---:|
| 600 token | 2.9e-2 | 7.4e-3 |
| 2,500 token | 4.6e-3 | 1.8e-2 |
| 15,400 token | 9.4e-3 | 1.4e-2 |

减半启动的更小缓冲还把每层四个专家移进主卡的家。贪心文本在两种情况下都在 3 到 24
token 后分道。固定放置上的固定提示词精确重复。

对着 BF16（100 块、同样的放置：家 主卡 34、第二卡 45、RAM 305），分裂在噪声内移动分数：

| 提示词专家 | PPL | KLD 均值 | Top-1 |
|---|---:|---:|---:|
| 仅主卡 | 3.0337 | 0.27693 | 83.93% |
| 跨卡分裂 | 3.0378 | 0.27709 | 83.88% |

按块配对，KLD 差是 +0.00016（95% CI -0.00113 到 +0.00145）、top-1 -0.05 点（-0.24 到 +0.14）。

### 提示词跳过

第 20 层之后，一行只读它自己的 127 位置窗口与第 20 层的压缩行。距读取末尾超过 2,668 个位置（20 × 127 + 128）的行因此停在第 20 层的压缩器。`--no-prompt-skip` 运行每一行。

- 数学相同：8K 读取在层输出、最后一个提示词 token 与 60 个生成 token 上逐位匹配完整读取。
- 真实读取中舍入移动。最后一个提示词行对完整读取：8K、32K 与 64K 处 KL 2.4e-6、1.7e-4 与 7.7e-5。完整读取上另一个
  分块尺寸把同一行移动 KL 3.2e-5、8.4e-4 与 1.2e-3。
- 状态只在读取末尾保存或恢复。

## 验证窗口

`--spec` 一次运行至多 8 行（默认 6）。放置固定时（`--diag-tier-frozen --diag-tier-ram 304`），在 2、3、5 与 8 行的窗口中、对草稿器也一样，每行的 logits 逐位等于普通解码的。温度 1 的采样文本
匹配普通解码。层级移动时，行按任何放置下的方式舍入：强行走普通文本、800 token 上 15 到 25 个散文
选择与 1 到 6 个代码选择不同。

一个晋升落在哪里决定 CPU 之后计算哪些专家，所以它也移动舍入。只在它替换的第二卡内容比主卡最旧的长 1,280 次查找以上（而非任何长度以上）时才送一个去第二卡，对着 BF16 在噪声内打分（100 块、家 主卡 35、第二卡 45、RAM 304）：any-longer 规则 KLD 0.27971、带余量 0.27944，按块配对 -0.00027（95% CI -0.00199 到 +0.00144）、top-1 83.89% 与 83.77%（-0.12 点、-0.32 到 +0.07）。

## 对 llama.cpp

Basalt 的 kernel 是同一张图自己的移植。同样权重上的按层张量、相对 RMS：路由器 logits 1e-7（解码）、
hyper-connection 链 1e-7（解码）到 5e-5（提示词）、`attn_out` 4e-3 到 1.1e-2（llama.cpp 自己的提示词噪声同样大小）。top-512
选择在 6,250-token 提示词上重叠 0.998。贪心解码在三个夹具中的两个上复现 llama.cpp 的前 16 个 token。

## 对 BF16 参考

参考：[质量](quality.md#bf16-参考)。各 25,500 行；发布的包在两卡上（400 W + 180 W）、UD-Q2_K_XL
在一卡上：

| 包 | PPL | KLD 均值 | KLD 中位 | KLD p99 | Top-1 |
|---|---:|---:|---:|---:|---:|
| 1017 UD-IQ1_M（发布的包） | 3.0456 | 0.2779 | 0.0566 | 2.86 | 83.88% |
| UD-IQ2_XXS（发布、fp16 缓存） | 3.1074 | 0.2408 | 0.0408 | 2.53 | 85.15% |
| GSQ-RCO IQ2_XXS（测过、未发布） | 3.6353 | 0.4311 | 0.0894 | 4.39 | 79.97% |
| UD-Q2_K_XL（转换、未发布） | 2.7356 | 0.1501 | 0.0201 | 1.76 | 88.42% |
| [STQ-1.75bpw-Q8Trunk](https://huggingface.co/florian862-art/DeepSeek-V4.1-Flash-1017-STQ-Basalt)（1.750 bpw、121.0 GiB 活动） | 2.8691 | 0.2153 | 0.0304 | 2.59 | 86.23% |
| [STQ-FullLoopCoda](https://huggingface.co/florian862-art/DeepSeek-V4.1-Flash-1017-STQ-Basalt)（平均 2.139 bpw、145.6 GiB 活动） | 2.7332 | 0.1518 | 0.0202 | 1.79 | 88.56% |

UD-Q2_K_XL 行是一块 300 W 的 RTX PRO 6000 Blackwell Max-Q 配 121 GiB RAM（家 主卡 153、RAM 159、文件 72）。
STQ 行是两张 300 W 的 16 GB RTX 5070 Ti 配 183 GiB RAM（`--gpu-mode split --kv fp8`、0% 溢出）。

缓存舍入不花可测的代价：带 `--kv fp16` 的同一运行打分 PPL 3.0387、KLD 0.2777、top-1 83.97%。

Engram 投影作一个 MMQ GEMM 与张量核上的索引器分数改变提示词的舍入、不改变它的质量
（有无的同样行：PPL 3.0520 与 3.0492、KLD 0.2800 与 0.2791、top-1 83.81% 与 83.87%）。

FP16 张量核上的解码稀疏 MQA（`--kv fp8` 与 `--kv fp16`）同样对着标量 FP32 kernel 保留质量
（钉住放置、`ppl_t=4` 下 40 块 / 10,200 行：PPL 3.1531 对 3.1546、KLD 0.25867 对 0.25980、top-1 84.42% 对 84.47%）。

直接把 STQ CPU 激活量化为 `q15`（在标量、AVX2、AVX2-VNNI 与 AVX-512 间逐位精确）并在 prefill 中批量驻留的小 STQ 专家同样留在对之前 Q8_0 CPU 路径的噪声内（STQ-1.75bpw-Q8Trunk 上 100 块 / 25,500 行、一块 300 W 的 RTX 5070 Ti、`--expert-cache 520 --reproducible`、27% CPU 选择：PPL 2.8699 对 2.8682、KLD 0.21620 对 0.21561、按块配对 +0.00060、95% CI -0.00054 到 +0.00174；top-1 86.21% 对 86.22%、-0.01 点、95% CI -0.17 到 +0.15）。

提示词跳过不能这样打分（512-token 块）。64K 提示词上，它之后的 200 个 token 密切匹配 `--no-prompt-skip`
（两次运行之间 KL 均值 6.2e-4）。

## 1214 UD-IQ1_M

带该发布 DSpark 草稿器的 [GGUF 包](../models/deepseek41.md#包)与 BF16 投影器为 242.104 GiB。
在 WikiText-2 上它打出 **3.3746 PPL**（100 块、25,500 个打分 token、每个验证窗口一个 token）。
[发布的参考](quality.md#bf16-参考)是 **1017 BF16**。对着它，KLD 均值 0.39776
（中位 0.10294、p99 3.6053）、top-1 一致 80.24%。这些量的是检查点变化与量化的两者。
要单独量出量化误差需要一个 1214 参考。

在 400 W 的 RTX 5090 与 180 W 的 RTX 5060 Ti 上的一次冷解码运行、121 GiB RAM、FP8 KV、默认起草。
质量与解码两次运行都在主卡上放每层 37 个专家、对等卡 45 个、RAM 302 个、磁盘上没有。

| 夹具 | 生成 token | tok/s | ms/窗口 |
|---|---:|---:|---:|
| 对话 | 844 | 92.4 | 21.24 |
| 结构化输出 | 8192 | 243.5 | 26.18 |
| 散文 | 1200 | 95.0 | 18.60 |

[1017 的路由测量](#有损路由标志)用了不同的放置与另一个会话。
下面两次运行复现 1214 的设置：

```sh
basalt-bench --model DeepSeek-V4.1-Flash-1214-UD-IQ1_M.basalt --gpu 0,1 --gpu-mode peer --kv fp8 --kld 100 --kld-base dsv41-bf16-base.kld
basalt-bench --model DeepSeek-V4.1-Flash-1214-UD-IQ1_M.basalt --gpu 0,1 --gpu-mode peer --kv fp8 -t conv,struct,prose --seed 1
```

### 1214 STQ 包

社区 [1214 STQ-Trellis `v8` 包](https://huggingface.co/florian862-art/DeepSeek-V4.1-Flash-1214-STQ-Basalt)直接从 `deepseek-ai/DeepSeek-V4.1-Flash-1214` 量化，同时保留原生 `MXFP8/BF16` 主干、`BF16` 视觉投影器、`Q8_0` DSpark 草稿器与 `Q6_K` Engram（`--ple-io direct`）。在 `basalt-bench --kld 100 --kv fp16`（`25,500` 行 WikiText-2）上对着原生 `DeepSeek-V4.1-Flash-1214` 参考（`base PPL 2.800`，与上面 base PPL 为 `2.731` 的 `1017 BF16` 参考分开）零溢出评分：

| 包 | 平均 bpw | 加载（RAM + 显存） | PPL | KLD 均值 | KLD 中位 | KLD p99 | Top-1 |
|---|---:|---:|---:|---:|---:|---:|---:|
| `DeepSeek-V4.1-Flash-1214-STQ-3.250bpw.basalt` | 3.250 | ~217 GiB | 2.8472 | 0.0308 | 0.0054 | 0.33 | 94.25% |
| `DeepSeek-V4.1-Flash-1214-STQ-2.750bpw.basalt` | 2.750 | ~185 GiB | 2.9255 | 0.0519 | 0.0092 | 0.55 | 92.76% |
| `DeepSeek-V4.1-Flash-1214-STQ-2.250bpw.basalt` | 2.250 | ~154 GiB | 2.9730 | 0.0912 | 0.0164 | 1.02 | 90.55% |
| `DeepSeek-V4.1-Flash-1214-STQ-1.750bpw.basalt` | 1.750 | 122.1 GiB | 3.1752 | 0.1875 | 0.0398 | 1.97 | 85.92% |

在对着原生 `1214` 的另外 10 个领域的在策略评估上（编码、工具调用、长上下文、推理、多语言与聊天；完整的领域分解在 [Hugging Face 模型卡](https://huggingface.co/florian862-art/DeepSeek-V4.1-Flash-1214-STQ-Basalt)），四个档位分别得 `97.44%`（`0.0117` KLD）、`96.71%`（`0.0185`）、`95.35%`（`0.0356`）与 `93.06%`（`0.0765`）的 top-1，16k-token 生成检查中 `0` 次严重循环（循环守卫关、含贪心 `T=0`），并核验了实时的 `--vision dynamic` 与并行工具调用。

用下面命令复现任意档位的 WikiText-2 KLD 行：

```sh
basalt-bench --model DeepSeek-V4.1-Flash-1214-STQ-3.250bpw.basalt --kv fp16 --ple-io direct --kld 100 --kld-base dsv41-1214-base.kld
```

## 有损路由标志

标志做什么：[质量](quality.md#有损路由标志)。这里 k 是 6，所以 `--route-tail-skip` 取 R 1 到 5（裸 5）、
`--route-prior` 给 `sqrt(softplus(logit)) + bias` 加 LAMBDA、它大约跑 0.5 到 3（裸 0.1）。

两卡（400 W + 180 W）、默认放置（每层 384 个专家中 RAM 层级 308）。速度：`basalt-bench -t conv,struct,prose
--seed 1`、每个一次冷跑（关的两次、其余之前与之后）；窗口毫秒数是步时间、草稿运气不移动它。
CPU 与总线选择：运行的 `TIER final` 行。质量：对 BF16 基的 100 块门槛。

| 标志 | CPU / 总线选择 | conv tok/s、ms/w | struct tok/s、ms/w | prose tok/s、ms/w | PPL | KLD | 相同 top-1 |
|---|---:|---:|---:|---:|---:|---:|---:|
| 关 | 5.0% / 2.6% | 93.7、20.80 | 245.5、23.32 | 97.7、17.10 | 3.0482 | 0.2803 | 83.84% |
| `--route-prior 0.1` | 2.8% / 1.1% | 112.2、17.67 | 274.8、21.24 | 111.9、15.33 | 3.0446 | 0.2824 | 83.87% |
| `--route-tail-skip 5` | 4.0% / 1.9% | 110.6、19.04 | 260.9、22.67 | 108.5、15.64 | 3.0457 | 0.2799 | 83.86% |
| `--route-tail-skip 3` | 2.5% / 0.8% | 132.5、16.09 | 283.6、20.80 | 133.5、14.09 | 3.0421 | 0.2865 | 83.70% |
| 两者（0.1、5） | 2.7% / 1.1% | 128.3、18.33 | 274.1、21.22 | 112.8、14.77 | 3.0446 | 0.2808 | 83.99% |

两卡上只有 7.6% 的选择错过两块 GPU，所以每个标志比单卡上赢得更少、花费也更少：`--route-prior 0.1`
把 conv 的窗口减 15% 换 +0.002 KLD、`--route-tail-skip 5`（丢掉的 31% 未命中）在门槛噪声内减 8%、
`--route-tail-skip 3`（丢 77%）减 23% 换 +0.006。约 0.002 以下的 KLD 台阶是放置噪声：路由跟随层级、
层级跟随运行的历史。

单卡上的 `--route-prior`：32 GB 卡上带 123 GiB RAM 层级的 UD-IQ1_M、
475 W、对 BF16 基（那里 2.7314 PPL）100 块、`--seed 1`、每行两次运行：

| `--route-prior` | 显存中的选择 | PPL | KLD | 相同 top-1 | tg conv | tg struct | tg prose |
|---|---:|---:|---:|---:|---:|---:|---:|
| 关 | 69.8-70.9% | 3.0507 | 0.2800 | 83.77% | 66 | 108 | 70 |
| 0.1 | 81.0-81.2% | 3.0595 | 0.2847 | 83.68% | 82 | 216 | 83 |
| 0.25 | 86.3% | 3.1515 | 0.3082 | 83.24% | 93 | 284 | 96 |
| 0.5 | 91.2% | 3.4108 | 0.3787 | 81.03% | 125 | 307 | 121 |

0.1 加 0.0047 KLD（包自身误差的 1.7%）换 conv 上四分之一还多的速度与 struct 上双倍；0.25 花六倍的
误差换更少。Prefill 不移动：批量提示词路径不吃标志。增益随窗口的宽度增长，
因为五行窗口向 CPU 要它计算的每个专家的五行。20 块快速检查把低的
提升夸大近一倍（它的文本更容易：那里基 PPL 2.2717 对全部 100 块的 2.7314）。

复现（基是 [basalt-kld-bases](https://huggingface.co/datasets/jesdga/basalt-kld-bases)）：

```sh
basalt-bench --model DeepSeek-V4.1-Flash-1017-UD-IQ1_M.basalt --gpu 0,1 --kld 100 --kld-base dsv41-bf16-base.kld -- --route-prior 0.1
basalt-bench --model DeepSeek-V4.1-Flash-1017-UD-IQ1_M.basalt --gpu 0,1 -t conv,struct,prose --seed 1 -- --route-prior 0.1
```