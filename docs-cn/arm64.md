# Arm64 与集成 Blackwell GPU

> 译自 [docs/arm64.md](../docs/arm64.md)｜基线 commit `cf67a365`（2027-01-02 随上游 main 重译）｜2026-12-12 译｜[索引与约定](INDEX.md)

Basalt 为带计算能力 12.1 的集成 Blackwell GPU 的 Arm64 构建：Linux 上是 DGX Spark 的 GB10 与
构建于它的机器；Windows on Arm 上是 RTX Spark 笔记本的 N1X。一个构建为一个 CPU 架构与一个计算
能力。带 12.0 的 x86-64 是默认的、在[平台](platforms.md)里描述。

## 构建

每个发布带一个 `linux-arm64` 与一个 `windows-arm64` 压缩包、都为 12.1 构建
（[发布压缩包](platforms.md#发布压缩包)）；从源码构建：

Linux 需要 CUDA 13、GCC 13+、CMake 3.24+ 与 Ninja、如 x86 上那样。

```sh
export CUDACXX=/usr/local/cuda/bin/nvcc
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_CUDA_ARCHITECTURES=121 -DBASALT_MODELS=all -DBUILD_TESTING=ON
cmake --build build
ctest --test-dir build -L cpu -LE avx512 -j 8 --output-on-failure
```

`-DBASALT_MODELS="inkling2;qwen4exp"` 只构建点名的模型、对首次构建快得多；`all` 构建每个模型。

`CUDACXX` 点名工具包自己的 `nvcc`：发行版 CUDA 包的 `nvcc` 可能在系统 glibc 的
`math-vector.h` 的一个 SVE 声明上停下。CMake 从机器挑出 Arm64 并把架构默认为 121、所以
`-DCMAKE_CUDA_ARCHITECTURES=121` 只是说出它。Arm64 主机上的 `-DCMAKE_CUDA_ARCHITECTURES=120` 为离散卡构建。
一个二进制持有一个能力的代码、并在启动时拒绝另一能力的卡。

需要 GPU 的测试在机器上如 x86 上一样运行。x86 kernel 的 AVX 测试与基准不在 Arm64 上构建。

### Windows on Arm

需要 CUDA 13.4 或更新（CUDA 对 Windows on Arm 的支持始于 13.4、它的 `windows-arm64` 包始于 13.4.1；13.5 与
MSVC 19.52 被测试过）与带 Arm64 编译器的 MSVC 工具链。从 Arm64 开发者提示符、或在
`vcvarsarm64.bat` 之后、如[在 Windows 上构建](platforms.md#在-windows-上构建)那样：

```bat
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_CUDA_ARCHITECTURES=121 -DBASALT_MODELS=all -DBUILD_TESTING=ON
cmake --build build
ctest --test-dir build -L cpu -LE avx512 -j 8 --output-on-failure
```

提示符是在 Windows 上挑架构的：x64 提示符构建 x86-64 二进制、它随后在启动时拒绝这块 GPU。
NEON kernel 在 MSVC 下与 GCC 下是同样的源码、CMake 自己找到工具包的 `lib/arm64` 导入库。
用 Arm64 Python 服务它。

## Arm64 构建改变什么

- **CPU kernel 是 NEON。** 包用到的每个格式的点积与激活量化器由 llama.cpp 的
  Arm 代码生成（`tools/port/extract_ggml_neon.py`）、NVFP4、MXFP4、MXFP8 与 Q2_0 行是 Basalt 自己的、视觉编码器的 CPU 乘积按 AVX2 文件的次序折叠它的
  通道。它们需要 Armv8.2 点积：GCC 与 Clang 被传入 `-march=armv8.2-a+dotprod`、MSVC 没有
  这样的开关、所以它的门槛是派发已经查看的运行时探测（`cpu_has_arm_dotprod`）。
- **没有源码没有要求的融合乘加。** 构建设 `-ffp-contract=off`、所以标量参考按它在
  x86 上的方式舍入；kernel 要求它们想要的 FMA。MSVC 自己不收缩任何东西、不需要开关。
- **内存次序。** x86 保持加载与存储有序；Arm64 不。平台层（`compiler.hpp`）有 `store_fence`、
  `load_fence`、`prefetch` 与 `cpu_relax`（`isb`）；轮询 GPU 或另一线程所写字的词的主机线程在读取那个词覆盖的东西之前拿一个加载
  围栏、发布它的先拿一个存储围栏。
- **同步拷贝。** 来自 pageable 内存的 `cudaMemcpy` 可以在字节到达设备之前返回、独立卡与
  集成 GPU 都一样、且非阻塞流不为它们等待。字节被这样的流读取的同步拷贝必须经过
  `core/device_copy.hpp`、它在之后同步默认流。

## 内存

CPU 与 GPU 共享一个内存池。GB10 的驱动把系统的空闲内存（MemFree）报告为 GPU 的空闲
内存、所以页缓存算作已用：一次大下载或文件读取之后紧跟着它可以报告系统可用量的一小部分。它的分配按需取回页缓存、所以 NVML 不给卡尺寸之处规划器把
集成 GPU 的空闲内存读作主机的可用 RAM（`core/gpu_mem_info.hpp`）、至多池的总量：Linux 上的
`MemAvailable`、Windows 上的 `GlobalMemoryStatusEx`、它把文件缓存排除在它叫可用的之外、因而给出 OS
计数的空间而不是分配可以靠逐出赢回的空间。NVML 也报告 carve-out 尺寸之处、见下文。
启动时 Basalt 为每块集成卡记一行、驱动自己的数字在主机的旁边：

```
basalt: gpu 0 is integrated: cudaMemGetInfo <free> MiB free of <total> MiB; host RAM <avail> MiB available of <total> MiB; --vram-reserve-mib <n>
```

规划器从可用的量定权重与缓存的尺寸、并把预留清在它之外。RAM 层级持有的一切
都出自同一个池、所以 `--vram-reserve-mib` 与 `--ram-reserve-mib` 一起是留给系统其余部分的空间。
预留没有集成 GPU 默认值：把它设为 OS 与机器上任何别的所需（几 GiB）。

Windows 下 GPU 还有一份专用的保留、在 NVIDIA 控制面板里定尺寸、Windows 把它排除在
主机 RAM 之外。`cudaMemGetInfo` 暴露出该保留之外的共享段时、规划器横跨那个共享池、
同时空闲内存以三个量封顶：`cudaMemGetInfo`、保留的空闲字节加上主机的可用 RAM
（以共享段的大小封顶）、以及剩余的承诺内存（以保留自身的空闲字节保底、这样未扩展的
页面文件不会缩小保留本身、并在虚拟内存句柄的后备缺页到来之前抓住它们）。没有更大的
共享段或主机读数时、两个数字都留在 NVML 的保留之内。GPU 没有 DXGI 非本地预算：
主机注册拿驱动授予的、如 Linux 上那样。

集成 GPU 在设备内存里持有每一个被路由专家、且没有设置显式 `--resident-budget-gib` 时，
规划器跳过把可出借的专家槽与自适应交换空位在主机 RAM 里复制一份（在缓存定尺寸之前
只计费锁定的检查点池、而不是对着统一内存探测 `cudaHostAlloc`）。只有部分专家放得下时，
RAM 副本持有的是没有缓存槽持有的那些专家、以及自适应交换的空位，而不是提示词路径与弹性
KV 借走的槽。两种情形下，被逐出或出借的槽都直接从映射的专家文件回填。集成 GPU 上省略 `--ple-io` 时，
只有 n-gram 表、被路由专家（扣除任何为物理 RAM 专设的 carve-out 之后）、
`--ram-reserve-mib` 与 6 GiB 安全边际都放得进可用物理 RAM 与剩余的 OS commit charge
两者之内时，Basalt 才自动选 `--ple-io ram`；传 `--ple-io direct` 或 `--ple-io ram`
总是优先。

## 基准

NVML 读集成 GPU 的很少：没有功率限制、没有真实的 PCIe 链路，Linux 上也没有内存尺寸
（Windows 上它只报告 carve-out 部分）。`basalt-bench` 经 `basalt-device` 用 CUDA 的 `cudaDevAttrIntegrated`
检测集成 GPU、`basalt-device` 缺席时回落到 NVML 缺失的内存尺寸。
`basalt-bench --hardware` 把这样的卡显示为 `integrated`、Arm CPU 由 `/proc/cpuinfo` 的它的核类型命名
（`10x Cortex-A725 + 10x Cortex-X925`）；Windows 改为从注册表命名它（`NVIDIA RTX Spark N1X, 20 cores`）。一个
`--community` 行把机器的统一内存（主机 RAM 加上操作系统排除的任何 carve-out）同时记录为 `ram_gib` 与 GPU 的
`vram_gib`、并从 `--power-label W` 取它的功率、集成 GPU 上它要求这个标志
（SoC 的限制是系统的、不是 GPU 的）、离散卡旁边拒绝它。只给数字。它必须取整为正的整数瓦数。

## 质量

GPU kernel 是离散卡的、为 12.1 编译、并给出与那块卡上相同的输出。NEON 专家 kernel 以不同于 AVX-512 的那些的次序求和、所以 CPU
专家与 x86 构建不逐位相同。EXL3 的 NEON 路径遵循标量 EXL3 的行累加次序。

## 限制

- Windows on Arm 的质量未测。
- Windows on Arm：显示关着（Modern Standby）时驱动把 GPU 的内存移到 RAM 与页文件、运行的引擎
  停顿。在 Windows 上用集成 GPU 服务期间，Basalt 持有一个系统与显示唤醒请求以防显示空闲入睡；合上盖子或手动让机器睡眠仍会中断服务。
- GPU kernel 是离散卡的那些、为 12.1 编译；没有为集成 GPU 的内存调优任何东西。
- NEON kernel 的输出与 x86 kernel 不逐位相同：专家在 CPU 上运行时贪心 token 可以与同一包的 x86 构建
  不同。
