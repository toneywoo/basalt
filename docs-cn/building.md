> 译自 [docs/building.md](../docs/building.md)｜基线 commit `d5f512f9f`（2026-12-30 随上游 main 重译）｜2026-12-12 译｜[索引与约定](INDEX.md)

# 构建与测试

`cmake --workflow --preset release` 配置 `build/` 并把默认模型构建进 `bin/`、把服务器的 Python 环境构建进
`.venv`（[README](README.md) 的快速开始）。本页其余部分面向你自己的构建：只构建部分模型、测试、或换一个生成器。
Windows：[平台](platforms.md)。

## 构建需要什么

配置在任何东西编译之前检查这些，缺什么就停下，用一行点名缺的是什么、它找到了什么、去哪里拿：

- nvcc。最低要求是 `.github/workflows/release.yml` 里默认 `CUDA_VERSION` 的 `major.minor` 部分。
  全新配置时，设 `-DCMAKE_CUDA_COMPILER=/path/to/nvcc` 来选它，或设 `CUDACXX`。否则搜索把 `CUDA_PATH`
  当作 `PATH` 之前的提示，`/usr/local/cuda/bin` 作为回退。Visual Studio 使用工具集的 `cuda=` 或
  `CUDA_PATH` 的工具包，后者需要它的 Visual Studio 集成。
- Basalt 能用来构建的生成器：Ninja（`PATH` 上有 `ninja`；Windows 上要在 Visual Studio 环境内）、Unix
  Makefiles，或 Visual Studio 2022 或更新。
- Linux 上 GCC 13 或更新，Windows 上 MSVC 19.44 或更新。Clang 照单全收，未经测试。

`CMakePresets.json` 需要 CMake 3.30 或更新（它选用 `cmake/presets/` 下主机的预设文件）；手动配置需要 3.24。

要把源码构建与发布压缩包对比，检查配置时的 `basalt: nvcc` 行与[发布清单](release-manifest.md)里压缩包的
`cuda_version`。工具包可能因平台而异。

例如，解码窗口乘积在 CUDA 13.2 或更新上直接把 FP4（E2M1）与 FP8（E4M3）转成 BF16，在 13.0 或 13.1 上
经 FP16 转。在这些路径之间切换需要重新构建。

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

## 经常构建

