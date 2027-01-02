# Hy4-flash

> 译自 [docs/models/hy4-flash.md](../../docs/models/hy4-flash.md)｜基线 commit `cf67a365`（2027-01-02 随上游 main 重译）｜2026-12-12 译｜[索引与约定](../INDEX.md)

腾讯的 Hy4-flash（`tencent/Hy4-flash`）。运行命令与任何模型相同：`basalt serve PACK`。它与其他模型支持的对比：[模型](index.md)。舍入与质量：[精度](../precision/hy4-flash.md)。

Hy4.1-flash 运行在同一架构上：[指南](hy41-flash.md)。

## 包

包为 `Hy4-flash-NVFP4.basalt`（158.7 GB），由腾讯的 BF16 检查点（Tencent Hy License 1.0）构建，含视觉投影器与 DFly2 草稿器：

- 被路由专家：NVFP4，由 BF16 一次性舍入（83.6 GB）。
- 注意力、latent、共享专家、稠密 FFN、Engram 与索引器投影及 token 嵌入：BF16 值的 Q8_0。
- 输出 head：文件内为 BF16；引擎加载时舍入为 Q8_0。norm、hyper-connection、router 与偏置：按存储的 F32。
- Engram 表：E4M3 码、每值一字节、由 BF16 一次性舍入（63.4 GB）。它留在文件里、按行读取。
- 视觉投影器（BF16，1.0 GB）与草稿器（文件内 BF16，1.7 GB），完整。

