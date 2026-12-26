# `basalt doctor --json`

> 译自 [docs/configuration/doctor-json.md](../../docs/configuration/doctor-json.md)｜基线 commit `a17557a0a`（2026-12-26 随上游 main 重译）｜2026-12-14 译｜[索引与约定](../INDEX.md)

`basalt doctor --json` 运行与 `basalt doctor` 相同的检查、给出相同的判定，只是把一个 JSON 对象写到标准输出，而不是把行写到标准错误。脚本或工具可以从中读取机器与检查结果。退出码与不带 `--json` 时相同：没有检查失败为 0，有失败为 1。标准输出上不写任何其他东西。

```sh
bin/basalt doctor --json [--config FILE | MODEL.basalt] [--models-dir DIR] [--python PY] [server args...]
```

`--models-dir DIR` 点名模型存放（或将存放）的文件夹，好让空闲磁盘空间在模型存在之前就能被报告。设置里带有模型文件时，报告的是它自己的文件夹；两者都给出时以 `--models-dir` 为准。

## 这个对象

```json
{
  "schema": 1,
  "ok": true,
  "python": {"version": "3.12.4", "executable": "/path/to/python"},
  "driver": {"name": "610.57.04", "cuda": "13.3"},
  "gpus": [{"index": 0, "name": "RTX 5090", "arch": "12.0", "vram_mib": 32607}],
  "cuda": {"cublas": {"found": true, "path": "/usr/local/cuda/lib64/libcublas.so.13", "version": "13.6.0"}},
  "ram": {"total_mib": 124113, "available_mib": 89553},
  "disk": {"path": "/data/models", "free_bytes": 227761209344, "total_bytes": 488420507648},
  "checks": [{"id": "driver", "status": "ok", "message": "the NVIDIA driver 610.57.04 (CUDA 13.3)"}]
}
```

- `schema` 是这个格式的版次。没有检查的状态为 `fail` 时 `ok` 为 true。
- 机器给不出的值为 `null`：驱动库描述不了的卡的 `vram_mib`、检查跳过机器时（`--mock-engine`）的 `driver` 与 `gpus`、不知道文件夹时的 `disk`。
- `gpus` 列出进程看到的卡（`CUDA_VISIBLE_DEVICES` 适用）；`index` 是 `nvidia-smi` 的编号，`arch` 是计算能力。
- `ram.available_mib` 是进程能拿到的 RAM，在 Linux 上受容器限额封顶。
- `checks` 按顺序每项检查一条。`status` 为 `ok`、`warn` 或 `fail`，`message` 是 `basalt doctor` 打印的那一行（`warn` 为 `warning:` 行），状态为 `fail` 时附带其修复办法。

## 检查项

| id | 看什么 | `warn` |
| --- | --- | --- |
| `driver` | NVIDIA 驱动存在且为 CUDA 13 发布 | 从不 |
| `gpu` | 能看到一张符合本构建计算能力的 Blackwell 卡 | 从不 |
| `cublas` | cuBLAS 库能加载 | 从不 |
| `video` | FFmpeg 6、7、8 或 9 能为视频输入加载 | FFmpeg 找不到或加载失败时 |
| `ram` | 进程能拿到的 RAM | 可用少于 8 GiB |
| `commit` | 空闲承诺内存（仅 Windows；其余场合省略） | 少于 16 GiB 或最大 GPU 空闲显存的 1.25 倍 |
| `wsl` | 在 WSL2 下运行 | 总在 WSL2 上（其余场合省略） |
| `python` | 解释器与 `uv.lock` 钉住的软件包 | 从不 |
| `config`、`model`、`port` | 配置文件能读、模型文件存在、服务器端口空闲或由正在运行的 Basalt 服务器占用 | 从不 |
| `web_port` | 独立的 Web 监听器配置正确且其端口空闲 | 从不 |
| `disk` | 模型所在处的空闲空间 | 空闲少于 10 GiB |
| `arguments` | 命令行能被读取 | 从不 |

只有 `fail` 会阻止 `basalt serve`。因先前一项失败而无法运行的检查（Python 未就绪时的设置项）直接缺席。