# 诊断与测量参数

> 译自 [docs/configuration/diagnostics.md](../../docs/configuration/diagnostics.md)｜基线 commit `cf67a365`（2027-01-02 随上游 main 重译）｜2026-12-12 译｜[索引与约定](../INDEX.md)

用于测量、调试与测试引擎的参数。全部默认关闭，且不是配置项。
二进制：**CLI** = `bin/basalt` 单次运行（`--tokens IDS`）、**serve** = `--serve` 引擎、**bench** = `basalt-bench`。

## Python 服务器里的原生崩溃

检查是哪个进程退出了。如果 stderr 显示 `Fatal Python error` 且带 `serve.server` 的帧，把服务器的 traceback 保存下来。服务器在导入时启用了 Python 的 `faulthandler`。分词器里一次失败的分配，可能正是分配器检测到更早一次写破坏的地方。带插装的引擎二进制检查不了另一个 Python 进程的堆。

要从 Linux 检出做简短复现，用与失败运行相同的 Python 环境、引擎与配置。以启用 CPython 调试分配器与分配跟踪的方式启动服务器。

```sh
PYTHONMALLOC=debug PYTHONTRACEMALLOC=5 python -m serve.server --engine-bin bin/basalt --config basalt_config.json
```

用相同的图像数、大致 token 数与并发回放一个合成请求。与纯文本请求和单客户端比较。保存第一条分配器诊断、Python 版本、包版本与服务器修订。跟踪会增加内存与 CPU 开销。这些检查只覆盖 Python 管理的分配，排除不了原生库里的错误。core dump 可能含凭据与提示词数据，保持私密。分享任何 backtrace 前先检查其中的敏感值。

## 一次性生成

