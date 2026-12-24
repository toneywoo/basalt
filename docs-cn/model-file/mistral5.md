# Mistral 5 Nano 包

> 译自 [docs/model-file/mistral5.md](../../docs/model-file/mistral5.md)｜基线 commit `a90835e`（2026-12-24 随上游 main 重译）｜2026-12-19 译｜[索引与约定](../INDEX.md)

包（`Mistral-5-Nano-Preview-MXFP4.basalt`）仅从 Mistral 的合并版发布构建
（[mistralai/NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview)，修订版
`9cd610c3f4de49ebdaed5ca745acee74757713d6`，Mistral 5 Ecosystem Open-Weight License）：`consolidated-*.safetensors`、
`params.json` 与 `tekken.json`。MTP 起草器的块在发布里。持有 `params.json` 与 `tekken.json` 的目录上，
`convert.py --checkpoint` 运行的就是 [checkpoint_mistral5.py](../../tools/convert/checkpoint_mistral5.py)；`--drafter` 与 `--head`
不适用。

构建好的包在 Hugging Face 上：

```sh
hf download jesdga/Mistral-5-Nano-Basalt Mistral-5-Nano-Preview-MXFP4.basalt --local-dir models
```

自己转换它：

```sh
hf download mistralai/NemoChonk-Nano-95B-A7B-Preview --revision 9cd610c3f4de49ebdaed5ca745acee74757713d6 \
  --local-dir Mistral-5-Nano-Preview
python3 tools/convert/convert.py --checkpoint Mistral-5-Nano-Preview \
  --out Mistral-5-Nano-Preview-MXFP4.basalt --workers 16
```

`--no-vision` 不留图像编码器；`--name` 设定 API 报告的名字。转换只读发布一次、不整持任何张量，在核心足够多、磁盘够快的机器上要几分钟。

## 文件里持有什么

模型有 72 个块（32 个 DeltaProduct 混合器、8 个稀疏注意力、28 个 MoE 与 4 个稠密 MLP）以及 MTP 块。

| 部分 | 格式 |
| --- | --- |
| 28 个 MoE 层与 MTP 块的被路由专家（每层 512、top 10、hidden 3,072、专家宽 4,096、潜 768） | MXFP4，发布的位，原样打包 |
| 稀疏注意力投影、索引器查询 | MXFP8，发布自己的块 32 规模之下 |
| 共享专家、稠密 MLP、MTP 输入投影 | MXFP8，发布自己的块 32 规模之下 |
| DeltaProduct 混合器投影 | MXFP8，每 32 值最小的 2 的幂规模 |
| 输出 head | MXFP8，每 32 值最小的 2 的幂规模（起草器在加载时用它的行的 2 位副本筛选；主模型验证，在单请求窗口里、卡有富余时经整个 head 的 2 位副本） |
| token 嵌入、路由器、潜投影、decay 与 beta 投影、索引器键与 head 权重 | BF16，按存储 |
| 范数、短卷积、decay 项、残差流的读、写与保留 logits、路由器偏置 | F32 |
| 视觉塔、合并器与适配器 | BF16，按存储 |

## 节

- `experts`、`experts.layout`：28 个 MoE 层与 MTP 块（最后）的被路由专家，每层 512 个，每专家一个 `[up | down]` 顺序的 MXFP4（ggml 类型 39，每 32 值 17 字节）blob（没有 gate 矩阵），从发布的 E2M1 半字节与 UE8M0 块规模逐位打包。`experts.layout` 在头行之后每层一行 `layer gu_type d_type offset blob_bytes`。
- `gguf`：其余每个张量在 Basalt 的 `mistral5` 名字下，每个一种形式（`meta.tensors` 给出类型、形状、尺寸与它的做法）：
  - MXFP8（类型 46，四个 UE8M0 规模然后每 128 值 128 个 E4M3 码），从 BF16 一次舍入：稀疏注意力的投影、索引器的查询、共享专家、稠密 MLP 与 MTP 输入投影在发布自己的块 32 规模之下（`mxfp8_release`）；DeltaProduct 投影与输出 head 在把最大幅度带进 448 以内的每 32 值最小 2 的幂规模之下（`mxfp8_own`）。
  - BF16 按存储：token 嵌入、路由器、潜投影、decay 与 beta 投影、索引器的键与 head 权重，以及视觉塔、合并器与适配器。
  - F32：范数、短卷积、decay 项、残差流的读、写与保留 logits、路由器偏置。
- `tokenizer/*`：词表、合并、token 类型与一个分词器文件，来自 `tekken.json`（字节级的秩作合并；1,000 个控制 token 在最前）。
- `meta`：来自 `params.json` 的模型设置（`gguf_kv`）、张量表、来源（文件名、尺寸与每个分片的一个指纹）、`params.json` 与 `tekken.json` 的哈希，以及许可证。

没有 `vision/mmproj` 节：图像编码器的张量（`v.*`）在 `gguf` 里，引擎从那里暂存它们。每个张量如何舍入、它在质量上花什么：[精度](../precision/mistral5.md)。

## 校验

```sh
python3 tools/convert/convert.py --verify Mistral-5-Nano-Preview-MXFP4.basalt --checkpoint Mistral-5-Nano-Preview --workers 16
```

对着构建它所用的发布读回包、什么都不写：每个节的 SHA-256、来源与两个 JSON 文件对照 `meta`、张量表对照转换器对发布的计划、每个专家与每个从发布重复的张量（舍入是确定性的）逐字节比较、专家布局，以及分词器节。一切都相符时退出 0。`tools/convert/test_checkpoint_mistral5.py` 转换并校验一个小的合成发布，并表明任何节种类里翻转的一个字节都会被拒绝。