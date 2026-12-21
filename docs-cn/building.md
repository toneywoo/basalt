> 译自 [docs/building.md](../docs/building.md)｜基线 commit `ff8d633`（2026-12-21 随上游 main 重译）｜2026-12-12 译｜[索引与约定](INDEX.md)

# 构建与测试

`cmake --workflow --preset release` 配置 `build/` 并把每个模型构建进 `bin/`、把服务器的 Python 环境构建进
`.venv`（[README](README.md) 的快速开始）。本页其余部分面向你自己的构建：只构建部分模型、测试、或换一个生成器。
Windows：[平台](platforms.md)。

## 构建需要什么

配置在任何东西编译之前检查这些，缺什么就停下，用一行点名缺的是什么、它找到了什么、去哪里拿：

- 发布压缩包所用 CUDA 版本（`major.minor`，见 `.github/workflows/release.yml` 的 `CUDA_VERSION`）或更新的
  nvcc。它是 `-DCMAKE_CUDA_COMPILER`、`CUDACXX`、`PATH`、`CUDA_PATH` 或 `/usr/local/cuda/bin` 里的那个，
  按此顺序；Visual Studio 生成器下是工具集的 `cuda=` 或 `CUDA_PATH` 的工具包，后者需要它的 Visual Studio 集成。
- Basalt 能用来构建的生成器：Ninja（`PATH` 上有 `ninja`；Windows 上要在 Visual Studio 环境内）、Unix
  Makefiles，或 Visual Studio 2022 或更新。
- Linux 上 GCC 13 或更新，Windows 上 MSVC 19.44 或更新。Clang 照单全收，未经测试。

`CMakePresets.json` 需要 CMake 3.30 或更新（它选用 `cmake/presets/` 下主机的预设文件）；手动配置需要 3.24。

## 服务器的 Python 环境

`python_env` 目标是每次构建的一部分，它在源码树里跑 `uv sync --locked --inexact`：那里的 `.venv` 拿到
`pyproject.toml` 点名的包、按 `uv.lock` 钉住的版本，机器没有 Python 3.12-3.14 时 uv 会装一个。`basalt serve`
用该解释器运行服务器。手动加进 `.venv` 的包留在原处。`pyproject.toml` 或 `uv.lock` 变化后、或 `.venv`
被删后，构建会再跑一次它。

uv 是 `PATH` 上的那个，或 `-DBASALT_UV=/path/to/uv`。没有时，配置把 `cmake/python_env.cmake` 钉住的
uv 发布下载进构建文件夹并对它的 SHA256 校验。`-DBASALT_PYTHON_ENV=OFF` 把环境留给你自己（手动
`uv sync`，与发布压缩包一样）。`uv sync --group test` 加上测试需要的东西。

## CUDA 库

CUDA 运行时链进每个程序。cuBLAS 与 cuBLASLt 在首次使用时经一张 Basalt 调用的函数表加载
（`cmake/cublas.cmake`、`src/platform/cublas_library.cpp`）：Linux 向系统加载器要 `libcublas.so.13`
（`LD_LIBRARY_PATH`，然后工具包的库文件夹——源码构建把它作为 RUNPATH 写进每个程序——然后加载器的缓存），
Windows 在 `basalt.exe` 旁边和每个 `PATH` 目录里找 `cublas64_13.dll`。`-DBASALT_CUDA_RUNPATH=OFF` 不带
RUNPATH，发布压缩包就是这样。程序因此没有它们也能启动；`basalt doctor` 报告它们能否加载，需要它们却
没有的运行停下，用一行说明怎么安装。调用表里没有的 cuBLAS 函数会链接失败：把它加进
`src/platform/cublas_library.cpp` 的列表。

## 仓库里有什么

- `src/`、`include/`：引擎（`basalt`、`basalt-bench`、`basalt-vision`）。
- `serve/`：Python 服务器，带 OpenAI 与 Anthropic API 和统计页。
- `tools/`：转换器（`tools/convert/convert.py`）、`.basalt` 读取器（`model_file.py`）、质量套件（`quality_suite/`）、wikitext KLD 门（`ppl_gate.py`）、贪心一致性检查与 tokenizer。
- `tests/`：一致性与单元测试。`data/`：专家 profile（`data/profiles`）与基准夹具（`data/bench`）。

构建不下载任何东西。Basalt 用到的 ggml 与 llama.cpp 部分（量化格式、CPU 点积、MMQ）在 `src/` 与
`include/basalt/ggml/`，按 `THIRD_PARTY_LICENSES` 中的 MIT 许可。

`-DWERROR=ON` 把项目警告变成错误（CI 在 Linux 上开启）。

## 生成器

发布预设在 Linux 上用 Ninja、Windows 上用 Visual Studio。它的两步也可以单独跑，并接收选项：

