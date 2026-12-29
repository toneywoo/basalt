# 精度

> 译自 [docs/precision/index.md](../../docs/precision/index.md)｜基线 commit `d5f512f9f`（2026-12-30 随上游 main 重译）｜2026-12-12 译｜[索引与约定](../INDEX.md)

每个模型有一页说明它用什么计算、每种舍入花什么代价。方法是共享的：[质量套件](quality-suite.md)。

- [Qwen3.8-Flash-Next](qwen38-flash-next.md)：各阶段、prefill、测到的代价、草稿与有损标志。
- [Flash-Next EXL3 包](exl3.md)：专家格式、kernel 奇偶、测到的质量与速度。
- [DeepSeek-V4.1-Flash](deepseek41.md)：各阶段、提示词路径、验证窗口、对 BF16 参考的质量与有损路由标志。
- [校准 NVFP4 包](calibrated-nvfp4.md)：被路由专家对着其输入统计舍入（加权规模、GPTQ 误差反馈、在 GPU 上）、如何构建一个，以及它为 Qwen4-35B-A3B 买到什么。
- [Qwen3.8-27B](qwen38-27b.md)：稠密栈的舍入与对 BF16 参考的质量。
- [Qwen4-35B-A3B](qwen4-35b-a3b.md)：包的各部分格式、解码与提示词舍入，以及按种类对 BF16 参考的质量。
- [Qwen4-35B-A3B 自动预填充](qwen4-35b-a3b-prefill.md)：重叠的直接 n-gram 读取对解码质量的影响。
- [Qwen4-35B-A3B 张量模式](qwen4-35b-a3b-tensor.md)：两块卡如何把它们的各半加总，以及对着单卡与 BF16 的代价。
- [Qwen4-35B-A3B peer 侧提示词归约](qwen4-35b-a3b-peer-reduce.md)：被路由提示词预填充中固定拆分的 peer 侧 FP32 归约，以及对着原始返回的配对质量套件结果。
- [Qwen3.6-35B-A3B](qwen36-35b-a3b.md)：NVFP4 被路由专家、KV 缓存舍入与对 BF16 参考的质量。
- [Qwen3.6-35B-A3B、计算细节](qwen35moe.md)：解码与提示词分块中的专家舍入，与长提示词质量。
- [Hy4.1-flash](hy41-flash.md)：专家格式（Q6_K、Q5_K、NVFP4、STQ `PAIR1` v8）、放置、KV 缓存格式与长上下文草稿，对着它的 BF16 参考。
- [Hy4-flash](hy4-flash.md)：权重、各阶段、注意力缓存、草稿、对 BF16 参考的质量与有损路由标志。
- [Inkling 2 Mini](inkling2.md)：权重、各阶段、注意力缓存与对参考的质量（把专家反量化为 BF16 的发布，不是真正的 BF16 模型）。
- [Gemma 4](gemma4.md)：权重、各阶段、注意力缓存、对 BF16 参考的质量（含 CPU 专家）。
- [ERNIE-5.5-Flash](ernie55.md)：权重、各阶段、HCA/MLA-DSA 注意力缓存、草稿与有损路由标志。
- [Mistral 5 Nano](mistral5.md)：包的各部分格式（发布的 MXFP4 专家逐位一致、MXFP8 投影）、提示词与解码舍入、对着 float32 参考的图像编码器，以及按种类对 vLLM BF16 参考的质量。
- [Muse Glimmer 1.5](museglimmer.md)：NVFP4 与稠密 STQ（`PAIR1`）权重、解码与提示词舍入、KV 缓存，以及对着它的 BF16 参考的质量。
- [GLM-5.3-Flash](../models/glm-5-3-flash.md)：它用什么计算、每种舍入花什么代价，在其指南而非专门的一页里——对 BF16 基的质量、引擎对着读同样 IQ1_S 字节的 llama.cpp 的实测，以及包在两者旁边的张量审计（[奇偶](../models/glm-5-3-flash.md#一致性)、[对 BF16 参考](../models/glm-5-3-flash.md#对-bf16-参考)）。
- [质量如何测量](quality.md)：套件简介、有损路由标志、贪心一致性与 wikitext KLD（它的 BF16 基与复现命令）。
- [质量套件](quality-suite.md)：质量测量。聊天对话上的一份存储 BF16 参考，按 KLD、top-1 与 PPL 比率打分、带对话自助法误差条，配对 A/B 与一个冒烟切片。