# 配置参考

> 译自 [docs/configuration/index.md](../../docs/configuration/index.md)｜基线 commit `cf67a365`（2027-01-02 随上游 main 重译）｜2026-12-12 译｜[索引与约定](../INDEX.md)

所有设置：服务器选项、引擎参数与采样字段。对速度与精度的影响：[运行](../running.md)、[精度](../precision/index.md)。

- [设置的给出方式](#设置的给出方式) · [自动设置](#自动设置) · [服务器](#服务器) · [模型与 GPU](#模型与-gpu)
- [上下文与 KV 缓存](#上下文与-kv-缓存) · [专家缓存与内存](#专家缓存与内存) · [提示词处理](#提示词处理) · [草稿](#草稿)
- [槽](#槽) · [对话缓存](#对话缓存) · [视觉](#视觉) · [适配器与控制向量](#适配器与控制向量) · [Responses 输出中的思考](#responses-输出中的思考) · [导入的 Responses 历史](#导入的-responses-历史)
- 分页：[模型与路由](models.md)、[适配器](adapters.md)、[采样](sampling.md)、[自适应层级](adaptive.md)、[冻结层级与可复现模式](placement.md)、[示例](examples.md)、[检查配置文件](config-check.md)、[doctor 的 JSON 报告](doctor-json.md)、[诊断](diagnostics.md)（诊断与测量参数、`basalt-bench`、`basalt-plan`、环境变量）

## 设置的给出方式

```sh
bin/basalt serve --config basalt_config.json [options]
bin/basalt serve MODEL.basalt [--python PY] [options]
```

- **服务器选项**（Python 服务器）：模型、地址、端口、槽、视觉、日志。命令行上写作 `--name value`。
- **引擎参数**（`bin/basalt --help`）：上下文、KV、专家缓存、预填充、投机。像任何参数一样给出；服务器按序传递并询问引擎接受哪些。

配置文件是一个 JSON 对象。引号字符串之外，`//` 开始一条注释直到行尾。
`models` 列出模型；`engine` 适用于接受它的每个模型；`server` 为全体共享：

```json
{ "version": 2, "models": [{ "model": "model.basalt", "kv": "int8" }],
  "engine": { "resident-experts": true }, "server": { "port": 8080 } }
```

- 设置在配置文件中的位置："server" 即 `server` 块；"entry or engine" 指模型条目或顶层 `engine` 块，为每个条目没有自设该值的模型设定它；"entry only" 仅指模型条目。
- 下表各行中的 **Flash-Next** 指 `qwen4exp` 引擎，它也运行 Qwen4-35B-A3B：Flash-Next 的行同时适用于两者，除非它为某一方点名单独的值。
- 键是去掉横杠的参数名。开关取 `true`。可重复的选项（`allowed-host`、`cors-origin`、`image-url-host`、`image-dir`）接受列表。`model` 的路径相对于文件。
- 数字是严格的。整数参数或配置值只接受整数：`8k`、`1e9`、`0x10` 与 `32768.0` 都被拒绝，报错为 `--X needs an integer within range`。实数参数拒绝 `nan` 与 `inf`。
- [`basalt_config.schema.json`](../../docs/configuration/basalt_config.schema.json) 是该文件的 JSON Schema：每个块的键与每个值的类型，供编辑器做补全与检查。服务器自己对值的检查仍归服务器。
- 点名了所属模型（仅 Flash-Next、仅 DeepSeek……）的行，在别的模型的条目里或命令行上会停止启动；在顶层 `engine` 里则对该模型略去，并有一行启动日志（[启动时检查](models.md#启动时检查)）。
- 优先级：命令行，然后配置文件，然后默认值；`--model` 与 `--alias` 不与 `--config` 同用（其条目已指名模型）。
  错误的块或未知名字会停止启动。`api-key` 与 `api-key-file` 不能进文件。
- 默认值是不需要了解机器就能使用的最快设置。会改变输出或内存的键（8,192 上下文、fp16 KV）留给你来设。

## 自动设置

省略时，引擎自行选择 `peer-exclusive`、`resident`（`resident-budget-gib`）、`pool-affinity` 与 `pool-workers`。给定的值永远优先。它打印一行 `[server] auto`，其中 `ram-experts` 是 `resident` 的量（持在 RAM 中的专家，不是整个模型）：

| 设置 | 规则 |
| --- | --- |
| `peer-exclusive` | 仅 Flash-Next。仅在有副卡、且完整专家套装放不进空闲 RAM 而去掉副卡份额后放得下时才开 |
| `resident` | 仅 Flash-Next。高于安全下限的空闲 RAM，上限为 GPU 不持有的专家。Windows 与 WSL2 上，副本页锁定时，它的整个 arena（专家、自适应交换的空位与提示词路径的出借区）还被限制在机器总 RAM 的 45%：上限先装最热的专家，且当上限容得下整个专家集时在上限剩下的部分里保留出借区 |
| `pool-affinity` | `auto` |
| `pool-workers` | 物理核数减主机线程；混合 CPU 上为 P 核减一再加 E 核（Linux 内核列出的低功耗 E 核不分配工作线程），在八分之一的逻辑 CPU（至少两个）不会保持空闲的地方再减去；非混合 SMT CPU 上为物理工作核加半个 SMT 兄弟（在主机线程之外留至少两个逻辑处理器）。最初几个解码窗口拿该数对较小的数（混合上为半 E 核，SMT 上为物理工作核）实测并留更快者（一行 info 点名；Inkling 2 Mini 不做实测、直接跑较小的数） |

在 WSL2 上，客户机可以把所有 CPU 暴露为一类、每核一线程。至少 12 个工作核放得下且 CPU 配额不减计数时，自动池还会实测该数向下取整的三分之二。设任一 pool 选项跳过此比较。Inkling 2 Mini 在这些客户机上保持初始计数，因为它的池不实测解码批。

混合或非混合 SMT CPU 上既未给 `pool-workers` 也未给 `pool-affinity` 时，池在最初的解码窗口上给两个数计时：混合上为 P 核减一再加半 E 核对全部 E 核（第二个数在主机线程之外留出八分之一的逻辑 CPU，至少两个，因此在无 SMT 的混合 CPU 上更低——8 个 P 核与 16 个 E 核上为 20——但绝不低于第一个），或非混合 SMT 上为物理工作核对加上半个 SMT 兄弟（在主机线程之外留至少两个逻辑处理器，受 cgroup 配额钳制）；两者相等时什么都不实测。留更快的那个；差距在 2% 以内留较小的数。给定的 `pool-workers` 跳过实测、直接跑该数。实测只比较这两个数，不试它们之间的数；某些 CPU 上两者之间的数更快，因此那种情况下用 `basalt-bench` 试几个 `--pool-workers` 值可能是值得的。

## 服务器

命令行为 `--name`；Where 列说明哪个配置块接受它。

<!-- flag rows: server engine -->
| 设置 | Where | 类型、取值 | 默认 | 作用 |
| --- | --- | --- | --- | --- |
| `model` | entry only | 路径 | 必需 | `.basalt` 文件：权重、分词器、聊天模板、草稿器、视觉投影器与默认采样。 |
| `alias` | entry only | 字符串 | 文件中的名字 | API 报告的模型名。 |
| `host` | server | 地址 | `127.0.0.1` | 监听地址。`0.0.0.0` 服务整个网络；绝不于无 `api-key` 时使用。 |
| `port` | server | 整数 | `8080` | TCP 端口。 |
| `listen-fd` | server | 整数 | 无 | 在该描述符上已打开的监听 TCP 套接字上服务（systemd 套接字激活传入 `3`），而不是绑定 `host` 与 `port`。其他任何值都会停止启动。`web-port` 仍绑定自己的端口。仅 Linux。 |
| `pool-spread` | server | 开关 | 关 | 在请求池里，没有会话 ID 的请求先按负载路由（有空位且没在读提示词的副本优先），提示词前缀匹配作平局裁决。 |
| `web-host` | server | 地址 | `127.0.0.1` | 页面的监听地址。需要 `web-port`。 |
| `web-port` | server | 整数，非 `port` | 无（单端口） | 页面独占的端口。页面、其数据、`/status` 与模型控制监听在 `web-host`/`web-port`，客户端 API（`/v1/*`、Anthropic、Kobold、`/metrics`）监听在 `host`/`port`；每方对另一方的路由答 404，`/health` 两边都答，`api-key` 守护两边。省略时：一个端口服务一切。[运行](../running.md#页面独占端口--web-port) |
| `api-key` | 命令行 | 字符串 | 无 | 在 `/v1/*` 上要求该 key（`Authorization: Bearer` 或 `x-api-key`）。仅命令行。 |
| `api-key-file` | 命令行 | 路径 | 无 | 从该文件第一行读取 key，使其不进程列表。不与 `api-key` 同用。仅命令行。 |
| `allowed-host` | server | 字符串，可重复 | 无 | 同时应答此 `Host` 名；`"*"` 关闭该检查。 |
| `cors-origin` | server | 字符串，可重复 | 无 | 允许此来源的网页调用 `/v1/*`。 |
| `max-output-tokens` | entry or engine | 整数 | `0` | 限制每个请求或流式输入分块生成的 token 数。未设限制时用此上限与剩余上下文中较小的那个。零关闭该上限。 |
| `fit-max-tokens` | entry or engine | 开关 | 关 | 把 `max_tokens` 钳到剩余上下文，而不是回 400。 |
| `open` | server | 开关 | 关 | 就绪时打开网页。 |
| `lazy` | server | 开关 | 关 | 启动时不加载；第一个请求时加载。丢弃 sidecar 编码器。 |
| `idle-unload` | entry or engine | 秒 | 关 | 空闲此时长后卸载。为别的程序释放显存。 |
| `idle-sleep` | entry or engine | 秒 | 关 | 空闲此时长后休眠：显存释放、RAM 保留、数秒唤醒。仅 Linux。[运行](../running.md#休眠--idle-sleep) |
| `model-cache-mib` | server | MiB | 关 | 把路由切换离开的模型驻留在 RAM，全部驻留模型合计至多这么多 MiB（最久未用的先出），切回时是一次 RAM 拷贝而非 SSD 加载。需多个模型且仅 Linux。[模型](models.md#在-ram-中驻留模型) |
| `max-loaded-models` | server | 整数，至少 1 | `1` | 同时加载的最多模型数。已加载模型的请求立即运行；其他模型的请求把它加载，先结束它那些卡上的模型，数目满时结束最久未用的空闲模型。两个加载的模型从不共享一张卡。[模型](models.md#同时加载多个模型) |
| `max-queue` | server | 整数 | 关 | 等待其模型轮到它的最多请求数；再多一个得 429 与 `Retry-After`。[模型](models.md#队列限制) |
| `queue-timeout` | server | 秒 | 关 | 一个请求等待其模型轮到它的最长时间；随后它得 503 与 `Retry-After`。[模型](models.md#队列限制) |
| `min-free-vram-mib` | entry or engine | 整数 | 关 | 仅当空闲显存达到该量才加载未加载的模型；否则 503。 |
| `grammar` | entry or engine | 开关（`--no-grammar`） | 开 | 在引擎内把工具调用与 JSON 格式（`json_object`、`json_schema`）约束到其 schema。没有它，其他 JSON 格式被 400 拒绝。 |
| `script-filter` | entry or engine | `off`、`auto`、`ban-cjk`、`ban-latin` | off | 在 `--serve` 中抑制跨语言文字泄漏（CJK、谚文、假名、西里尔、泰文、阿拉伯、希伯来、天城文），且不触碰未命中的热路径（命中会花一次掩码重绘）：`auto` 对系统/最近用户轮中不存在的文字施加 `-10` logit 惩罚并带自适应解锁。聊天模板把最近用户的文本直接放在轮标记或用户角色之后时，形如 `Translate this sentence into Japanese.` 的居首英文指令也从第一个 token 起允许目标文字。识别出的目标为日语、中文、韩语、俄语、泰语、阿拉伯语、希伯来语与印地语。`ban-cjk` 即使面对中文/韩文提示词也硬禁（`-inf`）CJK/谚文；`ban-latin` 让行内代码与代码围栏内的拉丁文保持不变。可按请求经 `script_filter` 覆盖。 |
| `max-payload-mib` | server | MiB | `256` | 服务器读取的最大请求体；更大的得 413。 |
| `health-loading` | server | `200` 或 `503` | `200` | 模型加载期间（启动加载、切换、唤醒）`GET /health` 的应答：`200` 回 200 带 `"loaded": false` 与加载百分比；`503` 回 503 带同样字段加 `progress`（0..1）与 `message`，供把任何 200 当作就绪的前置代理使用。 |
| `debug` | server | 开关 | 关 | 每请求一行日志，及模型原始文本。 |
| `request-lines` | server | 开关 | 关 | 在 stdout 回显每请求摘要。 |
| `log-colors` | server | `auto`、`on` 或 `off` | `auto` | 服务器控制台日志中的 ANSI 颜色：`auto` 给终端上色，除非设了 `TERM=dumb` 或 `NO_COLOR`；`on` 总是上色；`off` 关闭颜色。覆盖 `BASALT_LOG_COLORS`。 |
| `gbnf-grammar` | server | `on`、`off` | off | `on`：任何生成 API 上的请求可用其自己的 `grammar`（GBNF）或 `grammar_schema`（JSON schema）约束文本；off：这样的请求得 400。两种情况下工具与响应格式的文法都用 `grammar` 的。[采样](sampling.md#可选采样器与原始文法) |
| `more-samplers` | server | `on`、`off` | off | `on`：请求可设 `tfs`、`typical`、`top_a`、`xtc_*`、`dynatemp_*` 与 `smoothing_*`（它们需要 `top_k` 1 到 64）；off：这样的请求得 400。[采样](sampling.md#可选采样器与原始文法) |
| `session-headers` | server | 逗号分隔的头名 | 无 | 在内置列表（`x-opencode-session-id`、`x-session-id`、`x-claude-code-session-id` 等）之前优先读取的请求会话 id HTTP 头；请求体的 `session_id` 最后。该 id 选出持有对话的槽。 |
| `force-call-on-reopen` | server | 开关 | 关 | 对按块思考的模型：提供了工具且它在未说任何内容、未调用任何工具前先开第二个思考块时，关闭该块并强制一次调用，如同 `tool_choice` 为 `required`。关：由模型决定。 |
| `temperature`、`top-p`、`top-k`、`min-p`、`presence-penalty`、`frequency-penalty`、`repetition-penalty`、`penalty-last-n`、`seed` | entry or engine | number（`top-k`、`penalty-last-n`、`seed`：integer） | 模型文件的 `sampling`，否则引擎的 | 请求省略该字段时的默认。见[采样](sampling.md)。 |
| `tfs`、`typical`、`top-a`、`xtc-threshold`、`xtc-probability`、`dynatemp-min`、`dynatemp-max`、`dynatemp-exponent`、`smoothing-factor`、`smoothing-curve` | server | number | 模型文件的 `sampling`，否则关 | 请求省略该字段时的默认；其采样器被打开时需要 `more-samplers` `on`。取值范围：[采样](sampling.md)。 |
| `thinking-temperature` | server | number >= 0 | 模型文件的 `sampling`，否则关 | 请求省略该字段时的默认 `thinking_temperature`：思考块的 temperature；`temperature` 在 `</think>` 之后生效。见[采样](sampling.md)。 |
| `reasoning-effort` | entry or engine | `none`、`low`、`medium`、`high`、`xhigh` 或 `max` | 未设（模板默认） | 未指名档位、思考开关或预算的请求的推理档位。见[采样](sampling.md)。 |
| `terse` | entry or engine | 开关 | 关 | 为未设 `chat_template_kwargs.terse` 的请求把 Qwen Sharp 简短块追加到提示词；请求自己的值优先。仅 Qwen4。见[采样](sampling.md)。 |
| `reasoning-budget-tokens` | entry or engine | 整数 | `0` | 未指名预算的请求的思考预算。请求自己的值优先。 |
| `reasoning-wrap-up` | entry or engine | `model` 或 `bare` | `model` | 到达思考预算时，`bare` 只写闭合标记。`model` 在可用且放得下时加上模型的收尾句。见[采样](sampling.md#思考)。 |
| `thinking-loop-tokens` | entry or engine | 整数 | `256` | 一个 token 连续重复此时数、或一段至多 64 token 的文字逐字重复超过此时数且至少 8 次时结束思考；`0` 关闭。 |
| `thinking-max-codeblocks` | entry or engine | 整数 | `0` | 思考写满此时数的围栏代码块（` ``` `）即结束；`0` 关闭（例如 `6` 到 `8`）。 |
| `answer-room` | entry or engine | `auto` 或整数 | `auto` | 为关闭思考与回答保留的输出 token：`auto`，或固定数（`0`：不保留）。见[采样](sampling.md#思考)。 |
| `config` | 命令行 | 路径 | 无 | 配置文件。仅命令行。 |
| `totals-file` | server | 路径、`none` 或 `off` | 配置旁的 `<config>.totals.json`；多模型时 `<config>.totals.<model>.json`（模型名小写，只留字母、数字与点） | 跨重启保存请求与 token 计数的文件。`none` 或 `off`：不保存。既无配置文件又无 `totals-file` 时也不保存。 |
| `totals-reset` | server | 开关 | 关 | 从零开始累计：当前文件移为 `.prev.json`。 |
| `cost-in`、`cost-out` | server | 美元/百万 token，至少 0 | `0` | 每百万输入与输出 token 的价格，用于总计中的美元数字。 |
| `cost-cache-write`、`cost-cache-hit` | server | 美元/百万 token，至少 0 | `cost-in` | 每百万新写入与复用（缓存命中）输入 token 的价格。命令行给出的价格优先于总计文件中保存的；`POST /api/pricing` 在服务器运行时修改它们。 |
| `mock-engine` | server | 开关 | 关 | 用脚本化引擎代替模型运行，供客户端与测试用；不需要 `model`。 |
| `script` | server | 字符串，可重复 | 一句简短问候 | mock 引擎依次给出的回答；最后一个重复。 |
| `tokenizer` | server | 目录 | `pack/full/tokenizer` | mock 引擎的分词器（缺省时为字节分词器）。 |

### JSON Schema 模式

文法转换器支持正则表达式的子集，以 `^` 与 `$` 锚定；字符串字段的 `pattern` 成为模型必须满足的 GBNF 规则。支持：字面文本、`.`、带范围与取反的字符类（`[a-z]`、`[^0-9]`）、简写类 `\d`（`[0-9]`）、`\D`、`\w`（`[A-Za-z0-9_]`）、`\W`、`\s`（ASCII 空白：空格、制表符、LF、VT、FF、CR）与 `\S`、分组 `(...)` 与 `(?:...)`、交替 `|`，以及量词 `*`、`+`、`?`、`{m,n}`（结尾的 `?` 被接受，且由于匹配是锚定的，不改变哪些字符串通过）。转义 `\n`、`\t`、`\r`、`\\`、`\"`、`\[`、`\]`、`\-`、`\xNN`、`\uNNNN` 与 `\UNNNNNNNN` 指它们拼出的字符。简写在字符类内也有效（`[\d]` 即 `[0-9]`）。

pattern 匹配解码后的字符串值；文法规则匹配它的 JSON 编码。可打印字符原样出现；`"`、`\` 与控制字符以它们的 JSON 转义出现（`\"`、`\\`、`\t`、`\n`、`\r`、`\f`、`\b`，没有短转义的控制字符为 `\u00xx`）。因此 pattern 字符串始终留在其引号内、且始终解码为合法 JSON：`.` 与取反类吞不掉闭合引号或分隔符，原始控制字节也绝不会出现在字符串内。

不支持：单词边界断言 `\b` 与 `\B`、环视形式 `(?=`、`(?!`、`(?<=` 与 `(?<!`、pattern 内部的锚、无锚的 pattern，以及字符类内的取反简写（`\D`、`\W`、`\S`）。

转换器遇到该子集之外的 pattern 时，会为那个字段接受任何字符串，并按文法各记一次警告（`basalt grammar: warning: unsupported JSON Schema pattern ...`）。请求仍可能成功，因此 200 响应不是 pattern 被强制的证据。依赖 pattern 时请在应用中验证结果。

### Responses 请求中允许的工具

`/v1/responses` 接受 `type: "allowed_tools"` 且 `mode: "auto"` 或 `"required"` 的 `tool_choice`。
列出同一请求中声明的 function 或 custom 工具的名字与类型。
命名空间中的工具需同时给出其 `namespace` 与 `name`。服务器只向模型提供这些工具。

## 模型与 GPU

<!-- flag rows: server engine -->
| 设置 | Where | 类型、取值 | 默认 | 作用 |
| --- | --- | --- | --- | --- |
| `gpu` | entry or engine | `"0"`、`"0,1"`、`"all"` | 仅 GPU 0 | 卡，编号同 `nvidia-smi`。第一块是主卡；`all` 是按序的全部可见卡。未设置且可见多于一块卡：启动时一次警告。`basalt` 与 `basalt-bench` 也接受它。[GPUs](gpus.md) |
| `gpu-mode` | entry or engine | `"peer"`、`"split"`、`"pool"`（仅服务器）；`"tensor"`（Qwen4-35B-A3B 与 Mistral 5 Nano，两块卡） | 无 | 卡如何协同。`gpu` 指名两块及以上时必需，一块时报错。`basalt` 与 `basalt-bench` 也接受它。[GPUs](gpus.md#模式) |
| `gpu-share` | entry or engine | `"3,1"` | 按模式 | 相对份额，每卡一个正数、按 `gpu` 顺序。`basalt` 与 `basalt-bench` 也接受它。[GPUs](gpus.md#份额) |
| `peer-reserve-mib` | entry or engine | MiB 或列表 | 600 | 每个副卡在其专家与提示词缓冲之外保持空闲的显存（列表按 `gpu` 顺序每副卡一个值）。启动说副卡缓冲放不下时调高它。[GPUs](gpus.md#两块-16-gb-卡) |

## 上下文与 KV 缓存

<!-- flag rows: server engine -->
| 设置 | Where | 类型、取值 | 默认 | 作用 |
| --- | --- | --- | --- | --- |
| `max-context` | entry or engine | token | 8192 | 最长上下文。每个槽都能用到。KV 缓存随之增长。 |
| `kv` | entry or engine | Flash-Next 与 Qwen4-35B-A3B：`fp16`、`int8`、`nvfp4`、`k8v4`、`k8v5`（实验）；DeepSeek：`fp8`、`fp16`；Qwen3.8-27B：`fp16`、`int8`、`nvfp4`、`k8v5`（实验）；Qwen3.6-35B-A3B：`fp16`、`int8`、`nvfp4`、`k8v5`（实验）；Hy4-flash：`fp16`、`fp8`、`int8`（实验）、`nvfp4`（实验）、`f32`；Inkling 2 Mini：`fp16`、`fp8`、`int8`、`nvfp4`；ERNIE-5.5-Flash：`fp8`、`fp16`；Gemma 4：`fp16`、`fp8`、`nvfp4`；Mistral 5 Nano：`fp8`、`int8`；Muse Glimmer 1.5：`fp16`、`fp8`、`int8`、`nvfp4` | Flash-Next `fp16`、Qwen4-35B-A3B `fp16`、DeepSeek `fp8`、Qwen3.8-27B `fp16`、Qwen3.6-35B-A3B `fp16`、Hy4-flash `fp16`、Inkling 2 Mini `fp16`、ERNIE-5.5-Flash `fp8`、Gemma 4 `fp16`、Mistral 5 Nano `fp8`、Muse Glimmer 1.5 `fp16` | KV 存储。Qwen3.8-27B：`int8` 每位置内存约为 `fp16` 的一半，`nvfp4` 约四分之一。`nvfp4` 支持单卡、`peer` 与 `split`，不能与 `kv-resident` 组合（[指南](../models/qwen38-27b.md#内存)）。Flash-Next 与 Qwen4-35B-A3B：`int8` 显存减半（Qwen4-35B-A3B 推荐；`fp16`、`int8`、`nvfp4` 为实测值，[指南](../models/qwen4-35b-a3b.md#内存与卡)）；`nvfp4` 是旋转后的 4 位（每 16 值一个 E4M3 规模的 E2M1 码），内存约为 `int8` 的一半，常驻或流式窗口共用；`k8v4` 保持 K 为未旋转的 int8、V 存为旋转的 Q4_0（每值 4 位、每 32 值一个 fp16 规模，每单元 816 字节，对 `int8` 的 1,056）；`k8v5` 两侧都旋转、K 打包为 Q8_0、V 打包为 Q5_1（Flash-Next 每单元 928 字节，为 fp16 的 45.3%；Qwen3.8-27B 每位置 29 KiB 对 `int8` 的 33；Qwen3.6-35B-A3B 9.1 KiB 对 10.3）；`k8v4` 不与 `kv-resident` 同用，`k8v5` 把每个单元保持在一块卡上。DeepSeek：`fp8` 按模型参考舍入（FP8 窗口行、FP4 压缩行与索引键，每位置 920 字节）；`fp16` 保留未舍入值（每位置 3,200 字节）。Hy4-flash：`fp8`、`int8` 与 `nvfp4` 压缩稀疏层的潜行（INT8 与 NVFP4 为实验），`f32` 以 fp32 保留它们（`fp16` 内存的两倍）。Inkling 2 Mini：`fp8` 使全注意力缓存减半（E4M3、单位规模），`int8` 存带每 64 通道一个 fp16 规模的有符号 8 位码（每位置 18 KiB），`nvfp4` 在 8 次全注意力访问上存每 16 通道一个 E4M3 规模的 E2M1 码（每位置 10 KiB；固定滑动窗口环保持 FP8；[指南](../models/inkling2.md#内存)）。ERNIE-5.5-Flash：`fp8` 存压缩的 HCA 行（128:1）、FP8 MLA-DSA 潜行与 MXFP4 索引键（每位置约 4.5 KB，对 `fp16` 约 8.7 KB；[指南](../models/ernie55.md#内存)）。Gemma 4：`fp8` 以单位规模 E4M3 存注意力缓存（[指南](../models/gemma4.md)）。Muse Glimmer 1.5：`int8` 存带每 64 通道一个 fp16 规模的有符号 8 位码（每位置每层 272 字节，对 `fp16` 的 512），`fp8` 单位规模 E4M3，`nvfp4` 按 Meta 的配方：13 个全局层存每 16 通道一个 E4M3 规模的 E2M1 码（每位置每层 144 字节）、39 个窗口层保持 fp16（[指南](../models/museglimmer.md#内存)）。Mistral 5 Nano：`fp8` 按发布的方式存稀疏注意力的行（每 128 通道一个 2 的幂规模的 E4M3，每位置每层 528 字节），`int8` 以带每 128 通道一个规模的有符号 8 位码存同样的行。模型拒绝其他模型的值并点名接受的那些；`/v1/models` 按模型以 `kv` 列出它们（[models](models.md#请求与轮次)）。 |
| `kv-resident` | entry or engine | 单元数（Flash-Next 与 Qwen4-35B-A3B：最小 20,480；自 10 个验证行起，每行 2,056 个单元）、`host`（Hy4-flash、Mistral 5 Nano、Muse Glimmer 1.5）或 `auto`（Muse Glimmer 1.5），或 `0` | 0 | Qwen3.8-Flash-Next、Qwen4-35B-A3B 与 Qwen3.8-27B：N 个 KV 单元留在显存，其余在钉住的 RAM（Flash-Next/Qwen4-35B-A3B 上 `int8`、`k8v5` 与 `nvfp4` 槽共享批量窗口；Qwen3.8-27B 把前 N 个位置留在卡上、经总线读其余部分，[指南](../models/qwen38-27b.md#内存)）。Hy4-flash：`host` 以 NVIDIA 主机 NUMA VMM（映射进 GPU 的钉住主机 RAM）为稀疏层的潜 KV 行兜底，同时把池化的索引键与滑动窗口环留在显存；数值 N > 0 与 `auto` 被拒绝。Mistral 5 Nano：`host` 以 NVIDIA 主机 NUMA VMM（映射进 GPU 的钉住主机 RAM）而不是显存为弹性 KV 缓存单元兜底，把显存让给专家的家；数值 N > 0 与 `auto` 被拒绝。Muse Glimmer 1.5：`host` 以 NVIDIA 主机 NUMA VMM（映射进 GPU 的钉住主机 RAM）为 13 个全局层的弹性 KV 缓存单元兜底，同时把滑动窗口环留在显存；`auto` 把放得下的全局层尽量留在显存、只把溢出部分放到主机 NUMA VMM；数值 N > 0 被拒绝。 |
| `kv-disk` | entry or engine | 目录 | 无（关） | Qwen3.8-Flash-Next 与 Qwen4-35B-A3B。把流式 K/V 块以 `DIR` 里的磁盘兜底（无缓冲 `DirectFile` I/O），RAM 里只留显存常驻槽、该格式的规模表（`fp16` 与 `nvfp4` 没有，它们的规模是原样的或内联的）与一个小暂存环。支持 `--kv int8`（码 + 规模）、未量化的 `--kv fp16`（原始 FP16 块）与 `--kv nvfp4`（1152 + 1152 B 的打包块、内联 E4M3 规模在一个 4096 B 扇区里、带 1792 B 的零填充，于是每个块偏移都保持扇区对齐）。需要显式的正 `--kv-resident N`（最小 20,480；自 10 个验证行起，每行 2,056 个单元）与单条活动对话。 |
| `rope-scaling` | entry or engine | `none`、`linear`、`yarn` | 模型的，否则 `none` | Flash-Next 与 Qwen3.8-27B。扩展到训练长度之外（Qwen3.8-27B：`--max-context` 至多 262,144 x `rope-scale`）。运行期间固定，且改变每个位置的旋转、短提示词也一样（[精度](../precision/qwen38-27b.md#超过-262144-的上下文)）。 |
| `rope-scale` | entry or engine | number | 模型的，否则 1 | Flash-Next 与 Qwen3.8-27B。`linear` 与 `yarn` 的因子。 |
| `rope-freq-base`、`rope-freq-scale` | entry or engine | number | 0（模型自带） | Flash-Next 与 Qwen3.8-27B。RoPE 原始值。不了解就保持 0。 |
| `yarn-orig-ctx`、`yarn-ext-factor`、`yarn-attn-factor`、`yarn-beta-fast`、`yarn-beta-slow` | entry or engine | number | 0（模型的 262144）、auto、1、32、1 | Flash-Next 与 Qwen3.8-27B。YaRN 参数，同 llama.cpp。 |

## 专家缓存与内存

<!-- flag rows: server engine -->
| 设置 | Where | 类型、取值 | 默认 | 作用 |
| --- | --- | --- | --- | --- |
| `vram-reserve-mib` | entry or engine | MiB | 未设：各模型自带的富余（Flash-Next 700，槽过少的卡上降为 300；Qwen4-35B-A3B 544（Windows 与 WSL2 上 700，它们会页调设备内存），槽过少的卡上同样降为 300；Gemma 4、Inkling-2-Mini 与 Muse Glimmer 1.5 1 GiB；Hy4-flash 512 MiB；Mistral 5 Nano 512 MiB） | 主卡上为图、暂存与 head 保持空闲的显存。Flash-Next 与 Qwen4-35B-A3B 还会在其之外计入专家缓存加载后所取的东西（窗口缓冲与图、最初几个请求分配的），因此引擎就绪后与请求之间这些是空闲的，只有请求的暂存从中支出。给定的值在所有模型上含义相同并被保留，包括 0。唯一的例外是模型需要的下限（Linux 128 MiB、Windows 与 WSL2 256，驱动会在其以下页调；GLM 的晚加载空间可将其抬得更高）：更小的值被抬到下限，启动日志的 `VRAM reserve` 行会说明。Inkling-2-Mini 按所要求的预留定其溢出与会话尺寸，并拒绝满足不了的加载。 |
| `resident-experts` | entry or engine | 开关 | 有 profile 时开 | Qwen3.8-Flash-Next 与 Qwen4-35B-A3B。把 GPU 不持有的专家保持在页锁定的 RAM。RAM 紧张时回退为文件映射。 |
| `resident-budget-gib` | entry or engine | GiB | auto | RAM 中的专家至多 N GiB，最热优先。 |
| `mmap-experts` | entry or engine | 开关 | 关 | Qwen3.8-Flash-Next、Qwen4-35B-A3B 与 Mistral 5 Nano。用文件映射代替 RAM 副本。Mistral 5 把专家的家留在显存。在一块独立 GPU 上它可以用 16 个钉住的暂存缓冲（Nano MXFP4 约 51 MiB）从文件填充空余槽。为被提示词借走的槽补货可能推迟第一个 token 但加快解码。暂存失败时，家仍然可用。重启后的最初几轮因缺页调入而更慢，基准测试应丢弃它们。 |
| `shared-expert-arena` | entry or engine | 文件路径 | 关 | Qwen3.8-Flash-Next 与 Qwen4-35B-A3B。跨进程共享一个常驻 arena 文件（放到 `/dev/shm`）。第一个引擎填充它。随后的引擎在源文件未变时复用它。替换或修改包之后要用新的 arena 文件。 |
| `expert-profile` | entry or engine | 文件 | `data/profiles/<arch>-<layers>x<experts>.prof` | 哪些专家从显存开始。 |
| `expert-profile-save` | entry or engine | 文件 | 关 | Qwen4-35B-A3B、Flash-Next 与 DeepSeek-V4.1。退出时与请求之间保存学到的放置，供下一次启动使用。Qwen4 先排常驻专家。DeepSeek 计解码查找、只重排同一层里同样大小的专家。DeepSeek 上显式的 `--expert-profile` 在启动时优先于保存的文件。每个引擎与包用一个单独的路径。 |
| `expert-profile-save-every` | entry or engine | 分钟 | 10（`0` = 仅退出时） | 两次保存之间的最少分钟数。定期保存等最后一个活动请求结束。零为仅退出时保存。 |
| `resident-cpu-experts` | entry or engine | 开关 | 关（由 `resident-experts` 蕴含） | Qwen3.8-Flash-Next 与 Qwen4-35B-A3B。配 `mmap-experts`：把 RAM 驻留专家放在普通 RAM。 |
| `vram-elastic` | entry or engine | 开关 | 关 | 仅 Flash-Next。分段持有专家缓存，使 `POST /v1/vram` 能在请求之间借出显存（[有请求运行时排队](../running.md)）。 |
| `vram-segment-mib` | entry or engine | MiB，至少 64 | 512 | 仅 Flash-Next。`vram-elastic` 的段大小。 |
| `ple-io` | entry or engine | `direct`、`ram` | `direct` | Qwen4-35B-A3B、DeepSeek 与 Hy4-flash（有 n-gram 表的模型）。`direct`：行以 4 KiB 读取从 SSD 读，表不占自己的 RAM；`ram`：整表启动时锁在 RAM（系统给透明大页时在其上），读行更快、占 RAM。旋转磁盘需要 `ram`。在 ZFS 上，把包放在 `recordsize` 较小（如 16K）的 dataset 上：这些读取每次取整条记录，1M 条记录会拖慢提示词与解码两者。在把包复制过去之前设好；文件保留写入时的记录大小。Linux 上锁由 GPU 驱动持有，因此进程的锁内存上限（`ulimit -l`、systemd `LimitMEMLOCK`）不构成限制。 |
| `ple-row-cache` | entry or engine | 行数 | 1048576（`0` = 关） | Qwen4-35B-A3B 与 DeepSeek V4.1。`--ple-io direct` 下已取 n-gram 行的有界缓存。行大小取决于包。索引先占用每槽 8 字节；行数据随缓存填满而分配。`--ple-io ram` 则加载整表。 |
| `ple-inflight` | entry or engine | 整数，至少 1 | 256 | Qwen4-35B-A3B。`ple-io direct` 下 n-gram 表的在途 SSD 读取数。 |
| `expert-cache` | entry or engine | `auto` 或数量 | `auto` | 显存中保留的专家 blob。`auto` 取权重、会话与预留之后放得下的量。给定的数量被精确满足，否则启动以一行消息拒绝（放得下的量、空闲显存、预留）；绝不缩水。 |
| `ram-reserve-mib` | entry or engine | MiB | 2048 | 留给系统其余部分的空闲 RAM。专家层级在引擎自身主机缓冲之后取高于它的部分，服务期间的 RAM 守卫守住它。`0` 不留且关闭守卫。[内存下限](../running.md#内存下限) |
| `adapt-every` | entry or engine | 窗口 | 服务器上 1，`gpu-mode split` 下 4（`0` = 关） | Qwen3.8-Flash-Next 与 Qwen4-35B-A3B。每 N 个窗口一轮自适应。[自适应](adaptive.md) |
| `adapt-swaps` | entry or engine | 整数 | 96（`0` = 关） | Qwen3.8-Flash-Next 与 Qwen4-35B-A3B。一轮换入主 GPU 的最多专家数。[自适应](adaptive.md) |
| `peer-adapt-swaps` | entry or engine | 整数 | `adapt-swaps` | Qwen3.8-Flash-Next 与 Qwen4-35B-A3B。一轮换入副卡的最多专家数。 |
| `adapt-decay` | entry or engine | number | 0.85（`gpu-mode split` 下 0.7） | Qwen3.8-Flash-Next 与 Qwen4-35B-A3B。每轮后施加于路由计数的因子。[自适应](adaptive.md) |

## 提示词处理

<!-- flag rows: server engine -->
| 设置 | Where | 类型、取值 | 默认 | 作用 |
| --- | --- | --- | --- | --- |
| `prefill` | entry or engine | `auto`、`auto:N`（N = 8192、16384、32768 或 65536；其他的 N 向下取到其中之一，至少 8192）或 token 数 | `auto` | Flash-Next 与 Qwen4-35B-A3B。提示词分块大小。`auto` 可缩短首块以与 n-gram 读取重叠。 |
| `prefill-cpu-share` | entry or engine | 0 到 1 | 0.6 | Qwen3.8-Flash-Next 与 Qwen4-35B-A3B。流式提示词专家中由 CPU 计算的份额。固定，因此输出各次运行相同。 |
| `short-read` | entry or engine | token | 64（`0` = 关） | 仅 Flash-Next。至多 N token 的全新部分经解码窗口读取。 |
| `no-prompt-skip` | entry or engine | 开关 | 关 | 仅 DeepSeek。每一行都过每一层，最后一层到它的注意力为止。更慢；数学相同。[精度](../precision/deepseek41.md#提示词跳过) |

## 草稿

除非 `relaxed-drafting` 开启，输出与普通解码完全一致。

<!-- flag rows: server engine -->
| 设置 | Where | 类型、取值 | 默认 | 作用 |
| --- | --- | --- | --- | --- |
| `spec` | entry or engine | 整数 | 8（MTP；Mistral 5 Nano 上 4）、带 `--suffix-draft` 时 8 或带 `--suffix-draft 0` 时 6（DeepSeek DSpark / Hy4 DFly2）、16（Qwen3.8-27B、Muse Glimmer 1.5 30B；Inkling 2 Mini 带 `--suffix-draft`、带 `--suffix-draft 0` 时 8）、8（ERNIE-5.5 DSpark），其余 0 | 至多 N token 的验证窗口（Qwen3.8-27B：至多 16，UBTree drafter 下 32）。`0` 或 `1` 关闭。 |
| `drafter` | entry or engine | `dmtp`、`dflash2`、`mtp` | 单卡或与副卡并列时 `dmtp`（包里有它的 section 的话），否则 `dflash2`，再否则 `mtp` | 同时带 MTP 与 DFlash 2 块草稿器的包（Qwen4-35B-A3B）：由谁做草稿。`dmtp`：MTP 起草第一个 token，其后的其余由 DFlash 2 块起草；`dmtp` 不与层拆分或 `gpu-mode tensor` 同跑。 |
| `draft-vocab` | entry or engine | 文件或 `none` | Inkling 2 Mini：随包的 `data/draft-vocab/inkling2-dflash2.txt`；Mistral 5 Nano：随包的 `data/draft-vocab/mistral5-mtp.txt`；Qwen4-35B-A3B：包自带的 | 草稿器的 head 打分的 token 列表。Inkling 2 Mini 与 Mistral 5 Nano：id 的文本列表（DFlash 2 起草器的、MTP 块的），`none` 打全词表的分。Qwen4-35B-A3B：int32 id（转换器的 `--draft-vocab` 形式，启动时检查），替代包里的 `mtp/draft_vocab`；打全词表分的 head 拒绝它。[草稿](../models/qwen4-35b-a3b.md#草稿) |
| `draft-experts` | entry or engine | DeepSeek：32、64、96、128 或 0；ERNIE-5.5-Flash：0 到 128 | DeepSeek 32；ERNIE-5.5-Flash 按主卡的空闲显存定尺寸 | DeepSeek 与 ERNIE-5.5-Flash。DeepSeek：草稿器每阶段保留的专家数（`0` = 全部 128）。ERNIE-5.5-Flash：每阶段在主卡上缓存的热草稿专家（`0`：没有；更大的值即 128；负值即默认）。 |
| `suffix-draft` | entry or engine | token | 3（`0` = 仅草稿器） | 除 GLM、Mistral 5 Nano 与 Muse Glimmer 1.5 外的每个模型。提示词查找：从早先至少 N token 的重复填充窗口。其索引按 `max-context` 占主机 RAM：262,144 token 时每槽 64 MiB。 |
| `mtp-max-t` | entry or engine | 整数 | 0（= `spec`） | 仅 Flash-Next。限制 MTP 自己的窗口。 |
| `mtp-window` | entry or engine | 单元 | 32768（`0` = 全部） | Qwen3.8-Flash-Next 与 Qwen4-35B-A3B。MTP 草稿器关注最近 N 个单元。 |
| `relaxed-drafting` | entry or engine（`[P]`） | `true` 或 0 到 1 | 关 | 仅 Flash-Next。**改变输出。** 采样下保留模型给出概率不小于 P 的草稿。贪心、`logit_bias`、JSON 与工具调用保持精确。[精度](../precision/qwen38-flash-next.md#宽松草稿) |
| `route-tail-skip` | entry or engine（`[R]`） | `true` 或 1 到 k-1（k：该模型每 token 的被路由专家数；Flash-Next 为 1 到 9、Qwen4-35B-A3B 为 1 到 7） | 关 | Flash-Next、Qwen4-35B-A3B、DeepSeek、Hy4-flash 与 ERNIE-5.5-Flash。**改变输出。** 当 GPU 都不持有的专家在每个窗口入口中排名不高于 R 时跳过它们；单独使用时 R 为 k-1。Flash-Next 与 Qwen4-35B-A3B：需要设备 MoE 尾部。[精度](../precision/qwen38-flash-next.md#有损路由标志) |
| `route-prior` | entry or engine（`[LAMBDA]`） | `true` 或 0 到 16 | 关 | Flash-Next、Qwen4-35B-A3B、DeepSeek、Hy4-flash 与 ERNIE-5.5-Flash。**改变输出。** 给持有专家的 router scores 加 LAMBDA；单独使用时 LAMBDA 为 0.5（DeepSeek 0.1、Hy4-flash 0.01、ERNIE-5.5-Flash 0.05）。Flash-Next 与 Qwen4-35B-A3B：需要设备 MoE 尾部。[精度](../precision/qwen38-flash-next.md#有损路由标志) |

## 槽

<!-- flag rows: server engine -->
| 设置 | Where | 类型、取值 | 默认 | 作用 |
| --- | --- | --- | --- | --- |
| `max-running` | entry or engine | 1..64 | 1 | 同时运行的最多请求数，即 vLLM 的 `max_num_seqs`（[running](../running.md)）。给 1 与不设相同，所有模型皆然。批量窗口与槽的共享缓冲在启动时按其定尺寸，因此槽越多预留越多。槽来自模型的 KV 池，池在一张或多张卡上建在一条完整 `max-context` 对话旁边：放不下全部的卡拿到更少的槽（启动日志说明数量），绝不是更小的上下文。GLM 与 ERNIE 只跑一个槽并拒绝该设置。 |
| `kv-pool` | entry or engine | true、`"full"` 或 token 数 | true | 有 KV 池的模型从一个池为每个槽的单元兜底，每个槽都够到整个 `max-context`。`true`：它随对话增长与收缩。一个计数（`300000`、`"300k"`、`"1M"`）：从启动起持有这么多 token 的 KV，是一个下限；高于它时池像 `true` 一样增长与收缩。`"full"`：`max-running` 的每个槽各持有它的整个 `max-context`，全部在启动时分配、从不裁剪（`max-running` 为 1 时持有一个）。放不下的下限被拒绝，并给出放得下的最大计数。 |

设置 `max-running` 时，JSON `/metrics` 响应在每次启动时给出 `engine.batch_slots_asked` 与 `engine.batch_slots_granted`。单独的引擎授予一个请求。在请求池中，这些数字描述第一个副本，而 `live.slots.total` 统计整个池。
在 `/v1/status` 中，`concurrency.serving` 是容量，`concurrency.requested` 是请求的数量，没有显式请求时为容量。

引擎报告内存上限时，`engine.batch_slots_reason` 点名它。对于 `whole_context_slot_does_not_fit`，`batch_slots_needed_mib` 涵盖一条对话加上 `batch_slots_cuda`（启动日志的 CUDA 编号）上一个完整上下文的槽。对于 `slot_budget` 与 `slot_allocation_failed`，它只涵盖下一个槽。`batch_slots_free_mib` 给出测得的空闲内存，`batch_slots_kept_mib` 给出预算中留出的量。

## 停滞的请求

<!-- flag rows: server engine -->
| 设置 | Where | 类型、取值 | 默认 | 作用 |
| --- | --- | --- | --- | --- |
| `stall-seconds` | entry or engine | 秒 | 60（`0` = 从不） | 已服务请求的心跳（一个 token、一个提示词分块、一个验证窗口）停滞此时长即结束引擎，由服务器重新启动它，而不是让卡死的内核占着 GPU。提示词层从 SSD 读专家的包应调高：这样的层可能比一个解码步更久，默认值下它会在读取中途被结束（#1076）。 |

## 对话缓存

<!-- flag rows: server engine -->
| 设置 | Where | 类型、取值 | 默认 | 作用 |
| --- | --- | --- | --- | --- |
| `prompt-cache` | entry or engine | 整数 | 6 | 一条对话保留的检查点数，Flash-Next 上每个约 118 MB RAM。`0` 每个提示词都从头读。 |
| `checkpoint-pool-mib` | entry or engine | MiB | 4096 | 所有槽的检查点共享的页锁定 RAM，启动即持有（从不超过槽能放下的量）。池以加载后剩余的主机 RAM 为上限；Flash-Next 在其 RAM 副本之前先持有一条对话的检查点，因此槽绝不从专家手中拿 RAM。超出后最久未用的检查点离开。要求的池低于两个检查点会停止启动；RAM 上限使其低于两个时则带警告关闭，启动继续、无池。 |
| `prompt-cache-every` | entry or engine | token | `0`（关） | 单卡时，在 N token 的倍数处最多在 RAM 保留四个检查点，使被修改的消息能从修改之前继续。需要 `--prompt-cache`。Muse Glimmer 需要 2048 的倍数以对齐其提示词分块。Qwen4-exp 包（Flash-Next、Qwen4-35B-A3B）需要每个专家都在专家缓存中，且读取在检查点处被切断时舍入可能不同。 |
| `late-edit-checkpoint` | entry or engine | 开关 | 关 | 为长文本末尾附近的编辑多存一个更早的边界。需要一个槽、一个备用检查点，且没有 RAM 或磁盘对话层级。[Mistral 5 Nano](../models/mistral5.md#内存) 在已完成提示词遍历时用 1 到 256 的 `prompt-cache-root`。[Muse Glimmer](../models/museglimmer.md#内存) 在单卡、`kv-resident` 设为 `host` 且 `prompt-cache-every` 关闭时用该轮前最后一个完整分块。 |
| `prompt-cache-root` | entry or engine | token | 2048（`0` = 从不） | 系统提示词不短于此长度时在其末尾做检查点。 |
| `turn-token` | entry or engine | token id | 包自带的 | 开启一个聊天轮的 token；检查点放在它前面。 |
| `tail-role-token` | entry or engine | token id | -1（关） | 以此 token 开头的短尾随轮保留其前面的检查点。 |
| `conversation-cache-mib` | entry or engine | MiB | 0（关） | 驻留对话的 RAM 预算，含来自空闲槽的。 |
| `conversation-cache-page-lock` | entry or engine | `"on"` 或 `"off"` | on | 页锁定驻留对话的 RAM 层级。`"off"` 时该层级仍工作，OS 可以换出其页。 |
| `conversation-cache-prefault-mib` | entry or engine | MiB | 0（关） | 可选的 Qwen4 与 Mistral 5 对话驻留主机缓冲后台准备。启用时就绪与在途缓冲共享 RAM 缓存预算。 |
| `conversation-cache-slots` | entry or engine | 整数 | 4 | 普通驻留对话的上限；空闲槽在同一 RAM 预算内有自己的数量限额。 |
| `conversation-cache-min-free-mib` | entry or engine | MiB | 2560 | 驻留时保持空闲的物理 RAM。 |
| `conversation-cache-min-tokens` | entry or engine | token | 0 | 只驻留不少于此时数的对话。 |
| `conversation-idle-seconds` | entry or engine | 秒 | 0（从不） | 空闲对话这么久没有轮次后离开显存：RAM 或磁盘层级收得下就去，否则丢弃。它的单元回到 KV 池与专家缓存。当运行中的请求要它的空间时，超时而没有层级收的对话也被丢弃——没有这个设置时它留在显存里。 |
| `conversation-cache-eviction` | entry or engine | `lru` 或 `value` | `lru` | 压力下哪个驻留对话先离开 RAM 与磁盘缓存：最旧的，或按每 MiB 保留量节省的提示词读取最少的。 |
| `conversation-cache-park-mode` | entry or engine | `auto`、`stream` 或 `image` | `auto` | 停放如何到达磁盘层。`auto` 在 RAM 层放不下的图像、或 RAM 无法准入时从会话流式写出。在集成 GPU 上它也偏好流式空闲槽。`stream` 在磁盘层肯收的任何地方都流式。`image` 把整幅图像保持在 RAM 里直到写者拿到它。[运行](../running.md#磁盘上的对话--conversation-cache-disk-mib) |
| `conversation-cache-disk-mib` | entry or engine | MiB | 0（关） | 驻留对话的磁盘预算。[运行](../running.md) |
| `conversation-cache-disk-queue-mib` | entry or engine | MiB | 4096 | 排队快照（含正在写的那一个）的 RAM 上限。来自会话的直接写绕过这个上限；RAM 层放不下的停放从会话写出（`conversation-cache-park-mode`）。设 `conversation-cache-disk-mib` 为 0 可关闭磁盘缓存。[运行](../running.md#磁盘上的对话--conversation-cache-disk-mib) |
| `conversation-cache-disk-min-tokens` | entry or engine | token | 模型的下限（多为 8192） | 只把不少于此时数的对话存盘；RAM 驻留不变。 |
| `conversation-cache-dir` | entry or engine | 目录 | 模型缓存目录 | 磁盘层级的另一个目录。 |

开启 `conversation-cache-mib` 时，每个驻留对话都计入那份 RAM 预算，含空闲槽自持的。空闲槽驻留保持自己的数量限额（至多 `max-running` 与 `conversation-cache-slots` 二者中较大者）。腾空间时先丢弃保留的 K/V，再驱逐任何驻留；普通驻留先于空闲槽驻留被驱逐。大于可用 RAM 预算的镜像进不了缓存；磁盘层级可以收走它。RAM 层级关着时，空闲槽驻留仍用物理 RAM 准入地板。一条活动或空闲槽对话直接溢到磁盘时（在请求之间、休眠时或退出时），`conversation-cache-disk-queue-mib` 是图像层的上限：在 `auto` 下，受支持的会话在预捕获估计或已捕获的图像（包括向量容量）超过该上限时从会话写出，上限包括 `0`；`image` 从不流式、并跳过高于队列上限的保存。在 `/metrics` 中，`conversation.parked` 与 `conversation.bytes` 描述 RAM 层，`conversation.disk_*` 字段描述磁盘层。

在 `/metrics` 中，`conversation.bytes` 还包括保留的可分页复用缓冲。驻留日志中，"of the tier page-locked" 报告整个层级当前锁定的总量。Linux 的 `Mlocked` 与 `VmLck` 计数衡量 OS 锁定的内存，不含 CUDA 注册的主机缓冲（如专家存储）。

## 视觉

<!-- flag rows: server engine -->
| 设置 | Where | 类型、取值 | 默认 | 作用 |
| --- | --- | --- | --- | --- |
| `vision` | entry or engine | `off`、`dynamic`、`cpu`、GPU 编号 | `off` | 图像输入。GPU 编号在该卡上跑一个 sidecar（占其专家缓存的一份）。`cpu` 慢。需要带视觉投影器的模型。每图 32 MiB 与 6400 万像素。[运行](../running.md#视觉--vision) |
| `vision-exe` | entry or engine | 路径 | 无 | GPU 编号或 `cpu` `vision` 的 sidecar 编码器可执行文件。默认：引擎二进制旁的 `basalt-vision`（带引擎的后缀，Windows 上 `.exe`）。 |
| `vision-cache-mib` | entry or engine | MiB | 1024 | 每个编码器编码后的图像与视频的服务器缓存。把它抬到嵌入总尺寸之上以复用长视频。活动请求可超出该预算。0 为用后即弃。`media-cache` 开启时，已验证的字节也占 RAM。引擎句柄缓存有自己的上限。 |
| `media-cache` | entry or engine | 开关 | 关 | 配 `vision` `dynamic`：引擎支持时，之前见过的图像按引擎仍持有的嵌入发给引擎，不再重新编码。 |
| `image-url-host` | server | `HOST` 或 `HOST:PORT`，可重复 | 无 | 允许其他机器用此主机的 `http(s)` 图像 URL。[图像来源](image-sources.md) |
| `image-dir` | server | 目录，可重复 | 无 | 允许其他机器用此目录下的图像文件。[图像来源](image-sources.md) |
| `image-remote-only` | server | 开关 | 关 | 把本机的请求也当作远程。[图像来源](image-sources.md) |
| `video-max-tokens` | entry or engine | 64 到 262144 | 模型自带的视频预算，否则 8192 | 一段视频全部帧占用的图像 token 上限。视频需要 `vision` 与机器上的 FFmpeg 6、7、8 或 9。[运行](../running.md#视频) |

诊断参数：[诊断](diagnostics.md)。

## 适配器与控制向量

模型旁边的[适配器](adapters.md)，每个都是一个自己的模型名：LoRA 适配器，以及残差流上的控制向量。

<!-- flag rows: server engine -->
| 设置 | Where | 类型、取值 | 默认 | 作用 |
| --- | --- | --- | --- | --- |
| `adapter` | entry only | 文件、`{"file": FILE, "scale": S, "layers": [A, B], "mode": "add", "decode-only": true}` 或列表 | 关 | Flash-Next、Qwen4-35B-A3B、Muse Glimmer 1.5、Mistral 5 Nano、DeepSeek 4.1 与 Hy4-flash / Hy4.1-flash。模型旁边的 LoRA 适配器或控制向量；以 `base` 代替 `model` 时是一个自己的模型名（[适配器](adapters.md)）。 |

## Responses 输出中的思考

`/v1/responses` 把推理条目的思考恰好在一条通道上发送，由 `reasoning.summary` 选定：

| `reasoning.summary` | 思考以什么到达 | 事件 |
|---|---|---|
| `auto`、`concise`、`detailed` | 条目的 `summary`（一个 `summary_text` 部分）；无 `content` | `response.reasoning_summary_part.added`、`response.reasoning_summary_text.delta` / `.done`、`response.reasoning_summary_part.done` |
| 省略、`null`、`none` | 条目的 `content`（一个 `reasoning_text` 部分）；`summary` 为 `[]` | `response.reasoning_text.delta` / `.done` |

summary 通道在每个档位都携带原始思考：Basalt 不对它做摘要。Codex 请求 `auto` 并把思考显示为它的推理摘要。读取 `reasoning_text` 的客户端（开放权重服务器那样发送它）省略 `reasoning.summary`。任何其他值被拒绝（400）。在 `input` 里送回一个推理条目时它只到达提示词一次：从它的 `content`，没有则从 Basalt 自己的 `encrypted_content`，再没有则从它的 `summary`。

## 导入的 Responses 历史

`/v1/responses` 把 `agent_message` 条目里明确的 `input_text` 作为助手历史回放。Basalt 把加密部分标为不可用而不解码它们。没有可读文本的 agent 消息被跳过。若可读的对话一无所剩，就发送保留的历史或一条新的用户消息。