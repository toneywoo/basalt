# Muse Glimmer 1.5

> 译自 [docs/models/museglimmer.md](../../docs/models/museglimmer.md)｜基线 commit `c9873e392`（2026-12-22 随上游 main 重译）｜2026-12-21 译｜[索引与约定](../INDEX.md)

Meta 的 Muse Glimmer 1.5 30B（Apache-2.0）：文本、图像与视频，带 Meta 的 DFlash 2 起草器。用与任何模型相同的命令运行：`basalt serve PACK`。它与其他模型并列的支持情况：[模型](index.md)。舍入与质量：[精度](../precision/museglimmer.md)。

## 包

`Muse-Glimmer-1.5-30B-NVFP4.basalt`（[Hugging Face](https://huggingface.co/jesdga/Muse-Glimmer-1.5-Basalt)，17.98 GiB），
或用 `tools/convert/convert.py --checkpoint DIR --drafter DIR` 从 Meta 的 NVFP4 发布与它的 `assistant` 检查点
（起草器）构建（不带 `--drafter` 时 16.24 GiB）。其中每个张量都是发布的字节、视觉塔也是，且
`convert.py --verify` 检查这一点（[模型文件](../model-file/museglimmer.md)）。

### STQ 包

稠密 STQ-Trellis（`PAIR1`）包直接从 `meta-models/Muse-Glimmer-1.5-30B` 的 BF16 应用 Hadamard 旋转的网格编码与
自适应逐投影混合码率分配（1.50 至 4.00 bpw、`stq` 节中类型 id 192..212），同时把 token 嵌入、输出 head
（`1.41 GiB`）、范数、ViT-G/14 视觉塔（`1.61 GiB`）与 DFlash 2 起草器（`1.74 GiB`）保留在其原始格式
（[模型文件](../model-file/museglimmer.md#stq-包)、[精度](../precision/museglimmer.md#stq-包)）。它们在单卡上、
或跨卡带 `--gpu-mode split` 运行，包括 `--spec 16`、`--max-running` 连续批处理与 `--vision dynamic`。发布于
[Hugging Face](https://huggingface.co/florian862-art/Muse-Glimmer-1.5-30B-STQ-Basalt)（四档阵容）：

| 包 | 平均 bpw *（MLP / 注意力）* | 文本权重 | 文件大小 | 目标 GPU 层级 |
|---|---:|---:|---:|---|
| `Muse-Glimmer-1.5-30B-STQ-3.50bpw-Attn4.00.basalt` | 3.59 *（3.50 / 4.00）* | 11.93 GiB | 15.32 GiB | 24 GB / 2× 16 GB split *（或 1× 16 GB `--spec 0`）* |
| `Muse-Glimmer-1.5-30B-STQ-3.00bpw-Attn3.50.basalt` | 3.09 *（3.00 / 3.50）* | 10.47 GiB | 13.86 GiB | 16 GB 全包含 *（+DFlash 2 + 视觉 + 128K KV）* |
| `Muse-Glimmer-1.5-30B-STQ-2.50bpw-Attn3.00.basalt` | 2.59 *（2.50 / 3.00）* | 9.00 GiB | 12.39 GiB | 12 GB *（文本 + 128K KV）* / 16 GB *（全包含 + 256K+ KV）* |
| `Muse-Glimmer-1.5-30B-STQ-2.00bpw-Attn2.50.basalt` | 2.09 *（2.00 / 2.50）* | 7.54 GiB | 10.93 GiB | 12 GB 全包含 *（+DFlash 2 + 视觉 + 128K KV）* |

每个 `.basalt` 文件都捆绑 `1.74 GiB` 的 DFlash 2 起草器（仅在 `--spec > 0` 时加载）与 `1.61 GiB` 的视觉塔
（`--vision dynamic` 下暂存在钉住的主机 RAM、空闲显存 `0 GiB`）。为保住 STQ 的保真度，优先 `--kv int8`
（32K 时约 `0.31 GiB`、128K 时约 `0.95 GiB`）而非 `--kv nvfp4`：

```sh
bin/basalt serve Muse-Glimmer-1.5-30B-STQ-3.50bpw-Attn4.00.basalt --gpu 0,1 --gpu-mode split --kv int8 --max-context 524288 --spec 16 --vision dynamic
bin/basalt serve Muse-Glimmer-1.5-30B-STQ-3.00bpw-Attn3.50.basalt --gpu 0 --kv int8 --max-context 131072 --spec 16 --vision dynamic --vram-reserve-mib 300
bin/basalt serve Muse-Glimmer-1.5-30B-STQ-2.50bpw-Attn3.00.basalt --gpu 0 --kv int8 --max-context 131072 --spec 0
bin/basalt serve Muse-Glimmer-1.5-30B-STQ-2.00bpw-Attn2.50.basalt --gpu 0 --kv int8 --max-context 131072 --spec 16 --vision dynamic --vram-reserve-mib 300
```

## 架构

`museglimmer` 架构（代码在 `src/models/museglimmer`）：52 层、6,656 宽、稠密。

- **注意力：** 32 个查询头、2 个 128 的 key/value 头。每第四层（3、7、…、51）以无旋转位置注意每个位置；其余 39 层以 NeoX 旋转位置注意一个 2,048 的窗口。查询与键过一个无权重 RMS 范数、查询按一个学习的常数缩放；注意力输出上每查询通道一个 sigmoid 门。
- **MLP：** SwiGLU、19,968 宽。
- **范数：** 注意力与 MLP 前后是居心的 RMS 范数（权重 1 + w）；嵌入的行过一个无权重 RMS 范数。
- **Head：** 202,048 个 token、softcap（一个固定规模之后 `20 tanh(x / 20)`）。

## 算术

- **权重：** 每个乘积按存储读发布的 NVFP4 码、E4M3 规模与 FP32 张量规模。
- **解码：** 投影与 head 对着 bf16 激活、每至多 16 行的窗口读它们的权重一次；注意力在 fp16 张量核上按它自己的位置把每行的键分块（查询作为两个 fp16 项）并合并，所以一行的结果不依赖它旁边的行。
- **提示词：** 至多 2,048 个位置的分块、每块结束于 2,048 的倍数（结束于一个分块前 16 行内的一段按解码窗口运行），所以一个提示词的行在一次调用里或分部分都得到相同的算术，除非一部分结束于一个分块的前 16 行内。每个乘积在 FP4 张量核上跑 W4A4：MLP 的激活按发布的静态输入规模舍入到 NVFP4（SwiGLU 与它的舍入在一个内核里）、注意力投影的（范化的残差、门控的注意力）带每 token 规模。注意力在 fp16 张量核上以 flash 方式运行。分块不跑 head。
- **提示词精度，实测：** 上下文作为提示词读取的行（质量套件对话的每第 32 个助手行、10,151 行、`--kv int8`），对着 Meta 的 BF16 模型、以及对着 vLLM 服务的 NVFP4 发布（top 256 上的平均 KLD / 它的 p99 / 相同的 top-1）：

  | 提示词注意力投影 | 对 BF16 | 对 vLLM 中的 NVFP4 发布 |
  | --- | --- | --- |
  | W4A4、每 token 规模（此路径） | 0.0612 / 0.691 / 92.32% | 0.0430 / 0.472 / 93.60% |
  | A16（发布的配方） | 0.0534 / 0.618 / 92.77% | 0.0354 / 0.383 / 94.37% |

  解码在两种情况下都是 A16。
- **STQ 包（`PAIR1`）：** 解码窗口（`T = 1..64`）对着 FP16 激活即时解码 trellis 权重，使用带溢出安全 FP16 块 MMA 累加与 FP32 外部折叠的累加，在批量与窗口宽度、CUDA graph 重放与 `--gpu-mode split` 之间保持精确的 32 位行同一性。提示词分块运行块规模 MXFP8（`mxf8f6f4`、FP32 累加）、带行不变的分块拆分，并把 STQ 激活暂存别名到已死的注意力缓冲上。

## 内存

主卡上权重 14.6 GiB。每个槽的缓存：39 个窗口层保持 4,096 个位置的环（窗口与一个分块；fp16 键与值时 156 MiB），13 个全局层随 `--max-context` 增长、至多 1,048,576：

| `--kv` | 每位置（13 个全局层） | 一个单元（一层在一个位置的键、或值） |
| --- | --- | --- |
| `fp16`（默认） | 13 KiB | 512 字节 |
| `int8` | 6.9 KiB | 272 字节：256 个有符号码、每 64 通道一个 fp16 规模 |
| `fp8` | 6.5 KiB | 256 字节、单位规模 E4M3 |
| `nvfp4` | 3.7 KiB | 144 字节：128 字节的 E2M1 码（一字节两通道）与 16 个 E4M3 规模字节、每 16 通道一个规模 |

`nvfp4` 是 Meta 为发布定的配方（它的模型卡与 GETTING_STARTED：全局层为 1x16 块、无张量规模的 NVFP4，滑动窗口层为 BF16）：只有 13 个全局层的单元被量化，39 个环保留 fp16。一组的规模是它的最大幅度除以 6、舍入到 E4M3，每个通道对着那个规模取最近的 E2M1 码（0、0.5、1、1.5、2、3、4 或 6，平局取偶数码）；解码值在 fp16 中精确。`fp8` 与 `int8` 也量化环。每个读取者把单元解码为 fp16 瓦片给同样的注意力：解码窗口、提示词分块（相同的张量核内核）、槽的批量窗口、拆分的卡、驻留对话的单元（以量化形式存储）与树窗口的保留路径。

## 槽

一次运行一个请求，除非 `--max-running N` 要求至多 64 个（[运行](../running.md#并发请求)）。槽的缓存、它的 logit 与起草器的环在它持有对话时来自 KV 池（[连续批处理](../architecture/continuous.md)）、在一条完整 `--max-context` 的对话旁边，所以空闲槽只花费几个小缓冲；批量窗口的暂存按 N 个槽的行定尺寸。`--kv-pool N` 与 `--kv-pool full` 像每个池化模型一样持有一个下限，`--max-context` 或下限放不下的启动连同数字被拒绝。

运行中的槽一起在至多 64 行的批量窗口里解码、窗口读权重一次。一个请求的 token 与对数概率在单独与批量、带草稿或不带草稿时相同（贪心）。低于 16 个运行槽时每个槽起草进窗口的行的它那份、槽的起草器块以四个一遍一起运行；从 16 个槽起一轮每槽取一行、不带草稿，那里更快，且这些轮跳过起草器对行的视图：运行槽再次变少时，一个槽的起草器从它第一个带草稿的轮次起读它的上下文。

## 起草器

用 `--drafter` 转换的包携带 Meta 的 DFlash 2 起草器（`dflash.*`、1.74 GiB）：五层，在第 1、13、25、37 与 49 层读取目标的隐行、一遍起草一个 16 token 的块。这样的包默认 `--spec 16`（`--spec 0` 普通解码）；一个窗口对照目标检查草稿，所以贪心输出逐 token 是目标的。单卡单槽与 NVFP4 包上，`--spec 16` 的一个贪心请求一遍能检查至多 32 行的重复文本、或至多 64 行的序列。这些副本保持在普通 16 行块所需的 KV 页之内。整个序列窗口匹配、且序列填满另一个窗口时，引擎跳过其间的那趟 DFlash。目标检查每个提议。采样与文法保持普通窗口。

## 图像与视频

`--vision dynamic`（唯一模式）在主卡上以发布的视觉塔读图片与视频（一个 50 层的 ViT：它的注意力与第二个 MLP 乘积按发布为 MXFP8、第一个 MLP 的 NVFP4 码在卡上展宽到 BF16）。塔的权重留在页锁定 RAM、在请求的图片编码时每次两层流式进入，进入提示词路径的缓冲与模型在其缓存旁留出的空闲空间，所以塔在请求之间不持显存。它内核的暂存在卡上留下的东西出自卡的富余（至多其一半），所以 `--gpu-plan` 与启动把同样的上下文定尺寸。图片按 Meta 的处理器的方式定尺寸与切割（56 像素的格）；视频以每秒 2 帧采样（至多 600）、每两个帧一组是一张图片、其时间写进提示词、它的 patch 的每个 2 x 2 方块按发布的视频压缩比的要求取平均（[视频](../running.md#视频)）。

## 多块卡

`--gpu 0,1 --gpu-mode split`（至多 8 卡）按序划分层：每卡持有其层的权重与它们的单元，主卡还持有嵌入、head、采样与起草器。没有 `--gpu-share` 时主卡在该上下文下取它放得下的每一层、靠后的卡取其余，所以几乎放得下一块的模型在那里的解码速度保持；`--gpu-share` 改为按份额划分。拆分的 token 与 logit 在每个 `--kv` 下都逐位是一块卡的（[多块 GPU](../architecture/multi-gpu.md)）。用途：单元放不下一块的上下文（fp16 单元时 1,048,576 个位置）、或两块 16 GB 卡放这个包。

## 聊天

方言（`serve/models/museglimmer.py`）渲染检查点的模板、连同它的 `Current date` 行，只是文本内的 `<|`、`<image>` 与 `<video>` 保持按所写（模板会在它们里面放一个空格）。回复是指名的：`<|start|>assistant to=self<|message|>` 持有推理、`to=user` 是回答、`to=commentary` 是一个更新、`to=NAME` 是工具 NAME 的一个调用、写成 `<atem:function_calls>`、`<atem:invoke name="...">` 与 `<atem:parameter name="...">` 块；解析器把它们变成 JSON 参数、工具的 schema 类型为非字符串的参数按 JSON 读。`json_schema` 响应格式的 schema 按模板所写的那样陈述在系统消息里。推理档位 `low`、`medium`、`high` 与 `xhigh`（模板中 8、32、256 与 512）；`max` 即 `xhigh`、`none` 与 `minimal` 即 `low`、数字取最近的。

JSON 响应格式持有回答的消息：模型像往常一样在它之前推理、提供工具时它可改为调用一个工具、它先写的一个更新连同推理一起被返回，所以 content 只是那个 JSON 值。

服务器默认在每次渲染时用它的本地日期。要跨午夜保持同样的提示词前缀、向 `/v1/chat/completions` 或 `/apply-template` 的每个请求随带 `"chat_template_kwargs": {"current_date": "2026-01-02"}`、值为对话的开始日期。省略或 null 的日期用服务器时钟。给出的日期必须是 `YYYY-MM-DD` 形式的日历日期。服务器在轮之间不存日期。若对话跨过午夜、且回答依赖它、在较晚的消息里带上新日期。

## 质量

对着 Meta 的 BF16 模型、经[质量套件 v2](../precision/quality-suite.md)（417 条对话、322,164 个助手行、`--kv int8`、解码）：平均 KLD 0.0493、top-1 一致 93.09%（`--kv nvfp4`：0.0538、92.74%）；提示词路径的行与按种类的数字在[精度](../precision/museglimmer.md)页上。

## 速度

`basalt-bench`、`--kv int8`、`--seed 1`、一块 400 W 的 RTX 5090、每行一个冷引擎（两次的均值）。解码、一次一个请求、tok/s（夹具是 `conv`、`struct` 与 `prose`）：

| 起草器 | 对话 | 结构化输出 | 散文 |
| --- | ---:| ---:| ---:|
| 关（`--spec 0`） | 91 | 89 | 90 |
| DFlash 2（`--spec 16`，默认） | 292 | 999 | 199 |

起草器在三个上的接受：对话中草稿的 22%、结构化输出 97%、散文 13%，每窗口约 15 个草稿。

提示词读取、tok/s（`-p`）：

| 提示词 | 2K | 4K | 8K | 16K | 32K | 64K | 128K |
| --- | ---:| ---:| ---:| ---:| ---:| ---:| ---:|
| tok/s | 9,637 | 11,715 | 10,964 | 10,268 | 9,154 | 7,409 | 5,295 |

同时多个请求（`--slots`、`tools/batch_identity.py`：每个槽解码三个夹具之一的 256 个 token、全部槽一起）、它们全部的 tok/s；每个槽的 token 是它单独解码的那些：

| 请求数 | 1 | 2 | 4 | 8 | 16 | 32 | 64 |
| --- | ---:| ---:| ---:| ---:| ---:| ---:| ---:|
| 起草器开（`--spec 16`） | 236 | 388 | 476 | 635 | 921 | 1,276 | 1,545 |
| 起草器关（`--spec 0`） | 90 | 176 | 336 | 620 | 985 | 1,277 | 1,433 |

起草器在它的草稿被接受的地方回报最多：结构化输出接受几乎每个草稿、对话约五分之一、散文约八分之一。从 8 个请求起起草器加得很少：两者彼此在 8% 之内。

## 不支持

- `--gpu-mode peer`：稠密模型没有可借的专家；它跑 split。