# 多块 GPU

> 译自 [docs/architecture/multi-gpu.md](../../docs/architecture/multi-gpu.md)｜基线 commit `d5f512f9f`（2026-12-30 随上游 main 重译）｜2026-12-12 译｜[索引与约定](../INDEX.md)

一次运行如何用超过一块卡，给引擎贡献者。用户挑卡与模式；共享代码放置工作并报告它；每个模型为每个模式填一个小的契约。引擎从不给模式定价或挑模式，一张卡也从不被闲置而用户没有点名它。批量的构建方式相同（见[批量](batching.md)）。面向用户的一面：[configuration/gpus.md](../configuration/gpus.md)。

## 设置

`gpu` 说哪些卡，`gpu-mode` 说它们一起做什么，`gpu-share` 说按什么比例。同样三个名字被 `basalt` 与 `basalt-bench` 的标志（`--gpu`、`--gpu-mode`、`--gpu-share`）、服务器配置的条目选项（`serve/config.py` 的 `MODEL_OPTIONS`）使用，所以配置里的每个模型设定自己的。

| 设置 | 取值 | 默认 | 含义 |
| --- | --- | --- | --- |
| `gpu` | `0`、`0,1`、`1,0,2`、…、`all` | 单独 GPU 0，附一条点名其余可见卡的警告 | 卡，按 `nvidia-smi` 的编号。列出的第一张是主卡。`all` 是可见的每张卡按顺序，于是 GPU 0 是主卡。 |
| `gpu-mode` | `peer`、`split`（`tensor` 能解析，但没有模型跑它） | 无 | `gpu` 点名两张或更多卡时必须；一块卡时报错。 |
| `gpu-share` | 正数，每卡一个，如 `3,1` | 见[份额](#份额) | 按 `gpu` 顺序的相对份额；一块卡时报错。 |

- **peer：** 主卡跑每一层，其余帮忙：混合专家模型里的专家与提示词阶段，稠密模型里的提示词阶段。
- **split：** 层按顺序在卡之间划分；每层的 KV 与状态留在它的卡上；切割跟随份额。
- **tensor：** 每一层分片到各卡。保留：名字能解析且 `GpuModes::tensor` 存在，但没有模型跑它，也还没有它的钩子契约。

一次运行一个模式：不存在第三块卡上一个 peer 配 split 的东西。peer 模式内部模型保留其按操作的拆分（Flash-Next 的 head 与 GDN 拆分，跟随卡的带宽）与重叠的拆分窗口；那些是该模式的机制，不是共享层的一部分。

### 解析与拒绝

解析在 `program/gpu_select.cpp`，在任何 CUDA 调用之前。服务器用 `--gpu-plan` 向引擎要同样的检查（一行 JSON，带卡、模式与份额；它接受模型，所以模型的各模式也被检查），于是配置错误在任何加载之前停下启动。`choose_gpus` 检查卡，`check_gpu_modes` 检查模型的 `gpu_modes()`；共享的交易与切割（`model/multi_gpu.cpp`）拒绝需要份额的东西。文本按打印的原样（`gpu` 是照写的设置，模型是其注册表名）：

```
gpu "auto": expected a card number like 0, a list like 0,1 (the first is the main card), or all
gpu 0,1: GPU 0 is listed twice
gpu-mode "auto": expected peer, split or tensor
gpu-mode peer: gpu names one card (gpu "0"); a mode needs two or more
gpu-share: gpu names one card (gpu "0"); shares need two or more
gpu-mode split: GLM-5.3-Flash does not run it; it runs peer
gpu-mode tensor: Qwen3.8-27B does not run it (not built); it runs peer or split
gpu-mode peer: Hy4-flash takes at most 4 cards (the main card and 3 peers); gpu names 5
gpu-mode peer: GPU 1 (RTX 5060 Ti) would hold nothing: ...; use gpu 0
gpu-mode split: GPU 1 (RTX 5060 Ti) would hold nothing: its share ...
gpu 1,0: GPU 1 (RTX 4060 Ti) is sm_89; the main card must be sm_120
```

- 主卡必须是 sm_120。Split 与 tensor 要求每张卡都是 sm_120。Peer 在 `-DPEER_ADA=ON` 构建里也接受 sm_89 卡、在 `-DPEER_AMPERE=ON` 构建里也接受 sm_86 或 sm_80 卡，且只对 `GpuModes::peer_ada` 为真的模型（它的 peer 内核在该构建为较老卡编译的那些内核之列）。
- `--vision` 旁车在编码器为其编译的构建里也可以是较老的卡：像 peer 一样，它不跑任何模型层，所以主卡与每一张 split、tensor 卡都保持 sm_120。
- 仍然放不进其卡的部分连同其数字被拒绝（它需要什么、什么是空闲的）与要调低的设置（`gpu-share`、`max-context` 或 `max-running`）。已经放得下的 split 切割是每一字节份额。没有 `gpu-share` 时，放不下的那个在此之前把层移到有空间的卡上。什么都放不下的 peer 被拒绝，附 `use gpu 0`。
- `gpu` 没有点名的可见卡不是错误：`gpu` 未设置时每个模型启动时在 CLI、服务器与 bench 里各警告一次：`GPU 1 (RTX 5060 Ti) unused; to use more cards set gpu (0,1 or all) and gpu-mode`。
- 配置里 `gpu` 与 `gpu-share` 可以是数字、列表或字符串；服务器在一个收窄到选定卡的 `--gpu` 之外转发 `--gpu-mode` 与 `--gpu-share`（`CUDA_VISIBLE_DEVICES` 在任何 CUDA 调用之前设为它们，所以引擎内部主卡是 CUDA 设备 0）。

### 启动行

加载前一行、加载后一行，每个模型相同：

```
gpus: peer; <name> (nvidia-smi 0) main, share <s0>; <name> (nvidia-smi 1) peer, share <s1> (bandwidth)
gpus: <name> dense, KV, <n> experts (<size>); <name> <n> experts (<size>), prompt layers <a>-<b>
```

标签说份额来自哪里（`gpu-share`、`free VRAM`、`bandwidth`，或什么都未知时的 `equal`）；peer 显示提示词阶段的份额，split 显示层的。第二行里每张卡的部分是模型的 `gpu_report(card)`；共享层打印它。一块卡打印 `gpus: <name> (nvidia-smi 0)`。

## 份额

份额被归一化为和为 1 并在一次运行中保持固定。`shares_for(cards, ShareUse)` 带着它们的来源返回它们。给定的 `gpu-share` 用于每一种用途；否则默认取决于划分的是什么：

| 模式、部分 | 份额划分什么 | 没有 `gpu-share` 时的默认 |
| --- | --- | --- |
| split | 每卡的字节：它的各层权重加它们在上下文与槽下的 KV 与状态，以及卡无论其层是什么都持有的东西；切割是最接近份额的层边界。没有 `gpu-share` 时，放不下的部分把层移到有空间的卡上。有 `gpu-share` 时，放不下的部分被拒绝 | 启动时的空闲显存；设置了 `GpuModes::split_main_first` 的模型（Muse Glimmer，两卡多槽启动且没有 `gpu-share` 时除外、那种按空闲显存平衡）先填满主卡、把其前面的卡放不下的部分给每一张靠后的卡，且它的启动行不点名份额 |
| peer、专家 | 主卡之外的专家，按份额以最热优先分给各 peer；主卡总是先填满 | 模型为每个 peer 都给出测得的主机链路时为各 peer 测得的主机链路，否则为其空闲显存 |
| peer、提示词阶段 | 长提示词一个分块的层：主卡读前一部分，每个阶段卡按份额读下一部分 | 内存带宽（慢卡不得拿走一个分块层的大份额）；两块卡时切割随后按长读取的表现向主卡移动（`model::StageTuner`） |
| peer、主卡的热份额 | 仅在给出 `gpu-share` 时（Flash-Next）：最热的专家按份额在主卡与一个 peer 之间交错 | 关：主卡保留最热的 |
| tensor | 每卡的 head（保留） | 均等 |

## 共享层

| 部件 | 位置 |
| --- | --- |
| 解析 `gpu`、`gpu-mode`、`gpu-share`；`GpuMode`、`GpuModes` 与其拒绝；卡表；`CUDA_VISIBLE_DEVICES` 收窄；`--gpu-plan` JSON | `include/basalt/program/gpu_select.hpp`、`src/program/gpu_select.cpp` |
| `--gpu-plan` 的内存节：`ModelAdapter::plan_memory`、判定与最大上下文 | `include/basalt/model/memory_plan.hpp`、`src/model/memory_plan.cpp`、各模型的 `plan_memory` |
| `GpuCards`（主卡在前各卡、模式、份额、诊断切割）、`shares_for`、`split_cut`、`deal_experts`、`stage_cuts`、启动行 | `include/basalt/model/multi_gpu.hpp`、`src/model/multi_gpu.cpp` |
| Peer 的驱动器 | `include/basalt/model/peer_hooks.hpp` |
| Split 的驱动器 | `include/basalt/model/split_hooks.hpp`、`src/model/split_hooks.cpp` |
| 传输：每一对的 peer access、设备到设备或主机暂存副本、链路探测 | `include/basalt/core/card_link.hpp` |
| 提示词阶段与 peer 专家存储 | `core/prompt_stage.hpp`、`core/peer_experts.hpp`、`core/expert_tier.cpp` |
| 一致性检查 | `include/basalt/model/gpu_check.hpp`、`--diag-gpu-check`、`tools/gpu_identity.py` |

流程对每个模型相同：解析并收窄卡；检查 `gpu_modes()`（不支持的模式，或超过模式接受数的卡，在加载之前并在 `--gpu-plan` 里被拒绝）；模型说明它能划分什么，共享层分发或切割它（放得下的 split 切割被保留；没有 `gpu-share` 时，放不下的把层移到有空间的卡上，仍然放不下的部分连同其数字被拒绝）；模型的 `*_open` 放置它的部分；两条启动行打印。

RAM 专家层级及其直接暂存环的主机 VMM 映射限定在模型的卡上（`ExpertTierSpec::gpus`）：
访问描述符、累计钉住预算（`host_vmm_pin_budget`）与映射显存上限（`min_mapped_vram`）
只覆盖那些卡，且当只有一块模型卡读它时每次分配按卡跟踪。为卸载的编码器或起草器而
对进程可见的额外主机可映射卡不是读者，所以把 arena 映射进它会平白消耗那块卡的驻留。
没有卡列表时，辅助函数回退到在活跃的主机可映射卡上的先前行为。

### 模型声明什么

```cpp
// ModelAdapter (model/adapter.hpp): each mode takes at most how many cards, 0 = the model does not run it
virtual program::GpuModes gpu_modes() const = 0;   // {peer, split, tensor, peer_ada}
// LoadedModel: the hooks of each mode a model runs; null for a mode it does not run
virtual PeerHooks* peer() const { return nullptr; }
// The card's part of the start line after the load; by default the peer hooks' report
virtual std::string gpu_report(int card) const;
```

跑 split 的模型派生 `SplitHooks` 并在其加载期间自己调用 `split_open`；`gpu_modes()` 就是让共享层拒绝模型缺乏的模式的东西，所以每个模型都说明它，包括只跑单卡的模型（全零）。

### Peer

`PeerHooks`（`model/peer_hooks.hpp`）是架在模型写的钩子之上的驱动器。`peer_open` 在每个 peer 上运行 `peer_card`、读每个 `peer_room`、取 `peer_spec`、用 `deal_peers` 分发它（拒绝什么都放不下的 peer），并带着结果调用 `peer_place`；`peer_report(card)` 是启动行里该卡的部分。

| 钩子 | 契约 |
| --- | --- |
| `peer_card(card, device, err)` | 打开 peer 自己的缓冲，无论分给它什么（提示词份额的暂存、环形缓冲）。 |
| `peer_room(card)` | 每个 peer 都打开后留给分发的字节。 |
| `peer_spec()` | 划分的是什么（`PeerSpec`）：`deal` 是 `None`、`Blocks` 或 `Experts`；`unit` 是每层的字节（`Blocks`）或每专家的字节、最热优先（`Experts`）；`block_most`；`reserve`（分发之后留空的）；`main_holds_all`；以及提示词阶段的 `stage_layers`/`stage_lo`（0：无）。 |
| `peer_place(placement, err)` | 接收 `PeerPlacement`：每卡的层范围与专家数（blocks）、每个专家的所有者与每卡持有的数量与字节（experts）、阶段切割。 |
| `peer_main()` | 启动行里主卡的部分。 |

`Blocks` 给每个 peer 一段连续的层块，及其块内每层相同数量的专家，按其空间定尺寸（`core::policy::split_by_bytes`），给出 `gpu-share` 时以其份额为上限。`Experts` 一个一个分发、最热优先，每个给按其份额空闲最多的已打开 peer，在第一个放不下的专家处关闭一个 peer（`deal_experts`）。模型给出每个 peer 测得的主机链路且未设置 `gpu-share` 时，那些份额即这些链路，此后将一无所持有的 peer 仍被拒绝。阶段由 `stage_cuts` 按（或给定的）份额从带宽在 `[stage_lo, stage_layers)` 上切割。它们的缓冲证明放不进时 `peer_drop_stages()` 清除各阶段。

### Split

`SplitHooks`（`model/split_hooks.hpp`）：`split_open` 用 `split_cut` 在模型的 `split_spec` 上切割层。切割是每一字节份额。没有 `gpu-share` 时，放不下的切割把层移到有空间的卡上；什么都放不下的卡，或其部分仍然放不下的卡，被拒绝。然后它调用 `split_place`。

| 钩子 | 契约 |
| --- | --- |
| `split_spec(cards)` | `SplitSpec`：每层是它的权重加它在上下文与槽下的 KV 与状态；每卡是它无论其层是什么都持有的东西（head、草稿器、暂存）；每卡是其预留之外拥有的字节。 |
| `split_place(cut, devices, err)` | 卡 `i` 在 `devices[i]` 上运行层 `[cut.first[i], cut.first[i+1])`。 |
| `split_part(card)` | 启动行里该卡在其层之外的部分；为空：没有更多可说。 |

`split_report(card)` 在模型的部分前加 `layers a-b` 前缀。切割是累计字节最接近每卡字节份额的层边界，固定的在内。带 `GpuCards::main_first`（模型的 `GpuModes::split_main_first`）且没有 `gpu-share` 时，切割改为从主卡起逐张填满每卡、每张靠后的卡至少持有一层：靠后的卡更慢的稠密模型把它的层留在主卡上、只要放得下。没有 `gpu-share` 时，那个切割放不下的话层移到有空间的卡上。`gpu-share` 与 `--diag-gpu-cut` 保持给定值，放不下的部分被拒绝。保存的检查点不记录层放置。切割移动后恢复一个会按旧尺寸读每卡的 GDN 状态与草稿器环，那些字节因此被交换。

### Tensor（保留）

没有模型跑 tensor，也没有钩子类存在。设想的形式与其他相同：共享层解析 `tensor`、检查 `GpuModes::tensor`，模型侧的钩子说明它为什么不能跑（或打开它）。

## 哪个模型跑什么

各模式接受的卡数上限，来自每个适配器的 `gpu_modes()`。模型还带着原因拒绝一个模式。

| 模型 | peer | split | tensor |
| --- | --- | --- | --- |
| Qwen3.8-Flash-Next | 4 卡：专家一个一个分发，外加提示词阶段 | 8 卡 | 拒绝 |
| DeepSeek-V4.1-Flash | 5 卡：专家按层块 | 2 卡 | 拒绝 |
| Hy4-flash 与 Hy4.1-flash | 4 卡：专家按层块 | 2 卡 | 拒绝 |
| ERNIE-5.5-Flash | 6 卡：专家按层块 | 2 卡 | 拒绝 |
| Qwen3.8-27B | 2 卡：一个提示词阶段；解码留在主卡 | 8 卡 | 拒绝 |
| Inkling 2 Mini | 2 卡：从主卡溢出的专家，持在 peer 上 | 2 卡 | 拒绝 |
| Muse Glimmer 1.5 | 拒绝（稠密：没有可借的专家） | 8 卡 | 拒绝 |
| Gemma 4（仅单卡） | 拒绝 | 拒绝 | 拒绝 |
| GLM-5.3-Flash | 2 卡：专家按层块，在每个专家块里计算；无提示词份额 | 拒绝 | 拒绝 |
| Mistral 5 Nano | 6 卡：专家按层块 | 拒绝 | 拒绝 |

`peer_ada` 为 Flash-Next 与 GLM-5.3-Flash 而设。块分发模型（DeepSeek、Hy4、ERNIE、GLM、Mistral 5）共享 `core::ExpertTier`，它就是它们的 `PeerHooks`。Flash-Next 的 peer 是 `TierPeers`、split 是 `LayerSplit`（`src/models/qwen4exp/load`）；27B 的 `Loaded` 与 Inkling 的 `InklingModel` 派生两种钩子。

扩展时值得知道的模型特定 peer 行为：

- **Flash-Next** 在层 2..n 上取它的提示词阶段切割，且只在没有其他槽解码时才把一个部分拆成阶段；一个 peer 按层计算一个只被路由的提示词分块的专家的均衡份额（至 `kStreamAllMinPeer - 1` 个 token，提示词拆分让位保持在 `kPeerSplitDeferMax`），用硬件导出的吞吐率与测得的主机链路（`--reproducible` 下为仅驱动器的链路速率）。peer 提示词份额预分配一个 FP32 归约缓冲（`PeerShare::Dims::reduce_tokens`）、计入 peer 的提示词预算；对每一层，平衡器保持它基线的原始返回专家前缀不变，只在该固定分派下严格降低建模的层级时间时才启用 peer 侧加权 FP32 归约（`PeerShare::Reduce`）（打平保持原始）。`--diag-main-card-bits` 让另一张卡上的阶段计算主卡的位（内核规划里它的 cuBLAS 算法与主卡的 SM 数），于是 peer 或 split 能与单卡按位比较。
- **27B** peer：提示词阶段在模型的最后几层内读取（`stage_lo`）；什么都读不了的 peer（`--kv-resident`、该上下文下没有足够长的提示词、没有它各层的空间）被拒绝。Split 把每层的单元与状态留在它的卡上。
- **Muse Glimmer** split：每卡在前一块卡的 CUDA event 之后跑它的层。fp32 残差与 bf16 注意力输入在映射的页锁定内存里交汇。主卡上的一个最终图处理 head 与任何回来的起草器抽头。两卡多槽启动上，有草稿或超过半个批量窗口时，解码跨两卡重叠两个微批（`batch_stage0` / `batch_stage1`）。两卡 NVFP4 文本提示词上，如果没有草稿能够到该分块、或第二块卡有空间持有它的抽头，第二块卡收到当前输入后主卡就能开始下一个分块。一次停止排空已开始的分块并报告已完成的行。其他提示词与图片依次跑每卡的提示词路径。窗口产物按主卡的 SM 数规划、靠后的提示词产物跑主卡的 cuBLAS 算法（5060 Ti 自己的选择在短分块上不同），所以这个 split 不带 flag 也与单卡按位一致。提示词在窗口之间读取，不在旁边。起草器留在主卡：对靠后卡层的抽头随窗口的行回来（或在草稿能够到的提示词分块里到主卡的提示词路径）、在那里于主卡自己的抽头之后按它们的顺序跑，于是草稿是单卡的草稿。一个单独请求的窗口验证起草器的树，每张卡在其自己的层的单元上。
- **Inkling** peer：溢出的专家只活在 peer 的显存里，主机副本只给 peer prefill 竞技场持有的那些层；`core::PeerExperts` 在解码时于 CPU 池旁计算那些配对，提示词层里配对在 peer 上的行走第二条通道、其部分和返回。

## 一致性

`model/gpu_check.hpp` 只经由会话接口对着参考检查一个模式，所以它不点名模型，分两次运行，因为一个模式与其参考是两次加载。`basalt --tokens-file P --max-new N --diag-gpu-check --diag-gpu-trace T` 在一个 prefill 调用里读提示词（长的用模型的分块与任何提示词阶段），然后 N 个贪心步，把每步的 logits 与选择写入 T。参考上同一命令带 `--diag-gpu-ref T` 喂 T 的选择（不在两份文本上分步）并比较：按位的步、贪心一致、KLD（均值、最差）、top-1；只有按位时退出 0。

- `tools/gpu_identity.py` 对每个夹具提示词经由服务引擎比较贪心 token（`--ref-engine`：另一个构建）；`--logits` 还按位比较每个被接受行的 logits（Flash-Next）。它是 Flash-Next 服务引擎提供的唯一检查。
- `--diag-gpu-same` 配 `gpu-mode split` 与 `--diag-gpu-cut L` 把一个 split 的每个部分放到主卡上：模型放不进一块卡时该 split 的按位参考。
- `--diag-fixed-experts`（Flash-Next）固定专家放置使各运行一致：一个提示词的专家全在 GPU 上跑，一个窗口的验证器在显存里看不到任何专家。没有它，一次解码漏掉的专家在一次运行里跑在 CPU 池、在另一次里跑在卡上。
- `--diag-tier-frozen`（块分发模型）为比较冻结各 peer 的专家层级。

| 模式、部分 | 参考 | 门槛 |
| --- | --- | --- |
| peer、提示词阶段（27B；Flash-Next 在 `--diag-main-card-bits` 下） | 相同的分块、每层都在主卡、相同放置 | 按位：KLD 0、top-1 100%、贪心一致 |
| peer、提示词阶段、Flash-Next 正常跑 | 一块卡 | KLD 与 top-1 相同或更好 |
| peer、专家 | 每专家：它的行在主卡上 | 按位的行（每种专家格式一个内核奇偶测试） |
| peer、专家、整个模型 | 相同模式、层级冻结；单卡不是按位的、它的溢出跑在 CPU 上 | 贪心一致；解码路径对 BF16 基的 KLD 与 top-1 相同或更好 |
| peer、Inkling | 一块卡（CPU 专家） | KLD 与 top-1 相同或更好；peer 的行对相同专家等于主卡的；每个溢出的专家复制回：按位 |
| split | 模型在检查的上下文下放得下的一块卡；否则每个部分在一个 GPU 上的相同 split（`--diag-gpu-same`） | 按位：KLD 0、贪心一致 |
| tensor（保留） | 一块卡 | KLD 与 top-1 相同或更好；部分和以不同的舍入相遇时不是按位的 |

KLD 是经由解码路径的 [wikitext KLD](../precision/quality.md#wikitext-kld)；首选的质量检查是[质量套件](../precision/quality-suite.md)。peer 的专家求和可能对着单卡的重新排序，表现为舍入级的 KLD，不是 bug。

## 给模型加入一个模式

1. 说明 `gpu_modes()`（每模式最多几张卡，缺乏的模式为 0；`peer_ada` 仅当 peer 内核为 sm_89 构建时）。
2. 派生该模式的钩子并写上面的契约；卡计算什么留在模型，分发、切割、份额、拒绝与启动行留给共享层。另一个模型已经分发同样的东西时，复用它的驱动器输入（`Blocks` 或 `Experts`）而不是新的分发。
3. 模型有 split 或有 peer 的额外话语时覆写 `gpu_report`。
4. 用 `--diag-gpu-check` 对着上表的参考检查它，用 `tools/gpu_identity.py` 经由服务器检查。