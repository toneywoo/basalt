# 冻结层级与可复现模式

> 译自 [docs/configuration/placement.md](../../docs/configuration/placement.md)｜基线 commit `d5f512f9f`（2026-12-30 随上游 main 重译）｜2026-12-24 译｜[索引与约定](../INDEX.md)

`--diag-tier-frozen` 与 `--reproducible` 是用于比较运行的诊断参数。它们不是服务设置，带任一者的运行不是用户得到的放置下的运行。它们作用于不同的东西，且都不是相同输出的保证：各自陈述一个对下文点名的路径成立的意图。

| | `--diag-tier-frozen` | `--reproducible` |
| --- | --- | --- |
| 二进制 | CLI 与 serve | serve |
| 它做什么 | 停掉专家层级的提升与对错过专家的总线取数。 | 用固定成本与固定轮次替换跟随实测时间的决策。 |
| 放置 | 不被那两条路径移动。 | 仍在学习；Flash-Next 与 Qwen4-35B-A3B 上按固定轮次。 |
| 模型 | DeepSeek V4.1、ERNIE-5.5、Gemma 4、GLM-5.3-Flash、Hy4-flash、Mistral 5 | 各部分的范围如下。 |

## `--diag-tier-frozen`

在共享专家层级里，`fetch` 与 `promote` 立即返回（`src/core/expert_tier_lookup.cpp`）。错过 VRAM 层级的专家于是既不为一次查找经总线拷贝、也不在其后被提升进一个槽。

该参数不覆盖的：

- 启动仍填充层级，按空闲显存定尺寸。两次启动可以持有不同的集合。`--diag-tier-vram` 与 `--diag-tier-ram` 固定尺寸。
- 专家仍经主机内存到达 CPU 池，文件兜底的 RAM 层级仍从文件读它的错过。
- 交出或拿走槽的路径只在模型的代码检查该参数处设闸。Hy4-flash 与 Mistral 5 在增长的 KV 缓存要拿层级槽时检查它，并改为拒绝增长。多槽时，Mistral 5 还为每个槽的状态保住启动空间，于是它的层级在同一块卡上比学习层级持有更少的专家，且单卡上不为超出默认上下文的部分规划可借的 KV。
- GLM-5.3-Flash：提示词分块无论层级持有什么都把它需要的专家暂存在卡上，而 peer 的暂存槽来自提升，所以冻结的 peer 只计算它持有的专家、低估一个 peer（[GLM-5.3-Flash](../models/glm-5-3-flash.md#两块卡)）。
- Flash-Next 与 Qwen4-35B-A3B 有它们自己的层级并拒绝这个参数、`--diag-tier-vram` 与 `--diag-tier-ram`。`--expert-cache` 设定槽总数，不是每层上限。`--adapt-swaps 0` 与 `--peer-adapt-swaps 0` 停掉它们的自适应交换（[自适应](adaptive.md)）。

输出：卡与 CPU 池舍入不同，所以冻结运行的文本与未冻结运行的不同。已有的同一性检查按这种方式钉住层级，另外的钉住由它们的页点名（[DeepSeek](../precision/deepseek41.md)、[Hy4-flash](../precision/hy4-flash.md)）。那是那些检查的运行方式，不是对每个模型、窗口宽度或请求组合的承诺。

## `--reproducible`

意图，来自[参数参考](diagnostics.md#计时与剖析)：跟随实测时间的决策使用固定成本与固定轮次，于是从同一起点逐个重放的贪心请求重复它们的文本与专家放置。它不是逐位或生成文本的保证，也不冻结放置。

它改变什么取决于模型：

- 草稿策略（`src/program/serve/session_engine.cpp`）：窗口只按先验形状定价，适用于会话报告计时窗口的每个模型。Flash-Next 与 Qwen4-35B-A3B 不在其列；它们自己的 serve 循环为专家分派设定固定成本。
- 批量轮次（`src/program/serve/batch_round.cpp`）：固定规则替换实测轮次，适用于实测轮次的模型：DeepSeek V4.1 与 Mistral 5。
- Mistral 5：提示词的块拷入卡缺的每个专家。否则短读让 CPU 池计算其中一些，按测得的时间挑选，且池的轮次不同。`--diag-tier-frozen` 相同。
- 仅 Flash-Next 与 Qwen4-35B-A3B：自适应交换在每轮取它们的下一阶段，专家拆分按驱动报告的链路速率而不是实测做规划，提示词拆分的阶段切割不重调，弹性 KV 按启动时的空闲显存规划。
- Mistral 5 跳过临时解码副本，因为每层在其传输完成时变得可用。
- 其他模型：没有更多影响。

局限：

- 放置取决于历史。会话里较晚的同样提示词可能给出不同的文本，因为更早的请求移动过专家。从全新起点重放，或加 `--adapt-swaps 0` 与 `--peer-adapt-swaps 0`。
- 并发请求只在同一窗口被准入时才重复。
- `--expert-cache auto` 时槽数在两次启动之间可以不同。传一个显式的数。
- 它改变专家由哪条路径计算，不改变任一路径的算术。

## 性能权衡

两个参数都花掉默认路径拥有的速度。两种运行都不是门面结果。

- **冻结：** 错过卡的查找不能由副本补救，所以它跑在 CPU 池上（或 peer 上），且放置不跟随话题的改变。
- **可复现：** 测量会改进的决策使用先验。Flash-Next 与 Qwen4-35B-A3B 上，自适应步等它们的副本而不是与解码重叠，且一些重叠路径不被使用：两块卡上的窗口第二条链（[GPUs](gpus.md)）、单槽提示词读取的借贷归还，以及批量窗口的链路速率测量。

基准数字在两个参数都不开的情况下、在用户得到的放置下取得（[CONTRIBUTING](../../CONTRIBUTING.md)）。用这些参数来重复一次运行、检查贪心同一性（[质量套件](../precision/quality-suite.md)）或二分定位一个改变。