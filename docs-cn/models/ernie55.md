# ERNIE-5.5-Flash

> 译自 [docs/models/ernie55.md](../../docs/models/ernie55.md)｜基线 commit `d5f512f9f`（2026-12-30 随上游 main 重译）｜2026-12-12 译｜[索引与约定](../INDEX.md)

百度的 **ERNIE-5.5-Flash-Preview**（[Hugging Face](https://huggingface.co/baidu/ERNIE-5.5-Flash-Preview)，Apache-2.0 预览权重）。运行命令与任何模型相同：`basalt serve PACK`。它与其他模型支持的对比：[模型](index.md)。舍入与质量：[精度](../precision/ernie55.md)。

预览版为纯文本（无视觉编码器）。

## 包

现成的包 `ERNIE-5.5-Flash-Preview-MXFP4.basalt`（挂上 DSpark 后 `155.27 GiB` / `166.72 GB`，SHA-256 `7af8cd7a90ce86c269c4fbe5a24f0b5f40266d5f72d054ba9999a7edda088728`）可在 [Hugging Face](https://huggingface.co/florian862-art/ERNIE-5.5-Flash-Preview-Basalt) 下载：

```sh
hf download florian862-art/ERNIE-5.5-Flash-Preview-Basalt ERNIE-5.5-Flash-Preview-MXFP4.basalt --local-dir models
```

或直接从百度的官方 Hugging Face 检查点（`baidu/ERNIE-5.5-Flash-Preview`）构建，它含主权重与随包的 `model.mtp.*` DSpark 草稿器张量（节布局详见 [model file](../model-file/ernie55.md)）：

```sh
hf download baidu/ERNIE-5.5-Flash-Preview --local-dir ./ERNIE-5.5-Flash-Preview
python3 tools/convert/convert.py \
  --checkpoint ./ERNIE-5.5-Flash-Preview \
  --out models/ERNIE-5.5-Flash-Preview-MXFP4.basalt \
  --workers 16
python3 tools/convert/dspark_ernie55_attach.py \
  --checkpoint ./ERNIE-5.5-Flash-Preview \
  --into models/ERNIE-5.5-Flash-Preview-MXFP4.basalt \
  --workers 16
```

- 被路由专家（42 个 MoE 层 × 512 专家，`133.88 GiB`）逐位打包为 ggml `MXFP4`（`type 39`）。
- 稠密投影（`gguf`，`11.08 GiB`）：128×128 分块 FP8 投影一次性舍入为 `Q8_0`；`token_embd`、`output` head、compressor 投影与索引器 `wk` / `weights_proj` / `flash_gate` 为 `BF16`；norm、mHC 混合器、sinks 与 routers 为 `F32`。
- 随包的 DSpark 草稿器（`dspark`，`10.28 GiB`）：约 15 秒挂上，无需重新转换主模型（`--undo-dir DIR` 为 `--roll-back` 保留回滚状态）。

### 社区 STQ 包

STQ-Trellis（`PAIR1`、`experts.layout` v8）包直接从纯 BF16（`baidu/ERNIE-5.5-Flash-Preview-BF16`）把 42 × 512 个被路由专家中的每一个单独量化在 1.50 至 4.00 bpw 之间，同时让 `gguf` 稠密投影（`11.08 GiB`）、随包 DSpark 草稿器（`10.28 GiB`）与分词器（`0.04 GiB`）与 MXFP4 基础包逐位相同。发布于 [Hugging Face](https://huggingface.co/florian862-art/ERNIE-5.5-Flash-Preview-STQ-Basalt)（[精度](../precision/ernie55.md#stq-trellis-pair1-v8-包)）：

| 包 | 被路由专家平均 bpw | 磁盘 | 加载（RAM + 显存） | 系统 RAM |
|---|---:|---:|---:|---|
| `ERNIE-5.5-Flash-Preview-STQ-2.750bpw-v2.basalt` | 2.750 | 108.51 GiB | 105.9 GiB | 128–192 GB |

SHA-256：`6f4fa6a396f35b3d137a8767a243ed8d4d66f2b22af51ecbcd068aa041adf0dd`（被路由专家 `87.12 GiB`、对 MXFP4 `133.88 GiB` 为 `-34.9%` / 总计 `-46.8 GiB`（`-30.1%`）、`128–192 GB` RAM + `>= 16 GB` GPU 上 `0%` NVMe 溢出；被取代的实验性 `v1` 归档在 Git 标签 `v1` 下）。

```sh
hf download florian862-art/ERNIE-5.5-Flash-Preview-STQ-Basalt ERNIE-5.5-Flash-Preview-STQ-2.750bpw-v2.basalt --local-dir models
```

在一块 GPU、两块 GPU 的 `split` 模式、或多 GPU `peer` 模式上运行（包括紧凑的 v8 peer 槽与带 FP16 激活传递的并行 `StqPeerPrefill`；`--kv fp8` 是默认、显存放得下时用 `--kv fp16`）：

```sh
bin/basalt serve models/ERNIE-5.5-Flash-Preview-STQ-2.750bpw-v2.basalt
bin/basalt serve models/ERNIE-5.5-Flash-Preview-STQ-2.750bpw-v2.basalt --gpu 0,1 --gpu-mode split
bin/basalt serve models/ERNIE-5.5-Flash-Preview-STQ-2.750bpw-v2.basalt --gpu 0,1 --gpu-mode peer
```

## 架构

`ernie55` 架构（代码在 `src/models/ernie55/`）：43 层（1 稠密 + 42 Latent MoE），mHC 4 流 Sinkhorn-Knopp 残差，混合注意力：

- **注意力：** 37 层 HCA（RoPE 前带无权重 per-head Q-RMSNorm，128:1 压缩 KV 缓存、VHA PostMix 与 attention sinks）与 6 层稀疏 MLA-DSA（带 64 头 Lightning Indexer 与 256 桶确定性 radix top-K）。
- **MoE：** 每个 MoE 层 512 个被路由专家，top-10 激活 + 共享专家，潜空间 down/up 投影，SiTU-GLU softcap `4.0 / 25.0`。
- **DSpark：** 3 阶段 SWA-mHC 投机草稿器，取自目标层 `[40, 41, 42]`，每个验证窗口至多提议 7 个 token。
- **聊天、推理与工具：** `serve/models/ernie55.py` 实现百度的提示词模板、带 `reasoning_effort`（`none`、`low`、`medium`、`high`、`max`）的 `<ernie:think>` 推理，以及并行的 `<ernie:tool_call>` XML 工具调用。请求不提供工具时，调用作为文本留在思考或回答里。

## 内存

- **加载占用：**
  - **MXFP4（`155.27 GiB`）：** 共约 `152.6 GiB`（约 `9.1 GiB` 稠密/KV/DSpark + 其余专家分布在多块 GPU 与页锁定系统 RAM）；16–32 GB GPU 建议 192 GB 系统 RAM（`--ram-reserve-mib` 为操作系统与服务守卫预留主机 RAM）。
  - **STQ `2.750 bpw`（`108.51 GiB`）：** 共约 `105.9 GiB`（被路由专家 `87.12 GiB` + `Q8_0/BF16` 稠密主干、KV 与 `10.28 GiB` DSpark 分布在多块 GPU 与页锁定 RAM），在 `128–192 GB` 系统 RAM + `>= 16 GB` GPU 上以 `0%` NVMe 溢出运行。
- **上下文（`--max-context`）：** `1,024` 至 `1,048,576`（默认 `8,192`，原生 YaRN）。
- **每位置 KV 缓存（`--kv`）：**
  - `fp8`（默认）：约 `4.5 KB / token`（128:1 压缩 HCA + FP8 MLA-DSA + MXFP4 索引键）——`262,144` 上下文约 `1.13 GiB`。
  - `fp16`：约 `8.7 KB / token`。
- **对话缓存：** 完整混合 HCA（`disk_row_cells = 128` 池化）+ DSA（`k` / `v`）的 `save_cells` / `restore_cells` 支持（35K token 的 FP8 对话在磁盘/RAM 上约 `169 MB`）；DSpark 滑动环在恢复时干净地重置/回卷。
- **随包 profile：** `data/profiles/ernie55-43x512.prof`（180 请求的解码路由 profile）在启动时把最热的专家放到 GPU 上。
- **Prefill 暂存：** 临时的 `R = 8192` 复用 `PromptBufs` 经 `ExpertTier` 的 `lend()` / `reclaim()` 借用，在每个提示词之后保住温热的解码显存专家。

## 卡

`gpu` 指名 1 至 6 块卡（[GPUs](../configuration/gpus.md)）：

- **单卡（`"gpu": "0"`）：** 稠密权重、KV 缓存与最热的被路由专家在 GPU 0；其余专家住在页锁定 RAM，与 GPU 0 并行在 CPU 池上运行（多行 AVX2 / AVX-VNNI `vpdpbusd` MXFP4 内核，或 AVX2 / AVX-VNNI / AVX-512 / NEON STQ `PAIR1` 内核）。
- **peer（`"gpu": "0,1", "gpu-mode": "peer"`）：** 至多 6 卡（主 + 5 副），MXFP4 与 STQ `v8` 包皆可。每块副卡持有一段连续的 MoE 层专家（STQ `v8` 上为 256 字节对齐的紧凑按专家槽），解码期间计算其常驻专家，并经 PCIe 计算 RAM 专家中多 token 优先的一份份额；每个提示词层的 MoE 工作与持有该层块的 peer 分：经 `PeerShare`（MXFP4，带跨层 `PeerShare::prepare()` 预读）或并行 `StqPeerPrefill`（STQ `v8`，带速率均衡的 RAM 拆分与 `>= 64` token 分块的 FP16 激活传递），按每卡的链路与 SM 时钟计价（`ExpertTier::peer_take`）。最适合强不对称组合（如大主卡配较小/较慢副卡）、3 至 6 卡、或长上下文 STQ 预填充。
- **split（`"gpu": "0,1", "gpu-mode": "split"`）：** 双卡层拆分。卡 0 跑嵌入与层 `0..cut-1`，卡 1 跑层 `cut..42` 连同输出 head、采样与 DSpark 草稿器（做草稿时 `cut <= 40`）；每卡在一个共享 CPU 专家池上跑自己的专家层级与 `DecodeMoe` 图，4 流 mHC 状态经 P2P 跨越切割点（非 P2P 时经钉住的暂存）。自动切割从实时空闲显存出发、略抬高早期 MoE 层的权重，以均衡两卡的命中率。最适合两块对称的较小卡（如两块 16 GB 卡），此时拆分稠密权重与 KV 缓存换来的是两卡上比主卡小 LRU 更深的动态 LRU 层级；强不对称组合上 `peer` 仍更快。
- **`tensor`：** 拒绝。

两块 16 GB Blackwell 卡加 192 GB RAM 的 `basalt_config.json` 示例：

```json
{
  "version": 2,
  "models": [
    {
      "model": "models/ERNIE-5.5-Flash-Preview-MXFP4.basalt",
      "alias": "ernie-5.5-flash-preview-mxfp4",
      "gpu": "0,1",
      "gpu-mode": "peer",
      "max-context": 262144,
      "kv": "fp8",
      "spec": 8,
      "ram-reserve-mib": 24576
    }
  ],
  "engine": {
    "pool-workers": 20,
    "peer-reserve-mib": 350,
    "conversation-cache-disk-mib": 16384
  },
  "server": {
    "host": "127.0.0.1",
    "port": 8080
  }
}
```

## 参数

该模型只跑一个槽，不接受槽数参数（`--max-running`）。

- `--kv fp8|fp16` —— KV 缓存格式（默认 `fp8`）。
- `--spec N` —— 验证窗口大小（存在 `dspark` 节时默认 `8`，`0` 禁用）。
- `--draft-experts N` —— DSpark 每阶段 GPU 0 的专家缓存槽数，0 到 128（默认，或任何负数 N：按 GPU 0 的空闲显存定尺寸；`0`：仅 CPU、按 L3 分组预热，为 GPU 0 上的主模型专家释放约 321 MiB 显存）。
- `--route-tail-skip [R]` / `--route-prior [LAMBDA]` —— 可选的有损解码路由参数（默认关；裸 `--route-prior` 用 `0.05`；见[精度](../precision/ernie55.md#有损路由标志)）。
- `--diag-rows N` / `--draft-log PATH` —— 诊断分块上限与草稿器接受日志。

## 基准

- **硬件：** 2× NVIDIA RTX 5070 Ti（各 16 GB，SM 12.0），Intel Core Ultra 7 270K Plus（AVX2 + AVX-VNNI），192 GB DDR5-6200
- **占用：** `152.6 GiB` 加载于 `37.9–46 s`（`GPU 0: 9.1 GiB`、`GPU 1: 14.6 GiB`、`RAM: 128.9 GiB`，`--gpu 0,1 --gpu-mode peer --kv fp8`）

### `basalt-bench`（`--kv fp8`、功耗上限 300 W、`--gpu 0,1 --gpu-mode peer`）

| 测试 | 吞吐 | 接受 % | 草稿长度 |
|---|---:|---:|---:|
| `pp16384` | **751 t/s** | — | — |
| `pp65536` | **621 t/s** | — | — |
| `tg conv` | **36.9–40.5 t/s** | 69.0–72.4% | 1.51–1.71 |
| `tg struct` | **87.6–88.8 t/s** | 99.4–99.5% | 6.20–6.60 |
| `tg prose` | **45.3–46.4 t/s** | 62.8–65.7% | 1.50–1.60 |

### 长上下文服务（`--gpu 0,1 --gpu-mode peer --kv fp8`）

| 负载 | 吞吐 | 明细 |
|---|---:|---|
| **Prefill `0–8K`（`R=8192`）** | **836–844 t/s** | `pp=7,554` 于 `9.0 s`，`pp=8,192` 于 `10 s` |
| **Prefill `16K`（16,608 tok）** | **751 t/s** | `basalt-bench pp16384`（墙钟 `749 t/s`） |
| **Prefill `64K`（66,363 tok）** | **621 t/s** | `basalt-bench pp65536`（BF16 张量核 Lightning Indexer） |
| **Prefill `131K`（131,072 tok）** | **489 t/s** | `278 s`（`ctx=262144`） |
| **Prefill `170K`（170,328 tok）** | **433 t/s** | `393.3 s`、`tg=27.7 t/s`、`acc=82%`、`dl=2.1`（`ctx=262144`） |
| **持续解码（`7.5K` ctx，1,305 tok）** | **46.4 t/s** | `acc=74%`、`dl=2.7`、`hit=28.8%`、`pcie=44.8%` |
| **解码 @ `16K / 24K` ctx** | **40.9 / 42.0 t/s** | `ctx=65536` |
| **DSpark 草稿延迟** | **4.27 ms** | `conv --spec 3` |
| **CPU MXFP4 内核（单线程、2-tok down）** | **700 µs（8.95 GB/s）** | 对 ggml（`5805 µs`）**8.3×**，逐位 `memcmp == 0` |

### STQ-Trellis `2.750 bpw`（`ERNIE-5.5-Flash-Preview-STQ-2.750bpw-v2.basalt`）

#### 双 16 GB 桌面对比（`--kv fp8`、无损路由：1-GPU、`peer` 与 `split`）

在 2× RTX 5070 Ti（各 `16 GB`、`250 W`）+ 192 GB DDR5-6200 机器上测得（同一构建、`--max-context 32768 --pool-workers 20 --seed 42`、`0%` NVMe 溢出）：

| 指标 | MXFP4（`155.27 GiB`、`peer`） | STQ `2.750 bpw`（`1-GPU`） | STQ `2.750 bpw`（`peer`） | STQ `2.750 bpw`（`split`） |
|---|---:|---:|---:|---:|
| 被路由专家 | `133.88 GiB` | `87.12 GiB` | `87.12 GiB` | `87.12 GiB` |
| 加载（RAM + 显存） | `152.6 GiB` | `105.9 GiB` | `105.9 GiB` | `105.9 GiB` |
| 加载时间（权重 / READY） | `36 s / 41 s` | `24 s / 29 s` | `24 s / 28 s` | `26 s / 30 s` |
| 显存专家（总计） | `3,066`（`714` + `2,352`） | `1,050` | `4,536`（`1,050` + `3,486`） | `4,558`（`2,380` + `2,178`） |
| `pp512` | — | `249 t/s` | **`292 t/s`** | — |
| `pp2048` | — | `632 t/s` | **`729 t/s`** | — |
| `pp8192` | `1,243.0 t/s` | — | **`1,325 t/s`** | `1,185 t/s` |
| `pp16384` | `751 t/s`\* | — | **`1,387 t/s`** | `1,317 t/s` |
| `tg conv` | `39.9 t/s` | `36.9 t/s` | `55.0 t/s` | **`58.4 ± 1.1 t/s`**（`-r 3`） |
| `tg struct` | `78.2 t/s` | `62.9 t/s` | `81.1 t/s` | **`149.8 ± 0.5 t/s`**（`-r 3`） |
| `tg prose` | `43.4 t/s` | `43.1 t/s` | `56.5 t/s` | **`67.5 ± 1.0 t/s`**（`-r 3`） |

\* MXFP4 `pp16384` 来自上表早先的 `basalt-bench` 基线；MXFP4 列的 `pp8192` 与 `tg` 值是 `250 W` 下配套的 4 次 ABBA 验证中两次运行的候选均值（`B1`/`B2`）。在两块对称的 16 GB 卡上，`--gpu-mode peer` 在长上下文 STQ 预填充上领先（`pp8192` 上对 MXFP4 `peer` `+6.6%`、对 STQ `split` `+11.8%`，`pp16384` 上对 `split` `+5.3%`，以及对 1-GPU `tg conv` `+49%` / `tg struct` `+29%` / `tg prose` `+31%`），而 `--gpu-mode split` 在解码上领先（对 MXFP4 `peer` `tg conv` `+46%`、`tg struct` `+92%`、`tg prose` `+56%`）。

#### 双 GPU 工作站（`--gpu-mode split --kv fp16`、`0%` 溢出、`21,504 / 21,504` 专家）

| 测试 | 吞吐 | 接受 % | 草稿长度 |
|---|---:|---:|---:|
| `pp16384`（`16,608` tok） | **3,039 t/s** | — | — |
| `tg conv` | **108.4 t/s** | 53.95% | 3.04 |
| `tg struct`（`6,261` tok） | **266.3 t/s** | 99.40% | 6.58（`7.55` tok/趟） |
| `tg prose` | **108.0 t/s** | 45.54% | 3.00 |