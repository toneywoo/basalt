# Gemma 4

> 译自 [docs/models/gemma4.md](../../docs/models/gemma4.md)｜基线 commit `d5f512f9f`（2026-12-30 随上游 main 重译）｜2026-12-12 译｜[索引与约定](../INDEX.md)

Google 的 Gemma 4（Apache-2.0）指令模型：26B A4B（被路由专家）、31B 与 12B（稠密）。一个适配器运行所有尺寸；每个的运行命令与任何模型相同：`basalt serve PACK`。它与其他模型支持的对比：[模型](index.md)。

## 包

由 Google 的 BF16 检查点构建，草稿用其 assistant 草稿器，转换器为
`tools/convert/convert.py --checkpoint DIR [--drafter DIR] [--experts-mxfp8 LAYERS] [--mlp-nvfp4]`
（见 [model file](../model-file/gemma4.md)）：

| 模型 | 检查点、草稿器 | 层数（窗口、全注意力） | 宽度、MLP | 包 |
| --- | --- | --- | --- | --- |
| 26B A4B | `google/gemma-4-26B-A4B-it`、`-assistant` | 30（25、5） | 2,816、2,112 + 128 个 704 的专家，top 8 | 17.2 GiB 含视觉（不含 16.0） |
| 31B | `google/gemma-4-31B-it`、`-assistant` | 60（50、10） | 5,376、21,504 | 24.3 GiB 带 `--mlp-nvfp4`，含视觉 |
| 12B | `google/gemma-4-12B-it`、`-assistant` | 48（40、8） | 3,840、15,360 | 13.4 GiB，仅文本 |

- 被路由专家：NVFP4，由 BF16 一次性舍入，router 的 per-expert 规模折入每个专家的 down 规模。`--experts-mxfp8` 指名的层改持 MXFP8（E4M3，每 32 值一个 2 的幂规模，per-expert 规模折入 down 权重）：字节约为 NVFP4 层的两倍，更接近 BF16 模型。
- 注意力与 MLP 投影：FP8 E4M3，每矩阵一个 FP32 规模；MLP 的内部宽度补零到 128 的倍数。带 `--mlp-nvfp4` 时 MLP 的三个投影为 NVFP4 平面（与专家一样一次性舍入）：31B 的 FP8（29 GiB 投影）连同其缓存放不进 32 GB 卡。
- 输出 head（绑定嵌入，不绑定时为 `lm_head.weight`）：FP8 E4M3 行，每行一个 FP32 规模。token 嵌入 BF16，留在 RAM。
- Router F32，其输入规模已折入；norm 与层标量 F32。
- assistant 草稿器的投影与 head 同样为 FP8。
- 视觉塔及其到文本模型宽度的投影：按存储的 BF16 与 F32（`vision/mmproj`，1.1 GiB）。12B（Gemma 4 Unified）没有塔，而是直接进文本模型的 patch 嵌入器，外加一个音频投影：两者都不转换，故其包只读文本。

## 架构

`gemma4` 架构（代码在 `src/models/gemma4`）：

