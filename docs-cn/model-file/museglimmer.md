# Muse Glimmer 1.5 包

> 译自 [docs/model-file/museglimmer.md](../../docs/model-file/museglimmer.md)｜基线 commit `c3500f69`（2026-12-31 随上游 main 重译）｜2026-12-21 译｜[索引与约定](../INDEX.md)

包（`Muse-Glimmer-1.5-30B-NVFP4.basalt`）仅从 Meta 的 NVFP4 发布构建
（[meta-models/Muse-Glimmer-1.5-30B-NVFP4](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4)，Apache-2.0）：
NVIDIA Model Optimizer 对量化感知训练权重的 `MIXED_PRECISION` 导出。
持有 `config.json` 且其 `model_type` 为 `muse_glimmer` 的目录上，`convert.py --checkpoint` 运行的就是
[checkpoint_museglimmer.py](../../tools/convert/checkpoint_museglimmer.py)；`--head` 与 `--dflash2` 不适用。
视觉塔经 [checkpoint_museglimmer_vision.py](../../tools/convert/checkpoint_museglimmer_vision.py) 与它一起转换。
`--drafter` 把 Meta 的 DFlash 2 起草器
（[meta-models/Muse-Glimmer-1.5-30B-NVFP4-assistant](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4-assistant)，
Apache-2.0）以 `dflash.*` 张量加入（[checkpoint_museglimmer_drafter.py](../../tools/convert/checkpoint_museglimmer_drafter.py)）。

```sh
hf download meta-models/Muse-Glimmer-1.5-30B-NVFP4 --local-dir Muse-Glimmer-1.5-30B-NVFP4
hf download meta-models/Muse-Glimmer-1.5-30B-NVFP4-assistant --local-dir Muse-Glimmer-1.5-30B-NVFP4-assistant
python3 tools/convert/convert.py --checkpoint Muse-Glimmer-1.5-30B-NVFP4 --drafter Muse-Glimmer-1.5-30B-NVFP4-assistant \
    --out Muse-Glimmer-1.5-30B-NVFP4.basalt
```

`--name` 设定 API 报告的名字。转换读发布一次、约一分钟。

## Meta 的位，未改动

包里每个值都是发布的字节。没有东西被舍入、重新量化或转换成另一种格式。包以三种无损方式移动字节，校验步骤把每一种都还原：

- NVFP4 块规模（每 16 值一个 UE4M3 字节）按 `NVFP4_PLANES` 的 128 行 x 4 组瓦片摆放。字节相同；只有它们的顺序改变。
- 一层的 `q_proj`、`gate_proj`、`k_proj` 与 `v_proj` 按行堆叠成一个矩阵 `attn_qgkv`。它们的 E2M1 码与块规模不变地复制。这个堆叠之所以可能，只因为四者共享一个张量规模（`weight_scale_2`），转换器检查它、发布的量化规格陈述它。
- token 嵌入与输出 head 有 202,048 行、它不是 128 的倍数。它们用零行垫补到 202,112。
- 视觉塔的 MXFP8 矩阵（E4M3 码、每 32 值一个 UE8M0 规模）按 MXFP8 块（类型 46）摆放：每 128 值先它 32 值组的四个规模字节、然后 128 个码。一层的 `q_proj`、`k_proj` 与 `v_proj` 按行堆叠成一个矩阵 `v.blk.N.attn_qkv`、它们的偏置一个接一个。

## 文件里持有什么

模型有 52 层：39 个滑动窗口层（窗口 2,048、旋转位置）与 13 个全局层（每第四层、无旋转位置），hidden 6,656、32 个查询头与 2 个 128 的 key/value 头、门控注意力，以及宽 19,968 的 SwiGLU MLP。

| 部分 | 格式 |
| --- | --- |
| 注意力投影（`attn_qgkv`：q、gate、k、v；`attn_output`）、MLP（`ffn_gate`、`ffn_up`、`ffn_down`）、token 嵌入、输出 head | NVFP4（类型 45、`NVFP4_PLANES`）：E2M1 码按存储、然后瓦片中的 UE4M3 块规模；FP32 的 `weight_scale_2` 作为 `<name>.scale` |
| MLP 的静态激活规模（`input_scale`） | F32 `<name>.input_scale`、按存储（引擎按 token 缩放 MLP 的提示词激活，如模型训练时那样） |
| 范数（一层的四个居心范数、最终范数） | BF16、按存储（引擎对居心范数应用 `1 + w`） |
| 视觉注意力（`v.blk.N.attn_qkv`、`v.blk.N.attn_out`）与 MLP 的第二个乘积（`v.blk.N.ffn_down`） | MXFP8（类型 46）、码与规模按存储 |
| 视觉 MLP 的第一个乘积（`v.blk.N.ffn_up`） | NVFP4（类型 45）、同文本模型的 |
| 视觉 patch 嵌入、位置表、层范数、偏置、适配器（`v.adapter_fc1`、`v.adapter_fc2`）、投影（`v.projection`） | BF16、按存储 |

