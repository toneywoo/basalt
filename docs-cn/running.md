# 运行服务器

> 译自 [docs/running.md](../docs/running.md)｜基线 commit `a17557a0a`（2026-12-26 随上游 main 重译）｜2026-12-12 译｜[索引与约定](INDEX.md)

配置项见[配置总览](configuration/index.md)。诊断参数：`bin/basalt --help`。引擎版本与其构建所在的 commit：`bin/basalt --version`。多模型：[模型与路由](configuration/models.md)。

## 启动

页面立即可用，模型在页面之后加载。顶栏里的轮廓变绿即模型已加载完成。顶栏一行显示模型名及其状态（就绪时显示 `· Ready`，加载中显示 `· 42%`，离线显示 `· Offline`）；在选择器中切换模型即触发加载，选择器里每个模型的行上有一个电源图标用来加载或卸载它、一个睡眠图标用来休眠或唤醒它；被拒绝的加载或卸载会在顶栏显示错误。`/health` 和 `/metrics` 可查询加载进度：`load.percent` 与 `load.gib`，即已落位的 GiB 数占模型全部加载字节数（一张卡、第二张卡、RAM、用 `ple-io ram` 留在 RAM 里的 n-gram 表）的比例。加了 [`--health-loading 503`](configuration/index.md#服务器) 后，加载期间 `/health` 会返回 503 并带 `progress`、`message` 和 `Retry-After`，供前置代理判断就绪（代理把任何 200 都当作就绪）。启动时的加载一旦失败，服务器随即退出。加载期间请求会等待，失败则收到 503。

因设置被拒绝的启动（KV 下限、上下文或槽位放不下）以退出码 78 退出，服务器不重试：同样的参数只会被再次拒绝。之后某次加载的其他失败启动（从选择器加载、一次交换、引擎死掉后的重启）在 15 秒后重试：配置了多个模型时重试一次，只有一个模型时重试两次。

## 通过卸载实现的外部 GPU 所有权

在 Windows 或 Linux 上发送带 `{"unload":true}` 的 `POST /pause`。新的推理与加载请求收到 503。即使 HTTP 200 也要检查 `unload`：`busy` 值意味着此前准入的工作可能仍在使用 GPU 资源。等在途请求排空并重试，直到 `unloaded` 或 `not loaded`。外部使用 GPU 期间全程保持暂停。发送带 `{}` 的 `POST /wake` 恢复准入。权重按需重新加载。卸载丢弃活的引擎状态。

## 并发请求

多槽模型默认一次只跑一个请求，除非用 `--max-running N`（配置键 `"max-running"`）提高并发，上限为其槽位数（64）：对应 vLLM 的 `max_num_seqs`。`--max-running 1` 等同于不设置。它从 KV 池里划出 N 个槽，而池仍须装得下一整条 `--max-context` 的对话（单卡多卡同理），并在池能兜住某个请求的提示词时放行；后续请求按到达顺序等待。启动即按给定的 N 付费：批量窗口和槽的共享缓冲区按 N 个槽的行数分配，所以 8 槽的预留少于 64 槽，单槽预留最少（启动日志里专家缓存或 KV 池那一行会因剩余量而变大）。一条很长的 agent 会话可以占住池的大半，同时短请求在它旁边运行；单个请求也能独占整个上下文，与单槽时一样。启动日志的 `KV pool` 一行会写明池的大小及其可容纳的 token 位置数。当池不够用时，空闲对话先移入对话缓存（最久未用的先移），然后新请求等待正在运行的请求结束；无法增长的运行中槽会被抢占（其数据转入 RAM，回来时原样恢复）。`--kv-pool`（配置键 `"kv-pool"`）设定从启动起持有池的多少。`on`（默认）让池随其对话增长与收缩。`--kv-pool N`（token 计数：`300000`、`300k` 或 `1M`；k 是 x1000，M 是 x1000000）在启动时分配 N 个 token 的 KV 并持有到退出，是一个下限：高于 N 时池像 `on` 一样增长与收缩，绝不低于 N。`--kv-pool full` 持有池可能需要的一切，`--max-running` x `--max-context`，全部在启动时分配、从不裁剪：槽无需等空间、也不驻留，KV 总量乘以 N，且进程的显存保持平稳。`--max-context` 仍给每条对话封顶，无论 N 是多少。下限放不下的启动被拒绝，并给出数字与放得下的最大 N（用那个 N 启动即可运行）。从启动起持有的下限是专家层级拿不到的显存：小的一个恰好落在层级留给提示词与缓存的空间里、不改其他任何东西，大的一个让层级变小（启动日志说明少了多少）。Qwen4 与 Qwen3.8-Flash-Next 在启动结束、专家缓存落位之后兜住下限：恰好放得进缓存旁边剩余显存的下限不改其他任何东西，更大的一个占用缓存最后的槽位，如同它所代表的对话那样（启动日志说明占了多少），放不下的在那里被拒绝。

当每个被路由到的专家都在同一侧计算时（全部在 GPU 上——Qwen4-35B-A3B 常驻显存——或全部在 CPU 上），请求单独跑和批量跑的 token（贪心）结果相同。专家分布在显存与 RAM 之间时（专家缓存、CPU 池、PCIe 共享），一个 token 的比特位可能取决于它的专家在哪里算，而这取决于缓存的历史，因此多次运行之间、单独与批量之间，输出的末位比特可能有差异（见[批量执行](architecture/batching.md#无损一致)）。

GLM 与 ERNIE 只有一个槽，不接受槽数参数。每个槽都能用到完整的 `--max-context`；超过该长度的请求会被 400 拒绝，并写明长度。

每个槽通常最多保留三个检查点（系统提示词末尾、最近两轮），因此共享同一段长系统提示词的请求只需读一次；在同一槽里跟随客户端旁路请求（对下一条消息的猜测，连同已有对话一起发送）的那一轮，会从它前面那一轮继续。各槽共享一个页锁定 RAM 池。一块为一次保存留出。剩下的块至多每槽装一个检查点时，服务器在启动时警告。每条链的第一个检查点最后被淘汰。它们合起来可以填满池，连最新一轮的位置都不留。用更少的槽，或在池限额吃紧且主机 RAM 允许时调高 `--checkpoint-pool-mib`。

单卡上，`--prompt-cache-every N`（默认关）在一条长消息内按 N 的倍数最多保留四个检查点。客户端在长文档之后缩短先前的工具结果或改动一个问题时，下一次读取可以从编辑前最近的检查点继续。这些检查点用池里的空余空间、最先被淘汰，且要求 `--prompt-cache` 大于零。Muse Glimmer 接受 2048 的倍数，例如 `--prompt-cache-every 4096`，于是每个检查点都落在提示词块之间。Qwen4-exp 包（Flash-Next、Qwen4-35B-A3B）要求装得下每个专家的专家缓存。把 Qwen4-exp 的读取切成几段，在两个 token 接近平局时可能改变舍入与回答。

只有一个槽且未开对话缓存（`--conversation-cache-mib 0`，默认值）时，来自不同前缀的请求会把被顶掉的对话逐个移入 RAM，前提是空闲 RAM 保持在 `--conversation-cache-min-free-mib`（默认 2560）与 `--ram-reserve-mib` 二者中较大者之上。该对话的下一轮会从 RAM 恢复继续。

RAM 层级放不下的 park 先淘汰已停放的对话——由淘汰策略挑选的那些——直到它自己的物理 RAM 检查通过；只有连空层级都剩不下足够空闲时才拒绝。同样的淘汰也服务于要离开显存的空闲槽位的对话。写入磁盘层级的对话优先于淘汰 RAM 中的 park。

两个对话层级都未启用时，Qwen4 可以把旧驻留中的完整主机 K/V 分配直接喂给接替者，并在解码或空闲时间预先准备缺失的分配。备用存储的上限由活动镜像的需要和驻留层的空闲 RAM 下限决定。没有活动镜像时的空闲会丢掉备用存储；RAM 守卫也可能在不丢对话的情况下释放它。引擎在读取提示词和驻留之前会先通知 worker 停止，但不等待。驻留准入会算上 worker 在途的分段。

启用 RAM 对话缓存后，继续最近一轮不会再次驻留同一对话。被顶掉时，RAM 缓存可以复用一份覆盖被移出 token、图像与检查点的镜像。它成为最新的驻留；恢复它时使用较早捕获的运行状态，该状态不必与被移出状态逐位一致。

引擎对每个提示词做分词，并与各槽所持内容、它的检查点与驻留的对话做匹配。客户端原样回传的回复会延续它们，即使模型写它时的切分与分词器的切分不同。

### 会话亲和

多槽时，带会话名的请求会发往该会话对话所在的槽，从而下一轮接着已有的 K/V 继续。省略上一回复思考过程的文本轮次在保留最近一轮检查点时仍偏好其会话的槽；只共享系统提示词不够。会话取以下请求头中第一个被设置的，其次取请求体的 `session_id`：`x-llm-flow-id`、`x-claude-code-session-id`、`x-session-id`、`x-session-affinity`、`x-grok-conv-id`、`x-grok-session-id`。都没有的请求按最长共享前缀选槽，其次选最久未用的；一个空槽可能优先于一段短共享前缀。一个会话可以占用多个槽：客户端可能对一条会话及其并行子 agent 发同一个会话 id（Claude Code 的 `x-claude-code-session-id`，OpenCode 的 `X-Session-Id` 与 `x-session-affinity`，它们指向父会话），各对话各自守住其 K/V 所在的槽。不延续该会话任何已有槽的请求先取无主的槽，再取空的空闲槽，之后才顶掉自己的一条对话。

### 解码槽旁边的提示词读取

不超过 16,384 token 的提示词一次性读完，槽等待几秒。更长的提示词在槽持续解码的同时，由独立线程并行读取。期间到达的短请求在当前分块末尾优先处理。当显卡有富余内存容纳读取缓冲时，读取会把缓冲放在专家缓存之外，从而解码中槽的专家原地不动，其回复不受影响。显存没有这份富余时，读取会借用缓存末尾的槽，此时旁边解码的回复可能因近似平局而出差异。

## 控制台日志

每行以 `[server]` 开头，键值形式 `key=value`。启动时打印图例，每模型一行，以及 `ready`、`loaded`、`kv`、`slots`。读取提示词期间，槽打印 `pp=<已读>/<总数>` 及速率。请求生成期间，每 2 秒出现一行 `live`：每个槽的 `t/s` 是它自第一个 token 以来的平均速率，`total` 是各槽速率之和。`kv` 行给出每张卡兜住的会话状态（KV 缓存与循环状态）。槽从一开始就持有整个上下文的模型会打印其大小与 token 数；KV 随对话增长的模型打印 `elastic`：

```
[server] kv       0.1/10.6GiB cuda0 elastic slots=16 ceiling=936960
```

- `0.1/10.6GiB`：当前兜住的量对上限：即在不拒绝请求的前提下，一张卡为所有槽合计兜住的最大量。引擎在一切加载完成后给出该值，依据是卡实际能给出的量：高于预留的空闲显存，加上可从专家缓存压到其下限的部分。它从不是各槽完整上下文之和。
- `ceiling`：该上限下所有槽合计能持有的 token 数，即 `/v1/status` 给出的 `context.elastic_kv_ceiling`，并随其他分配占用或释放显存而保持更新。槽的首条对话还会兜住槽自身的状态，因此对话分散在多个槽时，持有的 token 比一条长对话略少。
- 带 `--kv-pool` 时该行读作 `held 4.0/4.0GiB` 而非 `backed/ceiling`：第一个数是卡从一开始持有的下限、第二个是其上限，`elastic` 只在上限高于持有的下限时出现。
- DeepSeek 的行给出的是单条完整对话的缓存。

配置的 `--max-context` 限制一条对话，它不预留那么多 token。弹性 KV 上限更低时，哪怕一条对话也可能在那限额之前就没空间。Qwen4 与 ERNIE 在估算不够时于启动警告。给生成的 token 与其他活动槽留出空间：降低上下文限额或释放显存。更大的 `--kv-pool` 下限预先留出空间，代价是专家缓存的容量。

每个请求结束打印一行 `done`：

```
[server] s1 done  pp=96/89c 0.1s  tg=1720 119.6t/s acc=65% dl=2.9  ttft=0.1s  end=stop  hit=89.7%  pcie=39.3%
```

- `pp=<提示词 token 数>/<缓存数>c`：速率只计新读取的 token。
- `acc` 以 `timings.draft_n_accepted` 除以 `timings.draft_n`。两个计数覆盖每一趟已完成的处理、包括思考与回答。报出的零也计数。任一趟缺任一计数时该对不可用。`dl` 给出单独跑与批量跑合起来的每个窗口的 token 数。多槽时一个窗口以固定行数服务每个忙碌槽，因此槽越满 `dl` 越趋近 1.0。日志只在提出过草稿时显示这两个比率。
- `end`：`stop`、`length`、`cancelled`、`disconnect` 或 `error`。
- `hit` 给出专家缓存命中率、`pcie` 给出经 PCIe 读取的被路由专家占比。日志与请求历史按跨趟的总量计算每个比率、缺任一所需计数时省略它。

### 请求计时字段

API 的 `timings` 对象及对应的 `done` 行数值都是请求级墙钟总量，不是单窗口的 CUDA 计时。`prompt_ms` 覆盖提示词读取；`decode_ms` 覆盖提示词设置之后的解码，包括主机耗时及属于该请求的解码窗口之间或引擎趟之间的间隙。在单独跑与批量执行之间切换的请求会累计适用部分，因此这些字段应与其他请求级测量值对比。需要按窗口或面向内核的速率时，请看引擎日志或 `basalt-bench` 的窗口指标。

引擎报告解码窗口时，`timings.decode_windows` 计数窗口数，`timings.decode_window_tokens` 计数这些趟产出的输出 token。后者除以前者即得服务器日志中 `dl` 的四舍五入前的值。计数包含 prompt-lookup 窗口，与草稿是否被接受无关。

引擎报告其净读取时间时，`timings.read_ms` 是提示词读取从引擎的 RESUME 到读取结束的时间（对话恢复的时间除外），对该请求的各次引擎趟求和；`timings.read_per_second` 按这段时间计新读取的 token 每秒数。不报告读取时间的引擎两项都省略。

引擎自己的 `basalt ...` 行写入 `~/.cache/basalt/<id>/engine.log`，每个模型文件一个目录（`<id>` 是取自文件的 16 个十六进制字符）；启动时 `[server] engine log: PATH` 给出路径。达到 10 MiB 的日志在下次启动时移为 `engine.log.1`。每行以服务器收到它的本地时间 `MM-DD HH:MM:SS` 开头。RAM 准入关闭时，引擎以 warn 级别说明一次，给出空闲 RAM、所需量及关闭的层级；重新打开时再说一次，附拒绝次数；统计页与 `/metrics`（`basalt_conversation_parking_refused_total`）携带自启动以来的计数，`basalt_conversation_parking_decisions_total{decision=...}` 用引擎自己 `CONV` 行打印的措辞点名哪道门把每次驻留拒之门外。`/metrics` 还携带页锁定：`basalt_conversation_cache_locked_bytes` 是层级现在锁住的量，`basalt_conversation_cache_lock_skipped_bytes_total` 是自启动以来被上限或操作系统留着未锁的量——锁被拒的驻留照样驻留，只是取回慢一些。引擎因故障或未处理异常死亡时，会写一行 `basalt crash: error: ...`（故障及其所在阶段），服务器的警告会引用它并附退出状态。该目录还放对话缓存。模型文件不解包：服务器直接从其各节读取分词器，引擎和 `basalt-vision` 直接读取其中的视觉投影器。

## 统计页

服务器地址下提供一个页面。其数字以一份合并快照经 `/api/state/stream` 送达：每秒一次，并在观察到请求、队列或模型状态变化时（每 100 ms 检查一次）；共享发布者为所有客户服务，没有按客户排队的快照，重连的客户收到其最新快照。这是合并视图，不是跨全部引擎与路由状态的事务视图；`/metrics`、`/slots` 与 `/api/logs` 仍是供外部客户端使用的 JSON 端点。每个 SSE 端点最多允许八个并发客户端。Logs 标签从 `/api/logs/stream` 接收实时控制台行，从其最后的游标重连，并对服务器重启或有界缓冲区丢行做出提示。两个日志端点在配置了 API key 时都要求该 key；页面把它放在 Authorization 头里发送。聊天、Salty、基准、分享卡片与请求页面在 [web 控制台](console.md)。页面顶部始终显示：

- 解码与预填充：实时速率及 60 秒图表；空闲时显示最后一个请求的解码，以及最近一次新读取不少于 512 token 的提示词读取（缓存续写的后续没有有意义的读取速率）。生成期间，解码数字是最近 2 秒的 token 数、对每个在生成的请求求和，头部用窗口与范围标注它；日志的 `live` 行与此不同是设计如此：它的每槽速率是各自请求第一个 token 以来的均值。解码数字的悬浮框给出最佳解码与对话缓存；预填充数字的悬浮框给出最近一条提示词、其前缀缓存命中及最佳预填充（服务器还没有时列出最快的读取）。
- 专家：最后一个请求的专家查找在哪里被服务（显存、对等卡、CPU 与 RAM、SSD），以加总为 100% 的图例呈现（SSD 一项是该请求的被路由查找中专家不得不从文件读取的占比，每次读取计一次；之后对该 RAM 副本的查找算 CPU 与 RAM）；另有从每层均匀采样的 640 个专家的分布图（`experts_map`）：颜色表示该专家现在位于何处，亮度表示最近解码查找它的频率，余烬色边缘表示最近一秒内有不在 GPU 上的查找。稠密模型按字节显示其权重。专家在 SSD 上时标题变为琥珀色。
- 没有模型加载时，是自行缓慢变化的 basalt 柱状场（每秒 8 帧，标签页隐藏时暂停，开启减少动效时为一帧静态画面）。

其下是各标签（数字键按顺序、`L` 看日志，或地址里加 `#tab=req|stats|slots|hw|logs`）：

- 请求（Requests）：队列（每个等待请求的 API、提示词 token 与等待时长）与最近请求，每行一条：时间、id、模型（多模型加载时）与槽（多槽时）、端点、时长、提示词 token、缓存占比、预填充速率、首 token 时间、输出 token 与速率，以及有草稿器或被路由专家时的草稿与其专家的服务位置。
- 统计（Stats）：每请求 token 数、最后一个请求、服务器启动以来最佳、对话缓存（`conversation`：`parked`、`bytes`、`evictions`、`refused`、`restored`、`restored_ms`）与总计（`totals`），包括开始计数的时间。保存的总计可以跨先前的运行。
- 槽（Slots）：每槽一张卡，显示其当前请求，空闲槽显示其最后一个请求、上下文及草稿情况；超过四个槽后改用紧凑行。`gpu-mode pool` 下它们上方每副本一行，给出其 GPU、实时状态、忙碌槽数与解码速率。没有模型加载时卡片保留、内容为空。
- 硬件（Hardware）：每张卡的负载、功耗、温度、显存与 PCIe 流量，以及 CPU、RAM、磁盘读取、显存中的专家、驱动与运行时长。
- 日志（Logs）：控制台行，全部或仅警告。引擎的长缓存行显示为缩写（`cache: restored 187k tokens in 912 ms`）；日志与 `/api/logs` 保留原始行。页脚始终显示最新一行及请求与 token 总计。

引擎自身的数字，由服务器在引擎就绪后用 `STATS` 询问：

- `/metrics` 的 `experts_map`：`total` 专家数，以及每个被采样专家的 `tier`（0 显存、1 对等卡、2 RAM、3 文件）、`routed`（每秒解码查找数，无运行时为 0）与 `recent`（其查找，按每秒 0.85 衰减）。
- `/slots` 每槽：运行中请求的 `started`（epoch 秒）、`path`（端点）与 `prompt_ms`（读取耗时）；其当前或最后一个请求的 `accept_pos`（按草稿位置计的接受比）与 `accept_hist`（每解码窗口 token 数，60 秒内每秒一个样本）；有被路由专家的模型还有 `hit`：其窗口的查找分为 `vram`、`peer`（第二张卡持有的专家）、`bus`（经总线拷入一张卡的专家）与 `cpu`，另有每秒的 `lookups_s`、`peer_s`、`bus_s`、`ram_s`。`/metrics` 以 `basalt_expert_lookups_total{tier=}`（`vram`、`peer`、`bus`、`ram`、`ssd`）计数同样的划分。多槽共享的批量窗口为每个槽各计其查找；槽经 `gpu-mode split` 各阶段运行的模型不计每槽的查找。
- `/metrics` 的 `history.gpus[]`：每卡序列 `util`、`power`、`temp`、`mem_used`、`pcie_rx_mb` 与 `pcie_tx_mb`，60 个样本、每个 1 秒。
- `/metrics` 的 `engine`：`commit`（构建的提交号）与 `expert_slots`（每张卡当前持有的专家数，休眠时更少）。
- `/metrics` 的 `hardware`：每卡的 `sm_clock` 与 `mem_clock`（MHz）、`throttle`（压低时钟的原因，无则为空）、`expert_slots` 与 `h2d_gbps`（启动测得主机的到设备链路带宽；Flash-Next 测它，其余模型省略）；`cpu_ccd`（共享 L3 缓存的每组建核的负载）、`ram_parts`（仅 Linux）与 `disk_hist`（读取速率最近 60 秒）。`ram_parts` 中 `experts`（RAM 中持有的专家权重）与 `other` 合计为 `ram_used`。单独的 `page_cache` 读数可能包含操作系统计为可用的内存。
- Flash-Next 对等卡的 `hardware.gpus[].peer_slots` 报告上一个请求边界处的已分配、已映射、在途与借出的专家槽。被淘汰的槽可能仍被映射，补员也可能在映射发布前就拥有一个槽。`unaccounted` 从分配量中减去已映射与传输中槽的并集及借出的槽。累计的 `skipped_refills` 计数涵盖主卡到对等卡重分配期间的拒绝，并随引擎重置。
- **Prometheus：** 当 `Accept` 要求 `text/plain` 或 `application/openmetrics-text`，或带 `?format=prometheus` 时，`GET /metrics` 返回 Prometheus 文本 exposition 格式（`text/plain; version=0.0.4`）；否则返回 JSON，统计页不受影响。每个指标都以 `basalt_*` 命名（请求、token、延迟直方图、草稿接受率总体及按位置、按层级的专家查找、对话缓存、引擎状态、GPU/显存分项与 RAM 分项）；为别的引擎命名做的仪表盘可用 Prometheus relabeling 适配。[定容服务器的指标](metrics.md) 列出队列时长、KV 拒绝、抢占、KV 填充与高水位指标，并给出定容上下文对并发的现成查询。

恰好一个请求运行时，头部字样显示 `Thinking`、`Answering` 或 `Tool call`（`live.phase`）。对话缓存数字来自引擎的 `conversation cache:` 行，并在引擎卸载、休眠或重启时清零；驻留时不打印该行的模型（DeepSeek）在其首次恢复后显示这些数字，且无淘汰。

## 页面独占端口：`--web-port`

`--web-port N` 把页面放在一个独占的监听器上（`--web-host`，默认 `127.0.0.1`），于是 API 可以对外发布（隧道、`--host 0.0.0.0`）而页面留在这台电脑上。页面的端口服务项目页面、`/web/*`、字体、`/api-monitor`、`/status`、页面数据（`/api/state/stream`、`/api/logs`、`/api/monitor`、聊天的路由）与模型控制（`/load`、`/unload`、`/sleep`、`/wake`、`/v1/load`、`/v1/unload`、`/models/load`、`/models/unload`、`/v1/vram`、`/v1/trace`、`/v1/cache/clear`、`/api/pricing`、`/api/totals-reset`）。`--port` 服务其余一切：`/v1/*`、Anthropic 路径、Kobold、tokenizer 路由、`/metrics`、`/props`、`/slots`。每方对另一方的路由答 404；`/health` 与 `/api/health` 两边都答。`--api-key` 对两边的守护与单端口时相同：页面不需要它就能加载，其数据需要它。聊天、Salty 与基准按浏览器打开页面所用的主机调用 `--port`（`--host` 是与 `--web-host` 不同的地址时按 `--host`），且 API 端口经 CORS 放行页面、无需 `--cors-origin`。`--open` 打开页面的端口。端口被占用会中止启动并点名其 flag；`--web-port` 等于 `--port`、以及只有 `--web-host` 没有 `--web-port`，同样中止。

## 驻留对话保住其 RAM

`--conversation-cache-mib` 驻留对话的层级是普通主机内存，不加干预时，机器需要空间的那一刻操作系统会把它压缩换出：常驻专家副本通过驱动做了页锁定，检查点池也为其设备副本做了页锁定，于是驻留 K/V 成了此处唯一可被随意回收的大块主机内存。在一台 59 GiB 的机器上，一边跑 220k token 的聊天、一边放 24 GiB 常驻专家副本时，引擎自己 10.64 GiB 中有 8.63 GiB 进了 swap 的都是驻留 K/V；每次对话切换都带来每秒 0.45-0.81 GiB 的主缺页、持续几秒（峰值每秒 21.2 万页），内存压力 `full` 高达 33%，音频守护进程在旁边跟着缺页。默认情况下，驻留 K/V 在其保持驻留期间做页锁定，上限为层级自身大小减去 RAM 预算不肯让出的部分；对话被恢复、淘汰或清除的那一刻锁即解除，因此锁定总量随驻留集合变化。操作系统拒绝的区间（`RLIMIT_MEMLOCK`，或 RAM 已在别处承诺）就保持可分页：对话照常驻留，只是取回慢一些，驻留行会在其驻留字节数旁点名该层级的页锁定总量。代价是明确的：回收转向模型的页缓存，冷预填充会多等一会儿磁盘。用 `--conversation-cache-page-lock off` 可让驻留 K/V 保持可分页，而不关闭 RAM 缓存。

## 磁盘上的对话：`--conversation-cache-disk-mib`

默认 0 关闭。给定预算后，不少于 8,192 token 的对话在离开 RAM、离开会话或退出时被写入模型缓存目录下的 `conversations`。每条已存对话的全部检查点在淘汰前都留在磁盘上。文件与其生成时的模型和设置绑定，并以哈希校验；坏文件被删除。目录受预算约束（最久未用的先淘汰），且每次写入都保证卷上留有 4 GiB 空闲。重启后，以已存对话开头的提示词会将其读回。要休眠的模型先写其对话。

磁盘预算与写队列各有独立的限额。`--conversation-cache-disk-queue-mib`（默认 4096）封顶所有排队快照（含正在写的那个）持有的 RAM。一个完整快照必须装进队列、且装进守卫之上的空闲 RAM。写完后写者释放那份 RAM。例如 int8 KV 的 Qwen4-35B-A3B 一百万 token 约占 12 GiB：16384 MiB 的队列在 RAM 与磁盘空间足够时能放一个这样的快照。该限额不预留内存。

零关闭排队；受支持的会话仍直接写、越过队列上限，除非强制 `image` 模式（[配置](configuration/index.md#对话缓存)）。要关闭磁盘缓存，设 `--conversation-cache-disk-mib 0`。是哪道限额挡住了保存，查日志便知。

Qwen3.8-Flash-Next 把空闲 RAM 装不下整个镜像、或其镜像超过 RAM 层级的整个预算也永远放不下的对话，从会话里每次几 MiB 地写向磁盘层级；对空闲 RAM 装不下整个的对话读取时，其 K/V 从文件直接进会话：两者都不需要为整条对话留 RAM，只需写缓冲或运行状态（按层拆分时照旧复制整个镜像）。`--conversation-cache-park-mode` 选择路线：`auto`（默认）是这两种情况，`stream` 对磁盘层级肯收的每个停放都这样做、RAM 层级只留流式放不下的，`image` 无论 RAM 放得下什么都保持整幅镜像的路线。这样的写入不在写队列里持镜像，因此上面的队列上限对其不适用；预算适用。为某请求做的这种写入的分片（它的驻留，或为腾空间而离开显存的空闲对话）在批量槽的分片之间解码，除非其某层正被他们的窗口读取（无批量草稿的服务器中草稿层的 K/V）；每个槽都要等为某槽窗口或请求之间做的写入及写入前腾出的空间等待。镜像 RAM 装得下的对话会被捕获，由磁盘层级的写线程写出。当连写缓冲或运行状态都不高于 RAM 守卫下限时，先腾空间：丢掉为下一次驻留保留的 K/V，写出已排队的镜像，驻留在 RAM 的对话离开 RAM（驻留最久的先走），直到有空间。其中每一步至多写一个到磁盘；其余的只有磁盘层级已容纳它们时才离开。仍找不到空间的步骤被拒绝。

## 休眠：`--idle-sleep`

在无请求达到给定秒数后，引擎释放其显存（驱动把 GPU 状态移到主机内存）。进程及其专家的 RAM 副本保留（稠密模型没有可先归还的缓存：驱动移动其全部 GPU 状态，双卡时移动两张卡的）。下一个请求在几秒内将其唤醒。仅 Linux。若 GPU 状态在空闲 RAM 中放不下且留不出 8 GiB，服务器保持清醒。`--idle-unload` 则改为结束进程。同时加载多个模型时，每个模型在其各自的空闲时长后休眠或卸载。

对即使 RAM 满也必须释放显存的桌面，把两个计时器都设上。例如 `--idle-sleep 300 --idle-unload 600` 在中断的空闲五分钟时尝试休眠、十分钟时卸载，即便休眠成功也是如此。RAM 拒绝让卸载计时器继续走。卸载后，下一个请求从存储重新加载包。内存中的对话可能丢失。

多模型时，[`--model-cache-mib`](configuration/models.md#在-ram-中驻留模型) 以同样方式让路由切换离开的模型在 RAM 中保持休眠，其下一轮是唤醒而非加载。

### 外部 GPU 所有权：`POST /sleep` 与 `POST /wake`

发送空 JSON 对象（`{}`）以持有每个已加载的模型（给出模型名则只休眠其中一个，见下），带 `Content-Type: application/json` 与配置的 API key。这些控制与 `/load` 一样使用同源/可信源检查。`/sleep` 通过与空闲休眠相同的 Linux 驱动挂起路径为当前模型做检查点，并停掉其视觉 sidecar。`200 {"status": "asleep"}` 确认两者都已释放显存。其进程、RAM 与对话保留。重复的 sleep/wake 调用是幂等的。

被拒绝的控制保留其状态与码（`409 busy`、`501 unsupported`、`503 no ram` 或 `503 not loaded`）并附加 `reason`。`no ram` 还返回 `ram_free_mib`（空闲主机 RAM）、`state_mib`（要持有的 GPU 状态）与 `keep_mib`（要保持空闲的 RAM）。`/wake` 仅在路由忙碌时给 reason；`not loaded` 没有。

显式休眠后，推理、自动模型切换与 `/load` 都返回 `503`，直到 `/wake` 成功。仅空闲休眠时仍在下一个请求时唤醒。外部 GPU 所有者必须等到 sleep 的 `200` 才能拿卡，并在唤醒前释放卡。`/wake` 在恢复模型、其专家缓存与 sidecar 之后才回复 `200 {"status": "awake"}`。进程已结束时可重新加载；唤醒失败则保留外部所有权占用。配置了多个模型时，占用覆盖路由器，唤醒回到被显式休眠的那个模型。[同时加载多个模型](configuration/models.md#同时加载多个模型)时，`/sleep` 与 `/wake` 覆盖每个已加载的模型。

### 单个模型：带 `{"model": NAME}` 的 `POST /sleep` 与 `POST /wake`

点名单个模型即只休眠或唤醒那一个，与 `--idle-sleep` 的做法相同：它的显存被释放，其进程、RAM 与对话保留，它的下一个请求将其唤醒。一个适配器条目共享它基模型的引擎：休眠其中任一个即休眠两个。没有占用：其他模型继续服务，推理、切换与 `/load` 照常进行。池化模型的每个副本都休眠或唤醒。路由器在它那个模型的请求之间运行它，绝不在切换、卸载、加载或另一次休眠期间运行。应答就是上面的那些：`200` 带 `asleep` 或 `awake`；该模型有请求在运行或排队时（或另一个模型在切换或卸载时）为 `409 busy`；其引擎不能休眠时为 `501 unsupported`；模型未加载时为 `503 not loaded`（唤醒不会加载它；驻留在 RAM 的模型经 `/v1/load` 或其下一个请求唤醒）；没有模型应答的名字为 `404`。控制台的模型菜单发送的就是这些。

`409 {"status": "busy"}` 表示有请求或转换在进行；等它结束后重试。`501` 表示不支持挂起；`503` 表示 RAM 不足、模型未加载或引擎操作失败。两者都不确认已释放。丢失的 HTTP 响应使所有权不确定：在用卡之前重试同一控制。`/v1/status` 报告 `external_sleep`，并在占用期间禁用 `auto_load`。卸载、空闲卸载与关闭会丢弃被外部挂起的进程而不恢复其 GPU 状态；卸载后只有显式唤醒允许再加载它。这些路由不执行外部命令。

## 借出显存：`POST /v1/vram`

在 [Mistral 5](models/mistral5.md#借出显存)上或启用 `--vram-elastic` 后，向 `POST /v1/vram` 发 `{"reserve_mib": N}` 留出 N MiB 空闲，或发 `{"reserve_mib": null}` 恢复启动时的预留。调整需要在请求间隙进行。空闲时立即生效并回 `200` 附新数字。有请求在跑时排队并回 `202 {"status": "pending"}`：待运行中的请求结束后生效，期间到达的请求为它等待，因此稳定流量无法把它一直挡着。后到的 POST 替换已排队的（`"replaced": true`）。请求体不合法回 `400`。模型休眠期间，预留被保留并在唤醒时生效（`200 {"status": "asleep"}`），未加载时同理。`GET /v1/status` 显示 `vram.pending`（排队中的预留，或 `null`）、`vram.applied` 与 `vram.error`（引擎拒绝了排队的那个）。[同时加载多个模型](configuration/models.md#同时加载多个模型)时，每个已加载的模型都应用该预留，应答在 `models` 里列出每个模型各自的。

## 飞行记录器：`POST /v1/trace`

启用 `--trace-ring` 后，引擎在 RAM 中保留最近若干秒的跟踪事件。`POST /v1/trace` 带 JSON 体（`{}`；与其他控制路由一样需要 `Content-Type: application/json`，否则 `415`）请求转储并回复 `200 {"path": FILE}`：该 JSON 文件可在 [ui.perfetto.dev](https://ui.perfetto.dev) 打开。

```bash
curl -X POST -H 'Content-Type: application/json' -d '{}' http://127.0.0.1:8080/v1/trace
```

请求解码期间转储同样有效，不需要请求间隙。被拒绝时回 `409` 附原因（未开 `--trace-ring` 时记录器是关的，或有转储仍在写），引擎无法被询问时回 `503`，未及时应答时回 `504`。`basalt serve --debug` 为每个模型打开记录器；`--trace-dir` 指定转储去向，`--trace-gap-ms` 让较长的解码间隙自行转储一次（见[诊断](configuration/diagnostics.md)）。

## 清空对话缓存：`POST /v1/cache/clear`

[对话缓存](configuration/index.md#对话缓存)把已停放的对话保留在 RAM（`--conversation-cache-mib`）中，并在给出 `--conversation-cache-dir` 时保留到磁盘上（`--conversation-cache-disk-mib`），回来的聊天无需重新读取其提示词。`POST /v1/cache/clear` 带 JSON 体（`{}`，`Content-Type: application/json`）在不停止引擎的情况下清空每个已加载模型的两级缓存，并回复总计与每个模型的数字：

```bash
curl -X POST -H 'Content-Type: application/json' -d '{}' http://127.0.0.1:8080/v1/cache/clear
# {"status": "ok", "conversations": 3, "ram_mib": 120, "disk_conversations": 2, "disk_mib": 900, "models": [...]}
```

过程中不向磁盘写任何东西。引擎在请求之间清空缓存，所以在途的请求不会被触碰，先跑完它的那一轮（槽在解码时，是在两个批量窗口之间）：调用会等待它。离开缓存的对话由原本要恢复它的那一轮重新读取。缓存不持有的东西保留：某个槽自己的对话（为它的下一轮保留在显存里）与活动对话的检查点。同一个 `--conversation-cache-dir` 里其他设置的文件也保留。同一模型的多个服务器可以共享该文件夹：每一个都恢复其他服务器存放在那里的东西。`409` 表示模型未加载或在休眠、或没有缓存；`503` 表示引擎无法被询问，`504` 表示它未及时应答（届时它会在轮到该命令时清空）。

## 内存下限

Basalt 拒绝会让机器没有内存可用的设置，且绝不缩水你要求的量：

- `--vram-reserve-mib` 低于 256 时在 Windows 与 WSL2 上抬到 256（Linux 上 128），启动日志会说明：空闲显存太少会让驱动把显存页调出去。
- `--ram-reserve-mib`（默认 2048）是留给系统其余部分的空闲 RAM。在 Linux 上全额预留适用于主机 RAM 与共享的祖先 cgroup，只有进程自己可见的 cgroup 把它的预留封顶在 2048 MiB。引擎先分配其主机缓冲，或在之后页锁定时扣住其 RAM；专家层级随后取空闲 RAM 减去预留、再减去驱动对其钉住页的追踪（启动日志中的 `RAM floor ...`）。Flash-Next 的副本在预留之外再留 2 GiB，给引擎读完空闲 RAM 后取用的主机内存（CUDA graphs、第一个请求），因此空闲 RAM 稳定在守卫之上而不是贴着它。Windows 上，超出钉住额度的补员被锁为普通内存并经 CUDA 暂存拷贝，补员也留出那份额度、外加加载检查看门狗的 1 GiB 下限与预留；其他平台只保留计划的预留。有专家留在文件里时，层级还为其读取所经的操作系统文件缓存留出下限：一个提示词分块的文件读取加两层这些专家的份额，至少 4 GiB，且从不超过专家缺的那部分 RAM。小预留旁边闲置的程序可能被换出。
- 服务期间，RAM 守卫守住预留：低于它，就把对话驻留到磁盘或丢弃。请求最多等 30 秒等 RAM 回来；整个等待期间一直低，则后续请求不再等待，直到回到预留之上。只有 RAM 危急时运行中的请求才以错误停止（空闲低于 1 GiB，或更小时低于预留的一半，或内存压力下低于预留：Linux 看 `/proc/pressure/memory` 上因内存停顿的任务；Windows 无此读数，连续 10 秒低于预留）。停止时会点名自引擎就绪以来什么在涨：别的程序，或引擎自己的 RAM（那就调低 `--resident-budget-gib`）。`--ram-reserve-mib 0` 关闭守卫。
- 加载期间，服务中的启动在空闲 RAM 少于 1 GiB、或更小于一个更小的 `--ram-reserve-mib` 时停止；`0` 也关闭这项检查，RAM 耗尽的加载此后可能让整台机器交换、或在一次分配上失败。Windows 上同样的检查与守卫看承诺内存（[平台](platforms.md#windows-的限制)）。
- SSD 上的专家只给一个警告，各模型相同：`N experts on SSD (X GiB) · free X GiB RAM`。控制台重复它，统计页增加一个 SSD 层级并把其 Experts 标题变琥珀色。
- 磁盘层级把其下限保持在预留之上一个 GiB。
- `--resident-budget-gib` 是一个上限。Qwen4-35B-A3B 把页锁定副本限制在下限之上的空间内。
- 自动 RAM 副本在专家之外为自适应交换的空位留出余地，因此它们不需要自己的设置。显式给出的 `--resident-budget-gib` 若在 RAM 空间的空位自身大小之内，会为它们归还最冷的专家：无处可去的被逐专家根本不被逐，层级也不动。
- Windows 与 WSL2 上，页锁定的 RAM 副本对照机器将要钉住的东西做计划，而不只是空闲 RAM：自动副本（没有 `--resident-budget-gib`）也把它的整个 arena（专家、自适应交换的空位与提示词路径的出借区）限制在机器总 RAM 的 45%。当这个上限容得下整个专家集与空位时，出借区留在上限剩下的空间里，且只在单卡上如此（用 `--gpu-mode peer` 或另一张卡的专家时，补集与空位单独钉在上限之下、没有出借区）；否则最热的专家被保留到上限为止，其余的从映射的文件读取、没有出借区。启动日志点名这个界限（`page-locked complement bounded to ... GiB`）。显式给出的 `--resident-budget-gib` 不会被那个天花板压低；它仍受高于预留的空闲 RAM 限制。

## 视觉：`--vision`

`--vision off | dynamic | cpu | <GPU 编号>`（配置键：模型条目或顶层 `engine` 里的 `"vision"`；不在 `server`）。编码器是 Basalt 自己的，所有模式给出的嵌入逐位一致。它们都从模型文件的 `vision/mmproj` 节就地读取投影器。文本仍可能因模式不同而有差异：sidecar 的显存开销挤压专家缓存，专家跑在 GPU 还是 CPU 上会移动 logits 的末位比特，因此贪心回答可能在若干 token 后分叉（`dynamic` 以不同的缓存大小做同样的事）。Qwen 系模型把图片的透明像素读作白色。

| 模式 | 编码器运行于 | 显存开销 | 新图像延迟 |
| --- | --- | --- | --- |
| `off` | 无 | 无 | |
| GPU 编号 | 该卡上的 sidecar `bin/basalt-vision` | 其专家缓存的一份 | GPU 编码 |
| `dynamic` | 引擎内部，主 GPU 上 | 静止时无（一些钉住的 RAM） | GPU 编码 |
| `cpu` | CPU 上的 sidecar | 无 | 慢得多 |

`--vision-exe PATH`（配置键：模型条目里的 `"vision-exe"`）指定 GPU 编号或 `cpu` 模式的 sidecar 可执行文件；默认是引擎二进制旁的 `basalt-vision`（带引擎的后缀，Windows 上为 `.exe`）。

`dynamic` 每图借用缓存末尾的槽并在之后补回，因此缓存事后不变。按层拆分（`gpu-mode split`）时它借主卡的槽，后面的卡保留自己的缓存；图像的行随后走拆分的提示词路径。Hy4-flash 只以 `dynamic` 读图：其主卡专家槽为请求的图片退回、并在提示词那样的过程后重新填满。Gemma 4 也只以 `dynamic` 读图，用它在其缓存旁留出的空闲空间。Mistral 5 Nano 也只以 `dynamic` 读图，用它图像编码期间借出的专家副本。Muse Glimmer 1.5 30B 只以 `dynamic` 读图像与视频：塔权重留在页锁定 RAM，请求的图片取提示词路径的缓冲与它在其缓存旁留出的空闲空间。请求可以指名哪些图像：见[图像来源](configuration/image-sources.md)。图像不能放在系统提示词里。

## 视频

开启图像输入后，Qwen4-35B-A3B、Qwen3.8-Flash-Next、Qwen3.8-27B 与 Muse Glimmer 1.5 30B 可读视频（DeepSeek、Hy4-flash、Inkling 2 Mini、ERNIE-5.5-Flash、Gemma 4 与 Mistral 5 Nano 不可）。用户消息或工具结果指名视频的方式与指名图像相同，来源也是同一批[来源](configuration/image-sources.md)：

| API | 部件 |
| --- | --- |
| OpenAI chat | `{"type": "video_url", "video_url": {"url": "..."}}`；llama.cpp 的 `{"type": "input_video", "input_video": {"url": "..."}}` |
| Responses | `{"type": "input_video", "video_url": "..."}` |
| Anthropic | `{"type": "video", "source": {"type": "base64", "media_type": "video/mp4", "data": "..."}}`，或 `url` 来源 |

帧按模型自己的处理器的采样方式采样：每秒 2 帧，4 到 768 帧，均匀间隔，每帧是其时刻屏幕上的那一帧。部件可设 `fps`（至多 60）与 `max_frames`（4 到 768）。所有帧缩放到同一尺寸，使整段视频装进 `video-max-tokens`（默认用模型自己的视频预算，Qwen4-35B-A3B 为 12,288 图像 token，其余 8192），每对帧作为一张图片读取、其时间写进提示词。Muse Glimmer 按 Meta 的 vLLM 移植读视频：每秒 2 帧（至多 600）、每帧缩放到至多 256 个 56 像素的格、一帧对的 patch 的每个 2 x 2 方块取平均（发布版的视频压缩比 4），所以一对至多 256 token；`video-max-tokens` 对它不适用。存储时转了方向的片段（如手机的竖拍片段）按直立读取。音频不读。

解码使用机器上的 FFmpeg 6、7、8 或 9（见[平台](platforms.md#视频用的-ffmpeg)）。启动时服务器打印 `video  on, FFmpeg 8 (...)`，或带原因的 `video  off`，此后视频会以该原因被拒绝。视频可以大到 1 GiB，装在持得下整个视频的容器里（MP4/MOV、Matroska/WebM、AVI、MPEG-PS/TS、Ogg、FLV、WMV、MXF、裸 H.264/HEVC/AV1 及类似）；播放列表、清单与脚本被拒绝。

Qwen3.8-Flash-Next 的帧在编码器的 GPU 上用 NVDEC 解码（H.264、HEVC、AV1、VP9 及 FFmpeg 的 NVDEC 支持的更老编码）；NVDEC 拒绝的流在 CPU 上解码，像素相同。Qwen3.8-27B 的帧总在 CPU 上解码。用 `dynamic` 时，无回复在跑的情况下专家缓存把 NVDEC 解码所需的内存借给它；有回复在跑时视频在 CPU 上解码，回复继续生成直到帧编码完成。对同一视频的下一个问题，无论在同一聊天还是新聊天，都从已读过的视频开始。