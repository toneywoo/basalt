# 文档

> 译自 [docs/configuration/documents.md](../../docs/configuration/documents.md)｜基线 commit `a90835e`（2026-12-24 随上游 main 重译）｜2026-12-12 译｜[索引与约定](../INDEX.md)

消息可以携带文档，与托管 API 一样：PDF、Office 文件或文本文件，放在用户轮或工具结果里。所有模型、所有 API 都能读。Claude Code 的 Read 工具就以这种方式发送 PDF，因此让 Claude Code 读论文、数据手册或规格书可以直接对着 Basalt 用。

| API | 部件 | 字节 |
|---|---|---|
| Anthropic Messages | `{"type": "document", "source": {...}, "title": "...", "context": "..."}` | `source` 的类型为 `base64`（PDF 或文本）、`text`、`content` 或 `url` |
| Chat Completions | `{"type": "file", "file": {"filename": "...", "file_data": "data:application/pdf;base64,..."}}` | `file_data` |
| Responses | `{"type": "input_file", "filename": "...", "file_data": "data:application/pdf;base64,..."}` | `file_data` 或 `file_url` |

base64 可以是一行、也可以按 MIME 编码器的写法折行；其中的空格与换行被跳过，与图像的 `data:` URL 一样。

`url` 来源或 `file_url` 是 `http(s)` URL、`file:` URL 或路径，读取规则与以此方式指名的图像相同（见[图像来源](image-sources.md)）：本机什么都行，别处仅限服务器放行的主机与目录。同一台机器上的 harness 可以只给文件名，而不必每轮发送其字节。

## 页码

Basalt 在文档的其他字段旁增加 `"pages"`（Chat Completions 中为 `file.pages`）：页与范围，如 `"1-5,8"`。只读这些页，且按它们自己的编号，帧里会说明读了哪些（`read="1-5,8"`）。给了路径时，harness 可以直接把长手册的 40-55 页递给模型，无需自行解析。

## 模型看到什么

- PDF 的文本层，逐页，包在 `<document name="..." pages="N">` 里，每页前有 `[page K]` 行，模型因此能指名页码。`context`（Anthropic）放在最前，包在 `<context>` 里。
- 没有文本、内容是图像（扫描件）的页就是那张图像，由视觉编码器像读消息中任何图像一样读取（`[page K: scanned, as an image]`）。文本少于 200 字符的页（幻灯片、盖章扫描件）先给文本、再给其中最大的图像（不小于 512 x 512 像素时）（`[page K, with its image]`）。图像需要 `--vision`；系统提示词里不能放图像。既无文本又无图像的页显示 `[page K: no text]`。
- 表单字段的填写内容跟随其页、位于 `[page K: filled form fields]` 之下，每行一个 `name: value`、按页面的顺序。名字在字段有 tooltip 时用 tooltip。勾选的框写 `checked`，选项组写被选中的那个。空字段与隐藏字段被略去。
- Word（`.docx`）文件给其段落与表格（单元格以 ` | ` 分隔、单元格内表格的行以 `; ` 分隔），内容控件与文本框的文本在其原位、修订更改按接受处理；PowerPoint（`.pptx`）文件按放映顺序给幻灯片文本（`[slide K]`、`slides="N"`）；Excel（`.xlsx`）文件给每个工作表的行（`[sheet NAME]`、`sheets="N"`）、空白单元格是邻居之间的一个空位。
- 文本文档（`text/*`、JSON、YAML、XML）给其文本。`content` 文档（Anthropic）给其自身的文本与图像块。

同样的字节每次给出同样的文本，且解析过的 PDF 会被保留，因此每轮重发文档的对话能保住其缓存前缀、只解析一次。

## 拒绝

每种都是 400 并点名该文档：带密码或不可读的 PDF、读取超过 600 页、页码超出末尾、文本文档上带 `pages`、超过 64 MiB、PDF 或文本以外的媒体类型、非 UTF-8 文本、被图像规则拒绝的 URL 或路径。服务器不留存文件：`file_id` 或 `file` 来源会被拒绝，并告知应改发的字段。不产生引用（citations）。

## 示例

```sh
curl -s 127.0.0.1:8080/v1/messages -H 'content-type: application/json' -d @- <<EOF
{"model": "model.basalt", "max_tokens": 1024, "messages": [{"role": "user", "content": [
  {"type": "document", "title": "paper.pdf",
   "source": {"type": "base64", "media_type": "application/pdf", "data": "$(base64 -w0 paper.pdf)"}},
  {"type": "text", "text": "What does section 3 measure?"}]}]}
EOF
```