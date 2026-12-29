# `basalt config check`

> 译自 [docs/configuration/config-check.md](../../docs/configuration/config-check.md)｜基线 commit `d5f512f9f`（2026-12-30 随上游 main 重译）｜2026-12-14 译｜[索引与约定](../INDEX.md)

`basalt config check FILE` 按 `basalt serve --config FILE` 的方式读取 `--config` 文件，点名服务器会拒绝的每一处设置，而不启动服务器、不加载模型、不碰 GPU。它用的是服务器自己的读取器（`serve/config.py`），所以它接受的就是服务器接受的。

```sh
bin/basalt config check basalt_config.json [--json] [--python PY]
```

退出码：文件没问题为 0，有错误为 1，无法检查为 2（没有 Python、没有这条命令行）。

每条错误在标准错误上占一行，格式 `FILE: PLACE: MESSAGE`。带 `--json` 时改为向标准输出写一个对象：

```json
{
  "file": "/path/basalt_config.json",
  "ok": false,
  "errors": [
    {"path": "server.bogus", "message": "not a server option (engine flags go under \"engine\")"},
    {"path": "engine", "message": "--nonesuch is not an engine flag"}
  ]
}
```

`path` 说明错误关于什么：`server.KEY`、`engine.KEY`、`models[N]` 或 `models[N].KEY` 表示文件中的位置，`engine` 或 `models[N]` 表示这个二进制没有的引擎标志，`--FLAG` 表示选项自己的解析器拒绝的值（`--port`），`null` 表示整个文件（读不了、不是 JSON、不是 v2 配置）。

## 它检查什么

- 结构：文件能读、是 v2 配置、`server` 与 `engine` 是对象、`models` 至少列出一项 `{"model": FILE}`。
- [适配器条目](adapters.md)：`base` 指名以其别名命名的那个模型条目，且条目中没有任何东西属于引擎。
- `server`、`engine` 之下以及模型条目里的每个键：放错分节的键、不是服务器选项的键、类型不对的值。文件里所有这类错误都会列出，不只是第一条。
- 值，按命令行解析器的读法检查。仅在上面的键全部正确时才执行这一步。
- `engine` 之下与模型条目里的引擎标志，对照这个二进制列出的标志（`--list-flags`）。
- 可读的 Qwen4-35B-A3B 与 Qwen3.8-Flash-Next 包的有效 `draft-vocab`，drafting 关时也查。相对词表路径用 Basalt 安装目录，与启动时一样。模型的原生加载器验证文件的内容。

只有启动才能发现的东西不在检查之列：模型文件是否存在、端口是否空闲、有哪些 GPU。`basalt doctor --config FILE` 检查那些。