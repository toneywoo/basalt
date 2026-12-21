# Mistral 5 Nano 精度

> 译自 [docs/precision/mistral5.md](../../docs/precision/mistral5.md)｜基线 commit `ff8d633`（2026-12-21 随上游 main 重译）｜2026-12-19 译｜[索引与约定](../INDEX.md)

Mistral 5 Nano Preview 的 `mistral5` 包对着 vLLM 参考运行它的模型所花的代价。发布不是 BF16：它的被路由专家是 MXFP4，它们被训练所在的格式，且不存在它们的 BF16 副本，所以包的专家就是发布自己的位。方法是[质量套件](quality-suite.md)；包与它的转换器在[模型文件](../model-file/mistral5.md)，模型在其[指南](../models/mistral5.md)。

## 各阶段在哪里舍入

| 部分 | 格式 |
| --- | --- |
| 被路由专家，以及 MTP 块的 | MXFP4（E2M1 码、每 32 值一个 2 的幂 UE8M0 规模），发布的半字节与规模逐位重打包（ggml 类型 39）；无 gate 矩阵，一个 up 一个 down |
| 注意力、共享专家、稠密 MLP、索引器的查询、MTP 输入投影 | MXFP8（E4M3 码、每 32 值一个 UE8M0 规模），在发布存储的规模之下，从 BF16 一次舍入 |
| DeltaProduct 投影、输出 head | MXFP8，带把最大幅度带进 448 以内的每 32 值最小 2 的幂规模，从 BF16 一次舍入 |
| 路由器、潜投影、decay 与 beta 投影、索引器的键与 head 权重、token 嵌入 | BF16 按存储 |
| 视觉塔、合并器、适配器 | BF16 按存储 |
| 范数、卷积、残差 logits、路由器偏置、decay 项 | F32 |
| DeltaProduct 状态 | F32 |
| 注意力缓存 | 每位置一行 528 字节的 FP8（E4M3）与一行 132 字节的索引器行（发布自己的 FP8 行）；`--kv int8` 以带同样规模的 int8 存注意力行 |

没有东西被舍入两次：每个 MXFP8 张量都从 BF16 检查点一步而来，且一个包持有每个张量的一份副本。

- **解码：** 卡上的 MXFP8 投影与被路由专家读 8 位激活（q8_1：int8 码、每 32 值一个规模），从 FP32 行每个乘积一次量化；CPU 计算的专家为它的 up 投影读同样的 q8_1 激活，并且当 AVX-512 主机上列主序的稀疏 `W_down` 布局生效时（全部专家驻留 RAM），down 投影直接从 FP32 的 squared-ReLU 隐行累加、而不先舍入到 q8_1。卡与 CPU 以不同的次序求和同一个乘积，所以贪心回复可能取决于专家坐在哪里。
- **提示词：** MXFP8 投影是 FP8 块规模张量核上的 W8A8 乘积（激活按每 32 值舍入到 E4M3）；专家在 int8 张量核上按专家分组、对着它们就地保持的 MXFP4 字节运行。32 行或更少的读取按解码窗口运行。提示词分块的 DeltaProduct 扫描与窗口的扫描以不同的次序对一行的状态的点积求和（一行的所有点积在一起、步的耦合来自行的内积），所以提示词的状态与窗口的在 FP32 末位上不同；两者都在 FP64 参考的 1e-6 以内。
- **索引器：** 选择每行最好的 2,048 个键的分数用发布规定的 FP8 索引器键；注意力本身读 FP8 的键与值行。
- **草稿：** MTP 起草器只提议；验证保留普通解码会产生的东西，且内核的求和每行按固定次序，所以一行的位不依赖它旁边的行。专家坐在同样位置时，贪心输出在草稿开或关、任何窗口宽度下都相同。`--spec 0` 的启动不加载起草器，所以它的专家缓存每层持不同数量的专家，且卡与 CPU 可能以不同方式舍入一个专家。
- **视觉：** 编码器以 BF16 激活与 FP32 累加运行它的 BF16 权重。对着 CPU 上同一塔的 float32 参考，行的余弦在一张图上平均 0.993 到 0.9999（相对 L2 误差 0.01 到 0.13，随 patch 数增长）；同一个塔在 torch 里以 BF16 运行离 float32 行的距离约为引擎的两倍。范数小的单行低于均值。图像的回答在[视觉](../models/mistral5.md#视觉)。

## 对参考的质量

参考是 Mistral 的 vLLM 分支里的发布（commit `16916ca8d880553d3fa46e40715654c1b6d2f2c3`、torch 2.14.0 配 CUDA 13.0、mistral_common 2.0.0rc1），BF16 激活与 KV 缓存、eager 模式、一块 H200 NVL，来自检查点修订版 `9cd610c3f4de49ebdaed5ca745acee74757713d6`。套件的 417 条对话（687,743 token、491,059 助手行）由带模型思考的贪心解码生成：Mistral 的模板没有关思考的设置，所以提示词要求推理档位 `low`，助手行包括 `[THINK]` 块。token 上限是其他模型的四倍，359 条对话自行结束。因为思考，这些数字与其他模型的不直接可比。

包通过服务请求的解码路径打分（`--spec 0`），一块 RTX 5090 上配 `--kv fp8`（默认）：

| 种类 | KLD 均值 |
| --- | ---: |
| chat | 0.0067 |
| multi-turn | 0.0065 |
| code | 0.0042 |
| reasoning | 0.0019 |
| tools | 0.0039 |
| long | 0.0100 |
| **全部** | **0.00601 ± 0.00016** |

整个套件上：top-1 一致 **97.32%**、PPL 比率 **1.0053**。误差条是[套件](quality-suite.md#设计)的对话自助法。大多数权重是发布自己的位，包舍入的（发布块规模之下的 MXFP8）是模型被训练所在的格式。

`--kv int8` 与第二块卡（`--gpu-mode peer`）没有在这里打分；副卡的专家是同样的位、以与主卡同样的方式在卡上计算。

## 复现

```sh
basalt-bench --model Mistral-5-Nano-Preview-MXFP4.basalt --quality ref_mistral5_nano_assistant.safetensors --quality-max-context 34000
```

参考文件与语料是 [jesdga/basalt-quality-v2](https://huggingface.co/datasets/jesdga/basalt-quality-v2) 的 `mistral5-nano-preview/` 文件夹（[给一个 Basalt 包打分](quality-suite.md#给一个-basalt-包打分)）。