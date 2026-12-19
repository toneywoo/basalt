# Inkling 2 Mini 包

> 译自 [docs/model-file/inkling2.md](../../docs/model-file/inkling2.md)｜基线 commit `be8125f3b`｜2026-12-12 译｜[索引与约定](../INDEX.md)

包（`Inkling-2-Mini-NVFP4-DQ8.basalt` 与 `Inkling-2-Mini-NVFP4-MX8.basalt`）仅来自 Thinking Machines Lab 的官方发布
（[thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)，Apache-2.0）：两个 safetensors 文件
（`model` 与 DSpark 草稿器 `mtp`）、`config.json`、`hf_quant_config.json`、分词器文件与聊天模板。没有其他
输入。[checkpoint_inkling2.py](../../tools/convert/checkpoint_inkling2.py) 是 `convert.py --checkpoint` 在模型类型
`inkling2_loop` 的检查点上运行的东西；`--drafter` 与 `--head` 不适用（草稿器在发布里）。

```sh
hf download thinkingmachines/Inkling-2-Mini --local-dir Inkling-2-Mini
python3 tools/convert/convert.py --checkpoint Inkling-2-Mini --out Inkling-2-Mini-NVFP4-MX8.basalt --name "Inkling 2 Mini"
```

- `experts` 与 `experts.layout`：24 层每层的被路由专家，每层 128 个，每专家一个 blob、按
  `[gate | up | down]` 次序（检查点的 `w13` 行交替 gate 与 up；它们被分开）。`experts.layout` 是一个文本文件，
  在一行头之后每层一行 `layer gu_type d_type offset blob_bytes`。
  - 层 0 到 19（发布的 NVFP4）：NVFP4（类型 40）blob。每 16 值的 E2M1 码与 E4M3 规模逐位搬移，半字节重组为 64 值块；blob 以一个 FP32 尾部 `{s_gate, s_up, s_down, 0}` 结束，
    `s` 是专家各矩阵的 `amax / outer_scale_denominator`（gate 与 up 共享一个来自 `w13` 的 `s`）。
  - 层 20 到 23（发布的 MXFP8），MX8 包：MXFP8（类型 46）blob、无尾部：四个
    UE8M0 规模然后 128 个 E4M3 码的 128 值块（132 字节），发布自己的位。
  - DQ8 包中的同样层：Q8_0 blob、无尾部（每 32 值 34 字节）。每个值是其 E4M3 码乘
    2^(UE8M0 - 127)，按 ggml 的参考 Q8_0 舍入；一个 Q8_0 块是一个 MXFP8 块。舍入误差：
    [精度](../precision/inkling2.md)。`convert.py` 写 MX8 形式；两者都能加载。
  - 引擎一次读专家的一行 256 个值，所以它为每层的专家分配时在最后一个 blob 之后带
    `mmq::read_past_bytes` 个额外的归零字节；文件里没有一个。
- `gguf`：其余每个文本张量，用 llama.cpp 风格的名。注意力投影（q、k、v、相对偏置、门、沉、
  输出）与 k 和 v 短卷积的权重投影为 Q8_0（ggml 对 BF16 值的参考舍入）；token 嵌入与输出 head 按存储为 BF16，超出真实词表的
  垫补行（201,024 中的 200,058）被丢掉，引擎加载时把 head 舍入为 Q8_0；循环
  控制器按存储为 BF16；范数、块残差与消息查询、路由器及其偏置、短卷积抽头、
  相对偏置表与 clip 规模为 F32（精确）。草稿器的张量以 `dspark.*` 在其中，按存储为 BF16 与 F32。
- `vision/mmproj`：视觉塔，按 llama.cpp 的 clip GGUF（投影器 `inkling2v`），按存储为 BF16 与 F32。
- `tokenizer/*` 与 `meta`：发布的分词器文件与聊天模板、它的几何（24 层、前奏、核心与尾声
  范围、循环的遍数、专家）与它的许可证；pre-tokenizer 是检查点的 o200k 划分。
- 每个舍入都是确定性的并运行一次，按 worker 进程分片。每个张量如何舍入及其质量代价：[精度](../precision/inkling2.md)。