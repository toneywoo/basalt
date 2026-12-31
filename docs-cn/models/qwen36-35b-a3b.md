# Qwen3.6-35B-A3B

> 译自 [docs/models/qwen36-35b-a3b.md](../../docs/models/qwen36-35b-a3b.md)｜基线 commit `c3500f69`（2026-12-31 随上游 main 重译）｜2026-12-12 译｜[索引与约定](../INDEX.md)

**Qwen3.6-35B-A3B 已弃用。** 默认构建包含它的后继 [Qwen4-35B-A3B](qwen4-35b-a3b.md)。
要运行已有的 Qwen3.6-35B-A3B 包，用 `-DBASALT_MODELS=qwen35moe` [从源码构建](../building.md#只构建部分模型)。

基于 Qwen3.5/3.6 混合架构栈构建的混合专家（MoE）模型（`qwen35moe`）。在一块 Blackwell GPU 上运行，命令与任何模型相同：`basalt serve PACK`。它与其他模型支持的对比：[模型](index.md)。舍入与质量：[精度](../precision/qwen36-35b-a3b.md)。

## 包

一个 `.basalt` 文件（21.1 GiB），由官方 BF16 检查点转换（[Qwen/Qwen3.6-35B-A3B](https://huggingface.co/Qwen/Qwen3.6-35B-A3B)，Apache-2.0），被路由专家在 GPU 上舍入为 4 位 NVFP4，并含 MTP 草稿器：

- 下载：[Hugging Face](https://huggingface.co/jesdga/Qwen3.6-35B-A3B-Basalt)（`hf download jesdga/Qwen3.6-35B-A3B-Basalt Qwen3.6-35B-A3B-NVFP4.basalt --local-dir models`）。
- 从 BF16 检查点构建：[model file](../model-file/qwen36-35b-a3b.md)。

对没有 next-token head 的 `qwen35moe` 检查点，没有 `mtp.*` 权重时转换器接受缺失或为零的 `mtp_num_hidden_layers`。得到的包没有 MTP 起草器。

## 架构

`qwen35moe` 架构：40 层（30 门控 delta-net、10 门控注意力），隐藏维度 2,048，32 个 value 头，每层 256 个被路由专家（top-8 激活）外加一个共享专家。它与 `qwen35` 共享 GDN、注意力、分词器、聊天方言与视觉栈，另加用于解码与预填充的 GPU 常驻 NVFP4 被路由专家 FFN 内核。

## 内存与卡

- **仅单卡：** 全部权重与被路由专家常驻主 Blackwell GPU（21.1 GiB）；多 GPU（`peer` 与 `split`）被拒绝。
- **上下文：** `--max-context`，默认 8,192，至多 262,144（更长按 `--rope-scaling yarn --rope-scale F`）。支持 `--kv fp16`（默认）、`--kv int8`、`--kv nvfp4` 与实验性的 `--kv k8v5`（10 个注意力层上每位置 9.1 KiB，对 int8 的 10.3；单卡，不与 `--kv-resident` 同用）。
- **槽：** 默认一次一个请求，除非 `--max-running N` 要求至多 64 个；每个槽的单元与循环状态来自 KV 池，只要池还兜得住一条对话（[运行](../running.md#并发请求)）。

## 草稿

默认开启，用包内的 MTP 草稿器（`--spec` 默认 8；`--spec 0` 关闭）。草稿步以 CUDA graphs 运行，草稿 head 对缩减后的候选词表打分。输出与普通解码逐位一致。

## 速度

RTX 5090 400 W 上 `basalt-bench --seed 1 -r 2`、`--kv int8`、包内 MTP 草稿器用默认值：

| 测试 | tok/s | 草稿接受率 | 每草稿 token 数 |
| --- | ---: | ---: | ---: |
| 提示词读取，16K token | 25,517 | | |
| 解码，对话 | 544 | 68.3% | 2.14 |
| 解码，结构化输出 | 1,005 | 98.3% | 6.41 |
| 解码，散文 | 503 | 62.3% | 1.94 |