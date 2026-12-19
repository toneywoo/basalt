# 平台代码

> 译自 [docs/architecture/platform-code.md](../../docs/architecture/platform-code.md)｜基线 commit `be8125f3b`｜2026-12-12 译｜[索引与约定](../INDEX.md)

OS 代码只存在于 `src/platform/` 与 `include/basalt/platform/`，以及 CMake 的 `if(WIN32)` 块中。其余任何地方都没有 `_WIN32`、`_MSC_VER`、`__linux__`、`<windows.h>`、`<sys/mman.h>`、`<unistd.h>` 或裸 OS 调用（mmap、madvise、pread、pthread/affinity、fork/exec/pipe、dlopen、/proc 或 /sys 读取）。`tools/check_platform_boundary.sh` 强制执行它。每条接缝都有一个 Linux 体与一个 Windows 体：Linux 体就是你本来也会写的那些代码，并且 `tests/platform/` 里有一个在两边都运行的测试。路径是 UTF-8 并经过平台的文件调用。