<!-- flag rows: engine -->
| 参数 | 二进制 | 默认 | 作用 |
|---|---|---|---|
| `--tokens`、`--tokens-file` | CLI | 必需 | 以 token id 给出提示词。 |
| `--max-new` | CLI | 16 | 生成的 token 数。 |
| `--greedy` | CLI | 开 | argmax 解码。 |
| `--seed` | CLI | | 在 `--top-k` 20、`--top-p` 0.95、`--temperature` 1.0 下以此种子采样；同一种子在每个模型上给出相同文本，`--temperature 0` 仍为贪心。 |
| `--stop-eos` | CLI | 关 | 遇回合结束 token 即停。 |
| `--eos-ids` | engine | 包自带的 | 回合结束 token。 |
| `--image FILE`、`--image-at N`、`--image-pad-id ID` | CLI、serve | | 给一次性提示词配图：其嵌入块放在索引 N 的提示词 token 之前（每个 `--image` 都要配一个 `--image-at`；索引递增且保持在提示词内）。`--image-pad-id` 是代表图像行的提示词 token（`--serve`；默认为包自带的）。 |
| `--vision-external` | serve | 关 | 服务器接受嵌入来自 `basalt-vision --model FILE` 的图像（服务器的 `vision` 配 GPU 编号时会启动它）。 |
| `--list-flags` | engine | | 打印本构建接受的参数并退出，不碰 GPU；服务器为检查配置而询问它们。 |
| `--gpu-plan` | engine | | 以 JSON 打印 `--gpu`、`--gpu-mode` 与 `--gpu-share` 的选择，连同启动会放到每张卡与 RAM 上的东西（[内存节](gpus.md#放得下什么计划的内存节)），并退出。 |
| `--plan-reclaim-mib CARD:MIB,..` | engine | 无 | 配合 `--gpu-plan`：每张卡（按 `--gpu` 编号）或主机 RAM（`host:MIB`）以 MiB 计、应在操作系统与驱动报告的数字之上额外算作空闲的内存，用于替换当前正在运行的进程（它要重启的服务器）的启动。[GPUs](gpus.md#替换正在运行的服务器的启动) |

## 计时与剖析

<!-- flag rows: engine -->
| 参数 | 二进制 | 作用 |
|---|---|---|
| `--stats` | CLI | 每 token 墙钟时间、主机阶段与池的明细。 |
| `--no-pool` | CLI | 跳过 CPU 专家池：仅 GPU 的下限。 |
| `--no-capture` | CLI | 直接运行各层，不用图。需要 `--no-pool`。 |
| `--stage-timing` | CLI | 按内核计数的各阶段占比。需要 `--no-capture`。 |
| `--graph-only` | CLI | 只对每层的 `pre` 图计时。 |
| `--gpu-only-full` | CLI | 重放每张图与 head，不用池：每 token 的 GPU 下限。不与 `gpu-mode split` 同用。 |
| `--gpu-stages` | CLI | 对每层的三张图计时、打印、退出。不与 `gpu-mode split` 同用。 |
| `--profile` | serve | 每请求的 GPU 阶段时间。不用于 A/B 计时。 |
| `--wait-stats` | serve | 解码循环中的主机等待时间。 |
| `--gap-warnings [N\|all]`（或 `=N\|all`） | serve | 每个超过 N 毫秒（默认 50）的解码间隙打一行警告并点名原因；`all` 去掉每槽限制；每小时至多 1000 行，之后为一条封顶行。`basalt serve --debug` 会打开它。 |
| `--trace-ring[=S]` | serve | 飞行记录器：在 RAM 中保留最近 S 秒的跟踪事件（默认 10，至多 60），由 `POST /v1/trace` 转储为 JSON 文件；转储在 [ui.perfetto.dev](https://ui.perfetto.dev) 打开。`basalt serve --debug` 会打开它。 |
| `--trace-dir DIR` | serve | 跟踪转储的去向（默认 `basalt-traces`）。 |
| `--trace-gap-ms MS` | serve | 不小于 MS 毫秒的解码间隙也会自行转储飞行记录器，每分钟至多一次。 |
| `--decode-timing` | serve | Qwen4：解码窗口、主机阶段、自适应交换字节数与按阶段计的首 token 时间。 |
| `--draft-log FILE` | serve | 每个验证窗口一行（宽度、接受数、时间），另加提示词查找每次跳过起草器启动时的一行 `K`（匹配数、提案数、窗口）。 |
| `--reproducible` | serve | 其余跟随实测时间的决策改用固定成本：草稿策略按尺寸的先验形状给窗口定价，批量轮次走其固定规则，自适应层级每步按固定轮次计（等它的拷贝），提示词拆分保住其第一刀，专家拆分按驱动报告的链路速率（生成代与宽度，不实测）与池的先验成本做规划。随后从同一起点逐个重放的贪心请求会重复其文本与专家放置；并发请求只在同一窗口被准入时才重复。弹性 KV 在启动检查点预留后的空闲显存基础上规划其专家缓存切割（按 32 MiB 取整）。若该查询失败，用实时空间；否则只有比规划低 256 MiB 以上的实时空间才会覆盖它。两种回退都会警告。它改变的是专家由哪条路径计算（GPU 或 CPU），不改变任一侧的算术。`qwen4exp` 包（Flash-Next、Qwen4-MoE）具备以上全部；其他模型具备草稿策略，以及模型实测其批量轮次处（DeepSeek V4.1、Mistral 5）的批量轮次。用于基准测试；与 `--diag-tier-frozen` 相对：[placement](placement.md)。配置：`engine` 下 `"reproducible": true`。 |

在 Qwen4 上，`--profile` 在最后一个活动请求结束时报告 GPU 阶段，更长的运行中每 256 个批量窗口报告一次。在主机规划的窗口上，`waitB` 测量等待 PCIe 规划的时间，`PCIe stage` 测量权重拷贝与指针更新，`PCIe grp` 测量专家计算。在 GPU 上规划的窗口跳过这些阶段。

带部分驻留的[自适应专家层级](adaptive.md)重放 `--reproducible` 时，检查启动日志里的专家缓存槽数。
用 [`--expert-cache auto`](index.md#专家缓存与内存) 时，可用显存可能在两次启动之间改变那个数目。
要做全新启动之间的比较，选一个两次运行都放得下的显式数目、并按同样的顺序逐个重放同样的请求。

会话里稍后重复一个提示词可能给出不同的结果，因为更早的请求可能移动过专家。要在一致性检查中
排除自适应交换，设 `--adapt-swaps 0`、对等层级再加 `--peer-adapt-swaps 0`。

在 Qwen4 请求解码循环上，`--decode-timing` 打印 `basalt decode timing` 与 `basalt decode host`。
前者概括验证、提交/产出与草稿；后者在循环计时标记处拆出主机阶段。没有 `--profile` 时 `profile read` 与 `draft prof read` 标记意义不大。自适应拷贝工作线程的时间与循环重叠。Swap MiB 统计提交到运行层的设备（含从对等卡提升）的专家拷贝数与转回 RAM 的淘汰数，不含对等缓存的补员。批量槽的报告使用共享的验证计时，以及槽活动期间的引擎自适应总量。这些可能包含别的槽的工作，不得跨槽求和。

一个解码中的槽为它的 KV 腾空间而把空闲对话移出显存时，它的计时报告也给出已完成停靠的次数与总墙钟时间。该时间包含任何重叠的工作、并且已经是请求槽的已用解码时间的一部分。提示词准入期间的停靠与被拒绝的移动除外。

每个请求通道还在它的 `prompt` 行之前打印 `basalt serve: to the first token`：从引擎接手请求到它
写下第一个 token 的时间，来自请求自己的循环或它移入的批量槽。各阶段加总即总数：`wait`（上一个请求留下的一次保存）、`match`（前缀匹配）、`ram`（RAM 守护）、`disk`（一个已存储对话的读取）、`park`（为腾空间停放的当前与空闲对话）、`restore`（一个槽的、驻留的或带检查点的对话被挂载）、`kv`（提示词的 KV 空间）、`read`（提示词分块与图片，含在一个分块旁边运行的槽窗口）、`slots`（分块之间的槽窗口）、`windows`（提示词尾部按解码窗口读取，括号里是它们的数量）、`commit`、`checkpoint`、`prompt end`（提示词缓冲被交还）与 `other`；随后是 `decode setup` 与 `first window`。等待空间或让位的请求开启一个新通道；服务器的队列不计入。

带 `--decode-timing` 时，提示词续写检查报告它所检查的候选中最长的 token id 前缀与合格的历史长度。精确匹配使用相同的 id。同字节的匹配可以保留同一段渲染文本的不同 token 切割。没有字节的标记必须按 id 匹配。改变的回复、图像边界或不足的上下文可以排除一次续写。提示词读取行给出实际的复用，它仍可以包含一个更短的共享前缀。该检查只记录计数。

对于没有工具调用的最后一轮，继续发送同样的 `tools` 列表并把 `tool_choice` 设为 `"none"`。Basalt 把工具声明留在提示词里、并在历史末尾加一条简短指令。回复解析器把工具标记当作文本。改为省略列表则可能改变提示词的开头、留下很少可复用的东西。

对 chat completions，把同样的 `messages` 与 `tools` 两次发给 `POST /apply-template`，一次带 `"tool_choice": "auto"`、一次带 `"tool_choice": "none"`。比较返回的 `prompt` 字符串找出第一处差异。引擎的提示词读取行报告它复用了多少 token。

## 转储与投机测试

<!-- flag rows: engine -->
| 参数 | 二进制 | 作用 |
|---|---|---|
| `--dump-residual`、`--dump-mixed`、`--dump-final-r` | CLI | 以 f32 写出残差或 head 输入，供二分定位。 |
| `--dump-routing` | CLI | 每层每位置被路由的专家 id 与权重。 |
| `--spec-oracle FILE` | CLI | 在无草稿器的包上配 `--spec N`：从期望的续写做草稿。验证精确性测试。 |
| `--prefill-until P` | CLI | 前 P 个提示词位置做批量；其余以 teacher-forced 方式运行。 |
| `--spec-corrupt N` | CLI | 每第 N 个草稿换成错误 token，测试拒绝。 |
| `--diag-batch-check` | CLI | 配 N 个会话（2 个及以上：`--max-running N`）与一个提示词：每个会话的窗口从全新起点单独运行，对照从全新起点结伴运行的同样窗口，逐位比较。随后有一遍控制，再跑一遍结伴运行且必须与之相符（[批量解码](../architecture/batching.md)）。Qwen4-35B-A3B 双卡拆分且开流水线时多跑两遍。分阶段运行必须与结伴运行逐位相符。重叠运行必须与各会话窗口单独运行相符（仅在 Qwen4-35B-A3B 上实测）。 |
| `--diag-gpu-check` | CLI | 配 `--tokens-file`、`--max-new N` 与两块及以上的卡：提示词与 N 个贪心步，记录每步的 logits（`--diag-gpu-trace FILE`）或与参考运行比较（`--diag-gpu-ref FILE`，它喂入参考的选择使每步看到相同上下文）：逐位步、贪心一致性、KLD（均值与最差步）、top-1（[多 GPU](../architecture/multi-gpu.md)）。 |
| `--diag-gpu-cut L` | CLI、serve | `gpu-mode split` 时：把第二块卡的第一层挪到主卡，替代份额切分产生的切割点。所有模型通用。 |
| `--diag-gpu-same` | serve | Flash-Next 配 `gpu-mode split` 与 `--diag-gpu-cut L`：拆分的两个阶段都跑在 GPU 0 上，作为拆分的参考。 |
| `--diag-main-card-bits` | CLI、serve | Flash-Next：其他卡的阶段使用主卡的 cuBLAS 算法并按其 SM 数规划，于是对等卡的提示词阶段与拆分对主卡（及 `--diag-gpu-same`）逐位一致。正常允许各卡用各自的，不花成本且保持 BF16 KLD 水平；该参数会花掉一点预填充速度。 |
| `--diag-fixed-experts` | CLI、serve | Flash-Next：提示词的专家全在 GPU 上运行、窗口的验证器看不到任何显存中的专家，于是 CPU 池计算每个窗口行；同一批专家的两种放置（一种拆分及其 `--diag-gpu-same` 参考）因此计算相同的行。 |
| `--diag-dump DIR` | CLI | DeepSeek 与 Inkling 2 Mini：把草稿器的块转储写入 DIR（Inkling 2 Mini：`dspark.bin`，筛选后的选择对照精确 head 的）。 |
| `--diag-logits FILE` | CLI | 把每个解码行的 logits（f32）写入 FILE：提示词的最后一个 token，配 `--diag-serial-prompt` 时为每个提示词 token；多于一行时是一个窗口，不做草稿。 |
| `--diag-serial-prompt` | CLI | 提示词按每步一个 token 走解码路径运行。 |
| `--diag-rows N` | CLI | Hy4-flash 与 ERNIE-5.5-Flash：以恰好 N 行的窗口读取提示词。 |
| `--diag-tree-verify` | CLI | Qwen3.8-27B：把每个普通验证窗口再按链状树窗口跑一遍并比较两者。 |
| `--diag-teacher` | CLI | DeepSeek 配 `--spec-oracle`：对文件的 token 做 teacher-forcing 并统计选择不同的数量。 |
| `--diag-tensor-link host\|p2p` | CLI、serve | 配 `gpu-mode tensor`：两块卡的 all-reduce 与 logit 交接使用的链路。`p2p` 写进另一块卡的内存（CUDA 报告没有 peer 访问时失败）；`host` 走页锁定的主机内存、每一对卡都有。用于在一台机器上比较两者。 |
| `--diag-tier-frozen` | CLI、serve | 专家层级：不对错过的专家做总线取数、不做提升，因此加载后该区级的放置不再被这两条路径移动（启动、SSD 读取、提示词暂存以及某些模型上的 KV 增长是另外的路径）。这是复现或二分定位某次运行的旋钮，不是塞更多或跑更快的手段。DeepSeek、ERNIE-5.5、Gemma 4、GLM-5.3-Flash、Hy4-flash 与 Mistral 5 读取它；Flash-Next 与 Qwen4-35B-A3B 不读取（`--adapt-swaps 0` 停掉它们的交换）。与 `--reproducible` 相对：[placement](placement.md)。 |
| `--diag-drafter-gpu DEV` | CLI、serve | DeepSeek：草稿器运行的卡。 |
| `--force-zero-doorbell` | serve | 在放不下全部专家的卡上做调度测试。输出按设计就是错的。 |

带 `--decode-timing` 时，每次新的图像编码报告它的网格、行数与耗时。含媒体的提示词部分报告媒体行、总 token 与整个部分的墙钟时间，包括文本与任何交错的工作。复用缓存的嵌入跳过编码。

## 专家与 n-gram 表

<!-- flag rows: engine -->
| 参数 | 二进制 | 默认 | 作用 |
|---|---|---|---|
| `--ple-delay-us U` | engine | 0 | 故障注入：每次 n-gram 行读取的完成不早于 U 微秒。表的读取设置（`ple-io`、`ple-row-cache`、`ple-inflight`）见[配置](index.md#专家缓存与内存)。 |
| `--diag-tier-ram N`、`--diag-tier-vram N` | CLI、serve | 关 | 每层在 RAM 层级持有 N 个专家、VRAM 层级至多 N 个，不论放得下多少。用于复现与二分定位放置。读取 `--diag-tier-frozen` 的模型读取此项。 |

### CPU 专家池测量

在混合 CPU、SMT CPU 或比较两个计数的 WSL2 客户机上，在引擎日志里找 `expert pool: comparing`。这个比较数的是有工作的 CPU 解码批。一个生成的 token 可能对应几个批或一个都没有。最后的 `active workers` 行给出选定的数量。如果池提前关停，日志给出达到的批数。Qwen4 启动信息里的 `pool_workers` 数的是创建的线程，比较搁置其中一些线程时它保持不变。

## 质量套件、KLD 门与 bench

<!-- flag rows: bench engine -->
| 参数或键 | 二进制 | 默认 | 作用 |
|---|---|---|---|
| `--concurrency N` | bench | 1 | 并发运行每个所选性能案例的 N 份副本。例如 `basalt-bench --model FILE -t conv -p 16k -r 3 --concurrency 4`。除非显式给出，否则设置 `--max-running N`；引擎必须提供至少 N 个槽。不适用于社区运行或仅质量运行。 |
| `--quality FILE` | bench | | 对着存储的 BF16 `.safetensors` 参考跑质量套件。[质量套件](../precision/quality-suite.md) |
| `--smoke` | bench | | 质量套件：确定性冒烟切片（每第 20 条不足 5,000 token 的对话）。 |
| `--quality-top K` | bench | 256 | 质量套件：每行写入的 top-K id（`score_top=K`，1..256）。 |
| `--quality-role R` | bench | `assistant` | 质量套件：打分的行（`assistant`、`other` 或 `all`）。 |
| `--quality-max-context N` | bench | 5120 | 质量套件：引擎用 `--max-context N`（`--` 之后被覆盖时除外），并跳过更长的对话。 |
| `--quality-boot B` | bench | 2000 | 质量套件：对话级 bootstrap 重采样（固定种子 0）。 |
| `--kld [N]` | bench | 20 块 | 经解码跑 wikitext PPL/KLD/top-1 门。[wikitext KLD](../precision/quality.md#wikitext-kld) |
| `--kld-base FILE` | bench | | `--kld` 用的 llama.cpp KL 散度基线。 |
| `--kld-t N` | bench | 3 | `--kld` 中每个验证窗口的 token 数。 |
| `--ppl-base`、`--ppl-out` | serve | | `ppl=` 请求（wikitext KLD）的基线文件，以及 `ppl=` 与 `score=` 请求写行的位置。 |
| `ppl=K`、`ppl_t=T` | 请求键 | | wikitext KLD 门：给块 K 打分；窗口宽度 T。 |
| `ppl_score`、`ppl_force` | 请求键 | `1`、`0` | `ppl=` 请求上的计时模式。`ppl_score=0` 让同样的 token 走同样的窗口但不打分、不写行，从而把一次运行的开销与其打分分开读。`ppl_force=1` 按解码的方式起草并决定窗口大小，再拿草稿对照块内 token 判定，于是所有起草规则都写出同样的文本，各次运行仅凭速度即可比较；行不打分，且重放时关闭宽松草稿与文法强制。 |
| `score=N`、`score_top=K` | 请求键 | | 对请求自身的 id 做 teacher-forcing，把从位置 N 起的行连同其 K 个最可能 id 写入 `--ppl-out`（0：整行）。[质量套件](../precision/quality-suite.md) |

要在运行前查看引擎命令，用 `bin/basalt-bench --config basalt_config.json --print-command`。

<!-- flag rows: bench -->
| bench 参数 | 默认 | 作用 |
|---|---|---|
| `-t conv,struct,prose[,grammar]` | `conv,struct,prose` | 解码夹具，按该顺序运行。`grammar` 为选装：在多字段 JSON 对象 schema 下运行 `conv.ids`，且除非被覆盖否则传 `--grammar on`。 |
| `-p DEPTHS` | 无 `-t` 或 `-p` 时为 `-p 16384` | 预填充深度，如 `32k`。 |
| `-r N` | 1 | 重复次数；大于 1 时表格显示均值与偏差。 |
| `--seed N` | | 给解码请求与预填充提示词的随机部分设种子。`-o json` 为这些运行把显式种子记录为十进制字符串。它不控制质量或 KLD 检查。 |
| `--config FILE` | | 从恰含一个模型的 [serve 配置](index.md#设置的给出方式)读取模型、GPU 与引擎参数（需要 Python）。模型路径相对于该文件。服务器与采样设置被忽略。模型设置覆盖 `engine`，命令行 flag 覆盖两者。模型不接受的参数引擎会拒绝，即使写在 `engine` 里。不要与 `--model`、`--community` 或 `--hardware` 同用。 |
| `--set "FLAG VALUE"` | | 替换或添加引擎参数（可重复）。 |
| `--engine PATH`、`--fixtures DIR` | bench 旁的 `basalt`、`data/bench` | 二进制与夹具。 |
| `-o md` 或 `json` | md | 输出格式。 |
| `--power-label W` | 从 GPU 读取 | 要打印的功耗上限。带 `--community` 时，[集成 GPU](../arm64.md)要提供以瓦计的系统上限。离散卡要求 NVML 读到的上限。 |
| `--logs DIR`、`--no-windows`、`--print-command` | | 日志、窗口统计、命令打印。 |
| `--hardware` | | 测量 CPU、RAM 与每块 GPU 的链路，然后退出。 |
| `--community`、`--submitter NAME`、`--notes TEXT`、`--community-dir DIR` | | | 社区预设及其行，行内点名模型（[社区跑分](../community.md)）。 |

`basalt-device`（构建目录，或解包发布版的 `bin/`）：`--max-context N`、`--list-devices`、`--link-rates`、`--integrated`、`--selftest`。

## 实验键（`--exp`）

`--exp NAME=VALUE[,...]` 设置实验开关。它们不作稳定性承诺，随其实验消失。

- `concur9_logit_hash=1`：在 stderr 打印每个被接受行的 head logits 哈希。
- `spec_log=1`：配 `--draft-log`，同时写出每行的目标分布。
- `host_ev=1`：打印每窗口验证、提交与草稿的 GPU 时间及空闲间隙。

## `basalt-plan`

`bin/basalt-plan`（随 `qwen4exp` 模型构建）打印专家层级如何定尺寸：固定开销之后显存能放多少槽。它不启动引擎。

| 选项 | 默认 | 作用 |
| --- | --- | --- |
| `--max-context N` | 引擎的 | 为之规划的上下文。 |
| `--vram BYTES` | 空闲显存 | 规划所用的显存。 |
| `--dense B`、`--embd B`、`--workspace B` | 模型的 | 稠密权重、嵌入与工作区的字节数。 |
| `--state B` | 该几何自带的循环状态与卷积历史 | 不可淘汰状态的字节数。 |
| `--pool B` | 固定开销后的预算 | 直接设定专家预算。 |

## 控制台颜色

在终端上，[服务器日志](../running.md#控制台日志)高亮加载、提示词读取与生成。绿色标记 `ready`、`loaded` 与 `end=stop`。黄色标记警告与 `end=length`。红色标记错误。重定向的输出保持无色，`TERM=dumb` 或非空 `NO_COLOR` 下的输出同样。
传入 `--log-colors {auto,on,off}`（CLI 或配置）或设置 `BASALT_LOG_COLORS`（`auto`、`on` 或 `off`）可覆盖默认的 `auto` 模式；`--log-colors` 优先于 `BASALT_LOG_COLORS`。`on` 始终用 ANSI 颜色包裹控制台流，即便输出被重定向、或带 `TERM=dumb`、`NO_COLOR`；`off` 关闭颜色。浏览器的日志缓冲保持无色。

## 环境变量

| 变量 | 作用 |
| --- | --- |
| `CUDA_VISIBLE_DEVICES` | 收窄引擎可见的卡；`gpu` 编号在其列表内计数（[GPUs](gpus.md)）。 |
| `CUDA_BINARY_LOADER_THREAD_COUNT` | Basalt 为并发提示词读取选择 eager CUDA 加载时，用至多八个可用的物理 CPU 核在启动时准备设备代码。显式设置此变量或 `CUDA_MODULE_LOADING` 则加载器线程数由你控制。 |
| `CUBLAS_WORKSPACE_CONFIG` | 未设置时，自备 cuBLAS 工作区的适配器（当前为 `qwen4exp` 与 `mistral5`）为默认池设 `:16:8`。显式值优先；其他适配器不改动它。 |
| `NO_COLOR` | 设为任何非空值（如 `1`）即在使用 `auto` 模式时关闭服务器的[控制台颜色](#控制台颜色)。 |
| `BASALT_LOG_COLORS` | 未传 `--log-colors` 时的[控制台颜色](#控制台颜色)模式：`auto`（默认，未设置或为空时同样）、`on` 或 `off`。选中任何其他非空值时在启动失败。 |
| `BASALT_I8_RASTER` | int8 提示词 GEMM 按 token 分块的栅格组：`0` 为 token 最快，N 为一组 N 个块。未设置：L2 小于 64 MB 时 token 最快，以上 4 块。 |
| `BASALT_QSA_UNION_CAP` | Qwen4-35B-A3B 与 Flash-Next 提示词读取：稀疏注意力并集内核的块数上限，1 到其极限。用于扫描；给定上限下输出是确定性的。 |
| `BASALT_QSA_DUMP` | 路径：把每个提示词分块的稀疏注意力选择追加到此文件，供与另一实现比较。 |
| `BASALT_EXP_DRAFT_COST` | `1`：批量轮次在草稿成本模型中给其草稿行定价。实验开关。 |

构建期变量（`BASALT_MODELS` 及其他 CMake 选项）见[构建](../building.md)。