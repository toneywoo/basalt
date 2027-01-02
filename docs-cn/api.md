# API 参考

> 译自 [docs/api.md](../docs/api.md)｜基线 commit `cf67a365`（2027-01-02 随上游 main 重译）｜2026-12-14 译｜[索引与约定](INDEX.md)

服务器在 `/openapi.json` 应答它自己 API 的 OpenAPI 3.1 文档，并在 `/docs`（Swagger UI）与 `/redoc`（ReDoc）渲染它。两个页面用相对 URL 向 CDN 要它们的 UI、向本进程要文档：位于代理前缀后的服务器三者都能服务，离线服务器仍能服务 `/openapi.json`（此时两个页面没有可绘制的 UI）。浏览器对照 `serve/api/openapi.py` 里的 SHA-384 哈希校验脚本与样式表。更新某个 UI 版本时，从对应的 npm 包刷新它的哈希，并检查两个页面仍能渲染。

- 文档点名生成路由（`/v1/chat/completions`、`/v1/completions`、`/v1/completions/stream`、`/v1/messages` 与 `/v1/messages/count_tokens`、`/v1/responses`）、模型列表（`/v1/models`、`/v1/models/{model}`）、tokenizer（`/tokenize`、`/detokenize`）、服务器自己的数字（`/health`、`/metrics`、`/props`、`/slots`、`/status`、`/v1/status`）与控制（`/v1/load`、`/v1/unload`、`/sleep`、`/wake`、`/pause`、`/v1/vram`、`/v1/trace`、`/v1/cache/clear`、`/v1/answer_now`），以及 llama.cpp 与 KoboldCpp 兼容路由（`/apply-template`、`/api/v1/generate`、`/api/extra/generate/stream`、`/api/extra/tokencount`）。
- 引擎报告 timings 时，`/v1/responses` 在普通回复里把 `timings` 放在 `usage` 旁边。流式时，`timings` 在 `response.completed` 或 `response.incomplete` 事件上放在 `response` 旁边。
- 在 `/v1/responses` 上，重放 `custom_tool_call` 时带上它的文本 `input`，并返回同一 `call_id` 的 `custom_tool_call_output`。客户端工具搜索时，重放 `tool_search_call` 与列出找到的工具或命名空间的 `tool_search_output`。把 `tool_search` 保留在 `tools` 里，好让找到的工具对模型可用。只有初始可用的工具留在领先的提示词前缀里；发现出的 schema（以及 `defer_loading: true` 的工具）在它们的 `tool_search_output` 结果处展开（每请求至多 64 MiB），同时保持对语法与回复解析器可用。重放通告 `type: "function"`、`type: "custom"` 或没有 `type` 的条目，命名空间成员也算在内。名字冲突时 `tools` 里的直接声明仍然优先。`additional_tools` 条目只在顶层 `tools` 字段缺席时提供工具定义。
- 在 `/v1/responses` 上，重放的 `compaction` 或 `context_compaction` 快照会在系统提示词里留下一条 `[Compacted context unavailable]` 通知。请同时发送可读的对话条目。只发快照会返回 HTTP 400。
- 出现在第一条之后的 `system` 或 `developer` 消息，在 Muse Glimmer 与 Mistral 5 Nano 上保留它的角色与它的位置——这两个模型的提示词格式允许系统轮出现在任何地方。在其他模型上，它在其位置上被当作一条用户消息发送；带图片的消息也一样。
- 在 `/v1/messages` 上，给失败的 `tool_result` 设 `"is_error": true`。模型会在结果之前看到 `[tool error]`，包括任何图片。省略该标志或设为 `false` 则结果保持不变。
- 在 `/v1/messages` 与 `/v1/messages/count_tokens` 上，`defer_loading: true` 的工具不进入提示词前缀。客户端搜索在 `tool_result.content` 里返回 `{"type": "tool_reference", "tool_name": "read_file"}` 块。后续轮次把延迟加载的定义保留在 `tools` 里，这样每次搜索结果都能带上匹配的 schema。展开后的引用合起来每个请求最多可占 64 MiB。语法与回复解析器使用完整的工具列表。
- [视频部件](running.md#视频)可设 `timestamp_offset` 为片段在秒的起始时间（有限、非负、默认 0）。带 `"timestamp_offset": 450` 时，3 秒处的一组在提示词里标为 453 秒。采样与缓存的视频嵌入不变。
- `/v1/messages/count_tokens` 用与 `/v1/messages` 相同的编码器与图片访问规则统计视觉 token。带图片的计数可能加载模型并读取图片；纯文本计数不需要加载模型。两者都不生成回复。
- `POST /pause` 以 503 与 `Retry-After` 拒绝新的推理与加载请求。已有请求继续，health 与 status 仍然可用。发送 `{"unload": true}` 可连同已加载的模型一起释放。若应答说 `"unload": "busy"`，等请求排空后重试。一次成功的服务器级 `POST /wake` 恢复准入。
- 要在批量引擎上串行化一个会话的请求，随一个稳定的会话标识（如 `x-opencode-session-id`）一起发送 `x-session-conversations: 1`。这也适用于原始补全与 Kobold 生成。给独立的 worker 不同的标识可以让它们并发运行。
- 会话标识还会钉住 Muse Glimmer 的 `Current date:` 行：会话首次渲染的日期为该会话保留，所以提示词前缀能挺过午夜。显式的 `chat_template_kwargs.current_date` 优先，并成为那个钉住的值；没有会话标识的请求每次渲染都用当前日期。
- 流式按路由说明：`stream: true` 应答 `text/event-stream`，各 API 用它自己的事件形状。
- `POST /v1/completions/stream` 是流式输入会话：其 NDJSON 体的第一行是请求对象，之后的每一行是一个输入块（`{"prompt": text}` 或 `{"prompt_tokens": [ids]}`，可选地带 `"sampling"` 覆盖或 `"max_tokens"` 上限）。体随到随读——chunked 或按 `Content-Length`——每个块在会话生成的同时续接会话的上下文；体的结束即输入的结束。一个块的采样覆盖只作用于那个块。与 `/v1/completions` 相同的采样器限制与 `--more-samplers` 设置适用。错误的覆盖在那个块生成之前结束会话：回答开始前为 HTTP 400、开始后为错误事件。每个块按这个次序使用第一个非 null 的上限：块的 `max_tokens`、它的 `sampling.max_new`、然后请求的上限。上限必须是至少 -1 的整数。没有上限、或上限为 0 或 -1 时，回复可以使用所有输入与先前的回复之后剩下的空间。回答以 SSE 流式应答（每一片 `{"chunk": i, "text": ...}`，每个块结束处 `{"chunk": i, "done": ...}`，整个会话 `{"done": ...}`）；`"stream": false` 把整个会话作为一个 JSON 对象应答。会话按原始方式运行，像 `/v1/completions` 一样：没有聊天模板，没有工具解析。token-id 会话（`prompt_tokens`）不接受字符串 `stop`：stop 可能切断一个 token，而会话以 token id 继续，无法精确表示那个前缀——这样的请求被拒绝。模型自己的结束 token 仍然结束每个块，文本会话与 `/v1/completions` 一样接受字符串 stop。
  token-id 块也可以带一张图像：`"multi_modal_data": {"image": "data:image/webp;base64,..."}`。
  调用方的 id 持有模型的视觉包装器、在图像应属的位置带一个 pad（Qwen 家族上是
  `<|vision_start|>` `<|image_pad|>` `<|vision_end|>`）。对有闭合图像标记的方言（Qwen），
  完整的包装器是必需的：闭合标记必须紧跟 pad；文本可以在包装器之前或之后，但不能在
  pad 与其闭合之间插入。没有闭合图像标记的方言保持 start/pad 规则。服务器编码图像
  并把 pad 展开到编码器的 token 数，所以 `prompt_tokens` 包含图像、会话的前缀精确续接。
  data URI 只在这条路由上、每块一张图像、需要 `--vision`；带图像的文本块、非 data URI、
  或与那一张图像不匹配的包装器（包括其 start 之后的连续段里零个或多个 pad、或缺失或错位的
  闭合标记）像其他坏块一样被拒绝（回答开始前 400、开始后错误事件）。文本与图像在一起
  仍是 chat 路由的形状。

  ```bash
  { printf '%s\n' '{"max_tokens": 64}'
    printf '%s\n' '{"prompt": "The capital of France is"}'
    printf '%s\n' '{"prompt": " and its largest city is"}'
  } | curl -N -X POST http://127.0.0.1:8080/v1/completions/stream \
        -H 'Content-Type: application/x-ndjson' -H "Authorization: Bearer $KEY" --data-binary @-
  # data: {"chunk": 0, "text": "..."} 为每一片，{"chunk": 0, "done": {...}} 在该块结束处，
  # {"done": {...}} 为整个会话，data: [DONE] 最后。curl 把 stdin 整体发出（Content-Length）；
  # 块以哪种方式都续接会话。改为流式发送体（chunked）的客户端在会话运行时喂它——
  # 该路由对两种编码一视同仁。
  ```
- `max_tokens` 切断一个工具调用时，服务器留着部分流式参数打开。运行工具前检查 finish reason。流在调用的闭合标记之前结束时，参数可能已是有效的 JSON。被截断的回复以 `length` 结束（`/v1/messages` 上是 `max_tokens`、`/v1/responses` 上是 `incomplete`）。非流式回复省略未完成的调用。
- 在 `/v1/chat/completions` 上，即使没有 `tool_calls` 也要检查 `finish_reason`。以 `"length"` 结束的回复可能描述了下一步、却在调用开始前用尽了 token。把那一步视为未完成。若 `fit-max-tokens` 钳短了输出上限，重试前先压缩对话。若请求的 `max_tokens` 太小，在可用上下文内调高它。已经运行过的工具的结果要保留。
- 认证跟随服务器的 `--api-key`：`Authorization: Bearer KEY` 或 `x-api-key`。文档与两个页面不需要密钥；它们不携带服务器的任何状态。
- 在 `/v1/chat/completions`、`/v1/responses`、`/v1/messages` 与 `/v1/messages/count_tokens` 上，图片部件可指名一个 `uuid`。Responses 上在消息里或函数或自定义工具的输出里用 `input_image`。在第一个请求上发送它的数据或 URL。之后的请求可发送 `{"type":"image_url","image_url":null,"uuid":"frame-1"}`。这对工具结果内容里的图片同样成立。带 API 密钥时，引用属于那个密钥。没有密钥时，保存应答的 `X-Basalt-Image-Session` 头并在之后的请求上发送它。单知一个图片 UUID 不授予任何访问。服务器在每个已加载服务里以 LRU 保留至多 64 张图片与 64 MiB。被保留的 UUID 总是指名它原来的像素，包括客户端重发不同数据时；给变化的帧一个新的 UUID。一个请求最多解析 64 MiB 的 UUID 图片字节，重复的引用逐个计数。淘汰或服务器重启使引用返回 HTTP 400、带 `Cache miss for image at index N but data is not provided.`。那时重发图片数据。图片文件与 URL 的访问检查在上传时适用。
- Basalt 超出 OpenAI 的字段（推理档位、`thinking`、`repetition_penalty`、`penalty_last_n`、`session_id`）写在每个请求的 schema 里，并在模型接受它们时保留。
- 这三个路由像 `/health` 一样在 `--web-port` 的两个监听器上应答：API 的文档属于 API 的端口。

`serve/tests/test_openapi.py` 持有文档必须点名的路由，因此添加了路由却不在文档里写一个字会让测试失败。

## 输出上限

在 `engine` 里或在模型条目上设置 `max-output-tokens`。条目覆盖引擎设置。零（默认）移除上限。上限为 512 时，省略限制或发送 `0` 或 `-1` 的请求在剩余上下文内最多可用 512 个 token。请求 64 的仍至多得到 64。请求 1,024 的在上下文检查之前被钳到 512。显式限制仍超出剩余空间时，服务器返回 400，除非 `fit-max-tokens` 开着。错误报告钳短后的有效限制。Responses 回显请求的 `max_output_tokens` 字段。实际输出数读 usage。

适配器独立于基础模型继承引擎设置。把上限设在 `engine` 下以覆盖没有自己的覆盖的条目。推理与用来结束它的 token 计入与回答相同的上限。小的上限可能不给回答留空间。

这适用于 chat、Messages、Responses、原始补全与 Kobold 生成。上限关闭时，Responses 仍要求在提供限制时它为正。对 `/v1/completions/stream` 它作用于每个输入块，包括带自己采样限制的块。
