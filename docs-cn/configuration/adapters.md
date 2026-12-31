# 适配器

> 译自 [docs/configuration/adapters.md](../../docs/configuration/adapters.md)｜基线 commit `c3500f69`（2026-12-31 随上游 main 重译）｜2026-12-24 译｜[索引与约定](../INDEX.md)

适配器在不用模型第二份副本的情况下改变模型的回答方式：一个 LoRA 适配器，或一个控制向量。模型的权重被读取一次、保持原样。每个适配器是它们旁边的一小组数，并得到一个自己的模型名。Qwen3.8-Flash-Next、Qwen4-35B-A3B、Muse Glimmer 1.5、Mistral 5 Nano 与 DeepSeek 4.1 接受适配器。

```json
{
  "version": 2,
  "models": [
    { "alias": "Qwen4", "model": "qwen4.basalt", "max-running": 4 },
    { "alias": "Qwen4-plain", "base": "Qwen4", "adapter": "antislop/adapter_model.safetensors" },
    { "alias": "Qwen4-agent", "base": "Qwen4", "adapter": [{ "file": "agent.gguf", "scale": 0.8 }, "languages.gguf"],
      "temperature": 0.3 },
    { "alias": "Qwen4-steered", "base": "Qwen4", "adapter": { "file": "vector.gguf", "mode": "project", "layers": [12, 29] } }
  ]
}
```

请求用它的 `model` 挑一个：`Qwen4` 是模型本身，`Qwen4-plain` 是带那个适配器的同一引擎。从一个名字到另一个不交换任何东西，它们全部的请求同时运行。

## 适配器条目

- `alias`：请求索要的名字。必需。
- `base`：它运行于其上的模型条目的别名。那个条目有 `model`；它自己不能是适配器条目。
- `adapter`：它带着运行什么。必需。
- 它自己的采样默认值与思考设置：`temperature`、`top-p`、`top-k`、`min-p`、各惩罚、`seed`、`reasoning-effort`、`reasoning-budget-tokens`、`reasoning-wrap-up`、`thinking-loop-tokens`、`thinking-max-codeblocks`、`answer-room`、`fit-max-tokens`。这些它取顶层 `engine` 的值，不取基条目的。

其余每个设置（`kv`、`gpu`、`max-running`、`vision`……）都属于引擎。在基条目里设它；在适配器条目里它停止启动。

带 `model` 的条目里的 `adapter` 对那个名字总是开着。它之上的适配器条目只带它们自己的文件运行，不也带基的。

## `adapter` 设置

一个文件名、一个对象、或它们的列表。一个列表被加成一个适配器。

| 键 | 含义 |
|---|---|
| `file` | 适配器，相对于配置文件。对 PEFT，给文件夹或它的 `adapter_model.safetensors` 文件（旁边带 `adapter_config.json`）。GGUF 适配器与控制向量取文件路径 |
| `scale` | 它施加得多强。默认 `1`；不能为 `0` |
| `layers` | `[first, last]`：只有这些层。默认为全部 |
| `mode` | 用于控制向量，且除非它的文件指名一个否则必需：`add` 把它加到残差流上，`project` 从残差流去掉它的方向。LoRA 不要它 |
| `decode-only` | 仅用于控制向量（默认 `false`）。为 `true` 时，提示词以中性方式在基模型上运行，于是 KV、RAM 与磁盘缓存与基模型共享，向量只引导解码；回复结束时恢复中性的提示词状态。权重或嵌入 LoRA 上拒绝 |

一个适配器的两个强度是两个条目。

没有配置文件时，`basalt serve` 命令行上的 `--adapter FILE[,scale=S][,layers=A-B][,mode=add|project][,decode-only=1|0]` 总是开着。

### 与另一种量化同用 LoRA

对 Muse Glimmer 1.5，在 GGUF 基上训练的 LoRA 可以在同一 checkpoint 的单卡 STQ 包上运行。导出时适配器保持独立。把 PEFT 文件夹或独立的 GGUF LoRA 传给 `--adapter`。把改动合并进权重的完整 GGUF 没有独立的因子可供 Basalt 施加。

