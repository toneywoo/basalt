# 图像来源

> 译自 [docs/configuration/image-sources.md](../../docs/configuration/image-sources.md)｜基线 commit `be8125f3b`｜2026-12-12 译｜[索引与约定](../INDEX.md)

请求以 `data:` URL、`http(s)` URL、`file:` URL 或路径指名一张图像。服务器读什么取决于请求是否来自本机。以 URL 或路径指名的[文档](documents.md)遵循同样的规则。

| 来源 | 来自本机 | 来自其他任何地方 |
|---|---|---|
| `data:` URL | 可以 | 可以 |
| `http(s)` URL | 可以，任意主机 | 仅 `--image-url-host` 指名的主机 |
| 路径或 `file:` URL | 可以，服务器用户可读的任意文件 | 仅在 `--image-dir` 指名的目录下 |

所有来源的共同限制：每图 32 MiB 与 6400 万像素，每次读取 60 秒，仅限常规文件，每请求 1 GiB 文件。
视频遵循同样的规则，每段视频与每请求各 1 GiB。

**本机**指：回环对端、无转发头、无非本地 `Host`、且 `Origin` 或 `Sec-Fetch-Site` 仅为 `none`（任何网页都算远程，包括服务器自己的页面）。`--image-remote-only` 使所有请求都算远程。

- `--image-url-host HOST[:PORT]`：仅限该主机。域名必须只解析到公网地址。IP 地址按字面接受，因此局域网内的机器可用 `192.168.1.20:8000`。
- `--image-dir DIR`：解析后的路径必须在 `DIR` 之下（符号链接与 `..` 解析之后）。

**转发器：** 本机上替他人转发请求的一切程序（默认是 nginx，以及 `ssh -L`、`socat`、LiteLLM 之类）会让请求看起来来自本机。要在那些程序处设置 `--image-remote-only`。Caddy、Apache、Traefik 与 `tailscale serve` 会添加转发头。

**共享机器：** 本机请求以服务器用户的身份读文件。要在那里设置 `--api-key`。

**容器：** 发布端口的客户端看起来是远程的。用 `data:` URL，或上述两个参数。