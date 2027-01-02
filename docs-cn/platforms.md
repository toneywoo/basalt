# 平台

> 译自 [docs/platforms.md](../docs/platforms.md)｜基线 commit `cf67a365`（2027-01-02 随上游 main 重译）｜2026-12-12 译｜[索引与约定](INDEX.md)

Linux x64 与 Windows x64（NVIDIA Blackwell，sm_120），以及带集成 Blackwell GPU（sm_121）的 Arm64：DGX Spark 上的 Linux 与 RTX Spark 笔记本上的 Windows on Arm，见 [arm64](arm64.md)。引擎的测试与基准都在 Linux x64 上进行。CI 构建全部四种平台并在每种上跑 CPU 测试。GPU 测试与质量套件需要一张卡。

主卡是本构建的 Blackwell（x86-64 上 sm_120，Arm64 上 sm_121），多 GPU 层级有一个例外：以 `-DPEER_ADA=ON` 或 `-DPEER_AMPERE=ON` 构建时，一块 sm_89（Ada）或 sm_86 / sm_80（Ampere）的副卡可以作为 Flash-Next、GLM-5.3-Flash、DeepSeek 或 Hy4-flash 的对等卡，持有并计算专家（`gpu-mode peer`，见 [GPUs](configuration/gpus.md#较老的副卡)）；其余路径与其余架构都只支持 Blackwell。

| | Linux | Windows | Linux Arm64 | Windows Arm64 |
| --- | --- | --- | --- | --- |
| 操作系统 | x86-64，AVX2（有 AVX-512 时用之） | Windows 10 1903+ x64 | Armv8.2 带点积指令、集成 sm_121 GPU | Windows 11 Arm64，同样的集成 sm_121 GPU |
| 编译器、构建 | GCC 13+、CMake 3.30+、Ninja | MSVC 19.44+（VS 2022 或更新）、CMake 3.30+ | GCC 13+、CMake 3.30+、Ninja | MSVC 19.44+（VS 2022 或更新）、CMake 3.30+ |
| CUDA、Python | 13、3.12-3.14 | 13、3.12-3.14 | 13、3.12-3.14 | 13.4+、3.12-3.14 |

CMake 3.30 是 `CMakePresets.json` 需要的；手动配置要 3.24。配置在任何东西编译之前检查 CUDA 版本、编译器与生成器（[building](building.md#构建需要什么)）。uv 做 Python 环境，并在没有 Python 3.12-3.14 的机器上装一个。

## 发布压缩包

每个发布版带 `basalt-vX.Y.Z-linux-x64.tar.gz`、`basalt-vX.Y.Z-linux-arm64.tar.gz`（DGX Spark 的，为 12.1 构建）、`basalt-vX.Y.Z-windows-x64.zip` 与 `basalt-vX.Y.Z-windows-arm64.zip`（RTX Spark 的，同样为 12.1 构建）：`bin/`（`basalt`、`basalt-bench`、`basalt-device`、`basalt-vision`）、`serve/`、`tools/`（服务器所导入的部分）、`data/`、`docs/`、`pyproject.toml` 与 `uv.lock`，以及许可证。不含 CUDA 库，也不含 Python 环境。需要：

- R580 分支或更新的 NVIDIA 驱动。x64 与 Linux Arm64 压缩包用 CUDA 13.0.2 构建，其 Linux 最低要求是 580.95.05；NVIDIA 自 13.0 起不再公布 Windows 最低要求，Windows 上请用当前驱动。`windows-arm64` 压缩包用 CUDA 13.5.0 构建，需要 R616 分支或更新的 Windows-on-Arm 驱动（CUDA 13.4 点名的是 616.41），这是首个为 RTX Spark 设备提供 CUDA 支持的分支。Linux 上，615 分支在 615.71.09 之前的构建会让每条回复无限循环：输出打转或看似乱码时，先升级驱动再做别的。
- cuBLAS 13（`libcublas.so.13` 与 `libcublasLt.so.13`；Windows 上是 `cublas64_13.dll` 与 `cublasLt64_13.dll`），在系统找得到的地方：Linux 上是加载器的路径（`ldconfig` 或 `LD_LIBRARY_PATH`；源码构建还会看它构建所用的工具包文件夹）；Windows 上从 `https://developer.download.nvidia.com/compute/cuda/redist/libcublas/windows-x86_64/`（Arm64 上是 `windows-arm64/`）下载 CUDA 13 的 `libcublas` zip、把 `bin\x64\cublas64_13.dll` 与 `bin\x64\cublasLt64_13.dll`（Arm64 上是 `bin\arm64\`）拷到 `basalt.exe` 旁边（或把那个文件夹放进 `PATH`），或安装 CUDA 13 工具包。CUDA 运行时链进程序。没有 cuBLAS 程序仍能启动；`bin/basalt doctor` 与 `bin/basalt serve` 会说它缺失以及怎么安装。Windows-on-Arm 机器上 x64 压缩包加载不了 Arm64 的 cuBLAS（x64 进程加载不了 Arm64 DLL）并拒绝 sm_121 GPU：那里请用 `windows-arm64`。
- v0.9.0 的 Windows 压缩包与使用动态 MSVC 运行时的构建，要按压缩包的架构安装 [Visual C++ v14 Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist)。那些可执行文件在 `doctor` 能运行之前需要它。当前的源码构建默认静态链接 MSVC 运行时。
- Linux 压缩包需要 glibc 2.38 与提供 `GLIBCXX_3.4.32`（GCC 13 的）的 libstdc++。两者都在 Ubuntu 24.04 上构建，因此在 Ubuntu 22.04（glibc 2.35）上无法启动，报 `version 'GLIBC_2.38' not found` 与 `version 'GLIBCXX_3.4.32' not found`。在这样的主机上请从源码构建，或使用容器镜像；没有更老基线的压缩包。Ubuntu 22.04 上的源码构建需要 GCC 13+ 与 CMake 3.24+，而该发行版不带（只有 GCC 11.4 与 CMake 3.22），得先升级工具链。
- 服务器的 Python 环境在压缩包顶层目录的 `.venv` 中，`bin/basalt serve` 在其存在时会使用它。[uv](https://docs.astral.sh/uv/getting-started/installation/) 按 `uv.lock` 钉住的版本做它，并在机器没有 Python 3.12-3.14 时装一个：

```sh
cd basalt-vX.Y.Z-linux-x64                   # 先 tar xzf 解压；Windows 上 unzip
uv sync
bin/basalt doctor                            # 驱动、GPU、cuBLAS、FFmpeg 与 Python 包，每一个问题一行
```

之后按 README 快速开始从模型下载做起：`bin/basalt serve --config basalt_config.json`。`bin/basalt-bench` 会启动旁边的 `basalt` 并读取压缩包里的 `data/bench`。

## 容器镜像

用 Docker 从干净的检出构建。镜像包含引擎、服务器、Python 环境、cuBLAS 与 FFmpeg 运行时库。构建不需要 GPU。要运行它，安装 NVIDIA container runtime 与兼容的主机驱动。默认目标是 x86-64 上的 sm_120 与 Arm64 上的 sm_121。

```sh
docker build -t basalt .
mkdir -p appdata/basalt models
```

要只构建两个[架构](building.md#只构建部分模型)，例如，在最后的点之前加 `--build-arg 'BASALT_MODELS=qwen4exp;deepseek41'`。默认的 `all` 跳过已弃用的架构。

把包放进 `models/`、把[配置](README.md#加载-qwen4)放进 `appdata/basalt/basalt_config.json`。文件里用 `/models/` 路径，并在启动前给 UID 1000 对 `appdata/basalt` 的写权限。

```sh
docker run --rm --runtime=nvidia -e NVIDIA_VISIBLE_DEVICES=all \
    -v "$PWD/appdata/basalt:/data" -v "$PWD/models:/models:ro" -p 127.0.0.1:8080:8080 basalt
```

`/data` 放 `basalt_config.json`（v2；`tools/migrations/config_v1_to_v2.py` 可转换旧文件），服务器的每模型目录在 `~/.cache/basalt` 下，即 `HOME` 指向之处：其引擎日志，以及对话磁盘层级开启时的该层级。模型包就地读取，所以包放在 `/models`，配置里用挂载路径指名它们（`/models/<pack>.basalt`）；配置中的路径相对于配置文件。入口命令是 `basalt serve --config /data/basalt_config.json --host 0.0.0.0`，镜像名之后的参数跟随其后（`--api-key KEY`）。在 `-p 127.0.0.1:8080:8080` 中，第一个端口是主机本地的，第二个必须与 `server.port`（默认 8080）相同。GPU 编号指容器内可见的卡。

服务器以 `basalt`（uid 与 gid 1000）运行，它只拥有 `/data`，只写 `/data` 与 `/tmp`，所以镜像以只读根运行。`/data` 必须在容器内对 uid 1000 可写，包括 Docker 创建的或旧镜像写过的目录：`sudo chown -R 1000:1000 appdata/basalt` 一次即可。带 `userns-remap` 的守护进程把 uid 1000 跑为主机上 remap 范围的起点加 1000（`grep dockremap /etc/subuid`），那就 chown 给那个 uid。rootless Docker 或 Podman 时，在容器内跑 chown：`docker run --rm --user 0 --entrypoint chown -v "$PWD/appdata/basalt:/data" basalt -R 1000:1000 /data`。Podman 上改用 `--userns=keep-id:uid=1000,gid=1000`，让它用户拥有的目录保持可写。
### 硬化部署

这个例子用一块 GPU、只读根与一个 API 密钥文件。它丢掉所有 capabilities 并限制进程数。

```sh
docker run -d --name basalt --runtime=nvidia -e NVIDIA_VISIBLE_DEVICES=0 \
    --read-only --tmpfs /tmp --cap-drop ALL --security-opt no-new-privileges --pids-limit 2048 \
    -v "$PWD/appdata/basalt:/data" -v "$PWD/models:/models:ro" -v "$PWD/secrets:/run/secrets:ro" \
    -p 127.0.0.1:8080:8080 basalt --api-key-file /run/secrets/api_key
```

密钥在 `secrets/api_key`，uid 1000 可读。挂载的是文件夹而不是文件，因为运行时可能无法在只读根里创建文件的挂载点。`--pids-limit` 计的是线程，CPU 专家池随核/线程数伸缩：核特别多的机器上调高它。

基准与质量数字描述的是原生运行，不是容器。

## 平台代码

操作系统相关代码只存在于平台层之后：[platform code](architecture/platform-code.md)。

## 视频用的 FFmpeg

视频输入在运行时加载 FFmpeg 的共享库（6、7、8 或 9 版的 libavformat、libavcodec、libavutil 与 libswscale；发布压缩包不含它们）。它从不运行 `ffmpeg`，所以 `PATH` 上的 `ffmpeg` 可执行文件不启用视频。Linux：发行版的运行时包（Ubuntu 26.04 上是 `libavformat62` 及其同族，24.04 上是 `libavformat60`），由系统加载器找到。Windows：与 `basalt.exe` 同目录或位于某个 `PATH` 目录中的共享版 FFmpeg 构建（8 版是 `avformat-62.dll`，9 版是 `avformat-63.dll`，及其余库，来自 gyan.dev 或 BtbN）；当前目录永远不会被搜索。gyan.dev 的 essentials 与 full zip 附带不带 DLL 的静态 `ffmpeg.exe`，所以 `ffmpeg -version` 能用而 `basalt doctor` 仍报告没找到 FFmpeg 库；只把可执行文件放上 `PATH` 的安装器有同样效果。改用共享 zip、把它的 DLL 放在一起，并把该文件夹加入 `PATH` 后打开一个新终端。没有它们时视频关闭，服务器会说明原因。它们加载成功时 `basalt doctor` 打印 `video input: <release> from <path>`，加载不成功时打印带原因的警告。GPU 解码需要带 NVDEC 的 FFmpeg 构建（发行版包以及 gyan.dev 与 BtbN 的构建都有）；没有则帧在 CPU 上解码。

## WSL2

Linux 压缩包在 WSL2 下运行，使用 Windows 驱动的 CUDA 库（`/usr/lib/wsl/lib`，它转发到 `/usr/lib/wsl/drivers/` 下的驱动存储）。

- 发行版内装了 Linux NVIDIA 驱动包（Ubuntu 的 `libnvidia-compute-*`，CUDA 元包或无人值守升级可能带入）会把自带的 `libnvidia-ptxjitcompiler.so.1` 放进 `/usr/lib/x86_64-linux-gnu`。`/usr/lib/wsl/lib` 里没有它，于是 Windows 驱动的 `libcuda` 加载了那个版本不匹配的副本，引擎启动即在 `cudaGetDeviceCount` 内以 `SIGSEGV` 死亡（栈中有 `__cuda_CallJitEntryPoint`）。移除该包（NVIDIA 的 WSL 指南说不要在 WSL 内装 Linux 驱动），或把存有配套库的驱动存储目录放到库路径最前：

```sh
export LD_LIBRARY_PATH="$(dirname "$(ls /usr/lib/wsl/drivers/nv_dispi.inf_amd64_*/libnvidia-ptxjitcompiler.so.1 | head -1)"):$LD_LIBRARY_PATH"
```

- 如果启动的时间大多花在 `placed   ram` 上，检查 `.basalt` 文件放在哪里。`/mnt/c` 下的包即使可执行文件在 Linux 上也经 Windows 挂载读取。在[发行版的 Linux 文件系统](https://learn.microsoft.com/en-us/windows/wsl/filesystems)上试同一个包，例如 `~/models` 下。拷贝之前在发行版内部与持有其虚拟盘的 Windows 盘上都检查空闲空间。保持构建与标志固定并比较冷启动。温的文件缓存可能掩盖差异。
- WSL2 把所有磁盘报告为旋转盘（`lsblk -d -o NAME,ROTA` 对 SSD 也显示 1），因此无论用的什么盘，那里都会出现 n-gram 表在旋转磁盘上的启动警告。
- WSL2 [限制页锁定的主机内存](https://docs.nvidia.com/cuda/wsl-user-guide/index.html#known-limitations-for-linux-cuda-applications)（`cudaHostAlloc` 与 `cudaHostRegister` 被拒绝，内核日志里有 `hv_vmbus: Failed to establish GPADL`），远低于客户机的 RAM。Basalt 为常驻专家与图像编码器的权重回退到可页化的主机内存；GPU sidecar 或默认池碰到映射或钉住分配错误（例如一次失败的 `cudaHostRegister` 之后的 `verify: mapped staging allocation failed`）时，调低 `--conversation-cache-mib` / `--checkpoint-pool-mib`（给至少两个检查点留空间）或试 `--vision cpu`（更慢、不钉权重）。在 systemd 下，确保 `/usr/lib/wsl/lib` 在 `PATH` 上、好找到 `nvidia-smi`。

## Windows 的限制

- 便携式主机注册保持在可见适配器的 DXGI 非本地限额之内，给驱动留有余量。整专家切片保留自己的设备别名；未注册的尾部锁定在工作集内。Qwen 与 DeepSeek 的常驻 RAM 层级在支持时使用 CUDA host VMM，回退为普通注册。host VMM 映射及其钉住预算限于模型的卡，而不是因卸载的编码器或起草器而可见的额外卡。映射到单个适配器的 host VMM，Basalt 留出 DXGI 非本地预算的 2%（至少 1 GiB）外加 512 MiB 给延迟的用量更新。层级进入之后，Mistral 5 被路由读取的缓冲可以用那 512 MiB、绝不动预留的其余部分。本地显存限额仍可能让一些层保持可分页。基于分配的钉住（allocation-backed pins）在 SLEEP/WAKE 之间保留在 RAM 中；专家缓存仍可交还其显存。
- 驱动把每个 GPU 分配与全部页锁定 RAM 计入承诺内存（commit charge，RAM 加页面文件），因此专家在 RAM 中的模型需要的承诺量可能多于其 RAM 用量。无法钉住内存的加载会说明当时有多少承诺空闲；接近零时，更大的页面文件可以让它加载。RAM 与承诺分开判断：引擎放进 RAM 的东西按两者都容得下定尺寸（专家与主机缓冲在空闲承诺内存之内；那些、预留与操作系统文件缓存的份额在空闲 RAM 之内，因为缓存不占承诺内存）。承诺内存成为计划的界限的时候，启动日志说 `commit charge`。单纯低的承诺内存既不挡加载也不挡请求，因为可能是 GPU 的内存把它填满了。低于 RAM 预留时引擎不在 RAM 里驻留对话、并说 `commit charge low`。只有当剩下不足 64 MiB 且 Windows 拒绝再承诺（系统管理的页面文件先增长）时，它才以 `commit charge used up` 停止。
- 共享专家层级与其旁边的提示词路径在文件缓存周围读文件专家，除非空闲 RAM 能把它们每一个都缓存住，于是缓存不会长进 RAM 预留。NTFS 上这样的读取一次一个跑、因为包也被映射，所以每个至多几 MiB。失败的直接读取回退到文件缓存。它们全都放得下时，读取保持缓存，例外是在层拆分 stage 的自动定尺寸层级旁边或带 peer 卡时。
- 大页需要“锁定内存页”权限（Administrators）。没有它，引擎使用 4 KiB 页并在启动时说明。
- 没有共享 arena 文件，没有 cgroup 限制。`--ple-io direct` 经文件缓存读取。
- `basalt serve` 把 Python 服务器作为子进程运行。
- 接显示器的 GPU 可能触发驱动的超时（TDR）。调高 `HKLM\SYSTEM\CurrentControlSet\Control\GraphicsDrivers` 下的 `TdrDelay`。
- 驱动桌面的卡其显存在多次启动之间会变动，因此贪心输出可能次次不同。钉住 `expert-cache` 并调高 `vram-reserve-mib` 可获得可复现的输出。
- Windows 上不测量质量，也没有为其发布的头条基准数字。Windows 问题请以 `windows` 标签报告 issue。
- CI 没有卡，因此从不跑 `gpu` 标签的测试，也看不到那些到处都失败的测试。在为压缩包构建的 Windows-on-Arm 机器上，CPU 套件全部通过，GPU 套件的失败是这些：三个测试用 `std::normal_distribution` 抽取的输入对照另一台机器上记录的哈希打分，其数字属于标准库；`prefill_mmq_mxfp4_test` 在 IQ2_XS 与 IQ2_S 上的 gate/up 检查以 1.5e-5 对着其 1e-5 容差；两者都不为某一台机器重录或重调。`gqa_attn_parity` 的冻结哈希为每个库的抽取各有一套，在这台机器上取 MSVC 的那套，所以其差异不在抽取：读 int8 缓存的运行符合记录，读 fp16 缓存的不符。这里看似引擎的故障其实是检查自身的问题：`dense_tc_parity` 的 swiglu-down 用 `cudaMemcpy`（传统流）上传其权重与 gate、up，却在文件其他各处都用的非阻塞流上启动它们，于是一个仍在途的可分页拷贝与启动发生竞争；该文件另外两处启动点正因如此先做了设备同步。#2085 把三次拷贝排到启动流自己的队列上，检查通过；没有涉及引擎路径。

## 在 Windows 上构建

从任意 shell，只要有 Visual Studio 2022 或更新（其"使用 C++ 的桌面开发"工作负载）以及装在其后的 CUDA 工具包：

```bat
cmake --workflow --preset release
```

该预设使用安装的最新的 Visual Studio、不需要 Developer 提示符。Basalt 检查 `CUDA_PATH` 指名的 CUDA 工具包的 Visual Studio 集成。要选一个特定的工具包，从一个全新的构建目录开始、分别运行配置与构建步骤。把 `<path>` 换成工具包的目录。

```bat
cmake --preset release -T "cuda=<path>"
cmake --build --preset release
```

Ninja 构建从所构建架构的 Developer 命令提示符跑（或在 Arm64 机器上执行 `vcvarsall.bat x64`、`vcvarsall.bat arm64` 之后）：

```bat
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTING=ON
cmake --build build
ctest --test-dir build -L cpu -j 8 --output-on-failure
```

配置与构建要用相同的控制台代码页与编译器语言。如果先前的构建打印了 `/showIncludes` 行、而 `ninja -C build -t deps` 显示 C++ 对象的依赖为零，重新配置并运行一次 `cmake --build build --clean-first`，替换那些对象及其缺失的头文件记录。

Arm64 上 CUDA 架构默认为 121，且需要 CUDA 13.4 或更新，这是首个支持 Windows-on-Arm 的版本（[arm64](arm64.md)）。Arm64 机器上的 x64 提示符会构建出 x86-64 二进制，它随后在启动时拒绝那块 GPU。

无论生成器是什么，可执行文件都落在 `bin/`（Visual Studio 生成器否则会把它们放进 `bin/Release`，离 `data/` 很远）。

`-DBASALT_MODELS` 与在别处一样只构建部分模型（见[构建](building.md#只构建部分模型)）。

若测试创建夹具失败，把 `TEMP` 与 `TMP` 指进构建树。CUDA 13.2+ 的头文件需要 `/Zc:preprocessor`；CMakeLists 已把它传给 nvcc 的主机编译器。

### 用 Ninja 检查增量构建

如果 MSVC 的 `/showIncludes` 前缀与 CMake 为 Ninja 记录的不同，一次头文件编辑可能留下按不同布局构建的对象。在 `-DBUILD_TESTING=ON` 下，全量构建之前检查 Ninja 是否记录了一个已知的 C++ 头文件：

```bat
cmake --build build --target platform_compiler_test
ctest --test-dir build -R "^ninja_header_deps$" --no-tests=error --output-on-failure
```

对 Ninja Multi-Config，构建加 `--config Release`、CTest 加 `-C Release`。`STALE` 条目意味着依赖日志不再与对象匹配。先重建测试目标。

如果 Ninja 报告 `#deps 0` 或遗漏 `basalt/platform/compiler.hpp`，在一个全新的构建文件夹里配置、并从同一个 Developer 命令提示符构建，保持编译器语言与代码页不变。安装了英文 MSVC 语言包时，可以在两步之前运行 `set VSLANG=1033`。使用编译缓存时，不用它重试。在新文件夹里重复该检查，然后在那里重建所有目标。检查通过之前，每次头文件更改后都用 `cmake --build build --clean-first`。

## 两种构建之间的数值

CPU 专家内核在 Windows 上由 MSVC 编译、Linux 上由 GCC 编译，x86-64 上用 AVX2 与 AVX-512，Arm64 上用 NEON。在同一提交上，`expert_parity` 与 `pool_test` 在两边都是 0 失败，且 pool 输出与串行运行逐位一致。

贪心 token 在两种构建之间可能有差异。一种构建各次运行之间是一致的，所以差异来自宿主机编译器的 CPU 专家代码。Windows 构建的质量未跑过（见[质量](precision/quality-suite.md)）。