# API 参考

> 译自 [docs/api.md](../docs/api.md)｜基线 commit `ff8d633`（2026-12-21 随上游 main 重译）｜2026-12-14 译｜[索引与约定](INDEX.md)

服务器在 `/openapi.json` 应答它自己 API 的 OpenAPI 3.1 文档，并在 `/docs`（Swagger UI）与 `/redoc`（ReDoc）渲染它。两个页面用相对 URL 向 CDN 要它们的 UI、向本进程要文档：位于代理前缀后的服务器三者都能服务，离线服务器仍能服务 `/openapi.json`（此时两个页面没有可绘制的 UI）。浏览器对照 `serve/api/openapi.py` 里的 SHA-384 哈希校验脚本与样式表。更新某个 UI 版本时，从对应的 npm 包刷新它的哈希，并检查两个页面仍能渲染。

- 文档点名生成路由（`/v1/chat/completions`、`/v1/completions`、`/v1/messages` 与 `/v1/messages/count_tokens`、`/v1/responses`）、模型列表（`/v1/models`、`/v1/models/{model}`）、tokenizer（`/tokenize`、`/detokenize`）、服务器自己的数字（`/health`、`/metrics`、`/props`、`/slots`、`/status`、`/v1/status`）与控制（`/v1/load`、`/v1/unload`、`/sleep`、`/wake`、`/pause`、`/v1/vram`、`/v1/trace`、`/v1/cache/clear`、`/v1/answer_now`），以及 llama.cpp 与 KoboldCpp 兼容路由（`/apply-template`、`/api/v1/generate`、`/api/extra/generate/stream`、`/api/extra/tokencount`）。
- 在 `/v1/responses` 上，重放的 `compaction` 或 `context_compaction` 快照会在系统提示词里留下一条 `[Compacted context unavailable]` 通知。请同时发送可读的对话条目。只发快照会返回 HTTP 400。
- 出现在第一条之后的 `system` 或 `developer` 消息，在 Muse Glimmer 与 Mistral 5 Nano 上保留它的角色与它的位置——这两个模型的提示词格式允许系统轮出现在任何地方。在其他模型上，它在其位置上被当作一条用户消息发送；带图片的消息也一样。
- 在 `/v1/messages` 与 `/v1/messages/count_tokens` 上，`defer_loading: true` 的工具不进入提示词前缀。客户端搜索在 `tool_result.content` 里返回 `{"type": "tool_reference", "tool_name": "read_file"}` 块。后续轮次把延迟加载的定义保留在 `tools` 里，这样每次搜索结果都能带上匹配的 schema。展开后的引用合起来每个请求最多可占 64 MiB。语法与回复解析器使用完整的工具列表。
- `/v1/messages/count_tokens` 用与 `/v1/messages` 相同的编码器与图片访问规则统计视觉 token。带图片的计数可能加载模型并读取图片；纯文本计数不需要加载模型。两者都不生成回复。
- `POST /pause` 以 503 与 `Retry-After` 拒绝新的推理与加载请求。已有请求继续，health 与 status 仍然可用。发送 `{"unload": true}` 可连同已加载的模型一起释放。若应答说 `"unload": "busy"`，等请求排空后重试。一次成功的服务器级 `POST /wake` 恢复准入。
- 要在批量引擎上串行化一个会话的请求，随一个稳定的会话标识（如 `x-opencode-session-id`）一起发送 `x-session-conversations: 1`。这也适用于原始补全与 Kobold 生成。给独立的 worker 不同的标识可以让它们并发运行。
- 流式按路由说明：`stream: true` 应答 `text/event-stream`，各 API 用它自己的事件形状。
- 认证跟随服务器的 `--api-key`：`Authorization: Bearer KEY` 或 `x-api-key`。文档与两个页面不需要密钥；它们不携带服务器的任何状态。
- Basalt 超出 OpenAI 的字段（推理档位、`thinking`、`repetition_penalty`、`penalty_last_n`、`session_id`）写在每个请求的 schema 里，并在模型接受它们时保留。
- 这三个路由像 `/health` 一样在 `--web-port` 的两个监听器上应答：API 的文档属于 API 的端口。

`serve/tests/test_openapi.py` 持有文档必须点名的路由，因此添加了路由却不在文档里写一个字会让测试失败。
