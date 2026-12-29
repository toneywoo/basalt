# 从发布版安装 Basalt

> 译自 [docs/install.md](../docs/install.md)｜基线 commit `d5f512f9f`（2026-12-30 随上游 main 重译）｜2026-12-21 译｜[索引与约定](INDEX.md)

这个演练用一块 Blackwell GPU 和一台 x64 电脑。Arm64 电脑请用 [Arm64 指南](arm64.md)。在 Linux 上用终端、在 Windows 上用 PowerShell。一次运行一条命令、在第一个错误处停下。

## 1. 检查你的电脑

运行 `nvidia-smi`。它看不到你的卡时，先安装或更新 NVIDIA 驱动。对着[平台要求](platforms.md)检查 GPU、驱动、CUDA 13 运行时库与操作系统。驱动报告里的 CUDA 版本本身并不能告诉你 cuBLAS 是否已安装。

安装 [uv](https://docs.astral.sh/uv/getting-started/installation/)、重新打开终端并运行 `uv --version`。发布版包含编译好的引擎。你可以跳过编译器与 CMake 步骤。

## 2. 解出引擎

打开 [Releases](https://github.com/jesdga95/basalt/releases/latest) 并展开 **Assets**。为你的系统选择名字包含 `windows-x64` 或 `linux-x64` 的归档。跳过源代码下载。在 Windows 上用 **Extract All**、在 Linux 上用你的归档管理器。在解出的文件夹里打开终端，那里你能同时看到 `bin`、`serve`、`pyproject.toml` 与 `uv.lock`（v0.8.0 起）。

在那里运行 `uv sync`。这会在 `.venv` 里创建一个私有的 Python 环境。把它留在原处。下载模型之前检查安装。

| 系统 | 命令 |
| --- | --- |
| Windows | `.\bin\basalt.exe doctor` |
| Linux | `./bin/basalt doctor` |

先解决任何失败的检查。Windows 报告缺失的 cuBLAS DLL 时，检查 CUDA 13 库文件夹是否在 PATH 上、并在更改后重新打开 PowerShell。

## 3. 加载一个模型

对着[包尺寸](https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt/tree/main)检查空闲磁盘空间。在同一个文件夹里运行下面的下载命令。它创建 `models` 文件夹。

```sh
uv tool run --from huggingface-hub hf download jesdga/Qwen4-35B-A3B-Basalt Qwen4-35B-A3B-NVFP4.basalt --local-dir models
```

在 `pyproject.toml` 旁边创建一个名为 `basalt_config.json` 的纯文本文件。在 Windows 上显示文件扩展名、并检查名字不以 `.txt` 结尾。把下面的内容粘贴进文件并保存。

```json
{
  "version": 2,
  "models": [{"model": "models/Qwen4-35B-A3B-NVFP4.basalt", "alias": "qwen4", "gpu": 0, "kv": "int8", "max-context": 8192}],
  "server": {"port": 8080}
}
```

先运行[配置检查](configuration/config-check.md)。启动服务器之前修复它报告的任何设置。

| 系统 | 检查文件 | 启动服务器 |
| --- | --- | --- |
| Windows | `.\bin\basalt.exe config check basalt_config.json` | `.\bin\basalt.exe serve --config basalt_config.json` |
| Linux | `./bin/basalt config check basalt_config.json` | `./bin/basalt serve --config basalt_config.json` |

## 4. 检查它能工作

让终端开着。在浏览器里访问 <http://127.0.0.1:8080/health>。服务器可能在权重就绪之前就能应答。刷新直到 `loaded` 为 true。服务器退出时，在终端里找第一个错误。包缺失时，把 `models` 里的文件名对着 JSON 文件里的路径检查。

在 <http://127.0.0.1:8080> 打开[网页控制台](console.md)并发送一条消息。

把你的 OpenAI 兼容客户端的 base URL 设为 `http://127.0.0.1:8080/v1`、模型设为 `qwen4`。或者从第二个终端发送[示例请求](README.md#尝试聊天)。在第一个终端里用 Ctrl+C 停止服务器。下次重新打开同一个文件夹、只运行第 3 步里的启动命令。