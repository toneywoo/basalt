# Qwen3.8-Flash-Next

> 译自 [docs/models/qwen38-flash-next.md](../../docs/models/qwen38-flash-next.md)｜基线 commit `9aa42c609`（2026-12-30 随上游 main 重译）｜2026-12-12 译｜[索引与约定](../INDEX.md)

运行命令与任何模型相同：`basalt serve PACK`。它与其他模型支持的对比：[模型](index.md)。舍入与质量：[精度](../precision/qwen38-flash-next.md)。

## 包

[Hugging Face](https://huggingface.co/jesdga/Qwen3.8-Flash-Next-Basalt) 上的包，命名均为 `Qwen3.8-FN-` 加：

- `NVFP4-DQ6_K`（默认）与 `NVFP4-DQ8`：NVIDIA 的 NVFP4 专家。`D` 是稠密投影的格式：Q6_K，DQ8 为 Q8_0。
  DQ8 比 DQ6_K 慢、KLD 更低（[精度](../precision/qwen38-flash-next.md#6-位稠密投影)）。
- `UD-IQ1_S`、`UD-IQ1_M`、`UD-IQ2_XS`、`UD-IQ3_XXS`、`UD-IQ4_XS`、`UD-Q4_K_XL`、`UD-Q5_K_XL`、`UD-Q6_K_XL` 与 `Q8_0`：Unsloth 的 GGUF 类型。
- Unsloth 的 `UD-IQ1_S` GGUF 按原样转换（70.4 GB）。它有一层的 gate 是 IQ2_S、up 行是 IQ2_XXS；每层都跑与其他 UD 包相同的快速内核。

EXL3 包由 ExLlamaV3 的 EXL3 量化在本地转换、不发布：[模型文件](../model-file/qwen38-flash-next.md#flash-next-exl3-包)、[精度](../precision/exl3.md)。

尺寸在卡上。布局与构建包的方式：[模型文件](../model-file.md)。

## 内存

- **上下文：** `--max-context`，默认 8,192。KV 缓存随之增长。`--kv fp16`（默认）、`int8`（显存减半）、`nvfp4`、`k8v4` 与实验性的 `k8v5`（每单元 928 字节，对 `int8` 的 1,056 与 `k8v4` 的 816）以精度换显存（[精度](../precision/qwen38-flash-next.md#测得的代价)）。
- **专家：** 主卡的缓存持有被路由最多的专家，系统 RAM 持有其余，自适应层级随对话变化移动它们（[自适应层级](../configuration/adaptive.md)）。
- **RAM：** 在 RAM 副本之前，先分配一条对话的检查点块（`--prompt-cache` 加一份用于保存）（页锁定，因此检查点以链路速度保存与恢复，保存与第一个解码窗口并行）；其余槽的块在加载之后、从副本在预留之上留出的 RAM 分配。页锁定提示词缓冲的 RAM 被持有：最大分块下的 PLE 行、拆分的交接、副卡提示词层的权重、交接与暂存。每个缓冲在制作时取走其持有的 RAM；没人取的去在补员之前归还。副本随后在驱动页追踪之外留出 `--ram-reserve-mib`（专家留在 SSD 时为 `RAM floor X GiB of N GiB free`）。启动的那一遍先填主卡；副本在该遍读入时取其 RAM，读入后即页锁定。
- **卡：** `gpu` 指名卡、`gpu-mode` 定它们做什么（[GPUs](../configuration/gpus.md)）；默认一块卡，`gpu` 未设置且可见更多卡时启动会警告。
  - `peer`（至多四卡）：主卡运行每一层；每块副卡持有主卡不持有的专家，在每个解码窗口计算其行及其在每个提示词分块中的份额，并读长提示词的一部分层。副卡剩余的空间放主卡最冷专家的副本，于是弹性 KV 从主卡挤掉的专家已经在副卡上（[GPUs](../configuration/gpus.md#peer-模式)）。比主卡快的副卡还分走每个 GDN 混合器与 head 的一份。peer 运行实测 BF16 KLD 0.06174 对单卡的 0.06221，top-1 91.84% 对 91.80%（[wikitext KLD](../precision/quality.md#wikitext-kld)）。
  - `split`（至多八卡）：层按 `gpu-share`（默认空闲显存）切割，每卡持有其层的稠密权重、缓存与专家；两块卡上窗口重叠（[GPUs](../configuration/gpus.md#split-模式)）。`--adapt-every` 大于 0 的拆分上，服务器每 N 个窗口跑一轮自适应，每卡的缓存换入它最常用的专家。拆分弹性 KV 及其交换仅在 Qwen4-35B-A3B 上实测。Flash-Next 跑同样的代码，未实测。磁盘上的一条对话属于保存它的切割点（单卡也是一种切割）：在另一种切割下它的状态会属于其他层，所以在那里不使用它、提示词被再读一遍。
  - `tensor` 被拒绝。
- **弹性 KV** 让一条对话扩进专家缓存、再把那空间归还。基座是有槽时 4,096 个单元、单独会话 32,768 个。按层拆分时每卡兜住它自己的层。带 `--kv-resident` 时，第一个会话把它的固定 GPU K/V 窗口保持在任何 `--kv-pool` 下限之外，而池化索引键与共享 RoPE 表按页随上下文伸缩；完整的 K/V 兜底留在钉住 RAM 里。额外槽在首次使用时取它们的 GPU 状态（包括固定 K/V 窗口，计入任何 `--kv-pool` 下限）、在其对话离开显存时归还。一个槽可以为复用保有一条空闲对话。在其他槽工作 15 秒后，它可以移入 RAM 或磁盘为专家释放空间。KV 短缺、或本来会让它的分块变窄或让专家缓存塌缩的冷提示词，可以更提前地回收它。启动行 `elastic KV: ...` 给出数字，`elastic KV: about N cells fit in the S sessions ...` 给出上限：专家缓存降到提示词分块所需槽位之前所有会话能持有的单元数，超过即拒绝请求。单元来自预留之上的空闲显存（有槽时还要在窗口图的空间之上），再来自专家缓存的尾部。服务器的 `kv` 行以 GiB 与 token 数给出同一上限（[控制台日志](../running.md#控制台日志)），`/v1/status` 以其当前值给出 `context.elastic_kv_ceiling`（无弹性 KV 时为 null），客户端可先压缩对话。`--kv-pool N` 或 `full` 从启动结束起兜住 N 个 token（或每个槽的整个上下文）的 KV：这些单元在请求需要时不再占用显存、也不再归还，且上限把它们计入（[运行](../running.md#并发请求)）。

## 长提示词

- `--prefill auto` 在上限之下以最少的等分块读取长提示词。在显存放得下全部专家的一块卡上限是 16,384 token：更长分块的专家缓存借贷经 PCIe 补回的代价超过其节省。专家从 RAM 流式，或卡以 `gpu-mode peer` 或层拆分运行时，是 65,536（小于 1.5 MiB 的专家为 16,384），因为每个分块都要重新流式专家。专家缓存能借给一个分块的量可能把它调低。流式的提示词专家中 CPU 计算 0.6（`--prefill-cpu-share`）。
- 不超过 64 token 的全新部分走解码窗口（`--short-read`）。
- `gpu-mode peer` 时，长提示词作为跨卡流水线读取（[GPUs](../configuration/gpus.md#peer-模式)）。
- 解码槽旁边的提示词读取：[运行](../running.md#解码槽旁边的提示词读取)。

## 草稿

包内有 MTP 草稿器时开启。`--spec N` 设定窗口（默认 8：最后被接受的 token 加至多 7 个草稿）。`--spec 0` 关闭。`--suffix-draft`（默认 3）也从上下文中早先的重复填充窗口。输出与普通解码完全一致（[精度](../precision/qwen38-flash-next.md#草稿不改变输出)）。结构化输出的草稿效果最好，散文最差。

包内的 DFlash 2 块草稿器代替 MTP 起草（`--drafter mtp` 用 MTP）。对 [incoai/Qwen3.8-Flash-Next-DFlash2](https://huggingface.co/incoai/Qwen3.8-Flash-Next-DFlash2)——它在每个目标层的 hyper-connection 流的均值上训练——：

```sh
python3 tools/convert/convert.py --drafter Qwen3.8-Flash-Next-DFlash2 --drafter-hc-mean --into PACK.basalt --undo-dir UNDO
```

默认八行 MTP 窗口与多个服务器槽下，单个活动请求在贪心、无约束解码期间可以用空闲的验证行做一个完整的重复序列。一块 GPU 上，该请求需要持续的高接受率、以及自适应缓存学会其专家的时间。peer 模式下，自适应层级需要更早的流量来热身。以冷层级开始的请求保持普通窗口。一旦热身，它们可以为一个单独运行过的请求服务第一个完整的提议。共享一轮之后，剩下的请求必须自己维持高接受率。
引擎按需捕获更宽的图，神经草稿窗口保持八行。

## 并行槽

槽来自弹性 KV：默认一次一个请求，除非 `--max-running N` 要求至多 64 个（[运行](../running.md#并发请求)）；批量窗口按 N 个槽定尺寸，因此槽越多专家缓存越小。弹性 KV 下，额外槽在首次使用时得到它的 GPU 状态、在其对话离开显存时归还。基座之内的小上下文、`--vram-elastic`、磁盘流式或没有 CUDA VMM 的设备从启动就保持分配 GPU 状态。一块卡的层拆分若在一条对话之外放不下一个完整上下文的槽，就跑单条对话、无槽。每种 `--kv` 格式都服务其槽：`fp16`（常驻）、`int8`、`k8v5` 与 `nvfp4`（常驻或流式）的槽行在共享窗口中运行；`k8v4` 与流式 `fp16` 没有共享窗口的注意力内核，其槽在单流窗口上轮流（总速约比单流低一成，不是多流的收益）。一个槽兜住其对话持有的 KV 单元（其运行状态，外加等量的单元，来自专家缓存）；空闲对话的 KV 在槽需要空间时移入 RAM；各槽共享一套单流窗口图。多槽的轮次只在实测该方式每秒更多 token 时才做草稿（连续批处理的 `SpecPolicy`）。

## 图像与视频

`--vision dynamic`、GPU 编号或 `cpu`（[视觉](../running.md#视觉--vision)）。视频在图像输入开启且机器上有 FFmpeg 时可用；帧用 NVDEC 在 GPU 上解码（[视频](../running.md#视频)）。

## 聊天、思考与工具

- **模板与调用：** 检查点的模板（`serve/chat_template.jinja` 形状），调用形如
  `<tool_call><function=NAME><parameter=K>V</parameter></function></tool_call>`，每轮多个。后面没有 `<function=` 的 `<tool_call>` 是文本，在回答与思考中都一样。请求不提供工具时（包括 `tool_choice: "none"`），调用作为文本留在思考或回答里。
- **思考内的调用：** 模型可能在其自己的 `</think>` 之前写调用。那里的调用结束思考并作为一次调用，按 Qwen 自家解析器的口径：行首、代码之外。思考在句子里提到的标签、后面没有名字的行、代码围栏或内联片段内的标签仍是思考文本，因此读取或引用调用标记的一轮保住其思考。引用检查看标签自己所在的那一行：早先行上未闭合的引用既不隐藏后面的调用、也不把调用变成文本。思考在围栏内结束时仍与回答的围栏行配对，但不会把模型在回答中写的调用变成文本。
- **引用内的标记：** 写关于回合结束标记的内容的一轮（"the parser extracts `<|im_end|>`"）在其上结束回答。回答恰好在模型打开的引用内停止时，标记保持为文本、回复继续，因此回答不会在句子中间被切断。闭合了一个引用的（如被引号包裹的回答末尾）不打开任何东西，其后的标记结束回合。词内的撇号根本不是引用：`It's called 'strata'` 在其引号对之后结束，那里的标记结束回合。紧跟数字之后的 `'` 或 `"` 是度量（`6'9"`），因此其后的标记结束回合，即便模型在那里确实打开过一个引用。
- **重放的思考：** 早先轮次的思考连同其标签作为文本回到提示词，因此那里写的调用永远不会成为标记。

## 有损参数

默认关闭。`--relaxed-drafting`、`--route-prior` 与 `--route-tail-skip` 各自改变输出，且各在一条启动警告中点名。它们做什么、代价是什么：[精度](../precision/qwen38-flash-next.md#宽松草稿)；两个路由参数在每个 MoE 模型上作用相同（[质量](../precision/quality.md#有损路由标志)）。

## 限制

- **双卡空闲休眠**可能丢掉第二卡的专家直到重启（在上下文 8,192 无弹性 KV 时观察到，64K 或 262,144 时没有）。