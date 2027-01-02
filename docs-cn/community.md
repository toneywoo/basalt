# 社区跑分

> 译自 [docs/community.md](../docs/community.md)｜基线 commit `cf67a365`（2027-01-02 随上游 main 重译）｜2026-12-12 译｜[索引与约定](INDEX.md)

[basaltllm.com/community](https://basaltllm.com/community/) 列出用户提交的基准运行、全部用同一预设取得所以行可比。每次运行是一个文件、`docs/community/runs/<model>/<id>.json`、它们共享的预设是 `docs/community/preset.json`。一次运行落在 `main` 上时、一个 action 把文件拷进页面读的表、所以合并的运行在几分钟内出现。

## 添加你的运行

1. 停掉任何在运行的 Basalt 服务器以释放 GPU、然后运行 `basalt-bench --community --model PACK --submitter NAME`。在[集成 GPU](arm64.md)上、加 `--power-label W` 与以瓦计的系统功率限制。离散卡省略它。

   bench 每个测量启动引擎一次、在 stderr 上显示加载进度、把它的行写进 `docs/community/runs/` 下并打印它。GPU 0 默认单独运行。要更多卡、把主卡列在前面并给一个模式、例如 `--gpu 0,1 --gpu-mode peer` 或 `--gpu 0,1 --gpu-mode split --gpu-share 3,1`。行记录引擎识别的每块卡（包括 peer）的功率与采样的时钟。各模型支持的模式与份额见 [GPUs](configuration/gpus.md)。
2. `--submitter NAME` 是必需的：你想显示的名字（一个不带空格的 name、至多 40 字符；它不被验证）。`--notes TEXT`（至多 200 字符、不带链接、`@` 或标记）可选；你也可以在 JSON 文件里手工添加或编辑 `notes`。
3. 审查 `docs/community/runs/` 下的新文件、提交它并开一个 pull request。文件名是运行的 id（见下）：如果你已有同一设置的运行、bench 覆写那个文件。除非你用 `--notes` 提供新的、它保留现有的 `notes`。`--community-dir DIR` 写在另一个社区文件夹下（持有 `runs/` 的那个）。bench 写不了文件时、它打印行并说去哪里保存。

### 来自发布压缩包

发布压缩包省略 `docs/community/` 与 `tools/check_benchmarks.py`。在你的发布 tag 处克隆仓库、给 `basalt-bench --community` 传 `--community-dir CLONE/docs/community`。从那个克隆运行检查器并提交行、然后从你的 fork 开一个 pull request。仅靠压缩包不能提交运行。

行记录可执行文件版本（`engine_version`）与 commit、注册模型名（`model`）、权重格式（`quant`）与 KV 缓存格式（`kv`）。混合专家块类型的 UD 包用它们名字里的 UD 标签、如 `IQ2_XS`。专家类型按层选定的包把它们全列出来、如 `Q6_K-Q5_K`。同一模型的行相互比较。

预设在模型支持且不标为实验性时选 INT8 KV。否则它用模型注册的社区格式：DeepSeek 与 ERNIE-5.5-Flash 为 FP8、[Hy4.1-flash](models/hy41-flash.md) 为实验性 INT8。没有这样格式的模型、如 Hy4-flash、运行它的默认。

专家部分坐在 SSD 上的运行也打印行、行标出它的形态：`ssd_experts`（只持在文件上的路由专家有多少）与 `ssd_experts_gib`（它们的大小、GiB）。27B 没有专家：bench 改为在它的任何权重坐在主机 RAM 里时拒绝行；它的 token 嵌入（引擎按设计把它留在页锁定 RAM 里）与 `--vision dynamic` 编码器（在 RAM 里等待、按请求加载）不算。

可选字段、`--community` 在引擎启动之前记录（`basalt-bench --hardware` 单独打印它们）：

- `cpu`：处理器与它的物理核数、如 "AMD Ryzen 9 9950X, 16 cores"。
- `ram_gbps`：主机 RAM 读取速度 GB/s、每物理核一个线程流式读 2 GiB 缓冲、多次遍中最佳。
- 每 GPU、`pcie`：驱动报告的链路、如 "5.0 x16"：最大世代（空闲时当前世代下降）与当前宽度（最大宽度是卡的、不是槽的、所以两卡分享的槽读 x8）。
- 每 GPU、`h2d_gbps`：钉住的主机到设备拷贝速度 GB/s、多次 256 MiB 拷贝中最佳。

每个测量过的基准请求之后、`--community` 采样引擎各 GPU 的 SM 时钟与显存时钟。行的可选每 GPU `sm_mhz` 与 `mem_mhz` 报告每个时钟的最高正读数（MHz）；从未观测到的字段省略。

可选字段、`--community` 从同样的三个解码请求记录（较早的行缺它们；`decode_tps` 保持它的含义、所以新旧行可比）：

- `decode_conv_tps`、`decode_struct_tps`、`decode_prose_tps`：那个夹具的生成 token 除以它的解码时间。`decode_tps` 仍是三个夹具的 token 之和除以它们的解码时间之和（token 加权、不是这三个的均值）。
- `accept_conv_pct`、`accept_struct_pct`、`accept_prose_pct`：模型接受的草稿 token 除以它提出的草稿 token、百分比；以及 `draft_len_conv`、`draft_len_struct`、`draft_len_prose`：每解码窗口提出的草稿 token 的平均数。模型没有在其中起草的夹具两者都留空。
- `ple_io`：对带 PLE/Engram n-gram 表的模型，引擎报告的生效 `--ple-io` 模式（`direct` 或 `ram`）。没有表的模型与更旧的行上省略。
- `engine_args`：预设传给引擎的参数、不带模型路径（至多 300 字符）。

bench 用房内格式写文件。手工编辑之后、运行 `python3 tools/check_benchmarks.py --fix docs/community`；它用房内格式重写文件并验证文件夹。CI 运行同一个检查器不带 `--fix` 并对任何其他格式失败。只含基准的 pull request 跳过完整构建。

## 一个设置一个文件

检查器比较 submitter（ASCII 不分大小写）、model、quant、CPU、RAM 尺寸、系统、按序的每块 GPU（名字、显存与功率限制）、以及 `engine_args` 里的 GPU 模式与份额比。缺的硬件字段匹配任何值。省略的模式或份额只匹配另一次省略。GPU 序号、上下文长度与 KV 格式不影响 id。

同样的卡可以有不同模式或比例的分开的运行。规划器、bench 与检查器把 `--gpu-share` 归约到按卡序的最小整数。例如 `3,1`、`6,2`、`0.75,0.25` 与 `+3e0,1e0` 在规划中与 id 里都用 `3,1`。把拆分反过来成 `1,3` 给不同的文件。

文件夹是模型的 ASCII 小写名。id 是紧凑 JSON 数组 `[submitter, model, quant, cpu, ram_gib, os, [[gpu name, vram_gib, power_w], ...]]` 的 SHA-256 的前 12 个十六进制位、submitter 为 ASCII 小写、数字为整数、缺的 CPU 为 `""`。任一 GPU flag 在场时、按模式然后份额的次序向外的数组追加两个字符串、省略的 flag 用 `""`。见 `tools/check_benchmarks.py` 里的 `row_id`。

已存在的文件留在它们的原路径、包括 id 省略 GPU 模式与份额的文件。bench 就地更新匹配的设置并保留它的 notes、除非你用 `--notes` 传入新的。它记录最新的参数、但以未归约权重命名的文件在 `--gpu-share` 里保留它们的原始拼写、好让它的 id 仍然匹配。没有记录模式的运行与有显式模式的运行保持分开。

若多个文件名匹配同一设置、bench 报告冲突的路径并保持文件不动。重跑 bench 之前为那个设置保留一个文件。