[ccache](https://ccache.dev) 跨构建目录与工作树保有编译对象；为三种语言都点名它：
`-DCMAKE_C_COMPILER_LAUNCHER=ccache -DCMAKE_CXX_COMPILER_LAUNCHER=ccache -DCMAKE_CUDA_COMPILER_LAUNCHER=ccache`。没有
启动器时，GCC 构建从一个预编译头加载标准库（`cmake/precompiled_header.cmake`）；ccache 看穿不了它，所以点名
启动器会把它关掉。没有启动器时，彼此归属的文件还作为一个编译（`cmake/batches.cmake`），所以一个文件独用的
名字不得出现在它的邻居里；`tools/check_batches.py build` 说出哪些是。

## 可选的主机优化

这三项设置默认关闭，在 Linux 上用 GCC 对 C、C++ 与 nvcc 的主机遍独立生效。需要各自
`bin/` 的每个构建使用单独的工作树（worktree）。把 `PACK` 换成模型文件。

- `-DBASALT_HOST_TUNE=<cpu>` 给 C、C++ 与 nvcc 主机编译器传 `-mtune=<cpu>`。例如用
  `-DBASALT_HOST_TUNE=znver5` 或 `-DBASALT_HOST_TUNE=skylake`。CMake 检查三者都接受该目标。
  调优保留基线 ISA、按文件的向量 flag 与运行时 CPU 检查。要恢复编译器默认，
  用 `-DBASALT_HOST_TUNE=` 重新配置。
- `-DBASALT_PGO=GENERATE` 用线程安全的计数器给 C 与 C++ 插桩。在具有代表性的请求上训练，
  然后用 `-DBASALT_PGO=USE` 重新配置同一个构建目录以读取它的 `pgo/` 配置文件。各阶段之间
  保持源码、编译器、路径与其他选项不变。其中任何一项变化时用一个全新的构建目录。

```sh
cmake -S . -B build-pgo -G Ninja -DBASALT_MODELS=mistral5 -DBASALT_PGO=GENERATE
cmake --build build-pgo --target basalt-bench
bin/basalt-bench --model PACK -t conv,struct,prose
cmake -S . -B build-pgo -DBASALT_PGO=USE
cmake --build build-pgo --target basalt-bench
```

- `-DBASALT_BOLT=ON` 在 `basalt` 里保留重定位并添加两个目标。安装 `llvm-bolt` 及其插桩
  运行时。插桩的引擎在退出时把 `basalt.fdata` 写进构建目录。在一个会话里训练它，
  在重新构建之前优化同一个二进制。优化后的副本把 `bin/basalt` 留在原处。

```sh
cmake -S . -B build-bolt -G Ninja -DBASALT_MODELS=mistral5 -DBASALT_BOLT=ON
cmake --build build-bolt --target basalt-bench bolt-instrument
bin/basalt-bench --engine bin/basalt-instrument --model PACK -t conv,struct,prose
cmake --build build-bolt --target bolt-optimize
bin/basalt-bench --engine bin/basalt-bolt --model PACK -t conv,struct,prose
```

要把三者合用，在第一次 PGO 配置时加上 `-DBASALT_HOST_TUNE=znver5 -DBASALT_BOLT=ON`。`USE` 构建之后，
从 `bolt-instrument` 构建开始跑 BOLT 步骤，把 `build-bolt` 换成 `build-pgo`。

## 只构建部分模型

`-DBASALT_MODELS=<ids>` 取架构 id 的分号列表或 `all`（默认）。`all` 自动包含新模型、
跳过已弃用的架构。用下面的 id。选中一个 id 包含它那一行的所有模型。

Qwen3.6-35B-A3B 已弃用。运行已有的包请用 [Qwen4-35B-A3B](models/qwen4-35b-a3b.md)、
或显式包含 `qwen35moe`。Qwen3.6-27B 与 Qwen3.8-27B 在默认构建里都仍用 `qwen35`。

| 模型 | Id |
| --- | --- |
| Qwen3.8-Flash-Next、Qwen4-35B-A3B | `qwen4exp` |
| DeepSeek-V4.1-Flash | `deepseek41` |
| Qwen3.6-27B、Qwen3.8-27B | `qwen35` |
| Qwen3.6-35B-A3B（已弃用、选装） | `qwen35moe` |
| Hy4-flash、Hy4.1-flash | `hy4flash` |
| Inkling 2 Mini | `inkling2` |
| ERNIE-5.5-Flash | `ernie55` |
| Gemma 4 | `gemma4` |
| GLM-5.3-Flash | `glm5next` |
| Mistral 5 Nano | `mistral5` |
| Muse Glimmer 1.5 | `museglimmer` |

```sh
cmake -S . -B build -DBASALT_MODELS=qwen4exp                  # 仅 Flash-Next 与 Qwen4-35B-A3B
cmake -S . -B build -DBASALT_MODELS=deepseek41                # 仅 DeepSeek
cmake -S . -B build -DBASALT_MODELS=qwen35                    # 稠密 27B 模型
cmake -S . -B build -DBASALT_MODELS=qwen35moe                 # 仅 Qwen3.6-35B-A3B
cmake -S . -B build -DBASALT_MODELS=hy4flash                  # Hy4-flash 与 Hy4.1-flash
cmake -S . -B build -DBASALT_MODELS=inkling2                  # 仅 Inkling 2 Mini
cmake -S . -B build -DBASALT_MODELS=ernie55                   # 仅 ERNIE-5.5-Flash
cmake -S . -B build "-DBASALT_MODELS=qwen4exp;deepseek41"     # 列表；分号要加引号
```

对单配置生成器，未设置构建类型时 Basalt 默认 `Release`。传 `-DCMAKE_BUILD_TYPE=Debug` 以调试配置构建。

未知 id 或空值会停下配置并列出有效 id。被排除模型的包在加载时失败，报错形如
`architecture is 'deepseek41', a Basalt model this build left out (built with BASALT_MODELS=qwen4exp); rebuild with cmake
-DBASALT_MODELS="qwen4exp;deepseek41" to load it`。该值保存在构建目录的缓存里：要改再传一次该选项
（`-DBASALT_MODELS=all` 回到默认模型）。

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