检查[目标模块](#文件可以改变什么)与张量维度匹配这个包。加载成功不说明 LoRA 迁移得好。用留出的提示词对比有无适配器的回答。

## 文件可以改变什么

| 模型 | 适配器可以改变 |
|---|---|
| Qwen3.8-Flash-Next、Qwen4-35B-A3B | 注意力与 DeltaNet 投影、共享专家、被路由专家的 down 投影、输出 head、token 嵌入 |
| Muse Glimmer 1.5 | 带它们的门的注意力投影、MLP、token 嵌入 |
| Mistral 5 Nano | 注意力与 DeltaProduct 投影、稠密 MLP、共享专家、被路由专家的两个潜投影 |
| DeepSeek 4.1 | 注意力的潜、查询与输出投影、共享专家、Engram 投影 |

控制向量在它们每一个上都改变残差流。一层取多个方向的一个用 `mode` `project`，且它们必须互成直角。

以 `abliteration-edit.npz` 或方向与强度的 `.safetensors` 文件发布的一个编辑改变投影写什么、不改变它的权重。对 Mistral 5 Nano 与 DeepSeek 4.1，`python3 tools/edit_to_gguf.py EDIT PACK.basalt OUT.gguf` 把它做成一个适配器。

改变其他任何东西的文件以一行点名它的话停止启动：路由器、被路由专家的 gate 与 up 投影、hyper-connection 矩阵、范数层、视觉编码器。DoRA、训练过的偏置、保存在因子之外的整模块、高于 256 的秩、pickle 文件（`.bin`、`.pt`）与为另一个模型做的适配器也一样。什么都不静默跳过。

`basalt config check FILE` 不启动任何东西就能找到错误的条目：未知的 `base`、是适配器条目的 `base`、适配器条目里的引擎设置、`adapter` 下错误的值。适配器文件本身在启动时读取。

## 模型列表

`/v1/models` 列出每个名字。适配器条目的一行有 `parent`，即其基的名字：

```json
{ "id": "Qwen4-plain", "object": "model", "parent": "Qwen4", ... }
```

配置了适配器条目时，请求必须指名它的模型：缺失或未知的名字是 404，绝不是来自错误那个的回答。一个适配器共享它基模型的引擎：睡眠、唤醒、加载与卸载指名其中任一个都作用于基模型及其上的每个适配器，所以控制台在适配器行上显示 `adapter` 标签、取代它们的电源与睡眠图标。`/metrics?model=NAME` 保留适配器的名字，但报告基模型跨全部副本的共享容量与活动，不只是那个适配器的请求。

## 局限

- **适配器在启动时选定。** 要添加或改变一个，重启服务器。
- **它们在服务器运行期间一直占显存：** 一个小的约 1 MB，一个覆盖每一层的高秩的有几百 MB。单步 BF16 与 F16 LoRA 因子在显存里保持 16 位（内核读取它们时加宽），而 FP32 文件、Q8_0 文件、混合类型的对与在同一投影上求和的步保持 FP32。专家缓存因此少这么多，带适配器的最初几个请求多占它一点。放不下全部专家的卡上，这也可能改变原始模型回答的一个词，如同任何其他缓存大小一样。配 `gpu-mode` `split` 时每卡持有一份，只是被路由专家的因子只在持有它们层的卡上。
- **带适配器的请求比不带的慢。** 适配器给它改变的每层加工作，秩越高越多。小的大约花 5 到 15 个百分点。每个投影上秩 64 可能把读取与写入速度都砍半。配 `gpu-mode` `peer`，只要已加载的适配器改变被路由专家或某个 DeltaNet 层的投影，带适配器的单个请求也不用原始模型单独运行时拥有的最快路径；控制向量两者都不改。
- **原始与适配的请求轮流。** 它们同时运行，但不在一个批量里，所以两者的混合比同样数目的任一者慢。带不同适配器的请求确实共享一个批量。
- **配 `gpu-mode` `peer`，改变被路由专家的适配器拖慢那个模型上每一个适配器**，包括不碰专家的那些。原始请求照旧运行。不需要它时，把那个适配器排除在外。它在一块 peer 卡上工作，两块及以上不工作，较老 GPU 世代的 peer 卡也不工作。
- **带这样适配器的长提示词**由一块卡独自读取，不经 peer 或 CPU 的帮助。
- **不与** `gpu-mode` `tensor`、`kv` `k8v4`、或 `kv` `fp16` 配 `kv-resident` 同用。
- **被路由专家的因子**对专家为 EXL3 或 STQ 格式的模型被拒绝。
- **投机解码保持开着。** 草稿来自原始模型，所以大改文本的适配器被接受的更少。输出无论如何都是适配后的模型的。
- **Muse Glimmer 1.5** 在单卡上带 NVFP4 或 STQ 包接受适配器。单个 MLP 内的 gate、up 与 down 投影不能混 STQ 与 NVFP4。8 位包或跨卡 split 不能用适配器。
- **Mistral 5 Nano** 在单卡上与配 `gpu-mode` `peer` 时接受它们，`tensor` 不接受。
- **DeepSeek 4.1** 还不接受被路由专家的因子：带有它们的文件停止启动。**Mistral 5 Nano** 同样一个也不接受。
- **对话按适配器保留。** 在另一个名字下继续的聊天从它的开头重读，`decode-only` 控制向量除外——它们共享基模型的提示词缓存、并在每个回复后恢复中性的提示词状态。