- **层：** 滑动窗口层（窗口 1,024，每对旋转位置都转）与全注意力层交错（部分"比例"旋转：前四分之一对转，其余直通）。Query 与 key 带权重 per-head RMS-norm，value 不带；注意力不缩放。
- **缓存：** 滑动窗口层持有一个环（其窗口）与一个提示词分块的行（分块把 key 直接写进其单元；会话未读过其后的分块时检查点保有），从不持有完整上下文。全注意力层每位置一个单元。key 即 value 的全注意力层（`attention_k_eq_v`）每位置只存一次，即 norm 后的投影：V 是该单元，K 由注意力读取时从它乘以 key norm 的权重旋转而得。`--kv fp8` 把两者存为单位规模 E4M3。`--kv nvfp4` 存 4 位码、每 16 值一个规模，约为 `fp8` 字节的一半，
质量代价有实测（[精度](../precision/gemma4.md)）。
- **前馈：** 每层一个稠密 GELU MLP；有专家的层上它与被路由专家并排运行（softmax router、top-k 归一化），各部分 post-norm，然后求和 norm 进残差并乘该层的标量。
- **Head：** 最终 norm、绑定嵌入、logit softcap。
- **草稿器：** Google 的 assistant 模型：anchor 的嵌入与模型最后的 norm 状态并置、投影到其宽度、过其各层，其 query 在 anchor 位置读模型最后滑动层与最后全层的缓存；其 head 挑选草稿、其状态进入下一步。`--spec` 限制窗口（默认：草稿器自带的草稿数加 anchor）。
- **视觉：** 27 层 ViT，16 x 16 patch（列与行位置表、注意力前后的 RMS norm 与一个门控 MLP，query 与 key 带 2D 旋转位置 per-head RMS-norm）；每 3 x 3 patch 的单元池化为一行、标准化并投影到文本模型宽度。图片的行顶替其 `<|image|>` token 并作为一个提示词分块读取：窗口层让它们互相双向注意，全注意力层保持因果。

## 提示词与解码

- **提示词：** 长于一个解码窗口的读取按至多 2,048 行的分块运行：投影与 MLP 作为 FP8 张量核上的 W8A8 乘积（激活按行舍入；NVFP4 MLP 为 FP4 张量核上的 W4A4），router 对分块用 fp32，专家在 FP4 张量核上（每个激活两个 FP4 项，约 8 位），MXFP8 层在 MXFP8 块规模张量核上（激活按 32 值舍入为 E4M3），两个乘积之间是 GELU，注意力为 fp16 张量核上的 flash 风格。全注意力层的 key 由 value 每分块旋转一次，进入注意力就地读取的 fp16 缓冲；带 `--kv fp8` 时分多趟，
每趟的 key 数与分块已花掉的缓冲放得下的一样多，所以没有缓冲随上下文增长。
- **解码：** 投影与 head 每窗口（至多 16 行）读一次其 FP8（或 MLP 的 NVFP4）权重；专家按专家分组运行；注意力把每行的 key 按其自身位置分块，每块在 fp16 张量核上（query 作为两个 fp16 项，使分数保持其 fp32 精度），随后合并，因此一行的结果不依赖旁边的行（批量窗口与草稿给出普通解码的 token）。精度：[Gemma 4](../precision/gemma4.md)。

## 内存

投影与 head 在主卡上；嵌入留在 RAM。26B A4B 的被路由专家由共享专家层级放置：卡在缓存之外持有的每一个都是那里的家（32 GB 卡上全部放下），其余按随包 profile（`data/profiles/gemma4-30x128.prof`）的最少路由优先，是页锁定 RAM 中的家。

- **解码：** 卡从一张其槽的表计算它的专家；某层的行路由到 RAM 专家时，这些行经映射内存交给主机，CPU 池计算它们、同时卡计算自己的，卡在该层结束前取回它们的行。会话持续路由到的 RAM 专家作为副本回到卡在"家"之外的空间。全部专家都在卡上时窗口完全不做交接。
- **提示词：** 一个分块读取卡上每个专家：每层的 RAM 专家被复制到卡上的一处暂存（两层的缓冲，一个填充时另一个被读），其空间由"家"旁的副本为提示词让出。

滑动层的环是固定大小；全注意力层的单元随 `--max-context` 增长，至多各模型的 262,144。单卡服务时，每个包从其 KV 池为槽的缓存兜底（[连续批处理](../architecture/continuous.md)）：池为一条完整上下文的对话留空间，26B A4B 的专家层级取其余下的，其批量窗口在每个专家都在卡上时每槽 16 行、至多 64（部分在 RAM 时 16，其提示词分块在窗口之间读取）。默认一次一个请求，除非 `--max-running N` 要求至多 64。`--kv-pool full`（或 N 个 token）时池的页从启动起就持有（running.md）。权重之外放得下的（单槽、草稿器已载、26B A4B 与 31B 开视觉，按引擎启动时的规划）：

