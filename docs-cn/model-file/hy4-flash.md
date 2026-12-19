# Hy4-flash 包

> 译自 [docs/model-file/hy4-flash.md](../../docs/model-file/hy4-flash.md)｜基线 commit `be8125f3b`｜2026-12-12 译｜[索引与约定](../INDEX.md)

## Hy4-flash NVFP4 包

NVFP4 包（`Hy4-flash-NVFP4.basalt`）来自腾讯的
BF16 检查点（[tencent/Hy4-flash](https://huggingface.co/tencent/Hy4-flash)，148 个分片，Tencent Hy License 1.0），经三个
输入：经 llama.cpp 的 `convert_hf_to_gguf.py --outtype bf16` 转成 BF16 GGUF 的检查点（llama.cpp 0a054d0b0，它
有 `hy_v4_flash`）、作 llama.cpp `mmproj-Hy4-flash-BF16.gguf` 的视觉投影器，以及 DFly2 草稿器——检查点的
`model.dfly_layers.*` 张量（它的最后一个分片 `model-00148-of-00148.safetensors`，或带那些 87 个张量的旁文件）。

```sh
python3 tools/convert/convert.py --gguf Hy4-flash-BF16.gguf --nvfp4 --hf-dir tencent-Hy4-flash \
    --mmproj mmproj-Hy4-flash-BF16.gguf --dfly tencent-Hy4-flash/model-00148-of-00148.safetensors \
    --out Hy4-flash-NVFP4.basalt --name "Hy4-flash NVFP4"
python3 tools/convert/convert.py --verify Hy4-flash-NVFP4.basalt --gguf Hy4-flash-BF16.gguf
```

- 被路由专家（层 1 到 41）NVFP4（类型 40）：blob `[gate | up | down]` 与 FP32 尾部 `{s_gate, s_up, s_down, 0}`；每矩阵张量规模 amax / (6 x 448)，每 16 值在 amax / 6 的一半
  到四倍之间取平方误差最小的 UE4M3 规模（27B 包的舍入）。
- BF16 投影（注意力、潜变量、共享专家、稠密 FFN、Engram key/value、索引器、嵌入）为 Q8_0、按 ggml 的参考
  舍入；`--dense-q6k` 把整 256 值行的投影作 Q6_K。head 保持 BF16（引擎加载时把它舍入为 Q8_0）；范数、hc、路由器与偏置按存储为 F32。
- Engram 表：E4M3 码（类型 43），舍入到最近、平局取偶，无规模；精确的分数与 RMS 误差去
  `meta.quantized_from.engram`。
- 分词器与聊天模板是 GGUF 的，除非它们等于 `--hf-dir` 的否则被拒绝。`vision/mmproj` 与 `dfly` 整体持有旁文件；
  `--hf-dir` 还提供 `LICENSE` 与 `config.json`。
- 每个舍入都是确定性的并运行一次，
  按 worker 进程分片。`--verify` 对着 BF16 GGUF 重复每个舍入并比较字节；它花的时间与
  构建一样多。每个张量如何舍入：[精度](../precision/hy4-flash.md#权重)。

## Hy4-flash 测试包

来自 [AngelSlim/Hy4-flash-GGUF](https://huggingface.co/AngelSlim/Hy4-flash-GGUF) 的 Q4_K_M（`general.architecture` `hy_v4_flash`）
加模型的 Hugging Face 目录（[tencent/Hy4-flash](https://huggingface.co/tencent/Hy4-flash)：仅 `LICENSE` 与 `config.json`）。什么都不重新量化：每个张量保留它的 GGUF 字节与名。

```sh
python3 tools/convert/convert.py --gguf Hy4-flash-Q4_K_M-00001-of-00002.gguf --hf-dir tencent-Hy4-flash \
    --out Hy4-flash-Q4_K_M-test.basalt --name "Hy4-flash Q4_K_M (test pack)"
python3 tools/convert/convert.py --verify Hy4-flash-Q4_K_M-test.basalt --gguf Hy4-flash-Q4_K_M-00001-of-00002.gguf
```

- `dense`、`dense.index`、`gguf`：如 DeepSeek 包（`gguf` 持有每个非专家张量，所以浮点张量也在
  `dense` 里）。三维张量（`attn_k_b`、`attn_v_b`）在 `meta.tensors` 里保留它们的 GGUF 形状；它们的稠密索引行是
  `(ne0, 其余的乘积)`。投影（注意力、潜变量、共享专家、层 0 的 FFN、Engram key/value、索引器）
  与 token 嵌入为 Q8_0，head BF16，范数、hyper-connection、路由器与偏置 F32。
- `experts`、`experts.layout`：每 MoE 层按层 id 一行，1 到 41（层 0 是稠密的、没有行）。Gate 与 up 是
  Q4_K，down 是 Q6_K（19 层）或 Q4_K（22 层），所以一层的 blob 是两种尺寸之一。
- `engram`：表，96 x 660,006,416 个 `F8_E4M3_RAW`（llama.cpp 的类型 43：每值一个 E4M3 码、无规模），2 MiB 对齐。
- `mtp/dense`、`mtp/dense.index`、`mtp/experts`、`mtp/experts.layout`：GGUF 的 next-n 块（最后一个块），按存储为 BF16、
  像主节一样布局（`meta.mtp.dense_shapes` 有三维形状）。官方检查点没有这样的层，所以
  引擎可以忽略这些节。
- `meta`：`arch` `hy4flash`、`geometry`、`engram`、`rope`（来自 `config.json` 的 MRoPE 节）、`hf_config`（整个
  `config.json`：视觉塔与 DFly2 设置）、`license`。`vision` 与 `dfly2` 在那些节被附加之前是 null。
- `--verify` 把包读回：每个节的 SHA-256、每个源张量在索引、布局或 `meta.tensors` 放置它之处被找到，
  带着它的类型、形状、大小与 SHA-256。