起草器（`dflash.*`）：五个非因果滑动窗口层、它们的注意力与 MLP 坐在双抽头动态卷积之内、模型五层输出的一个投影、以及一个低秩候选选择器。它没有自己的嵌入或 head；它读模型的。

包持有起草器时引擎运行它（`--spec`，带起草器默认 16、不带 0；0 或 1 关闭）：每个被抽取层的输出在该层结束时过它的投影块、提示词分块与解码窗口皆然，一个草稿是 16 行的一个块（最后的 token、然后 15 个掩码 token）、在模型的 head 的它的乘数与 softcap 之前打分，如发布给候选打分的那样。模型检查每个草稿，所以贪心输出在带与不带它时相同。

| 部分 | 格式 |
| --- | --- |
| 特征投影（`dflash.fc.0` .. `dflash.fc.4`：发布在五层输出并排上的矩阵、切成它的五个列块、每层一个、码与规模不变）、注意力（`attn_q`、`attn_k`、`attn_v`、`attn_output`）与 MLP（`ffn_gate`、`ffn_up`、`ffn_down`）投影 | NVFP4（类型 45、`NVFP4_PLANES`）同模型的、每个带它的 FP32 `weight_scale_2` 作为 `<name>.scale`；或选入的 `STQ_PAIR1`（类型 192..212） |
| 卷积（`attn_conv` / `ffn_conv`：`.weight` 内核投影、`.base` 基内核）、范数、选择器（`selector.hidden.weight`、`selector.pred`、`selector.succ`） | BF16、按存储；`attn_conv.weight`、`ffn_conv.weight` 与 `selector.hidden.weight` 也接受选入的 `STQ_PAIR1`（类型 192..212） |

## 节

- `gguf`：Basalt 的 `museglimmer` 名字下的每个文本张量；`meta.tensors` 给出每一个的类型、形状、尺寸与移动（`nvfp4_as_stored`、`weight_scale_2`、`as_stored`）。
- `tokenizer/*`：词表、合并、token 类型与一个分词器文件，来自 `tokenizer.json`（字节级 BPE、200,000 个 token 与 2,048 个特殊）与聊天模板。
- `meta`：来自 `config.json` 的模型设置（`gguf_kv`）、张量表、来源（文件名、尺寸与每个分片的一个指纹）、`config.json` 的哈希，以及许可证；带起草器时，它的设置在 `museglimmer.dflash.*` 下、它的文件与 `config.json` 在 `meta.drafter` 里。

## 校验

```sh
python3 tools/convert/convert.py --verify Muse-Glimmer-1.5-30B-NVFP4.basalt --checkpoint Muse-Glimmer-1.5-30B-NVFP4
```

对着它构建所用的发布读回包、不写任何东西。它检查每个节的 SHA-256、对着 `meta` 的来源与 `config.json`、对着转换器的计划的张量表，以及分词器节。然后它独立于转换器检查发布的位：对每个包张量它还原上面的移动（拆开堆叠、检查垫补行为零并丢掉它们、把块规模从它们的瓦片里取回、把 MXFP8 块拆回码与规模）并把结果与发布的张量逐字节比较。它还检查发布的每个文本与视觉张量都在包里。带起草器的包也接受 `--drafter DIR`：起草器的文件与 `config.json` 对着 `meta.drafter` 检查、每个起草器张量同样逐字节。一切都一致时它以 0 退出。`tools/convert/test_checkpoint_museglimmer.py` 转换并校验一个小型合成发布、并展示一个翻转的字节被拒绝。

## STQ 包

