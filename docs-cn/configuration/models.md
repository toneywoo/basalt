# 模型与路由

> 译自 [docs/configuration/models.md](../../docs/configuration/models.md)｜基线 commit `cf67a365`（2027-01-02 随上游 main 重译）｜2026-12-12 译｜[索引与约定](../INDEX.md)

多个模型共享一台服务器。请求的 `model` 字段挑一个，同一时刻只加载一个，除非 [`max-loaded-models`](#同时加载多个模型) 允许更多。切换（swap）结束一个引擎进程并启动下一个，或者把它[驻留](#在-ram-中驻留模型)起来。

```json
{
  "version": 2,
  "engine": { "conversation-cache-disk-mib": 32768, "conversation-cache-disk-queue-mib": 16384,
              "idle-sleep": 300, "vram-reserve-mib": 500 },
  "models": [
    { "alias": "Flash-Next", "model": "flash-next.basalt", "gpu": "all", "gpu-mode": "peer", "kv": "int8", "max-context": 262144, "max-running": 4,
      "vision": "dynamic" },
    { "alias": "DeepSeek", "model": "deepseek.basalt", "gpu": "all", "gpu-mode": "peer", "max-context": 1048576, "vision": "dynamic",
      "conversation-cache-disk-queue-mib": 4096 }
  ],
  "server": { "host": "127.0.0.1", "port": 8080 }
}
```

- `models`：每个条目有 `model`（相对于配置文件）与可选的 `alias`，即 API 报告的名字。以 `base` 代替 `model` 的条目是另一条目模型上的[适配器](adapters.md)，用自己的一个名字。
- `engine`：适用于接受它的每个模型。条目自己的值优先。这里两个模型都有 32 GiB 的磁盘预算：Flash Next 继承 16 GiB 的[写队列](../running.md#磁盘上的对话--conversation-cache-disk-mib)上限，DeepSeek 用 4 GiB 覆盖它。
- `server`：整台服务器共享：`host`、`port`、`listen-fd`、`web-host`、`web-port`、`allowed-host`、`cors-origin`、`image-url-host`、`image-dir`、`image-remote-only`、`max-payload-mib`、`model-cache-mib`、`max-loaded-models`、`max-queue`、`queue-timeout`、`lazy`、`open`、`debug`、`request-lines`。
- 条目接受引擎 flag 及这些服务器选项：`gpu`、`vision`、`max-running`、`kv-pool`、`idle-sleep`、`idle-unload`、`min-free-vram-mib`、`max-output-tokens`、`fit-max-tokens`、`grammar`、`video-max-tokens`、推理设置与采样默认值。
- `version` 为 `2`。旧形状的文件（没有 `models`）会被拒绝。
- 命令行对每个模型都优先。

## 启动时检查

每个条目在加载任何东西之前按引擎自己的规则检查：

| | 模型条目或命令行 | 顶层 `engine` |
|---|---|---|
| 模型没有的 flag | 停止启动 | 对该模型略去；启动行会说明 |
| 模型拒绝的值（`max-context` 超过其上限） | 停止启动 | 停止启动 |
| 未知名字 | 停止启动 | 停止启动 |

`kv` 接受各模型自己的值（DeepSeek 为 `fp8` 或 `fp16`）；别的值会停止启动并点名模型接受的值。两个相同的别名，或共享同一缓存目录的两个条目，同样停止启动。

仅凭配置就能判定的问题（文件不合法、模型文件缺失、端口被占）最先检查并立即退出。随后服务器开始监听，需要问引擎的检查在后台进行，所有模型同时查。模型检查完成之前，`/v1/models` 按配置列出它、状态为 `starting`，`/v1/status` 带一个 `startup` 对象（`state`、`total`、`checked`、`failed`），页面显示已检查的模型数。请求一个尚未检查完的模型会等它，最多一分钟，然后收到带 `Retry-After` 的 503。检查失败的模型被略去：日志点名它，列表中以 `failed` 加原因示人，对它的请求收到带该原因的 503，其余模型照常服务。只有当没有任何模型通过时，服务器才以状态码 2 退出。上表说明了哪些检查会停掉一个模型。

## 请求与轮次

在所有 API 上，请求的 `model` 是别名或文件名。模型或适配器别名优先于匹配的文件名，即使那个条目仍在启动或检查失败。从包里读出的名字与别名冲突时，给那个包它自己的别名。包的检查完成后它自己的名字优先于其他文件名；启动期间用显式别名稳定路由。有多个名字时，聊天请求必须指名模型。只有一个名字时，聊天请求可以省略 `model`、传 null 或用不同的非空白名字。`/v1/models` 显示 `starting`、`loaded`、`loading`、`unloaded` 或 `failed`。已检查模型的那一行还给出其上下文 `context_length`（在 `meta.n_ctx` 旁）与其模板接受的推理档位 `reasoning.supported_efforts`，这两个字段沿用 OpenRouter /models 的形状：档位从高到低排列、`none`（关思考）在最后，因此已在解析 OpenRouter 列表的客户端可以照读。档位从模型自己的模板读出：渲染结果相同的客户端档位算一个等级、是客户端档位时以方言自己的档位名命名（Qwen4 的行列 `xhigh`、`high`、`low`、`none`，Muse Glimmer 1.5 的行列 `xhigh`、`high`、`medium`、`low`、`none`，ERNIE 5.5 的行列 `high`、`medium`、`low`、`none`；`max` 这样的别名档位与 Qwen4 的 `medium` 在请求里仍被接受）；`minimal` 只在模板有那个等级时列出。`reasoning.default_effort` 是不点名 effort 的请求得到的等级：所列档位之一（设了 `--reasoning-effort` 就用它、否则用模板自己的默认），思考默认关时为 `none`，没有 effort 等级的模型为 `null`（它唯一的档位是 `none`）。模型为 `kv` 接受的 KV 缓存格式是该行的 `kv` 对象：`supported` 列出它们、默认值在最前，`default` 点名默认值，`experimental` 列出其中属实验性的受支持格式（没有则为空），例如 `"kv": {"supported": ["fp16", "int8", "k8v5"], "default": "fp16", "experimental": ["k8v5"]}`。不接受 `kv` 的模型没有这个字段。每个模型在引擎里声明一次它的列表，[配置表](index.md#上下文与-kv-缓存)的 `kv` 行与之相符。尚未检查的模型行只带配置里的上下文。

已加载的引擎报告的弹性 KV 容量小于一个上下文时，它的模型行还显示 `elastic_kv_ceiling`（以 token 计）。这是所有会话共享的池，不是留给一个请求的空间。对那个模型 `/health` 加上 `context_limited: true`，而不改变就绪状态。副本池或未知的上限不出现这两个字段。上限可能在引擎运行时改变。`context_length` 与 `max_context` 保持它们配置的值。

客户端会等过切换，不会因此收到 503。流式响应在等待期间每 10 秒发送 keep-alive 注释。

- 对已加载模型的请求在没有等待者时立即运行。一旦有对别的模型的请求在等，后到的请求排在它后面。
- 队首决定下一个模型；其切换在运行中的请求结束后开始。该模型一口气接走当时为它排队的所有请求，作为一个批次。
- [同时加载多个模型](#同时加载多个模型)时，一个请求只排在需要它的模型离开的请求后面。
- 加载失败对其批次回一个点名该模型的 503，队列继续。引擎在 `READY` 之前退出且对那次尝试没有有用的日志行时，服务器在其可用时报告退出状态。swap 至多两次加载尝试。只有一个模型时，启动加载失败会结束服务器。

## 同时加载多个模型

`max-loaded-models`（server 段或命令行，默认 `1`）是同时加载的最多模型数。

```json
{
  "version": 2,
  "models": [
    { "alias": "Qwen4", "model": "qwen4-35b-a3b.basalt", "gpu": "0" },
    { "alias": "Gemma", "model": "gemma-4-31b.basalt", "gpu": "1" },
    { "alias": "Qwen3.6", "model": "qwen3.6-35b-a3b.basalt", "gpu": "0" }
  ],
  "server": { "max-loaded-models": 2 }
}
```

- 对已加载模型的请求立即运行，无论其他模型在做什么，加载也算。
- 对未加载模型的请求把它加载。它任何一张卡上的模型先结束（或[驻留](#在-ram-中驻留模型)）。数目仍然满时，最久未用的空闲模型也结束。忙碌的模型绝不在请求中途被结束：必须走一个时，它运行中的请求先结束，它的
  新请求排在需要它离开的那个请求后面。
- 两个加载的模型从不共享一张卡，因为没有任何引擎设置封顶一个引擎拿一张卡显存的多少：第二个引擎会拿走第一个
  为其请求需要的空间。一个模型的卡是它的 `gpu` 卡（`pool` 的每张卡）与一块带编号的 `vision` 卡。设置高于
  `1` 而没有两个模型各在一批卡上会停止启动；合法配置下仍有模型共享一张卡时，启动记注不能同载的对。
  `min-free-vram-mib` 对每次加载仍然适用。
- 一次只加载一个模型；其余的在此之间服务。控制台为结束 `A` 的加载打印 `[server] swap A -> C (1 waiting)`，
  为不结束任何东西的加载打印 `[server] loading C`。
- `/v1/models` 显示每个模型自己的 `status`、`running`（其被准予的请求，运行中或等槽）与 `queued`
  （其等待切换的请求）。`/health`、`/v1/status` 与 `/metrics` 加上 `loaded_models`，从最久未用到最近
  使用的已加载模型；`/health` 的其余部分描述最后使用的模型。
- `/metrics` 描述最后使用的模型，其 `live.tok_s` 是全部已加载模型加在一起的生成速率（如同一个池的是其
  副本之和）；`/metrics?model=NAME` 只给那个模型。控制台的解码数字是加在一起的那个。Prometheus 序列
  仍是一个模型一条。两个及以上加载时，`/metrics` 加上 `live.models`（每个已加载模型的 `state`、`tok_s`、
  `generated` 与 `elapsed_s`）与 `loaded_requests`（它们最近的请求，最新在前，各带其 `model`）：控制台的
  Requests 表为每个在生成的模型显示一行 Running，外加一个 Model 列。
- 带 `{}` 的 `POST /sleep` 与 `POST /wake` 一次拿走并交回全部已加载模型的卡。带 `{"model": NAME}` 时它们
  只让那个模型休眠或唤醒，如 `idle-sleep` 所做：它的下一个请求将其唤醒，其余的继续服务（见
  [运行](../running.md#单个模型带-model-name-的-post-sleep-与-post-wake)）。`POST /v1/vram` 把预留应用到每个
  已加载的模型；它的应答是最后使用的模型那个，每个已加载模型的在 `models` 里。
- `idle-sleep` 与 `idle-unload` 对每个模型各自适用。`POST /v1/unload` 结束它点名的模型，保留其余的。

## 队列限制

等待其模型轮到它的请求默认无限排队：为一次切换、为一个必须先结束的模型、或为一个已经跑着它
`max-running` 个请求（默认一个）的模型的可用槽。设有任一限额时，三种等待都在同一个队列里、
先到先服务：

- `max-queue`（server 段或命令行）是等待的最多请求数。再多一个立即得到 `429` 与 `Retry-After`。
- `queue-timeout` 是一个请求等待的最多秒数。随后它离开队列，得到 `503` 与 `Retry-After`。已经收到
  keep-alive 注释的流式请求改为以一个错误事件结束。
- 等一次切换、然后又等一个槽的请求只等一次：它在队列里占一个位置，它的秒数从它到达起算。
  已经开始的请求绝不被任一限额结束。
- 错误是 OpenAI 的形状（`"code": "rate_limit_exceeded"` 或 `"queue_timeout"`），`/v1/messages` 上则是
  Anthropic 的（`rate_limit_error` 或 `overloaded_error`）。控制台打印 `[server] queue    full: ...` 或
  `[server] queue    timeout: ...`。
- `/v1/status` 与 `/metrics` 显示 `queue_limits`（限额、等待的请求、每个限额应答过的请求数），以及
  Prometheus 输出 `basalt_queue_refused_total{reason="full"|"timeout"}`。

请求强制工具调用时，即便两个限额都关着，思考与做出该调用也算作一轮。
随后的请求可以用其他空闲槽，但不能在两遍之间占据那一轮的位置。

## 切换保留什么

| | 跨切换 |
|---|---|
| 磁盘上的对话 | 保留在各自模型的目录里 |
| RAM 与槽中的对话 | 开启 `conversation-cache-disk-mib` 时退出写盘；否则丢失 |
| 休眠中的引擎 | 下一个对它的请求将其唤醒 |
| `POST /v1/vram` | 机器的；对每个能调整其层级的模型生效 |
| 指标 | 按模型（`GET /metrics?model=NAME`） |

`POST /v1/load` 带 `{"model": NAME}` 抢在请求之前切换。`/health` 与 `/metrics` 显示切换进度。控制台打印 `[server] swap: Flash-Next -> DeepSeek, 2 waiting`。

## 在 RAM 中驻留模型

`model-cache-mib`（server 段或命令行，默认关）把路由切换离开的模型留在 RAM 中。其引擎按 `idle-sleep` 的方式放入休眠：显存释放，进程、专家的 RAM 副本与对话保留，驱动把其余 GPU 状态持在 RAM 中。它的下一轮将其唤醒——一次 RAM 到显存的拷贝代替从 SSD 的加载，状态与之前相同。切换为它驻留的模型付费（驱动把其 GPU 状态拷到 RAM），也为被唤醒的模型付费（拷回），因此驻留对加载慢的模型收益最大（比如有许多专家要读的），对快盘几秒就能加载的模型收益很小。预算计算的是每个驻留模型在 RAM 中持有的量（其进程与驱动搬走的 GPU 状态），不是其文件大小。

- 状态放得下时，切换驻留它离开的模型：在预算之内、状态持住后仍有 8 GiB RAM 空闲（与 `idle-sleep` 相同）、且高于下限（任何模型的最大 `ram-reserve-mib` 加 1 GiB）。否则该模型按没有此设置的方式结束，控制台说明原因（`not parked: ...`）。
- 驻留模型超出预算时，最久未用的先结束。单独就超过预算的模型绝不驻留。
- 有模型驻留期间，服务器每 2 秒检查可用 RAM；低于下限时结束最久未用的那个（`unparked ...`）。引擎自己的 RAM 守卫随后无需为驻留者出手。
- 结束驻留模型会丢掉其只在 RAM 中的对话；磁盘上的（`conversation-cache-disk-mib`）保留。随服务器一起被停掉的驻留模型像引擎退出时那样写出其磁盘对话。
- 驻留占用的 RAM 对已加载模型不算空闲：引擎加载时按当时的空闲量确定其 RAM 层级大小。
- 它需要两个及以上的模型。Windows（以及任何驱动无法挂起进程的机器）在启动时拒绝该设置（`idle-sleep` 在那里只是警告）。启动会打印 `parking`；开启时 `/v1/models` 为每个模型显示 `parked_mib`。