```sh
cmake --preset release -DBASALT_MODELS=qwen4exp -DBUILD_TESTING=ON
cmake --build --preset release
```

手动（Windows 上在 Developer 提示符下，[平台](platforms.md#在-windows-上构建)）：

```sh
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

手动时，用 Ninja 构建（`-G Ninja`；Debian 与 Ubuntu 上的包名是 `ninja-build`）。`cmake --build build`
随后每 CPU 线程跑一个编译（Ninja 的默认；`-j <n>` 可改数目），一个线程空闲即开始编译：各库并行编译。

用 Unix Makefiles（Linux 上不带 `-G` 时 CMake 的选择），一个库的源文件要等它链接的每个库都构建完才开始，线程会闲置：
同样的全模型构建在相同 `-j` 下慢约三分之一。在那里不带数字的 `cmake --build build -j` 不限制同时运行的编译数，
构建内存可能超过机器总量（单个编译最高约 1 GB）；请给数字，如 `cmake --build build -j 16`。

生成器在构建目录首次配置时定死：要换就配置进新目录，或删掉旧目录。

## 只构建部分模型

`-DBASALT_MODELS=<ids>` 是架构 id 的分号列表，或 `all`——默认值，构建所有模型、含之后新增的。
被排除的模型完全不编译：其 C++ 与 CUDA 源码、内核与测试都跳过——DeepSeek 占掉构建时间的大头。

| 模型 | Id |
| --- | --- |
| Qwen3.8-Flash-Next、Qwen4-35B-A3B | `qwen4exp` |
| DeepSeek-V4.1-Flash | `deepseek41` |
| Qwen3.8-27B | `qwen35` |
| Qwen3.6-35B-A3B | `qwen35moe` |
| Hy4-flash | `hy4flash` |
| Inkling 2 Mini | `inkling2` |
| ERNIE-5.5-Flash | `ernie55` |
| Gemma 4 | `gemma4` |
| GLM-5.3-Flash | `glm5next` |

```sh
cmake -S . -B build -DBASALT_MODELS=qwen4exp                  # 仅 Flash-Next 与 Qwen4-35B-A3B
cmake -S . -B build -DBASALT_MODELS=deepseek41                # 仅 DeepSeek
cmake -S . -B build -DBASALT_MODELS=qwen35                    # 仅 27B
cmake -S . -B build -DBASALT_MODELS=hy4flash                  # 仅 Hy4-flash
cmake -S . -B build -DBASALT_MODELS=inkling2                  # 仅 Inkling 2 Mini
cmake -S . -B build -DBASALT_MODELS=ernie55                   # 仅 ERNIE-5.5-Flash
cmake -S . -B build "-DBASALT_MODELS=qwen4exp;deepseek41"     # 列表；分号要加引号
```

对单配置生成器，未设置构建类型时 Basalt 默认 `Release`。传 `-DCMAKE_BUILD_TYPE=Debug` 以调试配置构建。

未知 id 或空值会停下配置并列出有效 id。被排除模型的包在加载时失败，报错形如
`architecture is 'deepseek41', a Basalt model this build left out (built with BASALT_MODELS=qwen4exp); rebuild with cmake
-DBASALT_MODELS="qwen4exp;deepseek41;qwen35" to load it`。该值保存在构建目录的缓存里：要改再传一次该选项
（`-DBASALT_MODELS=all` 回到全部模型）。

## 测试

用 `-DBUILD_TESTING=ON` 配置、构建，然后跑 `ctest --test-dir build`。

- 内核一致性测试需要 GPU。`expert_parity` 与 `pool_test` 用合成夹具；`--file experts.bin` 检查真实 blob。
- Python 测试：`uv sync --group test` 后在仓库根跑 `.venv/bin/python -m pytest -q`。`pytest.ini` 点名 `serve/tests` 与 `tools`，服务器、工具、转换器与迁移测试一轮跑完。CTest 跑把原生可执行文件作为参数的驱动。
- Tokenizer 一致性：用 `-DBASALT_TOKENIZER_DIR=<某个包的 tokenizer/ 目录>` 注册 `tokenizer_parity`。

尾部过读（tail over-read）指读越过了张量拥有的最后一个字节，而驱动按 slab 分发设备内存，所以落在相邻分配字节里的
过读用普通的 `compute-sanitizer --tool memcheck` 抓不到。`tools/run_sanitizer.sh` 在
`--tool memcheck --padding 65536` 下跑一致性测试（在每个分配后加保护带），并先跑两个植入过读、必须报错的对照：
没有它们，绿跑证明不了任何事。sanitizer 返回目标自身的退出码，所以门控还读 sanitizer 打印的错误计数：
触发过读却仍以 0 退出的目标不算通过。

`basalt-bench` 从 `data/bench` 读提示词（在仓库根目录运行，或传 `--fixtures DIR`）。