稠密 STQ-Trellis（`PAIR1`）包把 52 层的五个稠密投影（`attn_qgkv`、`attn_output`、`ffn_gate`、`ffn_up`、`ffn_down`）中任意或全部、和/或 DFlash 2 起草器的 51 个稠密 GEMM 投影（`dflash.fc.0..4`、每层的 `attn_q`/`attn_k`/`attn_v`/`attn_output`/`ffn_gate`/`ffn_up`/`ffn_down`、`attn_conv.weight`/`ffn_conv.weight` 与 `dflash.selector.hidden.weight`）替换为 `STQ_PAIR1` blob、同时保持 token 嵌入、输出 head、范数、视觉塔、起草器范数、卷积基与候选查找表（`dflash.selector.pred`、`dflash.selector.succ`）在它们原来的格式里：

- **主干格式独立：** STQ 起草器张量逐张量检测、独立于主干格式，对 NVFP4、MXFP8 与 STQ 主干都工作（没有新 CLI flag）。起草器层内，`ffn_gate` 与 `ffn_up` 必须用同一格式（`STQ_PAIR1` 或 NVFP4）。带原生 NVFP4/BF16 起草器的现有包零额外显存或运行时开销。
- **节与类型：** STQ 投影张量住在 `stq` 节下、用相同的张量名（`<name>.weight`）、类型 id `192..212` 对应 `rate_n = 24..64`（步长 2、1.50 至 4.00 bpw）、形状 `[K, rows]`。所有 `STQ_PAIR1` 起草器矩阵打包进单个 4 KiB 对齐的设备 slab，纯 STQ 起草器跳过 cuBLAS 提示词暂存（`wb_` 与 `blas_ws_`）。
- **元数据：** `meta.stq` 记录 STQ 格式元数据与逐投影布局（`stq.layout`）；`attn_qgkv` 保持与 NVFP4 包相同的堆叠 `[q, gate, k, v]` 行布局。
- **校验：** `tools/convert/verify_museglimmer_stq.py` 检查节哈希、张量形状、`STQ_PAIR1` 字节长度，以及对着 BF16 检查点的可选反量化（`tools/convert/test_verify_museglimmer_stq.py`）。
- **码率图：** 发布于 [Hugging Face](https://huggingface.co/florian862-art/Muse-Glimmer-1.5-30B-STQ-Basalt) 的四档阵容把全部 260 个投影（`52` 层 × `attn_qgkv`、`attn_output`、`ffn_gate`、`ffn_up`、`ffn_down`）以自适应混合码率分配替换（注意力平均比 MLP 多分配 `0.50 bpw`）：`3.50bpw-Attn4.00`（`4.00` attn / `3.00–4.00` MLP、加权平均 `3.59 bpw`）、`3.00bpw-Attn3.50`（`3.25–3.75` / `2.50–3.625`、平均 `3.09 bpw`）、`2.50bpw-Attn3.00`（`2.75–3.25` / `2.00–3.125`、平均 `2.59 bpw`）与 `2.00bpw-Attn2.50`（`2.25–2.75` / `1.625–2.625`、平均 `2.09 bpw`）。

## 8 位包

从 BF16 检查点构建的包把文本模型持有为 MXFP8（类型 46：每 128 值四个 UE8M0 规模字节、然后
128 个 E4M3 码；形状 `[K, rows]`）与 `general.file_type` 46：

- **张量：** `token_embd.weight` 与 `output.weight`（词表用零行垫补到 128 的整瓦片），以及
  每层的 `attn_qgkv`、`attn_output`、`ffn_gate_up`（gate 的行、然后 up 的行）与 `ffn_down`。范数是
  检查点的 BF16 字节。没有张量规模、输入规模或分开的 `ffn_gate` 与 `ffn_up`：混合
  两种格式的包在打开时按张量的名字被拒绝。
- **塔与起草器：** `v.` 张量是用 `--vision-from` 给出的 NVFP4 发布的、`dflash.`
  张量是 `--drafter` 的，如 NVFP4 包一样逐字节。`meta.vision` 记录它们来自的发布
  （它的 `config.json` 哈希与分片指纹）。
- **元数据：** `meta.checkpoint` 点名 BF16 检查点与舍入；文本张量的来源是
  `mxfp8_own`。
- **校验：** `convert.py --verify PACK --checkpoint BF16_DIR --drafter DIR --vision-from NVFP4_DIR` 重复
  转换并把每个文本张量与它比较，并把塔与起草器与它们的发布逐字节
  比较。`tools/convert/test_checkpoint_museglimmer_mx8.py` 转换并校验一个小型合成检查点、检查
  每个码对着最近的 E4M3 值、并展示一个被改的字节被拒绝。