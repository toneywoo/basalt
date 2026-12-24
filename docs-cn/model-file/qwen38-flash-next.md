# Flash-Next 包

> 译自 [docs/model-file/qwen38-flash-next.md](../../docs/model-file/qwen38-flash-next.md)｜基线 commit `a90835e`（2026-12-24 随上游 main 重译）｜2026-12-12 译｜[索引与约定](../INDEX.md)

## Flash-Next NVFP4 包

官方文件是 NVIDIA 的检查点（[nvidia/Qwen3.8-Flash-Next-NVFP4](https://huggingface.co/nvidia/Qwen3.8-Flash-Next-NVFP4)、
修订 `fc694b54`），稠密投影为 Q6_K。转换器直接读 safetensors：专家逐位搬移，稠密
张量从 BF16 量化一次。

```sh
hf download nvidia/Qwen3.8-Flash-Next-NVFP4 --revision fc694b54 --local-dir nvidia

# 6-bit dense (the official file)
python3 tools/convert/convert.py --sections-from Qwen3.8-FN-UD-Q4_K_XL.basalt --checkpoint nvidia \
    --out Qwen3.8-FN-NVIDIA-NVFP4.basalt --name "Qwen3.8-Flash-Next NVIDIA-NVFP4"

# 8-bit dense variant
python3 tools/convert/convert.py --sections-from Qwen3.8-FN-UD-Q4_K_XL.basalt --checkpoint nvidia --dense-q8-0 \
    --out Qwen3.8-FN-NVIDIA-NVFP4-Q8.basalt --name "Qwen3.8-Flash-Next NVIDIA-NVFP4"
```

`--mtp-dense FILE`（官方 NVFP4、UD-IQ1_M、UD-IQ2_XS 或 UD-IQ3_XXS 包的 `mtp/dense` 字节）换入一个调过的草稿器层；转换器
把它记在 `meta.mtp.dense`。基础的词表必须是 NVIDIA 的。

## Flash-Next QAD 包

NVFP4 包的另一种选择，来自 NVIDIA 的量化感知蒸馏导出
（[nvidia/Qwen3.8-Flash-Next-NVFP4-QAD](https://huggingface.co/nvidia/Qwen3.8-Flash-Next-NVFP4-QAD)）：更低的 PPL、离
BF16 更远、并不更快（[实测](../precision/qwen38-flash-next.md#qad-检查点)）。被路由专家保留它们的 NVFP4 码与
规模；MXFP8 投影与 NVFP4 共享专家变成 Q6_K（行不是整块处为 Q8_0），索引器与
GDN 的 a/b 行为 BF16，FP8 的 n-gram 分片为 Q8_0。草稿器与视觉塔来自基础包。

```sh
hf download nvidia/Qwen3.8-Flash-Next-NVFP4-QAD --local-dir qad
python3 tools/convert/convert.py --sections-from Qwen3.8-FN-NVFP4.basalt --checkpoint qad \
    --out Qwen3.8-FN-NVFP4-QAD.basalt --name "Qwen3.8-Flash-Next NVFP4-QAD"
```

## Flash-Next FP4-Local 包

`--checkpoint` 也读 Model Optimizer 的 FP4-Local 布局，如
[nvidia/Qwen3.8-Flash-Next-FP4-Local](https://huggingface.co/nvidia/Qwen3.8-Flash-Next-FP4-Local)：分片坐在 `tensors/`、
被路由专家的规模是 CSF 流对（`weight_scale.nvfp4_csf_fixed`、`weight_scale.nvfp4_csf_exceptions`）、
投影是 MXFP8、范数权重 F32、n-gram 表 NVFP4。

- **专家：** 每个 CSF 对逐位解码为 UE4M3 规模；码与规模随后如 NVFP4 包一样搬移。
- **投影：** MXFP8 值（E4M3 码、每 32 一个 E8M0 规模）精确加宽为 f32，然后变成 Q6_K（行
  不是整块处为 Q8_0），或引擎读 BF16 处为 BF16，如 QAD 包。
- **N-gram 表：** E2M1 码 × UE4M3 块规模 × `weight_scale_2`，存为 Q8_0（一次舍入）。
- **草稿器与视觉：** 从基础包复制。

```sh
hf download nvidia/Qwen3.8-Flash-Next-FP4-Local --revision b9ce18a6 --local-dir fp4-local
python3 tools/convert/convert.py --sections-from Qwen3.8-FN-NVFP4.basalt --checkpoint fp4-local \
    --out Qwen3.8-FN-FP4-Local.basalt --name "Qwen3.8-Flash-Next FP4-Local"
```

## Flash-Next EXL3 包

来自 ExLlamaV3 检查点（Hugging Face 上的 [Qwen3.8-Flash-Next-exl3](https://huggingface.co/turboderp/Qwen3.8-Flash-Next-exl3)）。
被路由专家保留它们的 trellis 词与 fp16 `suh` / `svh` 向量；其余每个张量以双精度重建并
存一次（[精度](../precision/exl3.md)）。分词器、草稿器与视觉来自基础包，它必须
是同一模型的；n-gram 表也是如此，除非检查点有 `ngram_embedding.safetensors`。

```sh
python3 tools/convert/convert.py --sections-from Qwen3.8-FN-NVFP4-DQ8.basalt --exl3 DIR --out Qwen3.8-FN-EXL3.basalt
```

分词器节、以及随它的聊天模板，是基础包的。同一模型的调过模板可用
`--chat-template FILE` 放入：它写为 `tokenizer/chat_template.jinja`、在 `tokenizer.chat_template` 中重复，其
摘要记在包的元数据里。分词器与词表仍是基础的。

`experts.layout` v5 的类型是 `160 + 2K`（K = 1 到 8、1.5、2.5、3.5）；一个 blob 是 gate、up 与 down 的 trellis，随后
是它们的六个 fp16 向量。

`DIR` 里有 `ngram_embedding.safetensors` 时，`per_layer_token_embd.weight` 的类型是 `180 + K`（K = 1 到 8）：160
值的行、每行 `2 + 20K` 字节（一个 fp16 规模与 160 个 K 位的步长），且 `per_layer_token_embd.head_bias`（F16、160 x 16）
持有各 head 的偏置。`--ngram-from-base` 改为保留基础包的表；`meta.exl3.n_gram_table` 说明是哪一个。

## 带规模的 FP8 嵌入表

读取器接受存为 F8_E4M3（类型 44）、每值一个字节的 `per_layer_token_embd.weight`。
把 `meta.gguf_kv` 里的 `basalt.ple.scale` 设为该表的正、有限的 FP32 规模。主机把
每个解码值乘以该规模，直接读取与内存中查找都如此。读取器拒绝
缺失或无效的规模。这个设置独立于专家投影与它们的规模。