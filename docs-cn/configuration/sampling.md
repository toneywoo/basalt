# 采样与思考

> 译自 [docs/configuration/sampling.md](../../docs/configuration/sampling.md)｜基线 commit `cf67a365`（2027-01-02 随上游 main 重译）｜2026-12-12 译｜[索引与约定](../INDEX.md)

请求的采样字段优先。请求省略的字段依次取：同名的服务器选项、模型文件的 `sampling` 默认值、引擎的默认值。贪心请求（`temperature` 为 0）不受这些默认值影响，只受自己的影响。`/props` 报告实际生效的值。越界的值是 400 并点名该字段。

提高 `repetition_penalty` 后若采样回复漂向无关语言或不连贯文本，试 `top_p=0.95` 或 `top_k=40`。惩罚最近的 token 会给不太可能的 token 留下更多概率。`top_k`、`top_p` 与 `min_p` 三者全关而默认值抬高惩罚时服务器会警告。请求的覆盖仍然优先。

| 字段 | 类型、取值 | 作用 |
| --- | --- | --- |
| `temperature` | number >= 0 | `0` 为贪心。贪心请求在其他任何设置下都保持精确。 |
| `logit_bias` | token ID 映射到 -100 到 100 的数 | 在惩罚与采样前加偏置。`{"123": -100}` 禁 token 123。在 Qwen4、Flash-Next 与 Gemma 4 上每个请求保持自己的映射，即便多个请求一起解码。 |
| `top_p` | (0, 1] | 保留达到该概率的最小集合。`1` 为关。 |
| `top_k` | integer >= -1 | 保留最可能的 K 个 token。`0` 或 `-1` 为关。 |
| `min_p` | [0, 1] | 丢弃低于最高 token 概率乘以 `min_p` 的 token。 |
| `repetition_penalty` | > 0 | 对窗口内 token 的乘性惩罚。`1` 为关。 |
| `presence_penalty`、`frequency_penalty` | number | 平坦惩罚与计数惩罚。`0` 为关。 |
| `penalty_last_n` | 0..4096 | 惩罚作用的窗口（默认 64）。 |
| `seed` | integer | 在 Qwen3.8-27B 上固定抽取、得到可复现的采样回复；在 Flash-Next 上，同一会话历史（同样的请求按同样的顺序、逐个到达）下带相同种子的请求各次运行重复（见[自适应层级](adaptive.md)）。不设种子时，带块状草稿器模型（Qwen3.8-27B）上 `top_k` 为 1..64 的请求会抽取其草稿并按投机采样保留（见[精度](../precision/qwen38-27b.md#带草稿的采样)）：分布相同、保留的草稿更多，但文本随之取决于草稿策略选中的窗口。 |
| `relaxed_drafting` | [0, 1] 或 `false` | 该请求的宽松草稿阈值。`false` 或 `0` 强制精确采样。 |
| `tfs` | [0, 1] | tail-free 采样（koboldcpp 的 `sample_tail_free`）：在归一化二阶导质量超过 `tfs` 处截断列表。`0` 或 `1` 为关。需要 `top_k` 1..64。 |
| `typical` | [0, 1] | 局部典型采样：保留偏移分数占据 `typical` 质量的最小 token 集合。`0` 或 `1` 为关。需要 `top_k` 1..64。 |
| `top_a` | [0, 1] | 保留 p >= `top_a` * p_max² 的 token。`0` 为关。需要 `top_k` 1..64。 |
| `xtc_probability`、`xtc_threshold` | [0, 1]、[0, 0.5] | XTC（llama.cpp 的）：以 `xtc_probability` 的概率，丢弃大于等于 `xtc_threshold` 的头部 token、保留尾部——一种取自其自身随机流的反重复截断，因此开关它不会移动选择。需要 `top_k` 1..64。 |
| `dynatemp_min`、`dynatemp_max`、`dynatemp_exponent` | number >= 0 | Koboldcpp 的动态温度：温度变为 `min + (max - min) * (幸存列表的归一化熵)^exponent`。min = max 时为关（默认）。需要 `top_k` 1..64。 |
| `smoothing_factor`、`smoothing_curve` | >= 0、number | Koboldcpp 的平滑：logits 变形为 `-(k*sf*(l-h)²) + (s*sf*(l-h)³) + h`，h 为其最大值，k = (3-curve)/2，s = (curve-1)/2。`smoothing_factor` 为 0 是关（默认）；curve 为 1 是线性-三次默认形状。需要 `top_k` 1..64。 |
| `thinking_temperature` | number >= 0 | 回复思考块的 temperature；从 `</think>` 标签起由 `temperature` 接管，只设此项不设 `temperature` 的请求按贪心应答。`0` 为贪心思考。该标签按一个附加 token 或按拼出它的普通 token 读取。 |
| `mirostat` | 0 | 不支持：mirostat 的状态横跨整条回复，投机解码窗口无法跟随。带 `mirostat` > 0 的请求是 400。 |
| `samplers_order` | list | 只接受默认的 `rep_pen, top_k, top_a, tfs, typical, top_p, temp`（引擎的链是固定的）；别的一律 400。 |

另读：`max_tokens` / `max_completion_tokens`（`0` 或 `-1` = 上下文余量）、`stop`、`reasoning_effort`、`enable_thinking`、`reasoning_budget_tokens`（`0` = 无思考预算）。Anthropic 的 `thinking.budget_tokens` 是同一预算。
较早 assistant 消息的思考从 `reasoning_content` 读，缺席时从 `reasoning` 读。

llama.cpp 客户端也可用：`POST /tokenize`（`content`、`parse_special`）与 `/detokenize`（`tokens`）使用模型的分词器；`/props` 为该模型报告 `chat_template_caps`（工具调用、并行调用、推理档位、system 角色、保留推理、推理档位层级、推理档位被拒）；`chat_template_kwargs.preserve_reasoning` 把先前轮次的思考保留在提示词里；chat 端点读 `reasoning_budget`：`0` 关思考，`-1` 在最高档不设上限，N > 0 是其所指档位的 N-token 预算（low 至多 2048、medium 至多 8192、其余 high；DeepSeek 把 medium 渲染为 high、75 对 100；Hy4-flash 把 low 与 medium 渲染为 high）。字段冲突时，任一者的"关"优先，其次 `chat_template_kwargs.reasoning_effort`，再 `reasoning_effort`，再 `reasoning_budget` 隐含的档位，最后是条目的 `reasoning-effort`（未设：模板默认）。token 上限方面，`reasoning_budget_tokens` 优先于 `thinking_budget_tokens`，再 `reasoning_budget`，再 `thinking.budget_tokens`。

对 Mistral 5，在 `/v1/chat/completions` 或 `/apply-template` 上把 `chat_template_kwargs.preserve_reasoning` 设为 `false` 会丢弃较早 assistant 的推理，包括后接工具结果的调用带来的推理。提示词末尾的 assistant 回复保留其推理。

`chat_template_kwargs.terse`（Qwen4）把 Qwen Sharp 简短块追加到最后一条居前的客户端系统消息上（没有居前的系统消息时，作为 effort/工具轮之后的它自己的系统轮）；默认关，`true` 表示要它。服务器的 `terse` 选项（配置 `"terse": true`、`--terse`）使未设 `terse` 开关的请求默认为它。打开它、或在对话中改变它，都会改变第一条系统轮，因此存下的对话或其检查点会失配一次、提示词被重读。

`reasoning_wrap_up` 报告一个回复里第一次的预算或循环停止：`budget` 为 token 预算、`loop` 为重复的 token、代码块上限、或在服务器关闭之后思考又被打开。它在 chat 端点位于 `usage.completion_tokens_details`、在 `/v1/responses` 位于 `usage.output_tokens_details`、在 Messages 端点位于 `usage`。两种停止都没发生时它缺席，且它不给回复添加任何文本。

最后一条消息是助手自己的文本（无工具调用）、思考关着的对话是一次 prefill：回复从那段文本继续，像 llama.cpp 的服务器与 Anthropic 的 Messages API 续它一样。思考开着、或在思考关着仍打开一个短思考块的模板上，这样一个消息保持一个已结束的轮，回复在它之后开始。

### 在 Qwen4 对话中变化思考预算

Qwen4 编码器把 effort 放在你的系统消息之前。从 `high` 换到 `low` 改变了提示词的开头，所以即便历史未变也可能需要完整读取。要在保持相同前缀的同时限制较短轮次的思考，保持 `reasoning_effort` 固定、变化 `reasoning_budget_tokens`。例如查询发 `"reasoning_effort": "high"` 配 `"reasoning_budget_tokens": 512`，编辑发 `8192`。这封顶思考 token 的数量，不改变 effort 指令。若需要不同的指令，为每个档位保留一个单独的对话。

## 提示词进度

带 `return_progress: true`（llama.cpp 的字段）的流式 Chat Completions 请求，在提示词读取期间发送的 chunk 上带 `prompt_progress`：`{total, cache, processed, time_ms}`。`total` 是提示词的 token 数，`cache` 取自对话缓存的，`processed` 是已读取的（含缓存），`time_ms` 是读取花费的毫秒。整体进度为 `processed / total`，计时进度为 `(processed - cache) / (total - cache)`。与 llama.cpp 一样，这样的 chunk 的 delta 为 `{"role": "assistant", "content": null}`；最后一个的 `processed` 等于 `total`。没有该字段或为 `false` 时流不变；非布尔值是 400。

## Logprobs

请求可以索要每个生成 token 的对数概率及其位置处最可能的 token。引擎在 GPU 上由该行的完整 head logits 算出：token 在模型自身分布下的概率的自然对数，即在 temperature、惩罚、`logit_bias`、top-k/top-p 与任何文法掩码之前。回复的 token 有无它们都相同，解码速度只慢几个百分点以内。

- **Chat Completions：** `logprobs: true` 与 `top_logprobs`（0 到 20）。`choices[0].logprobs.content` 对每个回答 token 有一条 `{token, logprob, bytes, top_logprobs: [{token, logprob, bytes}]}`，最可能的在前。流式：每个 chunk 携带其 token 的条目。
- **思考与工具调用：** Basalt 增加 `logprobs.reasoning_content`（思考的 token）与 `logprobs.tool_calls`（`[{index, content}]`，每个调用的 token 按模型所写、含标记）：调用中最不可能的 token 就是模型打赌的地方。
- **Responses：** `include: ["message.output_text.logprobs"]` 配 `top_logprobs` 填充 `output_text.logprobs` 与每个 `response.output_text.delta`；Basalt 为 reasoning 与 call 条目（以及思考的 delta 事件 `response.reasoning_text.delta` 或 `response.reasoning_summary_text.delta`、以及 `response.function_call_arguments.delta`）增加 `logprobs`。
- **Anthropic Messages**（Basalt 扩展，API 本无此字段）：同样的 `logprobs` 与 `top_logprobs`。每个 `content_block_delta` 携带其 token 的 `logprobs`；消息本身、否则 `message_delta`，携带上述 `logprobs` 对象。
- **用途：** `response_format` 的 schema 中某字段为 `enum` 时，其值首 token 处的 `top_logprobs` 给出各标签的概率（一个分类器）；agent 中，某个工具调用的最不可能 token 远低于其备选时，说明模型对它没把握。
- 服务器自己写的 token（思考预算的收尾）没有 logprobs。

## 思考

- **预算：** `answer-room` 通过把思考限制在"上限减去预留、再减去服务器到限时所写的收尾句"来为回答保留输出 token，使回答保有整份预留。上限小到在预留之外放不下收尾句时，思考以裸收尾关闭。更小的预算（请求的，否则条目的 `reasoning-budget-tokens`）仍然优先。预留空间不保证回答完整。
  - `auto`（默认）：预留为 `min(max(512, cap // 4), cap // 2)`。8,192 token 的上限为回答留 2,048；700 的上限留 350。小于 32 token 的上限原样保留。
  - 整数 `N`：任何上限下固定预留，比 `auto` 大或小皆可，思考被限到 `cap - N` 再减去收尾句。`0` 不预留。`N` 达到或超过上限时思考只剩一个 token。
  - 配置文件中该值为 `"auto"` 或整数，写作 `100` 或 `"100"`；命令行上为 `--answer-room auto` 或 `--answer-room 100`。负数、`true`、`false` 或任何其他文本在启动时被拒绝。
  示例：`"answer-room": "auto"`、`"answer-room": 2048`（大上限时想得更长）、`"answer-room": 0`（不预留）。
  - 请求显式给出的预算小于等于 0 在所有模式下都退出预留。
- **预算收尾：** 到达预算时 `--reasoning-wrap-up bare` 以模型的闭合标记关闭思考。默认的 `model` 在模型定义了收尾句且放得下时使用它。配置文件中在 `engine` 下或模型条目里用 `"reasoning-wrap-up": "bare"`。

## 立即作答

客户端可以在回复思考进行时终止它：`POST /v1/answer_now` 关闭思考，回复在同一响应中继续进入回答。引擎会先完成进行中的解码窗口，因此可能先多到达几个思考 token；随后是收尾，方式与预算收尾相同，且无论思考多长，引擎只读收尾。它适用于 `/v1/chat/completions`、`/v1/messages` 与 `/v1/responses`，流式与否皆可，多槽亦可。无人请求的调用原样运行。

- **指名请求：** 每个 chat 响应都带 `X-Request-Id`，即响应自身的 id（`chatcmpl-...`、`msg_...`、`resp_...`，也是流 chunk 的 `id`）。发送 `{"request_id": "<id>"}`。随请求发送了 `x-client-request-id` 的客户端可以在任何回复到达之前改用该值。或指名会话：`{"session_id": "<id>"}`，或调用时带上该请求的[会话头](../running.md#会话亲和)，选中该会话最新的运行中请求。
- **应答：** `200 {"object": "answer_now", "request_id": "...", "state": "thinking"}`。仍在 `queued` 或读取 `prompt` 的请求也接受它，并在其首个 token 处关闭思考。
- **拒绝：** `409`，`error.code` 为 `not_thinking`、`error.state` 为 `answering` 或 `finished`，或消息点名思考已关；`404` 带 `unknown_request` 或 `unknown_session`；既无请求 id 又无会话时 `400` `no_target`。

```sh
curl -s localhost:8080/v1/answer_now -H 'Content-Type: application/json' -d '{"request_id": "chatcmpl-..."}'
```

该调用像每个 `/v1` 路由一样接受 API key。其他源的页面通过 `--cors-origin` 读取 `X-Request-Id`。

### 识别 Basalt

`/props`（llama.cpp 的路由，对其客户端不变）多带一个键 `basalt`：`{"version": "...", "capabilities": ["answer_now", "logprobs", "documents"]}`。在那里发现 `basalt` 的客户端即在跟 Basalt 对话；`"answer_now" in basalt.capabilities` 表示上述端点可用；`"logprobs"` 表示三个 API 都会返回 logprobs、含思考与工具调用的 token（见 [logprobs](#logprobs)）；`"documents"` 表示消息可携带 PDF 与文本文档（见[文档](documents.md)）；`"video"`（仅在视频开启时）表示该模型接受视频部件（图像输入开启、模型可读视频、找到 FFmpeg：见[视频](../running.md#视频)）。

## 可选采样器与原始文法

`tfs`、`typical`、`top_a`、`xtc_*`、`dynatemp_*` 与 `smoothing_factor` 在服务器未以 `--more-samplers on` 启动前都是关的：没有它，任何 API 上开启其中之一的请求会收到点名该 flag 的 400。什么也不切换的值（`tfs` 1、`top_a` 0、`smoothing_factor` 0、`dynatemp_min` = `dynatemp_max`……）两种情况下都放行。

开启 `--gbnf-grammar on` 后，任何生成 API 上的请求都可以用自己的文法约束文本：`grammar` 为 GBNF（llama.cpp 的语法），`grammar_schema` 为 JSON schema。它取代请求响应格式所要求的内容，且一个请求不能同时带 tools 与文法。没有该 flag 时这样的请求收到 400。chat 类 API 上工具调用与 `response_format` 的文法用 `--grammar` 的。

对于带标签分隔的工具参数、共用一个值开启符的情形，纯文本与结构化对象的 union 接受不带引号的文本或经 schema 检查的 JSON 对象。开头的 `{` 后随 `"` 或 `}`（忽略花括号周围的空白）选择对象文法；以那样方式开头的字符串可以用带引号的 JSON 字符串。其他受约束的值 union 保持它们现有的文法。

Qwen 的原始参数值可以包含字面的 `</parameter>`。其后的参数或函数闭合即使隔着 ASCII 空白也让该标签成为结构性的。像不断行空格这样的 Unicode 空格仍是值的一部分。只要必需参数还在，文法还限制独占一行的闭合标签。

`POST /v1/completions` 与 KoboldCpp API（`POST /api/v1/generate`、`POST /api/extra/generate/stream`）以纯文本续写提示词：无聊天模板、无思考、无工具解析，因此其文法从第一个生成 token 起就生效。

## 思考循环

- **单 token 循环：** 思考内一个 token 重复 256 次时，服务器关闭思考、模型作答（`thinking-loop-tokens`，`0` 关闭该功能）。只盯思考。`finish_reason` 保持诚实。
- **反复的少数词语：** 同一设置结束逐字重复一段至多 64 token 的文字、背靠背、超过那个 token 数且至少 8 次的思考。中间有改动的段落不算。
- **重复的代码块草稿：** `thinking-max-codeblocks`（默认 `0` 关；例如 `6` 到 `8`）在思考写满那么多围栏代码块（` ``` `）后关闭思考，止住失控的草稿重写循环。解析器离开思考状态时计数归零。

## 模型文件的默认值

模型的 GGUF 元数据键 `general.sampling.temp`、`top_p`、`top_k`、`min_p`、`penalty_repeat` 与 `penalty_last_n` 是对应字段的默认值。坏值会停止启动。生效的默认值打印在模型行上（`temp=1.0 top_p=0.95 ...`）。