# DeepSeek-V4.1-Flash

> 译自 [docs/models/deepseek41.md](../../docs/models/deepseek41.md)｜基线 commit `cf67a365`（2027-01-02 随上游 main 重译）｜2026-12-12 译｜[索引与约定](../INDEX.md)

运行命令与任何模型相同：`basalt serve PACK`。它与其他模型支持的对比：[模型](index.md)。舍入与质量：[精度](../precision/deepseek41.md)。

## 包

[Hugging Face](https://huggingface.co/jesdga/DeepSeek-V4.1-Flash-1214-Basalt) 上的 1214 包是 `DeepSeek-V4.1-Flash-1214-UD-IQ1_M`
（约 260 GB），带 DSpark 草稿器与视觉。[Unsloth 的 1214 GGUF](https://huggingface.co/unsloth/DeepSeek-V4.1-Flash-1214-GGUF) 从第一个分片转换、其余放在它旁边。对 UD-IQ1_M 保留全部五个分片，包括只含元数据的第一个分片与最后一个分片里的 Engram 表。GGUF 有 DSpark 设置但没有草稿器权重。要包含起草与视觉：

```sh
python3 tools/convert/convert.py --gguf UD-IQ1_M/DeepSeek-V4.1-Flash-1214-UD-IQ1_M-00001-of-00005.gguf \
    --dspark DeepSeek-V4.1-Flash-1214 --mmproj mmproj-BF16.gguf --out DeepSeek-V4.1-Flash-1214-UD-IQ1_M.basalt
```

用 Unsloth 的投影器、草稿器用[配套的 DeepSeek 发布](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)。该目录只需 `config.json`、`model.safetensors.index.json`、`tokenizer.json`、`tokenizer_config.json` 与含 `mtp.*` 的分片（48 个中的第 44 至 46 个）。纯解码省掉 `--dspark`、只要文本省掉 `--mmproj`。独立的草稿器 GGUF 配 [`--dspark`](../model-file/deepseek.md#deepseek-包) 也行。

1017 的包在 [Hugging Face](https://huggingface.co/jesdga/DeepSeek-V4.1-Flash-1017-Basalt)，由 Unsloth 的 GGUF 构建：
`DeepSeek-V4.1-Flash-1017-UD-IQ1_M`（约 260 GB）与 `-UD-IQ2_XXS`（约 285 GB，更接近 BF16，专家溢出到磁盘时更慢）。其布局与 DSpark 节：[model file](../model-file/deepseek.md#deepseek-包)。

Unsloth 的 `-UD-Q2_K_XL`（约 343 GB，MXFP4 与 IQ3_S down 专家、Q5_K Engram 表）无发布包；由 GGUF 转换，且最接近 BF16（[精度](../precision/deepseek41.md#对-bf16-参考)）：

```sh
python3 tools/convert/convert.py --gguf DeepSeek-V4.1-Flash-1017-UD-Q2_K_XL-00001-of-00007.gguf --dspark DRAFTER.gguf \
    --out DeepSeek-V4.1-Flash-1017-UD-Q2_K_XL.basalt
```

NVFP4 包 `DeepSeek-V4.1-Flash-1017-NVFP4`（约 428 GB，由 NVIDIA 的 NVFP4 检查点制作）也能加载：NVFP4 被路由专家、FP8 投影取 Q8_0、MXFP4 Engram 表（UD 套的 Engram 可能是 IQ4_NL、Q2_0、Q4_K、Q5_K、Q6_K、MXFP4 或 MXFP8）。它面向 RAM 装得下其大多数专家的机器（约 320 GB 及以上）；更少时大多数专家从 SSD 读取、解码很慢（专家 172.8 GiB 在 SSD、RAM 121 GiB、400 W + 180 W 时 2.8 tok/s）。

原生包由 DeepSeek 的发布本身构建（`deepseek-ai/DeepSeek-V4.1-Flash-1214` 或 `-1017`，约 476 GiB）：MXFP4 被路由专家逐位相同、FP8 投影为 MXFP8 带其自己的码与规模、FP8 Engram 表、BF16 嵌入与头部、以及该发布的草稿器与视觉塔（[做法](../model-file/deepseek.md#deepseek-原生包)）：

```sh
python3 tools/convert/convert.py --checkpoint DeepSeek-V4.1-Flash-1214 --stream-shards --out DeepSeek-V4.1-Flash-1214.basalt
```

### 社区 STQ 包

STQ-Trellis（`PAIR1`、`experts.layout` v8）包使用 Hadamard 旋转的网格编码与每专家混合码率分配（1.50 至 4.00 bpw）来降低加载的 RAM + 显存占用、同时把 KLD 保持得低（实测的 WikiText-2 KLD 与尺寸见[精度](../precision/deepseek41.md#1214-stq-包)）。PAIR1 专家可以使用 16 位码字窗口（`192..212`，外加追加的 sub-24 码率 `213..216`）、码率 44..64 处的 18 位窗口（`217..227`），或在 `16+18` 包中每专家两者兼用；三种形式在 GPU 与 CPU 上都逐位精确解码。

**1214 检查点包** —— 直接从 `deepseek-ai/DeepSeek-V4.1-Flash-1214` 量化，保留原生 `MXFP8/BF16` 主干、`BF16` 视觉投影器、`Q8_0` DSpark 草稿器与 `Q6_K` Engram 表（`150.2 GiB`，经 `--ple-io direct` 从 NVMe 直接流式读、`0 GiB` RAM）。发布于 [Hugging Face](https://huggingface.co/florian862-art/DeepSeek-V4.1-Flash-1214-STQ-Basalt)（[精度](../precision/deepseek41.md#1214-stq-包)）：

| 包 | 被路由专家平均 bpw | 磁盘 *（含 `150.2 GiB` Engram）* | 加载（RAM + 显存） | 目标系统 RAM |
|---|---:|---:|---:|---|
| `DeepSeek-V4.1-Flash-1214-STQ-3.250bpw.basalt` | 3.25 | 374.4 GiB | ~217 GiB | 256 GB+ / 多 GPU |
| `DeepSeek-V4.1-Flash-1214-STQ-2.750bpw.basalt` | 2.75 | 342.8 GiB | ~185 GiB | 192 至 256 GB |
| `DeepSeek-V4.1-Flash-1214-STQ-2.250bpw.basalt` | 2.25 | 311.1 GiB | ~154 GiB | 192 GB |
| `DeepSeek-V4.1-Flash-1214-STQ-1.750bpw.basalt` | 1.75 | 279.5 GiB | 122.1 GiB | 128 至 192 GB（Linux） |

**1017 检查点包** —— Q8_0 主干、Q6_K 输出 head、Q5_K Engram 表（从磁盘读）、Q8_0 DSpark 草稿器与视觉投影器。发布于 [Hugging Face](https://huggingface.co/florian862-art/DeepSeek-V4.1-Flash-1017-STQ-Basalt)（[精度](../precision/deepseek41.md#对-bf16-参考)）：

| 包 | 被路由专家平均 bpw | 磁盘 | 加载（RAM + 显存） | 系统 RAM |
|---|---:|---:|---:|---|
| `DeepSeek-V4.1-Flash-1017-STQ-1.75bpw-Q8Trunk.basalt` | 1.75 | 254.1 GiB | 121.0 GiB | 128 至 192 GB |
| `DeepSeek-V4.1-Flash-1017-STQ-FullLoopCoda.basalt` | 2.14 | 278.7 GiB | 145.6 GiB | 192 GB |

在单 GPU、两块 GPU 的 `split` 模式（对称组合）、或两块以上 GPU 的 `peer` 模式（非对称组合或 3 卡以上）下运行：

```sh
bin/basalt serve DeepSeek-V4.1-Flash-1214-STQ-2.250bpw.basalt --ple-io direct
bin/basalt serve DeepSeek-V4.1-Flash-1214-STQ-2.250bpw.basalt --gpu 0,1 --gpu-mode split --ple-io direct
bin/basalt serve DeepSeek-V4.1-Flash-1214-STQ-2.250bpw.basalt --gpu 0,1 --gpu-mode peer --ple-io direct
```

单卡或 `--gpu-mode peer` 且其余专家全在 RAM 时，主卡上的家跟随使用：在按专家定尺寸的层里，一个主卡的家给位于自己尺寸的专家让位，它为在主卡上与 RAM 中都找到的每个尺寸每层占一个空闲 RAM 位置（紧凑的副卡家保持固定）。没有这些位置的 RAM 时，这样的家保持固定、只有它们旁边的副本槽自适应。引擎在启动时记录是哪种；没有 flag。

## 内存

- **启动：** 专家按路由顺序分发、每次启动加载一遍，单卡与双卡方式相同。副卡（[卡](#卡)）持有别处没有的专家。RAM 装不下其余时，主卡也持有被路由最多的那些（家，尺寸以保持整个上下文下撑过一次提示词为准）；然后 RAM、被路由最多的先；其余由 CPU 从包里读取。RAM 全装下时，主卡的槽改为复制 RAM 层级的头部。无论哪种方式，主卡都用副本填满其余内存，直到只剩短提示词所需。启动行 `expert homes of 384 per layer: ...` 给出划分。
- **RAM：** 检查点块（`--prompt-cache` 加每槽 1 个，每个约 3 MB）在启动时页锁定分配，并在 RAM 层级定尺寸之前配一个同样大小的显存备用缓冲。提示词路径的主机缓冲在启动时、RAM 层级之前分配：文件读取的钉住环（仅当专家可能留在文件里，至多 240 个专家）、短读的暂存、副卡提示的行，以及一个分块的 Engram 读取。图片的解码像素与 patch 行是普通内存，随请求的图片读取而增长、读完即释放（最大的图片几百 MiB）；`--vision dynamic` 静止时不为图片持有任何东西——计划仍计入视觉的空间，因为请求的图片随时可能打开编码器，而 `--vision off` 把它收回（见下文**显存**）。层级随后在驱动对其钉住页的追踪之外留出 `--ram-reserve-mib`（`RAM floor X GiB of N GiB free`）。层级在放置它的槽之前，在每块卡上为它的钉住页预留显存映射。split 下每卡的层级读到的空闲 RAM 要减去它前面的层级已规划走的部分，因此两卡共享同一台机器的 RAM：第二卡对着剩余量给自己定尺寸，仍然不够的部分进文件。少 N 个位置就把每层 N 个专家留在文件里，并警告点名要释放的 RAM。
- **Engram 表：** 默认从包里按行读取（`--ple-io direct`），故不占自己的 RAM；`--ple-io ram` 在专家层级定尺寸之前预留其 RAM，然后把表按序暂存进 2 MiB 对齐的匿名内存（经 `MADV_HUGEPAGE` 的 hugetlb / 透明大页，支持处无缓冲读取），专家加载完后锁在 RAM；匿名分配失败时回退为只读文件映射。
- **槽跟随路由：** 持续未命中的专家挤掉最久未用的槽，两张卡上皆然。
- **文件里的专家：** 钉住的 RAM 层级缓存文件里的专家。解码步的每次文件读取开始于持有一个不在查找中的、最久未用的专家的 RAM 槽。单卡且带紧凑 IQ1_S、IQ1_M、IQ2_XXS、IQ2_XS、IQ2_S 或 STQ/EXL3 专家时，自适应 PCIe/CPU 拆分下就绪的 RAM 命中可以经不可逐出的取回暂存沿 PCIe 暂存，同时保留延迟的显存晋升。CPU 处理它的份额，并在计算每次文件未命中之前等待读取。最终的 TIER 报告给出 GPU 总线拷贝的份额与读入 RAM 的专家数。
- **上下文：** `--max-context` 从 1,024 至包的 1,048,576，默认 8,192。缓存随位置增长（短聊天几 MiB、1M 上下文约 0.97 GiB）进入层级留出的空闲内存。超过上限、或其缓存需要多于空闲内存一半的值被拒绝；四分之一以上给出警告。
- **CPU 副本：** 单卡且全部专家在 RAM 时，带 AVX-512 VNNI 而无 VBMI 的 CPU 把它计算最多的专家的第二份无损副本保持为位平面，读它们比 IQ1_S、IQ2_XXS、IQ2_XS 或 IQ2_S 块更快。层级规划之后，副本占用 `--ram-reserve-mib` 之上剩余 RAM 的四分之三、至多每层专家的四分之一（启动时 `ready experts: ... a layer as bit planes`），并在 CPU 计算专家的同时写出。输出逐位相同。最终的 TIER 报告给出从它们计算的 CPU 专家份额。
- **显存：** 层级只在启动时定一次尺寸，服务期间不变：提示词在那个总量内借槽、归还同样数量。`--expert-cache` 是全部层的总数（除以层数）：精确满足，否则启动以一行拒绝（放得下的量、空闲显存、预留）；`auto` 取放得下的量。`--vram-reserve-mib` 或 `POST /v1/vram` 设定保持空闲的量，并按当时的空闲内存重新规划一次尺寸。缓存、提示词与图像先取层级的副本（家不动），并把分块减半以放进预留之上。`--vision dynamic` 静止时不占卡上内存：请求的图片从"家"旁层级的副本（那些放不下时是全部副本）借编码器的权重与工作缓冲，图片读取后层级收回并补员。包带投影器且视觉开启时，"家"在其旁保持 1.5 GiB 空闲——`dynamic` 算作开，因为请求的图片随时可能打开编码器。`--vision off` 收回那部分空间："家"的保持按它缩小，所以家在活跃之处，关的启动比 dynamic 的启动每层规划更多的家，而只有副本的体制下两个标志规划相同。带 `Q6_K` 输出头的包只在专家层级附着**之后**、且只在每一层的专家都已驻 GPU 并有超出预留下限、剩余 KV 增长预留与内核模块预留的富余空间的卡上，才分配可选的 2 位校验 head 代理（`q6k_vhead`，`5120 x 129280` 时约 197 MiB；DSpark 在 head 卡上就地共享它、`split` 模式下卡 0 也通过富余门槛时打包在卡 0 上）。空间紧张或只有部分专家驻 GPU 的卡付 0 字节、丢 0 个专家槽，保持全精确的 `native_mmvq`。
- **缓存精度：** `--kv fp8`（默认）按模型参考的舍入方式存缓存，每位置 920 字节；`--kv fp16` 保留未舍入值，每位置 3,200 字节（1M 上下文约 3.2 GiB）。[精度](../precision/deepseek41.md#每个阶段在哪里舍入)
- **被拒绝的参数：** `--rope-*`、`--yarn-*`（YaRN 是模型的一部分）。

## 卡

`gpu` 指名卡、`gpu-mode` 定它们做什么（[GPUs](../configuration/gpus.md)）；`"gpu": "0,1", "gpu-mode": "peer"` 或 `"gpu": "all"`。该模型 `peer` 至多九卡（主卡加八块副卡）、`split` 两块；`tensor` 被拒绝并点名它支持的模式。

- **Peer：** 主卡之后的每块卡持有一段连续层的第二卡专家，各段的尺寸按每卡空闲内存（或 `gpu-share`）定，使每层保持相同数量的副卡槽。什么都放不下的副卡被拒绝。副卡在每个解码窗口计算其专家并接走每个提示词分块的份额。sm_89 副卡在 `-DPEER_ADA=ON` 构建中被接受，sm_86 或 sm_80 副卡在 `-DPEER_AMPERE=ON` 构建中被接受（[较老的副卡](../configuration/gpus.md#较老的副卡)）。最适合强不对称组合（如大主卡配较小/较慢副卡）或三至九卡。
- **Split：** 双卡层拆分：第一卡跑嵌入、视觉与层 `0..cut-1`，第二卡跑层 `cut..39` 连同输出 head 与采样；每卡在一个共享 CPU 专家池上跑自己的专家层级，DSpark 草稿器动态放在内存更平衡的卡上（目标特征跨切割点异步流式传输）。切割点在持有缓存的层边界上按实时空闲显存自动选择。最适合两块对称的较小卡（如两块 16 GB 卡），此时拆分稠密权重与 KV 缓存使两卡每层显存驻留率都提高；强不对称组合上 `peer` 仍更快，因为较慢的卡给它的层定节奏。
- **质量：** 对一块卡而言，副卡在 CPU 对 GPU 的专家舍入上有差异（参考自身选择上的 KLD 0.01，BF16 KLD 门 0.2805 对 0.2794）；层级冻结时文本相同。
- **STQ（`v8`）包：** 支持单 GPU、双 GPU `split` 与多 GPU `peer`（含面向 sm_89 副卡的 `-DPEER_ADA=ON` 与面向 sm_86 / sm_80 副卡的 `-DPEER_AMPERE=ON`）。当主机 RAM 持有其余专家且零文件溢出时，对等槽位按每个专家精确的 256 字节对齐 blob 大小打包；不少于 64 token 的提示词把对等驻留的与速率均衡的 RAM 专家拆到各卡上并行处理（`StqPeerPrefill`），对等显存紧张时回退为单卡暂存。

## 长提示词

- 分块为 16,384 token，为放内存对半折至 256。
- 超过 2,048 token 的读取通常归还主卡在短提示词工作区之外持有的副本；从 4,096 token 起，无"家"的主卡归还其全部槽。随后计划的槽重新打开、为空，并按路由顺序补员；若卡在提示词工作区与 KV 增长之外放不下它们全部，它打开放得下的数目、其余保持关闭直到空间回来。
- 一块集成 GPU 上全 STQ 专家直接溢到 SSD 时，读取保住其工作区、KV 增长与内存预留之外放得下的多余专家。有虚拟内存时它可以只释放那笔分配的尾部。回到解码时复用兼容槽里的权重、从盘读取其余专家。
- 有副卡时，分块的每层把其专家分掉：持有该层的卡计算它自己的与 RAM 专家的一份份额（经其自己的 PCIe 链路读取），主卡计算其余；份额按各卡的链路与 SM 时钟定价。每块副卡的提示词缓冲在其槽定尺寸之前出自其自己的内存。
- `--gpu A,B --gpu-mode split` 下，至少 128 token 的提示词自动打开临时的拆分模式 `PeerShare` 助手，借用空闲的搭档 GPU（`2048` 行 / 3 缓冲，空闲显存紧张时回退 `1024` 行 / 2 缓冲或关闭），提示词结束时关闭它们，使解码保有完整显存。无需额外参数。Prefill 收益随主机 DRAM 与 PCIe 带宽扩展：多通道工作站（四或八通道 DDR5、双 x16 PCIe 链路与充足显存余量）上最大，双通道桌面系统或 x8+x8 拆分拓扑（主机 RAM 或共享 PCIe 根带宽限制并发专家流式）上较小。
- 单块离散卡上，低于预读阈值、至少 128 token 的提示词分块可以把钉住的 RAM 专家拆到 GPU 与 CPU 之间。规划器在模型 attach 期间每格式测一次 CPU 代价（且只在活动 worker 数变化时再测），所以第一个符合条件的提示词不产生校准延迟。它先考虑行少的专家、只复制不同的输入 token，并为每条返回的输出行计费。Peer 或 split 配置、含任何 STQ/EXL3 层的包、单 worker 池与 `--reproducible` 保持固定的小行规则。在 `--reproducible` 之外，该规则跳过已经在被复制到卡上的专家。预读与解码用它们自己的调度。
- 单卡且全 STQ 包、卡外专家全在 RAM 时，至少 1,536 token 的提示词分块在该层的注意力运行期间把下一层的专家复制到卡上：先是被上一个分块路由到最多行的那些，然后按专家画像的顺序（没有画像时按专家编号顺序）。数目至多是链路在先前最后几层读它们自己的专家所用时间的 0.8 倍里搬得来的量，两者都随读取进行实测（`prefillp::stq_ahead_fit`；开始测量之前每 256 个 token 一个）；该层没有上一个分块可依据时至多 64 个、有时至多 128 个，以及分块每 32 个 token 一个（`prefillp::stq_ahead_count`）。提示词的工作区保持打开期间计入上一个分块：分块之间给其他槽的窗口让路的读取、或在图片之后继续的读取，回到 64 的上限。数目跟随机器的时间，输出不依赖它。缓冲（128 个专家 blob）最后取，只在它放进提示词留出的富余之旁时才取：这时日志说 `copies ahead`，放不下时说 `no copies ahead`。有副卡时不用，包的专家从文件读取时也不用。
- 不足 48 token 的短提示词与分块尾部在热的显存专家层级旁边经批量解码窗口运行、不借贷它（`lends=0`），避免短多轮或 agentic 追问上的层级淘汰与补员开销。
- 引擎从包文件读取卡与 RAM 层级都不持有的专家。在 Linux 上，受支持时它绕过操作系统文件缓存。低于长分块预读阈值时，受支持的、至少 2,048 行的 IQ 层可以在注意力期间开始一小批读取。它们先按专家 id 顺序尝试上一个分块的首批内核启动，再按启动时的排名。若读取器无法启动或批次失败，路由照常进行。引擎按启动顺序读取缺失的专家。未用到的预测花费一次文件读取、但不花费 GPU 拷贝。
- `--no-prompt-skip` 让每一行过每一层，最后一层到它的注意力为止（提示词里没有东西读它专家的输出）。没有它时，距读取末尾超过 2,668 个位置的行在第 20 层停下（数学相同；舍入不同；[精度](../precision/deepseek41.md#提示词跳过)）。
- 单卡且提示词跳过开启、原生非 STQ 专家时，前导分块整个停在提示词跳过层的两个相邻提示词分块（各至少 128 token、达到预读阈值、留有 `dual_extra_bytes` 与预读池的富余）把该跳过层之下的层按每次两个分块运行：注意力与路由按层以因果顺序运行，然后一次预读传递为两个分块暂存每组专家。层级为提示词借贷额外的第二分块工作区、并在提示词结束时收回；没有富余、或在图片读取上时，分块保持单个。
- 以持有的 token（或检查点）开始的下一轮只读新的尾部。一次长读取让位、它的请求离开之后，一个更短的提示词可能需要重新读取持有的 token 的一部分或全部。`done` 行的 `pp=N/Mc` 显示保住了多少 token。

## 工具调用

提供了工具时，服务器丢弃第一个参数没有外层调用的 DSML 调用块。块之后的文本仍然可见。无法识别的打开标记仍可能作为文本到来。绝不要执行从散文里提取的工具语法。使用 API 的结构化调用并校验工具名与参数。
请求不提供工具时，调用作为文本留在思考或回答里。

`tool_choice: "required"` 只用于必须调用工具的轮次。自动选择时，散文仍是合法的。设 `strict: true` 在工具语法关闭时把它打开；它已经开着时不再加第二套语法。`--force-call-on-reopen` 适用于基于块的思考方言，在这里没有作用。

### 以 `</think>` 开头的回复

思考开着时，回复可能以闭合标签开始。服务器按住其后的文本，直到它能分清空的思考块与晚开始的推理：第二个 `</think>` 使被按住的文本成为推理，而提供的工具的调用或回复的结束把它作为回答释放。第一个标签前的前导空白算作没有推理。
标签不能定下所有情形，因此第二个标签周围的字符说了算。引号或反引号之间的标签、两侧都有空格的标签、或前面一个空格后面一个标点的标签（`the </think> tag`、`Use </think>.`），是回答里的字面标签，其前的文本留在回答里。只有一侧有空格、或没有空格，结束推理。真正空的块且没有后续边界时，把它的回答保持到回复结束。

## 草稿

包内有 DSpark 草稿器时开启。一遍块草稿至多 5 个 token 并给出每个的接受概率。无种子的随机采样下（`temperature > 0`、`top_k <= 64`），草稿器从其自身的提议分布随机抽取草稿，并对照目标 logits 以无损拒绝采样验证，在采样的散文与对话上提高接受率而不改变输出分布；带种子与贪心运行用确定性 argmax 草稿。每个窗口取划算的草稿：在 1 至 6 行的窗口中，取由那些概率（按该概率的草稿被接受的频率校准）与本机为每个窗口尺寸实测的轮次时间算得每毫秒期望 token 数最多者（`include/basalt/spec/draft_policy.hpp`）。块草稿比最后使用的窗口至多多一个 token、至少 2 个。`--spec N` 限制窗口（默认 8，即最多；`--suffix-draft 0` 时 6，即最后被接受的 token 加整个块）。`--spec 0` 关闭。草稿器每阶段保留其被路由最多的 32 个专家（`--draft-experts`，默认 32；64、96、128 或 0 为全部）。`data/profiles/deepseek41-dspark-3x128.prof` 里的排名对被路由专家更少的包也适用。请求少于 128 个专家而排名缺失、为空或无效时，启动与 `--gpu-plan` 警告、并按每阶段全部 128 个专家记账。这可能多花几 GiB 显存。启动行显示实际加载的数目。

```
basalt deepseek41: drafter on GPU 0: 2.41 GiB, 32 of 128 experts per stage, windows of at most 6 tokens (--spec 0: off)
```

草稿器对路由与共享专家用 128 token 的注意力窗口与 10 的 SwiGLU 钳位。路由器用 sqrtsoftplus（GGUF gate ID `4`）、把选中的专家权重归一化并放大 1.5 倍。较旧的 GGUF 可能没有这些设置。加载器拒绝冲突的值、目标模型范围之外的目标层或掩码 ID、以及重叠的张量数据。

### 代价如何

UD-IQ1_M 包上实测，400 W + 180 W、RAM 121 GiB、`--pool-workers 8`：

- 草稿器每阶段 32 个专家占主卡 2.41 GiB，全部 128 个占 7.47 GiB（后者使每层 28 至 29 个专家留在文件里）。一块用 1.4 ms。`Q6_K`-head 的包上，草稿器在 head 卡上就地复用主模型约 197 MiB 的 `q6k_vhead` 代理（额外显存 0）；`split` 模式下放在非 head 卡且那张卡专家全驻并有富余时，它在专家层级附着后打包自己的约 197 MiB 代理副本（空间紧张的卡上 0 字节、0 个被挤掉的槽）。
- 贪心、800 token、冷启动，tok/s（每窗口 token 数）：

| | 代码 | 对话 | 散文 |
|---|---|---|---|
| 普通 | 62.2 | 64.7 | 65.2 |
| `--spec 3`、32 专家 | 82.6 (2.64) | 78.1 (2.26) | 69.6 (1.96) |
| `--spec 3`、全部 128 | 56.4 (2.69) | | 51.8 (1.89) |

- 长对话（12.5 万至 14.1 万 token，思考与工具，temperature 1，首轮之后的轮次）：普通 62.15 tok/s，`--spec 3` 32 专家 63.15。
- **在哪里划算：** 代码与结构化输出。temperature 1 的长散文上基本打平。

## 并行槽

槽经共享批量驱动共享一条解码流（[批量执行](../architecture/batching.md)），与所有模型一样：一轮把忙碌槽的窗口作为一个每槽 8 行、至多 64 的批量运行（启动时按 `--max-running` 定尺寸），每槽窗口至多 8。注意力的投影（窗口 latent、query 路径、分组输出）对每一行只跑一次，每槽的环、压缩器、索引器与稀疏注意力在其自己的对话上；批量的被路由专家只查一次，每个不同的专家对路由到它的行只算一次。有损路由参数对批量行的作用与对单独窗口相同。每个槽像单流一样做草稿，用其对话的草稿器窗口行；一个校准的窗口成本模型（`measured_rounds` + `routed_experts`）按每个草稿行的接受概率对轮次实测成本定价，把低价值草稿剪到每槽一行，同时把高置信草稿保留在一个不拆分的批量窗口里。各槽共享一个草稿器。

默认一次一个请求，除非 `--max-running N` 要求至多 64 槽，单卡双卡同理。空闲槽零成本：其环、压缩器状态、logits 与草稿器行是卡上 KV 池的一块区域，随其第一个位置映射；其压缩缓存随对话增长来自同一个池；专家层级按一条完整上下文的对话定尺寸，与单槽时相同。一个槽的提示词读取按规范网格的 4,096-token 分块进行，其间穿插其他槽的窗口（[连续批处理](../architecture/continuous.md#ram-中的专家)）。专家在 RAM 时，批量的行会触及与单槽窗口不同的专家，故一个请求的 token 单独与批量不相同。

## 有损参数

默认关闭。`--route-prior` 与 `--route-tail-skip` 改变输出，且各在一条启动警告中点名。它们在每个 MoE 模型上的作用：[质量](../precision/quality.md#有损路由标志)；在此处的代价与收益：[精度](../precision/deepseek41.md#有损路由标志)。没有它们时输出仍取决于哪些专家常驻，故不同的 RAM 层级尺寸可能改变文本（[精度](../precision/deepseek41.md#专家与放置)）。

## 限制

- **双卡空闲休眠**（peer 模式）只在 GPU 状态连同 8 GiB 富余放进空闲 RAM 时发生。121 GiB RAM 的机器上，两卡持有 38 GiB GPU 状态对 21 GiB 空闲，故模型保持清醒。单卡 1.9 s 入睡。
- **未实测：** 磁盘层级的恢复漂移，以及更大机器上的第二卡休眠。