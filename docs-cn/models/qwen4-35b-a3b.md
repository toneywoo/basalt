# Qwen4-35B-A3B

> 译自 [docs/models/qwen4-35b-a3b.md](../../docs/models/qwen4-35b-a3b.md)｜基线 commit `cf67a365`（2027-01-02 随上游 main 重译）｜2026-12-12 译｜[索引与约定](../INDEX.md)

Qwen 的首个 Qwen4 发布，Qwen4-Exp 架构（`qwen4exp`，[Flash-Next](qwen38-flash-next.md) 所用的那个）按其自身宽度。在一块 Blackwell GPU 上运行，命令与任何模型相同：`basalt serve PACK`。它与其他模型支持的对比：[模型](index.md)。舍入与质量：[精度](../precision/qwen4-35b-a3b.md)。

## 包

一个 `.basalt` 文件，由官方 BF16 检查点（[Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)）与 RadixArk 的 DFlash 2 草稿器构建：

- 下载：[Hugging Face](https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt)（`hf download jesdga/Qwen4-35B-A3B-Basalt Qwen4-35B-A3B-NVFP4.basalt --local-dir models`）。
- 卡放得下时用：同一仓库的 `Qwen4-35B-A3B-MXFP8.basalt`（96 GB 卡放得下每个专家），MXFP8 专家与 Q8_0 稠密投影，更接近 BF16（KLD 0.0390 对 0.0711）且更慢（[精度](../precision/qwen4-35b-a3b.md#8-位的包在同一把尺上)）。
- 构建它：[model file](../model-file/qwen4-35b-a3b.md)。

被路由专家为 NVFP4，按每个专家所见输入的统计舍入（带误差反馈的加权规模）；稠密投影为 int8 行、每行一个 FP32 规模，解码窗口的输出 head 是同类 int8 副本；hyper-connection 按 FP8 行读取（E4M3、每行一个 BF16 规模）；n-gram 表为 IQ4_NL，占文件大半、从 SSD 读取（或 `--ple-io ram` 从 RAM）；视觉塔、带草稿词表的 MTP 草稿器与 DFlash 2 草稿器都在内。每一阶段及其质量代价：[精度](../precision/qwen4-35b-a3b.md)。

其他来源用 `convert.py --checkpoint` 转换：RadixArk 的 NVFP4 检查点（[RadixArk/Qwen4-35B-A3B-NVFP4](https://huggingface.co/RadixArk/Qwen4-35B-A3B-NVFP4)，校准过的专家规模）保留其专家码与规模；Qwen 的 FP8 检查点（[Qwen/Qwen4-35B-A3B-FP8](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8)，块 FP8 专家）被反量化并一次性舍入为 NVFP4。

EXL3 包由 ExLlamaV3 的 EXL3 量化在本地转换、不发布：[model file](../model-file/qwen4-35b-a3b.md#qwen4-35b-a3b-exl3-包)、[精度](../precision/exl3.md)。

### 社区 STQ 包

STQ-Trellis（`PAIR1`、`experts.layout` v8）包直接从 BF16 应用 Hadamard 旋转的网格编码与每专家混合码率分配（1.50 至 4.00 bpw）——在 4.00 bpw 达到与 `NVFP4` 相当或更好的质量、同时让 6–16 GB 层级以更小的显存占用保持相近的保真度——并保留发布包的 `dense_i8`、`head_i8`、`hc_fp8`、`IQ4_NL` PLE、DFlash 2、MTP 与视觉塔。发布于 [Hugging Face](https://huggingface.co/florian862-art/Qwen4-35B-A3B-STQ-Basalt)（`v3` 五档阵容，[精度](../precision/qwen4-35b-a3b.md#stq-包)）：

| 包 | 被路由专家平均 bpw | 专家显存 | 文件大小 | 目标 GPU 层级 |
|---|---:|---:|---:|---|
| `Qwen4-35B-A3B-STQ-4.000bpw-24GB.basalt` | 4.00 | 15.15 GiB | 30.30 GiB | 16–24 GB+ |
| `Qwen4-35B-A3B-STQ-3.000bpw-16GB.basalt` | 3.00 | 11.40 GiB | 26.55 GiB | 16 GB（100% 显存） |
| `Qwen4-35B-A3B-STQ-2.750bpw-12GB.basalt` | 2.75 | 10.46 GiB | 25.62 GiB | 12 GB |
| `Qwen4-35B-A3B-STQ-2.500bpw-8GB.basalt` | 2.50 | 9.52 GiB | 24.68 GiB | 8 GB |
| `Qwen4-35B-A3B-STQ-2.000bpw-6GB-8GB.basalt` | 2.00 | 7.65 GiB | 22.80 GiB | 6–8 GB |

KV 缓存之前，非专家的显存开销固定：带 DFlash 2 约 4.5 GiB、`--drafter mtp` 约 4.0 GiB；放不进卡的专家留在主机 RAM。`--ple-io direct`（默认）时 `10.73 GiB` 的 n-gram 表留在 NVMe 上（额外 RAM/显存 `0 GiB`）；`--ple-io ram` 把它锁进主机 RAM。

EXL3/STQ 包在单 GPU 上或配 `--gpu-mode peer` 运行：副卡持有专家、并在每个解码窗口计算它们的行（设备规划尾部的均匀码率层经副卡的持久内核；混合码率层与宽于该尾部表的窗口把它们的那份经主机规划的路径运行、然后 CPU 池）；提示词期间副卡的专家在主卡上从它们的 blob 计算（尚无副卡提示词份额）。`split` 在启动时被拒绝（fp16 评分的质量数字与 int8 服务示例见[精度](../precision/qwen4-35b-a3b.md#stq-包)）。单 GPU 上：

```sh
bin/basalt serve Qwen4-35B-A3B-STQ-4.000bpw-24GB.basalt --kv int8 --max-context 262144 --ple-io direct --vision dynamic
bin/basalt serve Qwen4-35B-A3B-STQ-3.000bpw-16GB.basalt --kv int8 --max-context 262144 --ple-io direct --vision dynamic
bin/basalt serve Qwen4-35B-A3B-STQ-2.750bpw-12GB.basalt --kv int8 --max-context 131072 --ple-io direct --vision dynamic
bin/basalt serve Qwen4-35B-A3B-STQ-2.500bpw-8GB.basalt --kv int8 --max-context 32768 --drafter mtp --ple-io direct --vision dynamic
bin/basalt serve Qwen4-35B-A3B-STQ-2.000bpw-6GB-8GB.basalt --kv int8 --max-context 32768 --drafter mtp --ple-io direct --vision dynamic
```

## 架构

40 层（30 门控 delta-net、10 带索引器的 QSA 稀疏注意力），隐藏维度 2,048，16 个注意力头（2 个 256 的 KV 头），秩 256 的 4 条 hyper-connection 流，第二层上的 per-layer n-gram 嵌入（PLE），每层 256 个被路由专家（top-8）外加一个共享专家。部分旋转（每头的四分之一）配交错 M-RoPE，原生上下文 1,048,576。包的形状是引擎的 `kA3b`：其内核按形状构建，与 Flash-Next 相同。

## 聊天

包指名其聊天协议（`tokenizer.chat_protocol = qwen4`），服务器用 Qwen 自家的编码器（`encoding_qwen4.py`，在 `serve/models/qwen4_encoding.py`）而非兼容性 Jinja 模板渲染对话：工具 schema、其自身角色中的工具结果，以及 system 轮中的推理档位（`xhigh`、`high`、`low`、`off`）。
serve 前端已经接受客户端的档位拼写 `none` 与 `disabled`（off）、`medium`（high），以及 `max`、`maximum` 与 `extreme`（xhigh），并让 `enable_thinking: false` 胜过档位；Qwen4 把它们映射到编码器的 `off`、`low`、`high` 与 `xhigh` 档（`minimal` 即思考关，模型没有这样的档）。
编码器可以把 [Qwen Sharp](https://huggingface.co/peculiar-ragdoll/Qwen-Sharp-Chat-Templates) 简短块追加到最后一条居前的客户端系统消息上（修剪后的内容、两个换行、该块），或在没有居前的系统消息时作为 effort/工具轮之后它自己的系统轮：`chat_template_kwargs.terse: true` 表示要它，默认关；服务器的 `--terse`（配置 `"terse": true`）使未设 `terse` 开关的请求默认为它。Sharp 卡片报告带该块时回答约短 37%、思考约短 21%，并列出开启它时 MMLU-Pro 86.3 -> 81.7。
服务器若无法从包的元数据识别 Qwen4 协议且包无聊天模板，会报告其使用随包的兼容模板。协议也可从包的 pre-tokenizer 推断。
开思考时，该模板默认 `xhigh` 推理档位；Qwen4 编码器默认 `high`。
提示词按段分词，如同模型的分词器读编码器的输出：消息文本是数据（其中的控制标签保持为文本），且没有 token 横跨两段。回复按 token id 读取，如同模型自己的解析器：只有控制 token `</think>`、`<tool_call>` 与 `</tool_call>` 结束思考或开启与关闭调用，故写成普通文本的相同字符（关于工具调用的散文）保持为文本。请求不提供工具时（包括 `tool_choice: "none"`），即使是用控制 token 写的调用也作为文本留在思考或回答里。启用工具时，写在思考内部的调用在思考于它之上结束时运行；如果思考在调用之后继续，该调用作为文本留在思考里。生成在 `<|im_end|>` 与 `<|endoftext|>` 上都会停止。采样默认值是检查点的 `generation_config.json`（temperature 1.0、top-p 0.95、top-k 20）；请求字段优先。

`reasoning_effort: "none"` 时，提示词关闭思考块。模型随后写的任何解释出现在 `content` 里。解析器不能凭措辞区分解释与引用。要一个单独的推理通道，试 `"low"` 并在解析前校验回答。

## 图像与视频

图像需要 `--vision dynamic`（`basalt serve` 启动时视觉为关）。每张图占 64 至 16,384 个合并 token
（处理器的 `longest_edge` 为 16,777,216 像素）。编码器在请求之间释放其工作区。以下上限只适用于静态图像。

- [张量模式](../configuration/gpus.md#张量模式)中两块卡都保留其专家权重。编码器为每张图在第二卡上分配空闲显存。视觉权重与所请求画布并排放得下时留在卡上。空间吃紧且主机权重页锁定时，它也可以一次加载两层，在当前层运行时拷贝下一层。这给像素留出更多余地。更大的画布可能花更长的时间编码、并多出更多提示词 token。若最大的图像在启动时放不下，更大的图像被缩到放得下的尺寸，一条警告以合并 token 与方形像素给出该上限。调低 `--max-running` 或 `--max-context` 可按全尺寸读取它们。该上限每次启动设定一次。
- 其余情况编码器借主卡上的专家缓存槽。完整缓存只放得下更小的画布时，一条启动警告以合并 token 给出该上限。只有超过它的图像被缩小。该上限跨轮次保持固定。编码器可回收富余的 KV 兜底，同时保住驻留 token 与活动解码窗口。活动槽仍放不下图像时，请求失败。层拆分上编码器在窗口读取前归还那些槽，图片的行跨两卡。

视频默认全部帧至多 12,288 个合并 token（视频处理器自带的预算），每秒采样 2 帧；`--video-max-tokens` 设定另一预算，至多 262,144。Qwen 的长视频设置（`longest_edge` 469,762,048，约 22.4 万视频 token）即 `--video-max-tokens 229376` 加一个兜住它的上下文。

## 设置

命令行或配置文件给出（[配置](../configuration/index.md)）：

| 设置 | 在此处的作用 |
| --- | --- |
| `--ple-io direct` 或 `ram` | `direct`（默认）从 SSD 读 n-gram 表的行，故表不占自己的 RAM；`ram` 启动时把表锁在 RAM、读行更快。旋转磁盘需要 `ram`。 |
| `--kv` | `fp16`（默认）、`int8`（推荐）或 `nvfp4`（每 token 7.0 KB，对 int8 的 11.8；选装，[KV 缓存](#kv-缓存格式)）。`k8v4` 与 `k8v5` 像 Flash-Next 一样被接受，在本模型上未实测。 |
| `--max-context` | 默认 8,192，至多 1,048,576。 |
| `--drafter`、`--spec` | 包有 DMTP 且 MTP 在单卡或与 peer 一起时为 `dmtp`，否则有 `dflash2` 用 `dflash2`、再否则 `mtp`。`--spec` 默认 8，`0` 关草稿（[草稿](#草稿)）。 |
| `--max-running` | 同时运行的最多请求数，1 至 64，默认 1（连续批处理：每槽的单元与状态来自 KV 池；批量窗口按 N 定尺寸）。 |
| `gpu`、`gpu-mode`、`gpu-share` | 卡与它们的协同：`peer` 与 `split` 同 Flash-Next，服务器的 `tensor`（两块卡、每一层在它们之间拆分）与 `pool`（每卡一个引擎）。默认一块卡。 |
| `--vision`、`--video-max-tokens` | 图像与视频（[图像与视频](#图像与视频)）。 |

```sh
bin/basalt serve Qwen4-35B-A3B-NVFP4.basalt --kv int8 --max-context 262144 --ple-io ram --vision dynamic
```

## 内存与卡

- **单卡：** 32 GB 卡上每个专家都常驻，n-gram 表的行按需从 SSD 读取（`--ple-io ram` 改为把表锁在 RAM，读行更快、占 RAM）。
- **16 GB 卡：** 放不下的专家留在共享专家层级的 RAM 中，自适应交换放置对话用到的那些。单块 RTX 5060 Ti（`"gpu": "1"`）上草稿、图像、视频、工具与并行槽全部可跑。随包 profile（`data/profiles/qwen4exp-40x256.prof`）就是在那块卡上学的。
- **上下文：** `--max-context`，默认 8,192，至多 1,048,576。`--kv` 默认 `fp16`；`int8`（推荐）或 `nvfp4`。1,048,576 单元时 `--kv nvfp4` 让每个专家都留在显存（RTX 5090、NVFP4 包）。`--kv-resident N` 把 N 个单元留在显存、其余在钉住的 RAM（[KV 缓存格式](#kv-缓存格式)）。
  配 `--kv int8`、`--kv nvfp4` 或未量化的 `--kv fp16` 时，`--kv-disk DIR` 改为从磁盘流式传输剩余的 K/V 块
  （INT8 与 NVFP4 用一个 4096 B 扇区；FP16 块为 8192 B，是 INT8 块的两倍）。显式设定 `--kv-resident N`
  （见[驻留下限](../configuration/index.md#上下文与-kv-缓存)），并运行单条活动对话、
  关闭对话驻留。拆分模式不受支持。peer 模式下有多块卡时，使用 `--no-prompt-split`。
- **槽：** 默认一次一个请求，除非 `--max-running N` 要求至多 64；每槽的单元与循环状态来自 KV 池（[运行](../running.md#并发请求)）。超出槽数的请求排队，池有空间时准入。`--kv-pool N` 或 `full` 从启动结束起兜住池中这么多 KV。
- **多卡：** 引擎是 Flash-Next 的，故 `gpu-mode peer`（至多 4 卡上的专家与提示词层）与 `split`（至多 8）用同样的参数。副卡还接住弹性 KV 从主卡挤掉的专家：它在主卡缺的专家之外剩余的空间里放主卡最冷专家的副本，于是长上下文的 KV 不会把那些专家移到 CPU（[GPUs](../configuration/gpus.md#peer-模式)）。DFlash 2 草稿器在副卡旁与层拆分时都像单卡一样运行（拆分时它坐在主卡上、经映射的主机内存读被抽取的层）。服务器的 `gpu-mode pool` 每卡跑一个单卡引擎，各需容纳模型与其 KV 缓存的空间，`--max-running` 按卡（[GPUs](../configuration/gpus.md#请求池化)）。
- **张量模式：** `gpu-mode tensor` 把每一层与每个专家拆分在两块卡之间（[GPUs](../configuration/gpus.md#张量模式)）。

两块 250 W 的 16 GiB RTX 5070 Ti 上，v0.7.2 的原版 NVFP4 包读一个 519,647-token 的冷提示词为 13,389 tok/s，当时 worker 记录了 `do not fit CUDA1's slots; read on CUDA0`。副卡有更多专家槽后，worker 分给它第 20–39 层、同一提示词读到 24,067 tok/s。同样 524,288-token 容量下三次配对运行中，首个内容的中位时间从 39.27 降到 21.75 s。GPU 顺序、专家放置、n-gram 驻留与草稿设置一起变了。另一项原生解码对比中，对话与结构化输出分别提高 4.0% 与 15.2%，散文降低 2.6%。
[两种配置、逐次测量与复现步骤](https://github.com/jemo19/basalt/tree/5ecca56057ccebaf23d373755b5a5ff0f76513e1)

### 直接的 n-gram 行缓存

单卡上 NVFP4 专家部分在钉住 RAM 时，`--prefill auto` 可以拆分一个放得进一个分块的提示词。多于 16,384 token
时，第一个分块取至多一半的 token、至多 16,384。GPU 处理它时，读取方取第二个分块的 n-gram 行。这需要 8,192 行的
流式 NVFP4 路径、以及覆盖提示词借贷与 KV 占用的缓存槽的完整钉住 RAM 副本。`--ple-io ram`、`--reproducible`、
固定分块尺寸与 `auto:N` 跳过这种拆分。分块边界可能影响[舍入与解码质量](../precision/qwen4-35b-a3b-prefill.md)。

`--ple-io direct` 时，`--ple-row-cache N` 设定每读取方的上限、向下取整到 8 的倍数。索引每槽耗 8 字节。行存储随请求到达以至多 4096 行的块增长。每 8 槽一组逐出它最近最少使用的行。逐出复用存储、关闭读取方则释放它。上限设为零则跳过缓存。

## 草稿

默认开启（`--spec` 默认 8；`--spec 0` 关闭）：包内有 DMTP 草稿器且它在单卡或与 peer 一起运行时（见下）就用它，否则包内有 DFlash 2 块草稿器（若有）就用它，再否则用其 MTP 草稿器。贪心输出在开草稿与关草稿时逐位相同。转换器给草稿器一个草稿词表（`data/draft-vocab/qwen4-mtp.txt`，`mtp/draft_vocab` 节）：其草稿步对词表内那些 token 的 head 行、外加词表所缺的对话自己的 token 打分，而不是整个 248,320 行的 head：int8 head（`head_i8`，发布包）或 Q6_K head 经词表就地读取，其余 head 从那些行的副本读取。没有它的包在整个 head 上草稿、更慢。
`--draft-vocab FILE` 在加载时替换包的词表，无需再次转换。FILE 持有转换器 `--draft-vocab` 形式的 int32 token id：基础 tier 严格升序，随后可选一个追加 tier 严格升序，没有 id 出现两次，且至少留下 1,024 个词表 token 不列入。它在启动时读取并检查一次（格式坏的文件即使关着草稿也被拒绝）。MTP 对基础 tier 与它的 512 个上下文行打分，窗口含有所列 token 之一后的 32 轮也对追加 tier 打分；块草稿器（DFlash 2、DMTP）对基础 tier 与它们的 1,024 个上下文行打分。head 打全词表分的起草器（没有 int8 head 的块草稿器、MTP 的全 head 诊断模式）拒绝该 flag。每个草稿步为每个所列 token 读一行 head，所以更短的基础 tier 让各步更便宜；词表所缺的 token 只从上下文行提出。贪心输出在任何词表下相同。精确采样的输出保持模型的分布，但带种子的回复可能不同，因为草稿决定做哪些采样。`--relaxed-drafting` 下词表改变哪些草稿能被保留，所以不成立等价。

`--mtp-window` 把 MTP 注意力限制在最近 N 个单元（默认 32768，0 为全部）。短于所配上下文的窗口可把草稿 KV 放在由钉住主机 RAM 兜底的 GPU 环中，与目标的 `--kv-resident` 设置无关。环还持有写在当前 token 之前的单元，以及（有 per-slot 存储时）回滚历史。Basalt 若无法钉住主机副本，就把草稿 KV 留在显存。

会话支持弹性 KV 且无 per-slot 草稿存储时，整个工作草稿 KV 可弹性增长。有 per-slot 存储时，工作 KV 在启动时兜底，即便存储与目标 KV 起步更小。完整 int8 草稿 KV 兜底时，每配置单元预算约 1.2 kB（1,048,576 单元约 1.16 GiB）。以 `load: kv draft` 开头的启动行报告加载时兜底的草稿字节数。有两个或更多槽、INT8 草稿 KV 整体在显存（没有短于上下文的草稿窗口、无 KV 流式）与虚拟内存管理时，每个槽的草稿存储共享工作草稿 KV 的地址范围：存储持有某草稿轮所读单元的槽就地在那里草稿，而不是把它的页复制进工作 KV 再复制回来。工作草稿 KV 在启动时完整兜底。每个槽的 codes 与 scales 随它的序列增长缩水，独立舍入到分配粒度。以 `mtp: draft K/V:` 开头的启动行报告工作字节数与页表。一块 GPU 上全部目标专家驻留时，符合条件的槽共享一次草稿 pass，其层级权重为几个槽的行只读一次。其他放置继续逐槽草稿。

RadixArk 的 DFlash 2 块草稿器（[RadixArk/Qwen4-35B-A3B-Dflash2](https://huggingface.co/RadixArk/Qwen4-35B-A3B-Dflash2)，发布时 0.8 GB BF16，包内按舍入存储）作为其 `dflash2` 节加入包。引擎在 DMTP 不可用时选择它。用 `--drafter mtp` 改用 MTP：

```sh
python3 tools/convert/convert.py --drafter Qwen4-35B-A3B-Dflash2 --into Qwen4-35B-A3B.basalt --undo-dir UNDO
```

它读五个目标层，各作为下一层的块输入（hyper-connection 读取的混合行），一遍草稿一个 7 token 的因果块，其选择器在目标 head 的 top 16 候选中挑路径。带包的草稿词表时，其 head 对词表的基础 token 与 1,024 个上下文行（词表所缺、对话用到的：每个草稿的 anchor、提示词最近的 768 个）打分，而非每一行；其选择器把所列 token 的行留在卡上。其余 token 使用钉住主机内存里的完整码本。验证器在启动期间钉住内存不足时，Basalt 试图把完整表移到主卡（NVFP4 包上约 243 MiB）并重试失败的分配一次。表值保持不变。它在结构化输出上比 MTP 快得多（几乎每个草稿都被保留、每窗口 7 token 以上），散文上稍慢。

单卡上全部专家驻留且带 INT8 或 NVFP4 缓存时，一个短的 DFlash 2 窗口可以用一个富余行验证第二个选择。选择器沿提议的前缀按联合概率给备选排名，每多一步带一个折减。目标在同一逻辑位置评估两个延续、用惯常的计数器采样。若备选获胜，它的状态在提交前替换对应的主动行。这只在注意力读取完整前缀时适用。稀疏注意力、惩罚历史与拒绝采样保持线性窗口。

DMTP 草稿器以同样的方式加入，作为 `dmtp` 节（`convert.py --dmtp DIR --into PACK --undo-dir UNDO`），随后在单卡
与 peer 旁边成为默认：MTP 起草第一个 token，DMTP 块起草其后的其余。`--drafter dflash2` 或 `--drafter mtp` 选
另一个；`--drafter dmtp` 在层拆分或 `gpu-mode tensor` 下被拒绝。

## 速度

解码窗口在有专家溢出与否时都用张量核 tile 上的 16 位激活在卡上跑专家，副卡也在同样的 tile 上跑其专家。CPU 计算的专家、以及专家溢出时副卡或层拆分旁主卡的那份，读 8 位激活（q8_1、每 32 值一个规模），在质量套件 v2 上测得相同（[精度](../precision/qwen4-35b-a3b.md#激活)）。1,024 token 及以上的提示词读取把它们作为 FP4 乘积运行。

即便对一个贪心请求，改变哪些专家放得进显存也可能改变文本。CPU 与 GPU 舍入不同，所以移动一个被选中的专家可能改变哪个 token 获胜。对[质量比较](../precision/quality.md)，保持相同的专家 profile 与 `--expert-cache` 大小、并在单卡上使用 `--adapt-swaps 0`。有专家溢出时，宽批量也可能把本会单独跑在 CPU 上的专家跑在卡上（[连续批处理](../architecture/continuous.md)）。

RTX 5090 400 W、`--kv int8`、`--ple-io ram`、`--max-context 262144`、一次一个请求（`bench.sh`，两次运行中的第二次）。解码，tok/s：

| 测试 | 草稿关（`--spec 0`） | MTP（`--drafter mtp`） | DFlash 2（单卡与副卡旁的默认） |
| --- | ---: | ---: | ---: |
| 对话 | 313 | 392 | 445 |
| 结构化输出 | 313 | 529 | 1,080 |
| 散文 | 313 | 346 | 369 |

提示词读取，tok/s（一个请求经服务器，两次中的第二次）：

| 提示词 | tok/s |
| --- | ---: |
| 16K token | 32,715 |
| 32K token | 31,173 |

各 4096 token 的并发结构化输出请求（DFlash 2、`--max-context 16384`），全部运行时合计 tok/s：

| 请求数 | 1 | 4 | 8 | 32 |
| --- | ---: | ---: | ---: | ---: |
| Qwen4-35B-A3B | 1,059 | 2,398 | 3,386 | 5,581 |

### KV 缓存格式

`--kv nvfp4`（E2M1 码、每 16 值一个 E4M3 规模、Hadamard 旋转）在验证与批量窗口的张量核注意力上运行，故它接受批量窗口与全部 64 槽（`tools/batch_identity.py` 在 2、16 与 64 槽时守住）。它是选装的：质量套件 v2 上对 int8 约 +0.004 至 +0.008 KLD（[精度](../precision/qwen4-35b-a3b.md#kv-缓存)）。RTX 5090、Qwen4-35B-A3B NVFP4 包，tok/s 为 int8 然后 NVFP4：

| 测试 | int8 | nvfp4 |
| --- | ---: | ---: |
| 对话 | 494 | 540 |
| 结构化输出 | 1,157 | 1,177 |
| 散文 | 407 | 403 |
| C=1 / 4 / 16 / 32 并发 | 918 / 2,151 / 4,311 / 5,220 | 972 / 2,207 / 4,315 / 5,291 |
| C=64，稳态 / 全程 | 5,222 / 4,155 | 5,198 / 4,934 |
| 深解码，128K / 500K / 1M | 387 / 383 / 288 | 422 / 377 / 291 |
| 冷提示词读取，128K / 500K / 1M | 29.6K / 23.2K / 18.1K | 31.6K / 24.9K / 19.4K |

略低于 int8 的单元（散文、C=64 稳态、500K）差在接受率而非速度：每窗口时间相等或更低。

`--kv-resident N` 从钉住的 RAM 流式传输缓存。`nvfp4` 时流式缓存接受融合的解码前奏、其槽共享批量窗口（resolve 在并行块上运行、PDL 相连），且其输出与常驻缓存逐位一致。同卡 32K 下流式 `nvfp4`：结构化输出 1,152 tok/s 对常驻的 1,178，16 并发请求 4,359 对 4,488。128K 与 500K 下低 7 至 9%（PCIe 页拷贝），500K 时省 2.7 GiB。流式 `fp16` 与 `k8v4` 仍要轮流。

要在运行中的服务器上检查长上下文抽取，运行
`python3 tools/long_extraction.py --base http://127.0.0.1:PORT --tokens 4096 32768`。
合成的简报用英语与巴西葡萄牙语询问条款编号与批准的金额。
在每个目标之上为聊天格式化与 240 个生成 token 留出空间。要比较 KV 格式，保持包、
专家放置与 `--seed` 固定。对齐提示词的哈希与长度，然后把 JSON 格式错误与错误值分开检查。