| 模型 | 卡 | 卡上权重 | fp16 缓存 | `--kv fp8` |
| --- | --- | --- | --- | --- |
| 26B A4B | 32 GB | 14.6 GiB，每个专家 | 262,144（余 11.9 GiB 空闲） | 262,144（余 12.9 GiB 空闲） |
| 26B A4B | 16 GB | 2.6 GiB 加放得下的专家 | 262,144，每层 128 专家中 71 个在卡上（8,192 时 104） | 262,144，128 中 83 个（8,192 时 108） |
| 31B | 32 GB | 20.6 GiB | 约 123,600 | 约 238,200 |
| 12B | 32 GB | 11.5 GiB | 262,144（余 15.2 GiB 空闲） | 262,144（余 16.4 GiB 空闲） |
| 12B | 16 GB | 11.5 GiB | 约 73,700 | 约 192,500 |

31B 的权重放不进 16 GB 卡。

如果带起草器的包显存不足，用你常用的设置与 `--spec 0` 对照[GPU 计划](../configuration/gpus.md#放得下什么计划的内存节)。
同时检查 `memory.cards[0].weights` 与 KV 缓存。任何两个 token 或更多的窗口都会加载起草器的权重，所以把窗口从 32
缩短到 2 不会释放它们。`--spec 0` 把它们排除在外并关掉起草。缩短 `--max-context` 不会卸载起草器。

`--vision dynamic` 时图像编码器在缓存之外不占卡上内存：其内核的几 MiB 出自卡的富余，视觉开或关给出相同的上下文。

## 聊天

方言（`serve/models/gemma4.py`）渲染检查点的模板：默认开思考（system 轮里的 `<|think|>`，回复中的 `<|channel>thought ... <channel|>`），推理档位 `none` 时关。工具调用为
`<|tool_call>call:NAME{key:value,...}<tool_call|>`，字符串值夹在 `<|"|>` 标记之间；解析器把它们变成 JSON 参数。

## 图像

`--vision dynamic`（[视觉](../running.md#视觉--vision)）。图片被缩放（保持比例、bicubic）到 280 个单元内、整 48 x 48 单元的最大尺寸，可放大可缩小，同检查点的处理器；每单元一个 token，故一张图至多 280 token。透明像素铺在白底上。编码器权重暂存在页锁定 RAM（1.1 GiB），静止时不占卡上内存：塔的 27 层经一个区域（0.35 GiB）的两个槽流式通过，请求的图片从提示词路径的缓冲借该区域（读图片期间它空闲：图片在持有它们的分块之前读取），图片读完缓冲归还。RTX 5090 上带一张新图的请求首 token 用 70 至 120 ms（区域拷贝、编码器与提示词）。

## 速度

RTX 5090 400 W、`--kv fp8`、开草稿、单槽、26B A4B 与 31B 开视觉，三次聊天请求运行中的第二次（关思考：temperature 0.6 的解释、0 的 JSON 列表、0.6 的散文）与一个 16K token 提示词：

| 模型 | 上下文 | 解释 | JSON | 散文 | 提示词读取，16K |
| --- | --- | ---: | ---: | ---: | ---: |
| 26B A4B | 262,144 | 438 tok/s | 705 | 380 | 21,882 tok/s |
| 31B | 229,376 | 165 tok/s | 263 | 125 | 5,526 tok/s |
| 12B | 262,144 | 259 tok/s | 485 | 223 | 10,922 tok/s |

单块 RTX 5060 Ti 180 W 加 Ryzen 9 9950X（`basalt-bench`、fp16 缓存、上下文按其夹具定尺寸）：26B A4B 每层 128 专家中 24 个在 RAM，三个夹具解码 144、218 与 128 tok/s，16K 提示词读取 6,061 tok/s；12B 为 76、143 与 62 tok/s 及 3,376 tok/s。

## 质量

`basalt-bench --model PACK --quality REF.safetensors` 对着模型的 BF16 参考跑[质量套件](../precision/quality-suite.md)；结果：[精度](../precision/gemma4.md#对着参考)。