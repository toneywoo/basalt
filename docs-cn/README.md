> 译自 [README.md](../README.md)｜基线 commit `a17557a0a`（2026-12-26 随上游 main 重译）｜2026-12-12 译｜[索引与约定](INDEX.md)

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="../assets/basalt-lockup-dark.png"><img src="../assets/basalt-lockup-light.png" alt="Basalt" width="480"></picture></p>

Basalt 是一个面向大语言模型的本地推理引擎：**Qwen3.8-Flash-Next**、**DeepSeek-V4.1-Flash**、**Qwen3.8-27B**、**Qwen4-35B-A3B**、**Qwen3.6-35B-A3B**（opt-in）、**Hy4.1-flash**、**Hy4-flash**、**Inkling 2 Mini**、**ERNIE-5.5-Flash**、**Gemma 4**、**GLM-5.3-Flash**、**Mistral 5 Nano** 和 **Muse Glimmer 1.5**。它运行在 Linux 与 Windows x64 的 NVIDIA Blackwell GPU（sm_120）上，也支持 DGX Spark 与 RTX Spark 的集成 Blackwell（Arm64，sm_121）；放不进显存的部分（专家混合模型的专家）驻留在系统内存中，并可选使用更多 GPU。服务器讲 OpenAI 和 Anthropic 两种 API。网站：[basaltllm.com](https://basaltllm.com)。

<p align="center"><img src="../docs/img/frontend.webp" alt="回复流式输出时的 Basalt 网页界面" width="720"></p>

**help wanted：** 有空闲的 Blackwell 算力愿意拿来测试？见[贡献](../CONTRIBUTING.md#other-ways-to-help)。

有问题、要帮忙、或只是想聊聊：加入 [Discord](https://discord.gg/HMakYWw9G6)。

<p align="center">
  <a href="https://github.com/sponsors/jesdga95"><img src="../assets/donate/github.svg" height="44" alt="Sponsor on GitHub"></a>
  <a href="https://ko-fi.com/jesdga"><img src="../assets/donate/kofi.svg" height="44" alt="Support on Ko-fi"></a>
  <a href="https://paypal.me/jesdga"><img src="../assets/donate/paypal.svg" height="44" alt="Donate on PayPal"></a>
</p>

第一次安装发布版？跟着[分步安装指南](install.md)走。

## 要求

- 带 AVX2 的 Linux x86-64，或 Windows 10 1903+ x64，配 NVIDIA Blackwell GPU（compute capability 12.0）（[平台](platforms.md)）。
- 或 DGX Spark 及其他 GB10 机器：Linux Arm64 配其集成 Blackwell GPU（12.1）（[Arm64](arm64.md)）。
- 或 RTX Spark 笔记本：Windows on Arm 配 N1X 的集成 Blackwell GPU（12.1）与 CUDA 13.4+（[Arm64](arm64.md#windows-on-arm)）。
- R580 分支或更新的 NVIDIA 驱动，以及 CUDA 13 工具包（或其 cuBLAS 包）：Basalt 在运行时加载 cuBLAS。
- 构建则需要：Linux 上 CMake 3.30+ 配 Ninja 与 GCC 13+，或 Windows 上 Visual Studio 2022+ 及其 C++ 工作负载。
- 足以容纳放不进显存的专家的内存。
- 预构建 Linux 包需要 glibc 2.38 和带 `GLIBCXX_3.4.32` 的 libstdc++（GCC 13 的），因此 Ubuntu 22.04（glibc 2.35）上跑不了。那里请从源码构建或使用容器镜像（[平台](platforms.md#发布压缩包)）。
- v0.9.0 的 Windows 归档要安装与归档（x64 或 Arm64）匹配的 [Visual C++ v14 Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist)。没有它，连 `basalt.exe doctor` 都可能以 `0xC0000135` 静默退出。当前的源码构建默认静态链接 MSVC 运行时。

## 快速开始

要么从某个 [release](https://github.com/jesdga95/basalt/releases) 解出预构建包（Linux 与 Windows，x64 与 Arm64），
并在它的文件夹里用 [uv](https://docs.astral.sh/uv/getting-started/installation/) 建服务器的 Python 环境：

下面的命令用 **v0.8.0 或更新**的预构建归档。把 `X.Y.Z` 与平台换成你解出的文件夹名。在持有 `pyproject.toml`、`uv.lock` 与 `serve/` 的文件夹里跑 `uv sync`。uv 找不到 `pyproject.toml` 时，检查你是否在 `bin/` 里、或在解出文件夹的上一级。

v0.7.3 归档带 `requirements.txt`。那个发布版跟着 [v0.7.3 的说明](https://github.com/jesdga95/basalt/blob/v0.7.3/README.md#quick-start)走，或把更新的归档解进一个全新的文件夹。从 main 拷贝单个文件会混合版本。

```sh
cd basalt-vX.Y.Z-linux-x64
uv sync                                 # .venv，带 uv.lock 钉住的包；机器没有 Python 3.12-3.14 时也会装一个
```

要么从源码构建，它也会建 `.venv`（没装 uv 时会去取）：

```sh
git clone https://github.com/jesdga95/basalt
cd basalt
cmake --workflow --preset release       # 默认模型：bin/basalt、bin/basalt-bench、bin/basalt-vision，以及 .venv
```

Qwen3.6-35B-A3B 已弃用，需要 `-DBASALT_MODELS=qwen35moe`。下面的例子只构建其后继架构 `qwen4exp`。

```sh
cmake --preset release -DBASALT_MODELS=qwen4exp
cmake --build --preset release
```

该预设在 Linux 上用 Ninja、Windows 上用 Visual Studio 构建，所以不需要 Developer 提示符。只构建部分模型、
测试、或用自己的生成器：[building](building.md)。

然后检查机器。`basalt doctor` 每缺一样（驱动、GPU、cuBLAS、Python 包）就用一行点名并给出修法，
视频缺 FFmpeg 时给出警告，`basalt serve` 启动前跑同样的检查。Windows 归档在运行时需要 CUDA 13 的 cuBLAS DLL：从 NVIDIA 的 redist 目录
（`https://developer.download.nvidia.com/compute/cuda/redist/libcublas/windows-x86_64/`，Arm64 上 `windows-arm64/`）
下载 CUDA 13 的 `libcublas` zip、把 `bin\x64\cublas64_13.dll` 与 `bin\x64\cublasLt64_13.dll`（Arm64 上 `bin\arm64\`）
拷到 `basalt.exe` 旁边（或把那个文件夹放进 `PATH`），或安装 CUDA 13 工具包；`doctor` 点名它加载不了的 cuBLAS DLL：

```sh
bin/basalt doctor
```

在 Windows 上，从 PowerShell 运行 `.\bin\basalt.exe doctor`。

本示例用一张 Blackwell 卡。在 Basalt 目录下下载 [Qwen4 NVFP4 包](models/qwen4-35b-a3b.md)：

```sh
uv tool run --from huggingface-hub hf download jesdga/Qwen4-35B-A3B-Basalt Qwen4-35B-A3B-NVFP4.basalt --local-dir models
```

`uv tool run` 在单独的 Python 环境里运行 Hugging Face CLI。如果 CMake 在源码构建期间获取了 `uv`，把命令里的 `uv` 换成配置输出中 `made by` 之后打印的可执行文件路径。路径含空格时给它加引号。PowerShell 里用 `& "<path-to-uv.exe>" tool run ...`。

把配置写入 `basalt_config.json`：

```json
{
  "version": 2,
  "models": [{ "model": "models/Qwen4-35B-A3B-NVFP4.basalt", "alias": "qwen4", "gpu": 0, "kv": "int8", "max-context": 8192 }],
  "server": { "port": 8080 }
}
```

```sh
bin/basalt serve --config basalt_config.json
```

Windows 上用 `.\bin\basalt.exe serve --config basalt_config.json` 启动。权重就绪时控制台会记 `loaded`。客户端可以查 `http://127.0.0.1:8080/health` 的 `loaded` 字段。

用 OpenAI 兼容 API 发第一条消息：

```sh
curl -sS http://127.0.0.1:8080/v1/chat/completions -H 'Content-Type: application/json' \
  -d '{"model":"qwen4","messages":[{"role":"user","content":"Reply with the word ready."}],"max_tokens":32,"reasoning_effort":"none"}'
```

PowerShell 下：

```powershell
$body = '{"model":"qwen4","messages":[{"role":"user","content":"Reply with the word ready."}],"max_tokens":32,"reasoning_effort":"none"}'
(Invoke-RestMethod -Uri 'http://127.0.0.1:8080/v1/chat/completions' -Method Post -ContentType 'application/json' -Body $body).choices[0].message.content
```

其他上下文大小与多 GPU 配置见[配置](configuration/index.md)与[配置示例](configuration/examples.md)。
服务器自己的 API 参考在 `/openapi.json`，渲染为 `/docs` 的 Swagger UI 与 `/redoc` 的 ReDoc（[api](api.md)）。

## 模型

| 模型 | 上下文 | 起草器 | 图像 | 包 | 精度 |
|---|---|---|---|---|---|
| [Qwen3.8-Flash-Next](models/qwen38-flash-next.md) | 262K，YaRN 可更长 | MTP | 是 | [Hugging Face](https://huggingface.co/jesdga/Qwen3.8-Flash-Next-Basalt) | [精度](precision/qwen38-flash-next.md) |
| [DeepSeek-V4.1-Flash](models/deepseek41.md) | 1M | DSpark | 是 | [Hugging Face](https://huggingface.co/jesdga/DeepSeek-V4.1-Flash-1017-Basalt)（[STQ](models/deepseek41.md#社区-stq-包)） | [精度](precision/deepseek41.md) |
| [Qwen3.8-27B](models/qwen38-27b.md) | 262K | DFlash 2 | 是 | [Hugging Face](https://huggingface.co/jesdga/Qwen3.8-27B-Basalt) | [精度](precision/qwen38-27b.md) |
| [Qwen4-35B-A3B](models/qwen4-35b-a3b.md) | 1M | DFlash 2、MTP | 是 | [Hugging Face](https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt)（[STQ](models/qwen4-35b-a3b.md#社区-stq-包)） | [精度](precision/qwen4-35b-a3b.md) |
| [Qwen3.6-35B-A3B](models/qwen36-35b-a3b.md) | 262K | MTP | 是 | [Hugging Face](https://huggingface.co/jesdga/Qwen3.6-35B-A3B-Basalt) | [精度](precision/qwen36-35b-a3b.md) |
| [Hy4.1-flash](models/hy41-flash.md) | 1M | DFly2.1 | 是 | [Hugging Face](https://huggingface.co/jesdga/Hy4.1-flash-Basalt)（NVFP4）、[从 BF16 转换](models/hy41-flash.md#从-bf16-转换)或 [STQ](models/hy41-flash.md#社区-stq-包) | [精度](precision/hy41-flash.md) |
| [Hy4-flash](models/hy4-flash.md) | 1M | DFly2 | 是 | [Hugging Face](https://huggingface.co/jesdga/Hy4-flash-Basalt)（[hybrids](models/hy4-flash.md#社区混合包)、[STQ](models/hy4-flash.md#社区-stq-包)） | [精度](precision/hy4-flash.md) |
| [Inkling 2 Mini](models/inkling2.md) | 1M | DSpark | 是 | [Hugging Face](https://huggingface.co/jesdga/Inkling-2-Mini-Basalt) | [精度](precision/inkling2.md) |
| [ERNIE-5.5-Flash](models/ernie55.md) | 1M | DSpark | 否 | [Hugging Face](https://huggingface.co/florian862-art/ERNIE-5.5-Flash-Preview-Basalt) | [精度](precision/ernie55.md) |
| [Gemma 4](models/gemma4.md) | 262K | assistant drafter | 26B A4B 与 31B | [Hugging Face](https://huggingface.co/jesdga/Gemma-4-Basalt) | [精度](precision/gemma4.md) |
| [Mistral 5 Nano](models/mistral5.md) | 1M | MTP | 是 | [Hugging Face](https://huggingface.co/jesdga/Mistral-5-Nano-Basalt) | [精度](precision/mistral5.md) |
| [Muse Glimmer 1.5](models/museglimmer.md) | 1M | DFlash 2 | 是 | [Hugging Face](https://huggingface.co/jesdga/Muse-Glimmer-1.5-Basalt)（[STQ](models/museglimmer.md#stq-包)） | [精度](precision/museglimmer.md) |
| [GLM-5.3-Flash](models/glm-5-3-flash.md) | 包自带 | next-n，默认关 | 否 | [从 Unsloth 的 GGUF 转换](models/glm-5-3-flash.md#包) | [精度](models/glm-5-3-flash.md#对-bf16-参考) |

每个模型都读文档（PDF、文本），且起草器默认开启，表中另注明的除外。

STQ-Trellis 包使用 Hadamard 旋转的网格编码与混合码率分配（1.50 到 4.00 bpw），以获得更小的显存/内存占用（实测的权重、尺寸与 BF16 KLD 对比在[精度](precision/index.md)）：按专家的（`v8`）用于 [DeepSeek-V4.1-Flash](precision/deepseek41.md#1214-stq-包)（`1214` 1.75 到 3.25 bpw 与 `1017`；单卡、双卡 `--gpu-mode split` 与多卡 `--gpu-mode peer`）、[Hy4-flash](precision/hy4-flash.md#stq-trellis-pair1-v8-包) 与 [Hy4.1-flash](precision/hy41-flash.md#stq-trellis-pair1-v8-包)（3.00 到 4.00 bpw；单卡、双卡 `--gpu-mode split` 与带并行 `StqPeerPrefill` 的多卡 `--gpu-mode peer`）、[Qwen4-35B-A3B](precision/qwen4-35b-a3b.md#stq-包)（`v3` 2.00 到 4.00 bpw、6 到 24 GB 单卡；解码用 `--gpu-mode peer`），稠密逐投影的（`PAIR1`）用于 [Muse Glimmer 1.5](precision/museglimmer.md#stq-包)（2.00 到 3.50 bpw MLP / 2.50 到 4.00 bpw 注意力、12 到 24 GB 单卡与多卡 `--gpu-mode split`），更多模型随后跟上。

所有模型对比（各自上下文上限、flag 与卡）：[模型](models/index.md)。

## 视频

Qwen4-35B-A3B、Qwen3.8-Flash-Next、Qwen3.8-27B 与 Muse Glimmer 1.5 读视频；DeepSeek、Hy4.1-flash、Hy4-flash、Inkling 2 Mini、ERNIE-5.5-Flash、Gemma 4、GLM-5.3-Flash 与 Mistral 5 Nano 不读。聊天消息里视频和图片同样命名，且需要 `--vision` 与机器上的 FFmpeg。Flash-Next 用 NVDEC 在 GPU 上解码帧；27B 在 CPU 上解码。请求如何命名视频、以及限制：[视频](running.md#视频)。

## 文档

- **关于：** [Basalt 是什么、由谁做的](about.md)。
- **运行：** [运行](running.md)、[定容指标](metrics.md)、[配置](configuration/index.md)、[模型与路由](configuration/models.md)、
  [采样](configuration/sampling.md)、[图片来源](configuration/image-sources.md)、
  [文档输入](configuration/documents.md)、
  [诊断](configuration/diagnostics.md)、[平台](platforms.md)。
- **模型：** [模型](models/index.md)、[Flash-Next](models/qwen38-flash-next.md)、[DeepSeek](models/deepseek41.md)、
  [Qwen3.8-27B](models/qwen38-27b.md)、[Qwen4-35B-A3B](models/qwen4-35b-a3b.md)、[Qwen3.6-35B-A3B](models/qwen36-35b-a3b.md)、[Hy4.1-flash](models/hy41-flash.md)、[Hy4-flash](models/hy4-flash.md)、[Inkling 2 Mini](models/inkling2.md)、
  [ERNIE-5.5-Flash](models/ernie55.md)、[Gemma 4](models/gemma4.md)、[Mistral 5 Nano](models/mistral5.md)、[Muse Glimmer 1.5](models/museglimmer.md)、
  [` .basalt` 文件](model-file.md)、[文件格式变更](basalt-file-changelog.md)。
- **质量：** [精度](precision/index.md)、[方法](precision/quality-suite.md)。
- **构建与开发：** [构建](building.md)、[添加模型](architecture/adding-a-model.md)、[社区跑分](community.md)、
  [changelog](../docs/changelog/index.md)、[贡献](../CONTRIBUTING.md)。
- **编码 agent：** 在 Basalt 检出里，改动或跑分 Basalt 之前，让你的 agent 阅读 [AGENTS.md](../AGENTS.md) 并遵循 [CONTRIBUTING.md](../CONTRIBUTING.md)。

## 致谢

- **代码：** [Strata](https://github.com/Niko1221/Strata)，Basalt fork 自的项目（MIT）；[Infernix](https://github.com/Wallawalla47/Infernix)
  （Ian Ranson 及贡献者，Apache-2.0），其内核经改编使用；[ggml 与 llama.cpp](https://github.com/ggml-org/llama.cpp)
  （MIT）；以及 [NInfer](https://github.com/Neroued/ninfer)（Neroued 及贡献者，Apache-2.0），其 FP8、int8 与专家
  内核经改编使用。许可：[THIRD_PARTY_LICENSES](../THIRD_PARTY_LICENSES)。
- **模型：** [Qwen](https://huggingface.co/Qwen)、[DeepSeek](https://huggingface.co/deepseek-ai)、[Tencent](https://huggingface.co/tencent)（Hy4.1-flash 与 Hy4-flash）、Thinking Machines Lab（Inkling 2 Mini）、[Baidu](https://huggingface.co/baidu)（ERNIE-5.5-Flash）、[Google](https://huggingface.co/google)（Gemma 4）、[Mistral AI](https://huggingface.co/mistralai)（Mistral 5 Nano）与 [Meta](https://huggingface.co/meta-models)（Muse Glimmer 1.5），按各自模型卡片上的许可；
  [Unsloth](https://huggingface.co/unsloth) 的 GGUF；[NVIDIA](https://huggingface.co/nvidia) 的 NVFP4 检查点；
  [QUASAR-QAT](https://huggingface.co/QUASAR-QAT/Qwen3.8-27B-QUASAR-NVFP4) 的 NVFP4 27B（Apache-2.0）；[z-lab](https://huggingface.co/z-lab/Qwen3.8-27B-DFlash2) 的 DFlash 2 起草器。
- **Salty：** 聊天里动画的 Salty 是 [Cobble](https://github.com/DumiFlex/pixel-mascots)，由 [DumiFlex](https://github.com/DumiFlex) 绘制（MIT）。

感谢所有[贡献](https://github.com/jesdga95/basalt/graphs/contributors)或
[打赏](https://github.com/sponsors/jesdga95)本项目的人。

## 许可

MIT，见 [LICENSE](../LICENSE)。