从 [Hugging Face](https://huggingface.co/jesdga/Hy4-flash-Basalt) 下载（`hf download jesdga/Hy4-flash-Basalt Hy4-flash-NVFP4.basalt --local-dir models`），或自己构建同样的文件：[model file](../model-file/hy4-flash.md#hy4-flash-nvfp4-包)。由 AngelSlim 的 Q4_K_M GGUF 转换的测试包也可以（[model file](../model-file/hy4-flash.md#hy4-flash-测试包)）。

### 社区混合包

三个确定性、未校准的混合包直接由腾讯的 BF16 检查点构建：最敏感的 25 个 MoE 层（`L01..08`、`L17..33`）保持比其余 16 个不太敏感的层（`L09..16`、`L34..41`）更高的精度。三者都保持相同的 Q8_0 稠密权重、E4M3 Engram 表（文件内 59.0 GiB，不在加载 RAM 中）、BF16 head、视觉投影器与 DFly2 草稿器。精度数字：[精度](../precision/hy4-flash.md#混合-k-quant-包)。

| 包 | 敏感 25L / 其余 16L | 磁盘 | 加载 RAM（+ 约 7.2 GiB GPU） | 系统 RAM |
|---|---|---:|---:|---|
| [25L-Q6_K / 16L-NVFP4](https://huggingface.co/florian862-art/Hy4-flash-Hybrid-Q6_K-NVFP4-Basalt) | Q6_K / NVFP4 | 169.6 GiB | 100.0 GiB（共 107.2） | 192 GB（128 GB 紧张） |
| [25L-Q5_K / 16L-Q4_K-Q5_K](https://huggingface.co/florian862-art/Hy4-flash-Hybrid-Q5_K-Q4_K-Basalt) | Q5_K / Q4_K gate+up、Q5_K down | 159.7 GiB | 91.0 GiB（共 98.2） | 128 至 192 GB |
| 官方 [Hy4-flash-NVFP4](https://huggingface.co/jesdga/Hy4-flash-Basalt) | NVFP4 / NVFP4 | 147.8 GiB | 77.8 GiB（共 85.4） | 128 GB（96 GB 紧张） |
| [25L-Q4_K / 16L-Q3_K](https://huggingface.co/florian862-art/Hy4-flash-Hybrid-Q4_K-Q3_K-Basalt) | Q4_K / Q3_K | 139.7 GiB | 71.0 GiB（共 78.2） | 96 GB（SSD 溢出或双卡 `--peer-exclusive` 时 64 GB） |
| [STQ-Trellis 4.000 bpw（`v2`）](https://huggingface.co/florian862-art/Hy4-flash-STQ-Basalt) | STQ `PAIR1` v8（按专家） | 138.6 GiB | 69.6 GiB（共 79.6；`split`：RAM 71.2 GiB） | 96 至 128 GB（溢出 0 %） |

### 社区 STQ 包

STQ-Trellis（`PAIR1`、`experts.layout` v8）包把 41 × 512 个被路由专家逐个单独量化——经 Hadamard 旋转
tile 的、带激活误差补偿的 Hessian 校准网格编码——直接来自腾讯的 BF16 检查点。稠密主干（Q8_0 / BF16）、
Engram 表（59.01 GiB E4M3、留在文件里按行读取）、SigLIP2 视觉塔与 DFly2 草稿器保持混合包保留的样子。
发布于 [Hugging Face](https://huggingface.co/florian862-art/Hy4-flash-STQ-Basalt)
（[精度](../precision/hy4-flash.md#stq-trellis-pair1-v8-包)）：

| 包 | 被路由专家平均 bpw | 磁盘 | 活动 RAM + 显存 | 系统 RAM |
|---|---:|---:|---|---|
| `Hy4-Flash-STQ-4.000bpw-v2.basalt` | 4.000（专家 69.55 GiB） | 138.59 GiB | 共 79.6 GiB（`split` 2× 16 GB：显存槽 5,945、RAM 71.2 GiB；`peer`：紧凑槽） | 96 至 128 GB（磁盘溢出 0 %） |

SHA-256：`f0ab6e8d9929df6c2cc9a32eea3d679359deb81abfd7ce0eeed274ddbfd53be8` *（先前的 `v1` 包归档于 Git tag `v1` 之下）*

```sh
hf download florian862-art/Hy4-flash-STQ-Basalt Hy4-Flash-STQ-4.000bpw-v2.basalt --local-dir models
```

在一块 GPU、`split` 模式的两块 GPU、或多 GPU `peer` 模式上运行——在 `peer` 上，紧凑的按专家槽以每个
专家自己的尺寸持有它，64 行及以上的提示词分块经 `StqPeerPrefill` 与主卡并行跑
（[卡](#卡)）：

```sh
bin/basalt serve models/Hy4-Flash-STQ-4.000bpw-v2.basalt
bin/basalt serve models/Hy4-Flash-STQ-4.000bpw-v2.basalt --gpu 0,1 --gpu-mode split
bin/basalt serve models/Hy4-Flash-STQ-4.000bpw-v2.basalt --gpu 0,1 --gpu-mode peer
```

## 架构

`hy4flash` 架构（代码在 `src/models/hy4flash`）：42 层，四条恒等 hyper-connection 流。

- **注意力：** MLA，共享一个 latent。一个位置的缓存行是 576 个值（norm 后的 512 值 latent 与 64 个 roped 值）；注意力有可学习的 sink 与 sigmoid 输出门。12 个稀疏层（0、1、5、9、……、41；32 头）保留每个位置的行，索引器为每行挑出其注意的 2,048 个位置：每 4 个位置池化一个 key，保留最好的 511 组加当前组。至多 2,048 个位置时全部保留。越过那个点，分数上的一个小差别就可能改变哪四个位置进入截断。至多八行的验证窗口以与单 token 解码相同的 FP32 累加次序给每一行打分。30 个滑动窗口层（64 头）注意最近 512 个位置。
- **MoE：** 第 0 层是稠密 FFN；第 1 至 41 层有 512 个被路由专家（top 16）与一个共享专家。被路由专家在一个 1,536 宽的 latent 中运行：该层把输入投影下去、专家求和投影回来，故一个专家的三个矩阵是 1,536 x 1,536。
- **Engram：** 第 1、11、21、31 层加上哈希 n-gram 表的行，每 token 每层 16 行、每行 96 值。

## 内存

- **专家：** 共享专家层级，放置同 DeepSeek（[内存](deepseek41.md#内存)）：主卡持有被路由最多的专家的副本，每块副卡持有自己的专家，系统 RAM 持有其余（被路由专家 77.8 GiB），由 CPU 在那里计算。启动行 `expert homes of 512 per layer: ...` 给出划分。启动按随包路由 profile `data/profiles/hy4flash-42x512.prof` 放置专家，故启动后的第一个请求就能命中被路由最多的那些。早期层路由更广、分到更多主卡副本（第 0 至 3 层约为均值的 1.4 倍，最安静的 0.73），总量相同。
- **RAM 之外的专家：** RAM 装不下每个专家时（启动警告 `N experts on SSD`），被路由最少的留在包里。解码把一个 token 路由到的那些读入 RAM 层级、CPU 在那里计算；带 STQ 层的单卡上，在自适应 PCIe/CPU 拆分下，已就绪的钉住
RAM 命中可经不可逐出的取回暂存（fetch scratch）通过 PCIe 暂存，同时保留延迟的 VRAM 晋升。提示词分块经两个 16 blob 的钉住缓冲把其文件专家直读上卡，一个缓冲填充时另一个的副本在运行。长提示词每个分块都重读它们，因此比全部专家在 RAM 时读得慢。
- **STQ `v8` 包：** 每个专家以自己的尺寸待在一个紧凑槽里——副卡也一样、没有按最宽 blob 的填充——各层全是 STQ 的提示词留在统一专家环之外：它的层按分块暂存或融合它们的专家（文件专家经同样的两个 16 blob 钉住缓冲、与驻留及 RAM 专家重叠），层级的副本不拷进环里。
- **副本按用途让位：** 赢得主卡槽的专家挤掉最近被查找最少的专家的那个槽（每次查找都计数，至多 15；计数每 256 token 减半、随每个提示词重新开始），同等者中用最久的那个。每隔几个 token 复现一次的专家能在成串只来一次的专家中保住其副本，早先话题的专家不会占着卡过下一个话题。DeepSeek 的槽只按年龄让位。
- **卡：** 主卡持有稠密权重（含 Q8_0 head 为 6.76 GiB）、缓存与草稿器（0.87 GiB）；其余卡是副卡（[卡](#卡)）。
- **等待：** 解码层的专家求和等待 CPU 与副卡的行时，主卡做完自己的专家后其内存即空闲。它随后把下一层的注意力 gate 与输出乘积（最后一层之后是 head）读进其 L2、至多 56 MB，行到位即停；这些乘积随后读 L2 而非内存。
- **Engram 表：** 默认从包里按行读取（`--ple-io direct`），故不占自己的 RAM；`--ple-io ram` 在专家层级定尺寸之前预留其 RAM，然后把表按序暂存进 2 MiB 对齐的匿名内存（经 `MADV_HUGEPAGE` 的 hugetlb / 透明大页，支持处无缓冲读取），专家加载完后锁在 RAM；匿名分配失败时回退为只读文件映射。
- **上下文：** `--max-context` 从 1,024 至 1,048,576，默认 8,192。12 个稀疏层保留每个位置一行；窗口层的环不增长。
- **主机驻留 KV（`--kv-resident host`）：** 把 12 个稀疏层的池化索引键与 30 个窗口环留在显存，同时以钉住的主机 NUMA VMM RAM 兜底稀疏潜 KV 行（在单卡、`peer` 与 `split` 上都工作），在深上下文时为专家的家释放显存（数值 `N > 0` 与 `auto` 被拒绝；主机 NUMA VMM 不可用时回退到显存）。
- **缓存精度**默认为 `--kv fp16`。选 `--kv fp8` 或实验性的 `--kv int8` 与 `--kv nvfp4` 可压缩稀疏行。窗口环与池化键保持 FP16。见[布局](../precision/hy4-flash.md#注意力缓存)与 [Hy4.1 质量结果](../precision/hy41-flash.md#缓存精度)。加上池化的索引键，每个位置占：

  | | 每位置 | 128K | 256K | 1M |
  | --- | ---: | ---: | ---: | ---: |
  | `--kv fp16` | 14.6 KB | 1.8 GiB | 3.6 GiB | 14.3 GiB |
  | `--kv fp8` | 8.6 KB | 1.1 GiB | 2.1 GiB | 8.4 GiB |
  | `--kv int8` | 9.2 KB | 1.1 GiB | 2.3 GiB | 9.0 GiB |
  | `--kv nvfp4` | 5.8 KB | 0.7 GiB | 1.4 GiB | 5.6 GiB |

- **KV 池：** 每条对话随增长从各卡的 KV 池兜底其缓存、其槽的环与 logits（[连续批处理](../architecture/continuous.md)）。池持有一条完整 `--max-context` 的对话；专家层级随缓存增长为它们让出副本的空间，空闲对话离开显存后收回。池兜不住其位置的提示词被拒绝。
- **显存：** `--vram-reserve-mib` 与 `POST /v1/vram` 设定保持空闲的量，同 DeepSeek。

## 卡

`gpu` 指名卡、`gpu-mode` 定它们做什么（[GPUs](../configuration/gpus.md)）：多卡机器上 `"gpu": "all", "gpu-mode": "peer"`。该模型 `peer` 至多四卡（主卡加三块副卡）、`split` 两块；`tensor` 被拒绝并点名它支持的模式。

- **Peer：** 共享专家层级同 DeepSeek：每块副卡持有一段连续层的专家，尺寸按其空闲内存（或按 `gpu-share`）定，在每个解码窗口计算它们并接走每个提示词分块的份额。什么都放不下的副卡被拒绝。sm_89 副卡在 `-DPEER_ADA=ON` 构建中被接受，sm_86 或 sm_80 副卡在 `-DPEER_AMPERE=ON` 构建中被接受（[较老的副卡](../configuration/gpus.md#较老的副卡)）。最适合不对称组合（如 32 GB 主卡配 16 GB 副卡）或三至四卡。STQ `v8` 包上，副卡以紧凑的按专家槽持有它的专家，64 行及以上的提示词分块跑 `StqPeerPrefill`：副卡计算它自己的专家、外加按测得的链路与计算速率计价的一份 RAM 专家——在它运行的每个专家都足够大时以 FP16 接该分块的激活——并把它们的行与主卡的一起返回。
- **Split：** 双卡层拆分：第一卡跑嵌入、视觉与层 `0..cut-1`，第二卡跑层 `cut..41` 连同输出 head、采样与 DFly2 草稿器；每卡在一个共享 CPU 专家池与其自己的 KV 池上跑其专家层级，槽跨两卡工作。自动切割按每个被路由层占两卡剩余专家显存的份额加权，使两卡专家命中率均衡；做草稿时切割点过第 25 层被拒绝（草稿器在第二卡上读目标层 25..41）。STQ `v8` 包跑同样的拆分，切割点按每层自己的 blob 字节数加权。最适合两块对称的较小 Blackwell 卡（如两块 16 GB 卡），此时拆分稠密权重、缓存与专家槽使每层显存驻留率高于 `peer`；单块 32 GB 卡或强不对称双卡组合上，单卡或 `peer` 仍更快。

## 长提示词

- 分块至多 16,384 token，放不下内存时对半折。分块内注意力以 2,048 行为步运行；窗口层的环与索引器最近位置的行按 256 行一步取，故一个槽的环保持小。
- 1,024 token 及以上的提示词只借其缓冲与专家环需要的层级槽；环在一层计算时把下一层的专家复制到卡上。它留下的槽保住其专家，下一轮就能找到。更短的提示词保住卡的槽、把缓冲放在其旁边；8 行及以下的 RAM 专家由 CPU 接手。
- 有副卡时，每个分块的专家在两卡间分：副卡计算它自己的与链路代价更低的 RAM 专家。
- STQ `v8` 层把 24 行及以下的显存常驻专家成组启动运行，其余的按专家暂存：小时在压缩 blob 上融合，或大时反量化到 FP16 跑 gate/up 乘积、钳制 SwiGLU 与 down 乘积。
- 索引器为每行给每个池化 key 打分，故其成本随上下文增长。1,015,207 token、`--kv fp8` 下提示词读取用 486 s（2,090 tok/s，两卡都在默认功耗上限），并找到了 50 % 处的 needle。253,410-token 提示词中 10 %、50 % 与 90 % 处的 needle 在两种缓存格式下都被找到。

## 草稿

包内有 DFly2 草稿器时开启。一遍块草稿至多 5 个 token 并给出每个的接受概率，草稿策略按每毫秒期望 token 数挑窗口，同 DeepSeek（`include/basalt/spec/draft_policy.hpp`）。head 一次跑一个草稿，每个草稿在接受率给出后过词表的行，在第一个窗口放不下的草稿处停止。`--spec N` 限制窗口（默认 8；`--suffix-draft 0` 时为 6，即最后被接受的 token 加整个块）；`--spec 0` 关闭。

草稿器是五个稠密 MLA 层，读目标层 25、29、33、37 与 41：每层在该目标层的索引器选出的位置、在该层的缓存中注意，故其成本不随上下文增长。它不保有缓存，目标检查每个草稿：输出是普通解码的（[精度](../precision/hy4-flash.md#草稿)）。其投影在加载时舍入：注意力的 gate 与输出及 MLP 为 Q4_0，其余 Q8_0。其草稿经每行 2 位的副本（116 MB）从目标自己的 Q8_0 head 挑选：副本最佳值附近的行被精确打分，如同目标给它们打分的那样。DFly 能读 FP16、FP8、INT8 与 NVFP4 稀疏行。启动行：

```
basalt hy4flash: drafter: 5 layers reading target layers 25..41, 0.66 GiB on the GPU (Q8_0 and Q4_0 projections)
```

## 并行槽

槽来自 KV 池：默认一次一个请求，除非 `--max-running N`（服务器的 `max-running`）要求至多 64 个（[连续批处理](../architecture/continuous.md)）。空闲槽什么都不持：其环、logits 与草稿器随其第一个位置而造、随其最后一个位置而去。忙碌的槽在每槽 8 行、至多 64 的批量窗口中一起解码（启动时按 N 定尺寸），一个窗口的专家向其层级只取一次、供其所有行，故一个专家的权重对路由到它的每一行只读一次。提示词单独读取，其余槽在其分块之间等待（其分块借贷专家层级与 CPU 池）。专家在 RAM 时，一行的专家可能在批量中跑在卡上、单独跑在 CPU 上，故一个请求的 token 不保证单独与批量相同（同 DeepSeek）。

## 图像

仅 `--vision dynamic`（[视觉](../running.md#视觉--vision)）。编码器（SigLIP2 派生的 ViT 及其投影器，928 MiB）一次性暂存在钉住的 RAM；请求的图片在编码期间从专家层级借主卡上的空间，层级随后收回。图片被缩放（Pillow 的 bicubic，同 transformers 的处理器）到 4 至 4,096 个合并 token；长度超过宽度 200 倍以上的被拒绝。其行取三轴旋转位置，图片位置的 Engram 行被掩码。

## 聊天、思考与工具

- **模板：** 包自带的 Jinja 模板。其特殊 token 带后缀（腾讯发布版为 `:opensource`，AngelSlim 的为另一个），服务器从模板读取，故停止 token、思考标签、工具标签与图像 token 跟随包。消息内的 token 文本保持为文本。
- **思考：** `reasoning_effort` 设为 `none` 时渲染 `no_think`（空的 `<think></think>`）。档位 `low`、`medium` 与 `high` 渲染 `high`。`max` 渲染 `max`，而在模板没有 `max` 的 [Hy4.1-flash](hy41-flash.md#聊天) 上渲染 `high`。两者都拒绝数字。`chat_template_kwargs.preserve_reasoning` 即模板的 `preserved_thinking`。思考预算以 `</think>` 关闭思考。
- **工具：** 模型写
  `<tool_calls><tool_call>NAME<arg_key>K</arg_key><arg_value>V</arg_value>...</tool_call></tool_calls>`。每个值按请求 schema 中该参数的类型读取（允许字符串处为文本，其余为 JSON）；支持每轮多个调用。请求不提供工具时，调用作为文本留在思考或回答里。
- **采样：** 包默认 temperature 0.9、top_p 1.0、无 top_k；请求的字段优先。

## 有损参数

默认关闭。`--route-prior` 与 `--route-tail-skip` 改变输出，且各在一条启动警告中点名。它们在每个 MoE 模型上的作用：[质量](../precision/quality.md#有损路由标志)；在此处的代价与收益：[精度](../precision/hy4-flash.md#有损路由标志)。没有它们时输出仍取决于哪些专家常驻，故不同的层级尺寸可能改变文本（[精度](../precision/hy4-flash.md#专家与放置)）。

## 限制

- 无视频。
- `split` 要两块卡；三或四卡用 `peer`。
- 超长提示词之后主卡持有的专家槽更少，因为缓存占用了它们的房间：1,015,207 token、`--kv fp8` 后每层 129 中剩 75，对 253,410 后的 114 至 122。解码随后在 CPU 上计算更多专家。

## 速度

服务用 `bench.sh`（服务器的第二遍），RTX 5090 400 W 配 180 W 的 RTX 5060 Ti，发布的包：

| | 结果 |
| --- | --- |
| 解码：对话、结构化、散文 | 92.2、171.5、83.8 tok/s |
| 提示词读取 | 3,454 tok/s |

### STQ `4.000 bpw` 包

生产 `v2`（`Hy4-Flash-STQ-4.000bpw-v2.basalt`、SHA-256 `f0ab6e8d…`、2× RTX 5070 Ti 16 GB `split`、`--kv fp16`、DFly2 开、显存槽 5,945、RAM 71.2 GiB、磁盘溢出 0%）：`pp8192` 1,441 tok/s、`pp16384` 1,801 tok/s、解码 `conv` 52.0 / `struct` 95.9 / `prose` 51.9 tok/s（DFly2 接受率 73.5% / 98.2% / 59.8%）；100 块 wikitext 门（`hy4flash-bf16-base.kld`、`--kv fp16`）：平均 KLD 0.1601（中位 0.0220）、top-1 87.82%、PPL 19.83（BF16 18.42）。

归档的 `v1`（`Hy4-Flash-STQ-4.000bpw-FullLDLQ.basalt`、SHA-256 `661502de…`、Git tag `v1`）跨模式的放置对比（`basalt-bench -p 8192 -t conv,struct,prose --seed 1 --kv fp8 --max-context 16384`、DFly2 开、2× RTX 5070 Ti 16 GB 300 W）：

| 模式 | 显存槽（GPU 0 + 副卡） | RAM 层级 | `pp8192` | `conv` | `struct` | `prose` |
|---|---:|---:|---:|---:|---:|---:|
| 单 GPU | 1,476 | 71.2 GiB | 1,431.1 tok/s | 33.9 tok/s | 52.0 tok/s | 33.3 tok/s |
| 双卡 `split` | 5,945 | 71.2 GiB | 1,464.7 tok/s | **59.5 tok/s** | **115.3 tok/s** | **61.1 tok/s** |
| 双卡 `peer` | 5,740（1,476 + 4,264） | 56.8 GiB | **1,518.0 tok/s** | 43.0 tok/s | 59.8 tok/s | 44.2 tok/s |

归档 `v1` 的 wikitext 门（`--kv fp8`）：100 块（`split`）平均 KLD 0.1741（中位 0.0241）、top-1 87.05%、PPL 19.66（BF16 18.42）；20 块（`peer`）平均 KLD 0.1830（中位 0.0228）、top-1 88.10%、PPL 19.38（BF16 17.60）；以 `--vision dynamic`、连续批处理（`--max-running 2`）与长上下文 needle 遍历验证（[精度](../precision/hy4-flash.md#stq-trellis-pair1-v8-包)）。