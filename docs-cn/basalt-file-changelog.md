# `.basalt` 文件格式变更

> 译自 [docs/basalt-file-changelog.md](../docs/basalt-file-changelog.md)｜基线 commit `a90835e`（2026-12-24 随上游 main 重译）｜2026-12-12 译｜[索引与约定](INDEX.md)

版本是文件头里 magic 之后的 `u32`。引擎读版本 2 与 3；
[模型文件](model-file.md)页描述当前那个。

## 版本 3

当前版本，为每个包写它，无论一个文件还是分片。它的小节是版本 2 的。

- **分片：** 一个包可以来在 `NAME-01.basalt`、`NAME-02.basalt`、…这些文件里；文件头的保留字节持有该文件的
  分片号、其后分片的数量与包 id，一个小节条目点名持有它的那一片，第 1 片的索引列出其后各片的大小。
  这些字段为零即一个文件的包。版本 2 的包总是一个文件；版本 2 之下的分片被拒绝。只读版本 2 的引擎把任何
  版本 3 的包作为更新的格式拒绝。见[包的分片](model-file.md#包的分片)。

## 版本 2

仍然读（一个文件的包）。引擎拒绝版本 1 的文件并点名
[tools/migrations/basalt_v1_to_v2.py](../tools/migrations/README.md)、它从版本 1 的文件写出版本 2 的文件、
无需下载或任何重新量化。

- **包含：** `meta`、`tokenizer/*`、`dense`、`dense.index`、`experts`、`experts.layout`、`gguf`、`mtp/*`、`hc8`、
  `dspark/gguf`、`vision/*`。
- **新增 `hc8`、现为必需：** 解码读取的 hyper-connection 矩阵的 int8 副本、于是一个
  启动按原样读它们、跳过读取与量化 BF16 矩阵。
- **移除 `profile`：** 专家 profile 决定哪些专家在启动时进显存。它是独立于权重改进的
  放置策略、所以它移到了引擎（`data/profiles`）、那里更好的 profile 不需要新文件。
- **`experts.layout` v7、无版本变化：** gate 与 up 行类型不同的层（Unsloth 的 UD-IQ1_S：一个层上 IQ2_S gate
  与 IQ2_XXS up）在 `# experts v7` 头下以第六列给出 up 类型。转换器只为这样的模型写 v7；
  其余每个包保留 v5（GGUF）或 v6（NVFP4）。v7 之前的引擎拒绝 v7 包并要求
  更新。
- **EXL3 专家类型、无版本变化：** `experts.layout` v5 类型 `160 + 2K`
  （K = 1 到 8、1.5、2.5、3.5；[模型文件](model-file/qwen38-flash-next.md#flash-next-exl3-包)）。它们之前的引擎
  把这样的包作为没有 kernel 的专家格式拒绝。
- **`experts.layout` v8 与 STQ PAIR1 专家类型（`192..212`、`213..216` 与 `217..227`）、无版本变化：** `# experts v8` 按专家存储
  `(gu_type, d_type, offset, blob_bytes)` 记录、所以混合速率的包在文件与 RAM 层级里把每个专家紧凑打包、
  不向最宽的专家垫补。STQ PAIR1 trellis 专家用 W16 类型 id `192..212`（`24..64` 中偶数 `n` 的
  `192 + (n - 24) / 2`、16 位码字窗口、`0.125`-bpw 步进的 `1.50` 到 `4.00` bpw）、追加的 sub-24 W16
  类型 id `213..216`（`16..22` 中偶数 `n` 的 `213 + (n - 16) / 2`、`1.00` 到 `1.375` bpw、
  复用 `n=24/26` 的码本行而不改动 `192..212`）、以及 W18 类型 id `217..227`（`44..64` 中偶数 `n` 的
  `217 + (n - 44) / 2`、18 位码字窗口）、在与 EXL3 同样的 Hadamard-128 旋转 16 x 16 tile
  布局上、带无 LUT 的位算术码本（`tools/convert/stq_pack.py`）。一个包可以用任一种窗口、
  或按专家混用两种（`meta.stq.window` 为 `16`、`18` 或 `16+18`）。v8 / PAIR1 之前、sub-24 类型
  （`213..216`）之前或 W18 类型（`217..227`）之前的引擎拒绝这样的包。
- **稠密 STQ `PAIR1`（`stq` 节与 `stq.layout`）、无版本变化：** 稠密模型（Muse Glimmer 1.5）把逐投影的
  `STQ_PAIR1` blob 存在 `stq` 节下、类型 id `192..212`（`rate_n = 24..64`、1.50 到 4.00 bpw）、
  带 `meta.stq` / `stq.layout` 元数据（[Muse Glimmer 1.5 包](model-file/museglimmer.md#stq-包)）。
  稠密 STQ 支持之前的引擎拒绝这样的包。
- **EXL3 n-gram 行类型、无版本变化：** 类型 `180 + K`（K = 1 到 8、每 160 值行 `2 + 20K`
  字节）的 `per_layer_token_embd.weight`、旁边是
  `per_layer_token_embd.head_bias`（F16、160 x 16）
  （[模型文件](model-file/qwen38-flash-next.md#flash-next-exl3-包)）。它们之前的引擎按类型拒绝这个表。
  行宽是张量的 `ne0`（`2 + ne0 K / 8` 字节、偏置 `ne0` x 16）、即模型的 `n_embd` / 16：
  Qwen4-35B-A3B 的行是 128 个值（[模型文件](model-file/qwen4-35b-a3b.md#qwen4-35b-a3b-exl3-包)）。
  文件允许 16 的任意倍数；引擎按整的 32 值块读取、至多 160。v0.7.0 至 v0.7.2 按块几何
  拒绝宽度不是 160 的表。
- **张量类型 45、`NVFP4_PLANES`、无版本变化：** 作为码平面与 128 x 4-tile UE4M3 规模的 NVFP4（TMA
  布局；[模型文件](model-file/qwen38-27b.md#nvfp4_planes张量类型-45)）、FP32 规模是单独的 `<name>.scale`。Qwen3.8-27B
  包的 MLP 与 head 用它；引擎拒绝那个包较早的 ggml 块形式。
- **张量类型 44、`F8_E4M3`、无版本变化：** 每值一个 E4M3 码、矩阵的 FP32 规模作为单独的
  `<name>.scale` 张量（F32 [1]）、如 NVIDIA 的 FP8 检查点存储它们的那样。Qwen3.8-27B 包的投影用它。引擎
  在它之前的按名拒绝这样的张量（"the dense kernels read ..."）。
- **Engram 行类型、无版本变化：** `engram` 节持有 IQ4_NL、Q5_K、Q6_K、MXFP4 或 MXFP8 的行
  （类型 43：一个 E8M0 规模、然后每 32 值 32 个 E4M3 码、如 Unsloth 的独立表存储它的那样）、几何在
  `meta.engram`（`type_id`、`row_values`、`row_bytes`）里。更宽集合之前的引擎拒绝
  未知的 `type_id`。
- **新增 `dspark/gguf`、可选、无版本变化：** DeepSeek 包的 DSpark 草稿器。引擎忽略它
  不点名的节、所以它之前的引擎把这样的包普通运行、而没有它的包在任何引擎上普通运行。
- **新增 `dmtp`、可选、无版本变化：** qwen4exp 包的 DMTP 草稿器（hyper-connection 上的 DFlash2 草稿、
  带 MTP T1 残差）、整体连同它的张量表存储在 `meta.dmtp`
  （[tools/convert/dmtp_attach.py](../tools/convert/dmtp_attach.py)）里。它坐在 `dflash2` 节旁边、需要
  包的 `mtp/*` 节与一个为已发布草稿点名模型（Qwen4-35B-A3B）的 `gguf_kv.general.name`；引擎忽略它不点名的节、
  所以它之前的引擎把这样的包
  普通运行、而没有它的包在任何引擎上普通运行。
- **新增 `meta.dflash2.mean_layers`、可选、无版本变化：** qwen4exp 包的 DFlash 2 起草器读取那些层的
  hyper-connection 流的均值时、用它代替 `target_layers`。它之前的引擎拒绝该起草器；
  那里用 `--drafter mtp` 运行。
- **裁剪 `meta`：** 无 `sampling`（服务器读 GGUF 元数据的 `general.sampling.*` 键）、无 `profile` 或
  `hc8` 记录、无转换器修订——那些在每节被替换时都变的出处。

## 版本 1

- **包含：** `meta`（带 `sampling`、`profile` 与 `hc8` 记录和转换器的 git 修订）、
  `tokenizer/*`、`dense`、`dense.index`、`experts`、`experts.layout`、`gguf`、`mtp/*`、`profile`、可选的 `hc8`、
  `vision/*`。
- 第一个单文件格式：引擎、服务器与视觉 sidecar 加载的一切。没有 `hc8` 时
  引擎在每次启动量化 hyper-connection 矩阵。