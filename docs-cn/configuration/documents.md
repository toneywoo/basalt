# 文档

> 译自 [docs/configuration/documents.md](../../docs/configuration/documents.md)｜基线 commit `cf67a365`（2027-01-02 随上游 main 重译）｜2026-12-12 译｜[索引与约定](../INDEX.md)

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
- 没有文本、内容是图像（扫描件）的页就是那张图像，由视觉编码器像读消息中任何图像一样读取（`[page K: scanned, as an image]`）。文本少于 200 字符的页（幻灯片、盖章扫描件）先给文本、再给其中最大的图像（不小于 512 x 512 像素时）（`[page K, with its image]`）。图像需要 `--vision`；系统提示词里不能放图像。超过编码器 6400 万像素或 32 MiB 的图像把宽与高减半直到放得下。彩色超过 1875 万像素的只读到 6400 万像素、不带软掩模，并存为 JPEG、PNG 的行或至多 75 MB 的 plain 样本；灰度超过 7500 万像素的只存为不带软掩模的 JPEG。两者都给这些限制内不小于 512 x 512 像素的图像让路。既无文本又无图像的页显示 `[page K: no text]`。
- 表单字段的填写内容跟随其页、位于 `[page K: filled form fields]` 之下，每行一个 `name: value`、按页面的顺序。名字在字段有 tooltip 时用 tooltip。勾选的框写 `checked`，选项组写被选中的那个。空字段与隐藏字段被略去。
- 在 PDF 查看器里打到页上的文字与批注按它们的位置进入页的文本：在其行上位于它们之前的词之后（`Given name: [typed: Marta]`）、在批注标记的词之后（`within 30 days [comment by Ann: Make it 60]`）、或不在任何行上时在最接近的词旁边。在读作图像的页上，附近没有词的它跟着图像各占一行、它的框以图像的千分比计（`{"bbox_2d": [left, top, right, bottom], "text_content": "Marta"}`）。隐藏的被略去。在文本超过 65,536 字节、或带希伯来语或阿拉伯语的页上，它们全部跟着文本。
- Word（`.docx`）文件给其段落与表格（单元格以 ` | ` 分隔、单元格内表格的行以 `; ` 分隔），内容控件与文本框的文本在其原位、修订更改按接受处理。Word 显示在段落前面的编号与项目符号（`3.2`、`(a)`、`Article 5`）是文本的一部分。上方带注音的词读时不带注音。脚注、尾注与批注站在它们的标记处（`[footnote 2: ...]`、`[comment by NAME: ...]`）。其页的页眉最先、页脚最后，每段文本各一次（`[header: ...]`、`[footer: ...]`）。
- PowerPoint（`.pptx`）文件按放映顺序给幻灯片文本与表格（`[slide K]`、`slides="N"`），Excel（`.xlsx`）文件给每个工作表的行（`[sheet NAME]`、`sheets="N"`），空白单元格是邻居之间的一个空位，日期为 `2026-12-31`、时间为 `14:30`、超过 24 小时的时间为 `36:15`、百分比为 `41.5%`，无论工作表以什么格式显示它们，其他数字不带只是其存储添加的位（`0.415`、而非 `0.41499999999999998`）。存为 Strict Open XML 的文件读法相同。
- Office 文件从符号字体（Symbol、Wingdings、Webdings）取的记号就是那个记号：`50 μg`、而非 `50 mg`。
- 文本文档（`text/*`、JSON、YAML、XML）给其文本。`content` 文档（Anthropic）给其自身的文本与图像块。

同样的字节每次给出同样的文本，且解析过的 PDF 会被保留，因此每轮重发文档的对话能保住其缓存前缀、只解析一次。

## 搜索结果

Anthropic 的 `search_result` 块（`{"type": "search_result", "source": "...", "title": "...", "content": [...]}`），无论在用户轮还是工具结果里，是 `<search_result source="..." title="...">` 内每行一个的它的文本块。没有字符串 `source` 与 `title`、或其 `content` 不是文本块列表的块是 400。

## 拒绝

每种都是 400 并点名该文档：带密码或不可读的 PDF、读取超过 600 页、页码超出末尾、文本文档上带 `pages`、超过 64 MiB、PDF 或文本以外的媒体类型、非 UTF-8 文本、被图像规则拒绝的 URL 或路径。服务器不留存文件：`file_id` 或 `file` 来源会被拒绝，并告知应改发的字段。不产生引用（citations）。

对 Office 文件，服务器至多读 1,000 个 XML 部件与总共 64 MiB 的解包 XML。Excel 工作簿对表列表与日期系统都只计一次。同一工作表或幻灯片读多次则每次都计。

## 示例

```sh
curl -s 127.0.0.1:8080/v1/messages -H 'content-type: application/json' -d @- <<EOF
{"model": "model.basalt", "max_tokens": 1024, "messages": [{"role": "user", "content": [
  {"type": "document", "title": "paper.pdf",
   "source": {"type": "base64", "media_type": "application/pdf", "data": "$(base64 -w0 paper.pdf)"}},
  {"type": "text", "text": "What does section 3 measure?"}]}]}
EOF
```