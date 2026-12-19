# GPU

> 译自 [docs/configuration/gpus.md](../../docs/configuration/gpus.md)｜基线 commit `6e8f36f`（2026-12-19 随上游 main 重译）｜2026-12-12 译｜[索引与约定](../INDEX.md)

三个设置决定一次运行如何使用它的卡。引擎从不替你选模式或切割点：`gpu-mode` 做决定，`gpu-share` 定比例；模型跑不了的模式、或放不下任何东西的卡，会在加载前连同原因一起被拒绝。

它们在服务器（模型条目里的 `"gpu"`、`"gpu-mode"` 与 `"gpu-share"`，或 `--gpu`、`--gpu-mode`、`--gpu-share`）、`basalt` 本身与 `basalt-bench` 中含义相同。服务器还支持 `gpu-mode pool`。

| 设置 | 取值 | 默认 |
| --- | --- | --- |
| `gpu` | 一个编号（`0`）、一个列表（`0,1`、`1,0,2`）或 `all` | 仅 GPU 0；启动时一次警告点名其他可见的卡（仅当 `gpu` 未设置时） |
| `gpu-mode` | `peer`、`split`、`pool`（服务器）；`tensor` 可解析但所有模型都拒绝 | 无；`gpu` 指名两块及以上的卡时必需，一块时报错 |
| `gpu-share` | 每卡一个正数，按 `gpu` 的顺序（`3,1`） | 按模式（[份额](#份额)）；一块卡时报错 |

- 卡的编号与 `nvidia-smi` 一致。列表中的第一块是主卡；`all` 是按序的全部可见卡，故 GPU 0 即主卡。设置了 `CUDA_VISIBLE_DEVICES` 时，编号在其列表内计数。
- 主卡必须是 Blackwell（sm_120）。靠后的卡也必须是 sm_120，例外是 `-DPEER_ADA=ON` 构建中 sm_89（Ada）的副卡、或 `-DPEER_AMPERE=ON` 构建中 sm_86（Ampere）的副卡（[较老的副卡](#较老的副卡)）。
- 编号超出可见卡、或同一块卡列了两次，会以错误停止启动。
- **闲置的卡：** `gpu` 未设置且可见多于两块卡时，每个模型在启动时警告一次（`GPU 1 (RTX 5060 Ti) unused; to use more cards set gpu (0,1 or all) and gpu-mode`），CLI、服务器与 bench 都会。这是警告不是错误。指名了卡（`gpu 0`）就是一种选择，什么都不打印。
- **被拒绝的值：** `gpu: auto`、带 `gpu` 列表却不带 `gpu-mode`、以及按卡的调优参数都是错误，消息中会给出合法形式（[升级](../../docs/changelog/0.5.7.md#upgrading)）。

```
gpus: peer; RTX 5090 (nvidia-smi 0) main, share 0.80; RTX 5060 Ti (nvidia-smi 1) peer, share 0.20 (bandwidth)
```

启动在加载前打印这一行，加载后打印每卡的分额。直接引擎的 `--gpu-plan` 检查模型的模式、以单个 JSON 对象打印该选择与份额，然后退出。`basalt serve` 子命令启动 Python 服务器。

### 放得下什么：计划的内存节

`--gpu-plan` 还会对选定的卡预演启动的内存：它在每张卡上开一个上下文以读取其空闲内存，读取包的头部、元数据与小节（`dense.index`、`experts.layout`、tokenizer），并按启动使用的同样尺寸摆放启动会放到那里的东西。不读任何权重，所以计划对只含这些范围的包也能工作。传入你启动时会用的 flag（`--max-context`、`--kv`、`--gpu`、`--gpu-mode`、`--ple-io`、`--vram-reserve-mib`、`--expert-cache`）；计划为它们作答，并为每个 `--kv` 值给出能启动的最大上下文、以及完整上下文占用时把全部路由专家留在卡上的最大上下文。

要为动态图像读取器做计划，加上裸引擎开关 `--vision`。服务器启动器把它拼作 `--vision dynamic`。

```
basalt --model pack.basalt --serve --kv int8 --max-context 262144 --gpu 1 --gpu-plan
```

16 GB 卡上该回答的内存节，保留其五个 `largest_context` 条目中的两个（全程字节）：

```json
"memory": {
  "kv": "int8", "context": 262144, "verdict": "ram", "why": "",
  "experts": {"total": 10240, "bytes": 18119557120},
  "cards": [{
    "device": 0, "visible": 1, "role": "main", "free": 16516710400, "total": 16660430848,
    "reserve": 570425344, "weights": 2732589056,
    "kv": {"bytes": 123153408, "per_token": 12100, "full": 3245534208},
    "workspace": 235979936, "runtime": 494385984, "vision": 0,
    "experts": {"count": 6984, "full": 5219, "bytes": 12359780352, "share": 0.682},
    "used": 15945888736
  }],
  "host": {"experts": 5021, "expert_bytes": 18119557120, "ple_mode": "direct", "ple": 0,
           "pinned": 1264386048, "total": 19383943168, "available": 122246189056},
  "largest_context": {"fp16": {"starts": 537600, "fits": 0}, "int8": {"starts": 977920, "fits": 0}}
}
```

| 字段 | 含义 |
| --- | --- |
| `kv`、`context` | 计划的 `--kv` 值与上下文：flag 的，或模型的默认值。 |
| `verdict` | `fits`：它能启动、全部路由专家在卡上，且完整上下文占用时它们仍留在卡上。列在 `host` 下的量（含 RAM 中的 n-gram 表）仍可能占用 RAM。`ram`：它能启动，路由专家在 RAM（启动时，或上下文的 KV 让出它们的空间后）。`no`：启动拒绝。 |
| `why` | 对 `no`，用启动自己的话说明缺什么。 |
| `experts` | 模型的路由专家及其字节数（稠密模型为 0）。 |
| `cards[]` | 按启动顺序的每张卡：`device`（启动的 CUDA 编号，0 为主卡）、`visible`（其在计划 `cards` 列表中的位置）、`role`（`main`；持有旁边专家的卡为 `peer`；运行后续层的卡为 `split`）。 |
| `free`、`total` | 启动前读到的卡的内存；`free` 含 `reclaimed`。 |
| `reclaimed` | `--plan-reclaim-mib` 在驱动报告的数字之上计为该卡空闲的量（未使用时为 0）。 |
| `reserve` | 启动在其上保持空闲的量：显存预留，以及 KV 池在其旁留出的备用。 |
| `weights` | 稠密权重与启动制作的副本：int8 与 FP8 形式、头部、草稿器、解码窗口的副本。 |
| `kv.bytes`、`kv.per_token`、`kv.full` | 启动兜底的 KV 与循环状态、再多一个位置增加的量、以及整个上下文的量。KV 池启动时什么都不兜、随对话增长；弹性 KV 兜其首批单元，其余取自专家缓存的最后槽位。给出 `--kv-pool full` 或 token 计数（并配 `--max-running` 槽）时，启动先持有下限，`kv.bytes` 即每张卡上的那个下限，按启动的摆放方式摆放：`full` 是每个槽都放整个上下文（`kv.full` 为单个槽），计数是若干个整个上下文的对话、其余合为一个。专家、verdict 与 `largest_context` 在其后计数；卡放不下的下限使 verdict 为 `no`，并附启动自己的拒绝与放得下的 token 计数。 |
| `workspace` | 缓存旁持有的提示词与解码窗口缓冲。 |
| `runtime` | 启动为专家缓存定尺寸之后分配的量：图、CUDA 运行时自身的内存、页锁定 RAM 的映射、最初请求增加的量。 |
| `vision` | 卡上的图像编码器。 |
| `experts.count`、`experts.full`、`experts.share` | 启动时在卡上的路由专家、完整上下文占用时的数量、以及占全部的份额。 |
| `used` | 启动占用的卡上内存：`weights`、`kv.bytes`、`workspace`、`runtime`、`vision` 与专家。 |
| `host.experts` | 完整上下文占用时没有卡持有的路由专家：CPU 从 RAM 读取它们。 |
| `host.expert_bytes` | 持有专家的 RAM。`qwen4exp` 的页锁定副本按整个专家集定尺寸，RAM 放不下的机器被启动拒绝。 |
| `host.ple_mode`、`host.ple` | 对带 n-gram 表的模型：`--ple-io`（`direct` 从盘读行，`ram` 把表持有在 RAM）与其占用的 RAM。 |
| `host.pinned`、`host.total`、`host.available` | 其他页锁定缓冲（token 嵌入、码本、检查点池）、其总和，以及启动前可用的 RAM。 |
| `largest_context` | 对模型接受的每个 `--kv` 值：能启动的最大上下文（以 1024 为步长），与达到 `fits` 的最大上下文。0：没有。 |

边分配边定尺寸、不做预演的模型回答 `"memory": null` 并在旁边给出 `"memory_reason"`。预演覆盖：

- Qwen4 与 Flash-Next（`qwen4exp`）：单卡；peer 带任意数量的 peer，主卡的缓存放不下的专家、以及按各 peer 空闲内存发下去的其最冷专家副本，如同启动分发它们那样；split 分到任意数量的卡，在启动选定的切割点，每卡持有其层、权重、KV 与自身层的专家缓存。
- Qwen3.5/3.6/3.8（`qwen35`、`qwen35moe`）：单卡，以及 split 分到任意数量的卡、在启动的切割点，每卡持有其层、权重与单元。
- Gemma 4：单卡。
- Mistral 5 Nano：单卡，以及 peer 带至多五块卡（专家、每卡一段层）；split 被拒绝。当每块副卡都能双向到达主卡时，解码或批量窗口给副卡的卡对从卡到卡直连、不经主机；否则经主机。提示词分块与起草器始终用主机。
- Inkling 2：单卡（去 RAM 的专家按启动挑选的那些）；peer，那些专家发给第二卡；split 在启动的切割点，每卡持有其层的每个专家。
- DeepSeek V4.1 Flash、Hy4-flash 与 ERNIE 5.5 Flash：单卡，以及 peer 带任意数量的 peer。专家层级的放置按启动定尺寸它的方式：每张卡经由完整上下文的一个提示词持有的家、启动时在短提示词旁的副本、第二卡的层块，以及 RAM 层级与文件持有的量。

其他模式与模型回答 `null` 并附原因，Qwen3.8-27B 的 peer 模式（提示词层在第二卡）也在其中。
split 的计划即启动的切割：一张卡的 `kv` 是切割点让出空间的那些单元，启动随对话对它们的使用兜底。

#### 替换正在运行的服务器的启动

已在卡上运行的服务器占着内存，它自己的重启会释放这些内存。要为替换它的启动做计划，用 `--plan-reclaim-mib` 按卡传入那份内存，以 MiB 计、按 `--gpu` 编号；计划在每处读取卡的空闲内存时都把它算作空闲（卡的数字、verdict、`largest_context`、split 的切割点），直至卡的总量，并按卡报告为 `reclaimed`。服务器进程占用的内存可从 `nvidia-smi --query-compute-apps=pid,gpu_uuid,used_memory` 查到。

```
basalt --model pack.basalt --serve --kv int8 --gpu 0,1 --gpu-mode peer --plan-reclaim-mib 0:21504,1:3100 --gpu-plan
```

计划不用的卡被略去；没有 `--gpu-plan` 时该参数被拒绝。

## 模式

- **peer：** 主卡运行每一层并解码；其他卡帮忙。帮什么取决于模型：持有并计算混合专家（MoE）的专家、读长提示词的最后几层，或两者都做。
- **split：** 层按序分配到各卡；每卡持有其层的权重及其 KV 缓存与循环状态，窗口或提示词分块从一张卡跨到下一张。切割点跟随份额。
- **tensor：** 每一层切分到所有卡。名字保留；没有模型运行它。

| 模型 | peer | split | tensor |
| --- | --- | --- | --- |
| [Qwen3.8-Flash-Next](../models/qwen38-flash-next.md#内存) | 至多 4 卡：专家与提示词层 | 至多 8 卡 | 拒绝 |
| [DeepSeek-V4.1-Flash](../models/deepseek41.md#卡) | 至多 5 卡：专家、每卡一段层 | 2 卡 | 拒绝 |
| [Hy4-flash](../models/hy4-flash.md#卡) | 至多 4 卡：专家、每卡一段层 | 2 卡：切割点以上的层，其余连 head | 拒绝 |
| [Qwen3.8-27B](../models/qwen38-27b.md#卡) | 2 卡：长提示词的最后几层 | 至多 8 卡 | 拒绝 |
| [Inkling 2 Mini](../models/inkling2.md#两块卡) | 2 卡：溢出主卡的专家 | 2 卡 | 拒绝 |
| [ERNIE-5.5-Flash](../models/ernie55.md#卡) | 至多 6 卡：专家、每卡一段层 | 2 卡 | 拒绝 |
| [Mistral 5 Nano](../models/mistral5.md#两块卡) | 至多 6 卡：专家、每卡一段层；配 `-DPEER_AMPERE=ON` 的 sm_86 副卡 | 拒绝 | 拒绝 |
| [GLM-5.3-Flash](../models/glm-5-3-flash.md#两块卡) | 2 卡：专家、按副卡空间定尺寸的一段层；配 `-DPEER_ADA=ON` 的 sm_89 副卡 | 拒绝 | 拒绝 |

模型拒绝的模式会报错并点名它支持的模式，例如 `gpu-mode split: DeepSeek-V4.1-Flash does not run it; it runs peer`。卡多于模式所需时以该模式的最大卡数拒绝。一次运行一种模式。

## 请求池化

`basalt serve --gpu 0,1 --gpu-mode pool` 时，服务器为每块选中的卡跑一个单 GPU 引擎。配置文件中在模型条目里设 `"gpu": "0,1", "gpu-mode": "pool"`。`gpu: all` 使用全部可见卡。每卡需要放得下自己的模型与 KV 缓存的空间。槽上限 `max-running` 按副本各自适用；一个列表给每卡各自的值，按 `gpu` 的顺序（`"max-running": "16,8"` 在第一块卡跑 16 槽、第二块卡跑 8 槽），用于大小不同的卡。pool 模式没有 `gpu-share` 设置。

客户端对所有请求用同一个模型别名。无亲和时，服务器把每个请求发给最空的副本（在途请求数除以槽数；槽数相同时取最少的）。会话 ID 让对话留在上次服务它的副本上。没有会话 ID 时，默认优先选最近看到的提示词前缀最长的副本。偏好的副本满了而另一个有空位时，两种偏好都用更闲的副本。负载与槽数都打平的副本轮流接收新的会话 ID。

带 `--pool-spread`（`server` 中配置 `"pool-spread": true`）时，没有会话 ID 的请求去在途请求最少的副本。负载相同时，最长的共享前缀仍然获胜。会话路由在这个选项有无下都用同一策略。铺开可能要求在更冷的副本上重读提示词。

每个响应在一块 GPU 上生成。`/metrics` 报告总生成速率及各副本的 GPU 与状态。路由切换到另一个已配置模型时，它会等每个副本上的请求结束。

## 份额

份额归一化为和为 1，并在运行期间固定。份额划分什么取决于模式：

| 模式、部分 | 份额划分的东西 | 无 `gpu-share` 时的默认 |
| --- | --- | --- |
| split | 每卡的字节：其层的权重，加该上下文与槽数下它们的 KV 与状态，再加无论其层是什么该卡都要持有的部分；切割点是按份额最接近的层。无 `gpu-share` 时，放不下的部分把层移到有空间的卡上。有 `gpu-share` 时，放不下的部分被拒绝 | 启动时的空闲显存 |
| peer、专家 | 主卡不持有的专家，按最热优先分给副卡；主卡先装满。Flash-Next 与 Qwen4-35B-A3B 随后把主卡最冷专家的副本发下去，直到副卡空间用尽 | 模型为每块副卡都测得主机链路时为副卡测得的主机链路，否则为其空闲显存 |
| peer、提示词层 | 长提示词分块的各层：主卡读第一段，每卡按份额读下一段 | 内存带宽 |
| peer、主卡的热份额 | 仅在有 `gpu-share` 时：Flash-Next 按份额把最热的专家在主卡与副卡之间交错 | 关：主卡留最热的 |

仍然放不下其卡的部分会被拒绝并给出数字（需要多少、空闲多少）；调低该卡的 `gpu-share`、`max-context` 或 `max-running`。已经放得下的 split 切割点保持为每字节份额。无 `gpu-share` 时，放不下的会先把层移到有空间的卡再拒绝。什么都放不下的副卡（主卡持有全部专家，或其空间已用尽）同样被拒绝，附 `use gpu 0`。Flash-Next 与 Qwen4-35B-A3B 只在副卡空间用尽时才拒绝副卡：在持有全部专家的主卡旁边，副卡只放副本。

## peer 模式

- **专家（Flash-Next、DeepSeek、Hy4-flash、Inkling、ERNIE-5.5、GLM-5.3-Flash）。** 每块副卡持有主卡不持有的专家，并在每个解码窗口计算它们的行，像主卡的缓存一样跟随对话。这些行就是主卡内核的行，因此专家坐在哪里不改变它们。Flash-Next 与 Inkling 逐个分发专家、最热优先；DeepSeek、Hy4-flash、ERNIE-5.5 与 GLM-5.3-Flash 给每块副卡一段连续的层，尺寸按其空间定——GLM 单副卡时那是整个模型，按其显存付得起的数量持有每层的专家（`expert homes of 288 per layer: main card 0, second card 49, RAM 239`）。
- **提示词行。** 副卡还计算每个提示词分块中它的专家份额：任何分块在副卡上与在主卡上一样快，较慢的卡上至多 2,559 行的分块（较慢的卡给长分块带来的损失超过它替主卡链路省下的专家）。会话不读提示词阶段的模型没有份额可取，其副卡只计算专家行——GLM-5.3-Flash 就是这种模型，它完全不要提示词暂存缓冲。Inkling 用共享的 `peer_take` 价格给每层的取用定价。加载时，由估算的行分布决定副卡的 prefill arena 持有层的哪些主机副本（加载时填充）；提示词时，分块的取用按该分块真实的路由行计算，第二卡计算该层行的这一份额；主卡运行其余部分（层持在溢出 arena 时从那里取，否则从其自身副本取）。只有当第二卡的主机链路是两者中较慢的、且 arena 的未来明显更快时，才为某层占用 arena；拒绝的层照旧跨到第二卡。第二卡的提示词通道与其页锁定行缓冲只打开一次——在第一次需要非零份额的读取的第一层上——并对其后的每次读取保持打开，直到提示词路径被拆除；份额全为零的读取从不打开它们。若 arena 未覆盖的层打不开通道，整个提示词读取失败（带原因的 `basalt::log::warn` 行是给运维的线索）——大提示词可能在空间不足的卡上直接失败，而不是变慢。
- **提示词层（Flash-Next、Qwen3.8-27B）。** 提示词中长的全新部分在其他对话不解码时，作为跨卡的流水线读取：主卡读一个分块的前几层并交下去，副卡在前面卡读下一分块时读接下来的层，主卡完整读最后一个分块。解码从不用该阶段。
  - Flash-Next 的切割点来自第 2 层到最后一层的份额。两块卡且无 `gpu-share` 时，份额的切割点是该阶段读的最多层数：每次长读取后，若该阶段是流水线的长杆，切割点向主卡移动（`prompt split:` 行会说明），因此比其内存带宽所暗示更慢的卡不会拖住读取。给定的 `gpu-share` 被精确保持。短于一个分块的部分、不足 4,096 token 的分块、短到可在较慢副卡上仅按路由读取的分块，以及其他槽解码期间到达的提示词，都留在主卡。
  - 副卡的权重、提示词状态与缓冲在读取期间进入其层级的末尾槽，因此提示词之外解码不变。
  - 已加载的控制向量被拷贝到每个阶段卡。
- **按运算的拆分（Flash-Next）。** 内存比主卡快的副卡分走每个 GDN 混合器与 head 的一份（[GDN 拆分](../precision/qwen38-flash-next.md#跨两块卡的-gdn-拆分)）。head 份额按其两次跨卡传输、以副卡实测的主机链路速率与单个请求窗口宽度计价，因此链路窄的副卡分不到 head 份额。
- **主卡专家的副本（Flash-Next、Qwen4-35B-A3B）。** 副卡在装下主卡不持有的专家之后剩余的空间里（主卡持有全部专家时是全部空间），放主卡专家的副本，最冷优先。上下文增长时弹性 KV 按任意大小步进拿走主卡最冷的槽；有副本的专家留在 GPU 上——没有副本它就得从 RAM 读——其行在下一窗口由副卡计算。主卡持有其专家期间副本不服务任何路由，因此空闲副卡对一个窗口毫无成本，且它最先交出自己的槽给自适应轮次或 KV 移到副卡的专家。KV 交还其单元时，主卡又把副卡持有的专家收进自己的槽，权重低于无人持有的。启动行说明有多少（`peer GPU 1: N experts, ... M of them copies`）。副本来自 RAM 副本，因此 `peer-exclusive` 下没有副本。与别的共享服务共用的副卡需要更大的 `peer-reserve-mib`，因为启动会把它填到该值。
- **调优：** `peer-reserve-mib`（默认 600）是每个副卡在其专家与提示词缓冲之外保持空闲的显存：所有副卡一个值，或逗号分隔的列表（配置文件里是 JSON 数组）按 `gpu` 顺序每副卡一个值；`peer-exclusive` 在 RAM 紧张时让副卡的专家不进 RAM。对 Qwen4-35B-A3B，`no-prompt-split` 让长提示词完全在主卡上读、副卡仍计算它的专家行。当副卡读它那份层更慢时这有帮助。`gpu 0` 让一切留在主卡。

副卡改变与不改变什么：

- **Qwen3.8-27B：** 长 prefill 比单卡读得快；解码留在主卡。
- **Inkling 2 Mini：** 只有专家溢出超出主卡弹性副本覆盖范围时副卡才帮忙。默认设置下一块卡最快，主卡持有全部专家时副卡被拒绝（[Inkling](../models/inkling2.md#两块卡)）。
- **GLM-5.3-Flash：** 在困惑度门的真实文本上，一块 GeForce RTX 4070 Ti SUPER 副卡承担了主层级 51.6% 的专家查找，把门跑快 28%（422.4 对 586.5 秒），困惑度落在该层级自身运行波动带内——5.5328 对 5.5217，而同样两行的两次单卡运行在 92.55% 的选择上一致。没有任何钉住（这正是用户运行的样子）；`basalt-bench` 在两个 1,200-token 夹具上交替两臂，`conv` 上读 15.2 对 **20.1** tok/s、`prose` 上 16.8 对 **23.2**（+32% 与 +38%），副卡把 48% 的查找从主机路径上接走。层级冻结、副卡只计算其持有的专家时，解码运行快 12.5%——冻结臂把副卡低估了 3 倍（[GLM-5.3-Flash](../models/glm-5-3-flash.md#两块卡)）。
- **舍入：** 副卡的提示词读取与单卡的在求和顺序舍入上有差异，与对专家求和的任何重排相同。`--diag-main-card-bits` 让 Flash-Next 的其他卡计算主卡的比特，此时提示词阶段逐位一致（[诊断](diagnostics.md)）。

## split 模式

每卡运行一段层，依次接力，窗口交出一次给下一卡。切割点在任何权重放置之前于启动时按份额确定；每卡只持有自己层的稠密权重，其余显存归该模型的专家或缓存。

- **Flash-Next：** 任何卡都不持有的专家从一份所有阶段共享的钉住 RAM 副本读取，每卡的自适应交换留在其自己的层内。
- **Flash-Next 与 Qwen4-35B-A3B：** 两块卡的层拆分且两条及以上聊天在解码时，引擎跑两条窗口链。一条聊天的窗口可以在另一条链的窗口旁边运行。单条聊天照旧运行。流水线按规则开启，无参数。只有当两块卡的全部专家连同其预留都放进显存时才启动。放不下时，启动日志给出 `pipe batch: off: experts would leave VRAM`，拆分照旧运行。新聊天的提示词读取先排空流水线。可复现模式下不建第二条链，流水线关闭。批量行会报告：`pipelined N (chain A a, chain B b)` 计数经流水线运行的窗口，`drains D (K for upkeep)` 计数排空，其中 K 次来自保养，保养每 256 个任务运行一次。仅在 Qwen4-35B-A3B 上、两块 16 GB 卡上实测：批量一致性检查在 2 与 4 槽时给出相同的 token。KV 为某个专家槽需要空间时，第二条链交还其显存，流水线保持关闭直到重启（日志行 `pipe batch: off: chain B gave its VRAM to the KV` 报告此事）。
- **Hy4-flash：** 两块卡在一个共享 CPU 专家池上分割层（稠密权重、KV 缓存、每卡一个专家层级），多槽亦如此。在两块等容量等速度的较小卡上（如两块 16 GB Blackwell），拆分提高每层专家的显存驻留率，解码上可能胜 `peer`；在强不对称的组合上（如 32 GB 主卡加 16 GB 副卡），或一块卡已持有大多数专家时，`peer`（或单卡）更快，因为较慢的卡给拆分定节奏（[Hy4-flash](../models/hy4-flash.md#卡)）。
- **Qwen3.8-27B：** 输出逐位上只属于主卡（[27B](../models/qwen38-27b.md#卡)）。
- **Inkling 2 Mini：** 拆分把其层的每个专家持在其卡上；在单卡能持有或弹回其专家的上下文下它比单卡慢（[Inkling](../models/inkling2.md#两块卡)）。
- 拆分每次跨卡花掉窗口中固定的一份：用于一块卡放不下的模型或上下文（或两块对称 16 GB 卡上的 Hy4-flash）；一块卡大得多或快得多时用 peer。

## 两块 16 GB 卡

两块 16 GB 卡（比如两块 RTX 5080）上 `gpu "0,1"` 配 `gpu-mode "peer"`：每卡在其余显存里持有专家。引擎给第二卡定尺寸时留出其提示词缓冲的空间（约 200 MiB，计算所得）再加 `peer-reserve-mib`（默认 600 MiB，至少 128）。若启动打印 `prefill peer: the peer's buffers do not fit`，调高 `peer-reserve-mib`（可能有显示或其他程序在用该卡），其专家相应缩小。`peer GPU 1: N experts` 说明它持有多少，Flash-Next 与 Qwen4-35B-A3B 上还有多少是主卡专家的副本。两块等容量 16 GB Blackwell 卡上的 Hy4-flash，`gpu-mode "split"` 是另一种选择，把层的稠密/KV 占用与专家层级都分到两卡。

## 较老的副卡

可以用构建参数为副卡内核构建两种较老的架构、每种都在主卡 sm_120 旁边：sm_89（Ada）用 `-DPEER_ADA=ON` 构建参数、sm_86 或 sm_80（Ampere）用 `-DPEER_AMPERE=ON`（两者默认关，以压低构建时间）。没有它们，或任何 Blackwell 之前的卡，都会在启动时被拒绝。这种副卡做什么：

- 它持有专家并用标准 CUDA 内核（Q8_1/Q2_0、NVFP4 与 GGUF i-quant 行、dp4a 算术）计算其行，解码窗口与提示词的专家块都一样。其行经主机到达主卡：消费级卡不能读另一块卡的内存，层级把它们散布进主卡已在读的钉住块。暂存提示词的模型也允许副卡读其专家在提示词分块中的份额，按较慢卡规则（至多 2,559 行的分块）；不声明提示词分块的模型不给其副卡暂存缓冲。
- 它不运行主卡的工作：稠密权重、KV 缓存、草稿器、TMA 与 FP4 张量核专家内核留在 Blackwell 卡上。Flash-Next 与 Hy4-flash 的 NVFP4 专家经整数 NVFP4 行（`mmq_nvfp4` 的每 16 规模点积）在副卡上运行；其他模型的 NVFP4 专家只在主卡。1,024 行起 Flash-Next 主卡在 FP4 张量核上读其 NVFP4 专家，因此它旁边副卡的份额更早束缚分块：Flash-Next 的副卡接 NVFP4 分块至多 767 行（RTX 5090 配 RTX 4080 副卡：512 行时 x1.36；2,559 行时份额在 1,000 行为 x0.85、2,048 行 x0.69）。
- Flash-Next 的两阶段验证 head 给副卡其词表份额（`q80p_vhead`），与 sm_120 副卡一样。
- Flash-Next、GLM-5.3-Flash、DeepSeek 与 Hy4-flash 接受 sm_89 或 sm_86 副卡（DeepSeek 与 Hy4-flash 也把其提示词份额的激活暂存在那里）；27B 与 Inkling 拒绝该卡（`gpu-mode peer: GPU 1 (RTX 4060 Ti) is sm_89; Qwen3.8-27B runs peer on sm_120 cards`）。split 与 tensor 需要 sm_120 卡（`gpu-mode split: GPU 1 (RTX 4060 Ti) is sm_89; split and tensor run on sm_120 cards`）。

三块及以上的卡属社区测试范围：该路径只在两块卡上检查过。欢迎三块到六块卡机器的报告（[社区](../community.md)）。