# 加入模型

> 译自 [docs/architecture/adding-a-model.md](../../docs/architecture/adding-a-model.md)｜基线 commit `d5f512f9f`（2026-12-30 随上游 main 重译）｜2026-12-12 译｜[索引与约定](../INDEX.md)

模型住在 `src/models/<arch>/` 与 `include/basalt/models/<arch>/`。共享代码从不点名它（`tools/check_model_layering.sh` 检查这一点）。

## 模型写什么

- 一个适配器（`include/basalt/model/adapter.hpp`）：验证文件、描述它、做出它的 `LoadedModel`、命名它的 token、pre-tokenizer 与工具调用形式。它是 `basalt::models::<arch>::make_adapter()`，在库 `model_<arch>` 里。
- 一个 `ModelSession`，带 `decode_window`、`prefill_chunk` 与其支持的各状态调用。
  对话从检查点恢复的模型在 `running_state` 里列出其运行状态（设备区域，按固定顺序，外加一个主机 head），并在 `running_restored` 里取回 head；共享引擎经页锁定块复制它（`core/checkpoint_transfer.hpp`），自己从不读模型的内存。
  缓存持有只向前推进的状态的模型——循环状态、卷积历史——在读取从 `pos == 0` 开始时必须重启那个状态：引擎跨对话在每槽保留一个会话，不保留检查点的模型得不到别的信号来知道一个对话开始了（`ModelSession` 上没有重置钩子，而那两个可能让停靠的对话回来的调用——`running_state` 与 `save_cells`——正是这样的模型会拒绝的；serve 把一个被拒绝的恢复读作放弃恢复、从开头读提示词的提示，见 `serve/session_engine.cpp` 的 `restore_image`，所以 `pos == 0` 确实是一个新对话到达之处）。跳过它不会弄坏一个对话，只会弄坏那个槽里之后的每一个对话，所以它是一个困惑度数字而不是一次崩溃（`glm5next`：`GlmCaches::reset` 同时来自 `prefill_chunk` 与 `decode_window`；`deepseek41` 在同一处修剪其 op）。
  不是每个只向前的缓冲都需要它，只有那些读在写之前拿走的才需要，所以逐个问一遍：在每个窗口触及的每个位置都写过的缓存拿不出陈旧的行，以绝对位置为键、被每个窗口重写的交接也同样拿不出（`glm5next` 的 MLA 潜变量与索引器池，以及 `mtp_prev_*` 里草稿器保留的尾部——`mtp_keep_row` 按位置选择它、`mtp_rows` 在每个草稿窗口上覆写它）。
- `serve/models/` 里的一种方言：提示词渲染、输出解析、停止文本。`/v1/models` 里的 effort 层级与默认 effort 从模板为每个客户端层级渲染的东西读出，所以方言本身不列它们：它在 `effort_level` 里把一个客户端层级映射到它模板的等级（模板有那些等级时还设置 `minimal_effort` 与 `none_effort`）。把它的聊天模板加进 `serve/tests/test_reasoning_effort.py` 的 `dialect_services()`（包的模板没有内建时，作为 fixture 放 `serve/tests/fixtures` 下）；没列在那里的方言会有一个测试失败。

注册它是一个词：`BASALT_BUILTIN_MODELS` 里的 id（`cmake/models.cmake`），它把它加进 `-DBASALT_MODELS`（[构建](../building.md#只构建部分模型)）与 `src/models/builtin.cpp` 里的注册。模型在 `CMakeLists.txt` 里的一切（它的库、内核、测试与工具）都放在 `if(BASALT_MODEL_<ARCH>)` 之下，所以没有它的构建一个都不编译。

然后路由器需要一个配置条目。服务器里没有东西点名模型。

它在 [models.json](../../docs/models/models.json) 里的条目（以它的注册表条目命名，见下）说明它支持什么：`type`（`moe` 或 `dense`）、`maxContext`（训练长度）、`input`（`text`、`image`、`video`、`audio`）、`maxGpus`（任何 `gpu-mode` 接受的卡数上限）、`expertsInRam`、`pack`（一个 Hugging Face URL 或 `null`）与 `guide`。带包的条目还有 `packs`、发布在那里的包的文件名（只限一个模型的文件、最小的在前），以及 `recommend`：`kv`（模型接受的 `--kv` 值、按尝试的顺序）与 `context`（至多 `maxContext`）。条目还可以有 `successor`、替换它的那个更新模型的 id（同样的 `type`、带包）：推荐模型的工具在 successor 可运行时优先选 successor。

## 核心为一个会话持有什么

会话把这些转发给共享的部件，自己一个也不写：

- 窗口头行上的请求，`core::HeadDraws`（`basalt/core/head_draws.hpp`）：一个请求在卡上的 logit 偏置、在语法掩码或偏置下再次采样的行、以及一个窗口各行的 logprobs。会话持有一个，给它的自有分配一次（`init`），用 `core::HeadRows` 说明它最后一个窗口把行留在何处（logits、流、惩罚的历史、行不在请求顺序时的一张行映射），并转发 `set_logit_bias`、`resample_row` 与 `row_logprobs`。它自己的采样把 `bias()` 传给采样器。会话给失败措辞上它自己的前缀。
- 专家层级报告（`basalt/core/tier_reports.hpp`）：`expert_counts`、`experts_by_card`、`expert_map` 与 `info_words` 的层级措辞，按层顺序遍历会话的层级（跑层的每张卡各一个）。
- 小的加载助手：把一个设备缓冲放进它所有者的列表（`core::device_take`）、`basalt/model/pack_json.hpp` 的元数据读取器（`numbers`、`ints`、`num_or`、`int_array`、`tensor_layer`）与 BF16 加宽（`kernels::f32_from_bf16`）。

提示词读取、窗口及其采样、缓存及其停靠形式、以及放置仍归模型：每个移植的网格、让出点、同步点与缓存布局都不同。

## KV 下限

`--kv-pool full|N` 从启动起持有 KV 页的一个下限，`--gpu-plan` 摆放同一个下限。带 KV 池的模型为两者共用写一个每卡纯函数，只从包与标志（没有会话、没有设备内存）：

```cpp
core::KvFloorShape kv_floor_shape(/* pack, flags, card */);
// label：拒绝里该卡的名字（"CUDA1"），单卡时为空
// plan： {slots, context, conv(p)}：一条 p 个位置的对话映射的页的字节数，含草稿器，每个缓存的粒度完整（core::kv_pages）；
//        `first` 表示第一个槽映射方式不同
// after：卡上下限之后打开、且必须仍放得下的东西（专家层级的最少放置），没有时为 0
```

启动用 `core::hold_kv_floor(pool, floor, shape, budget, err)`（`core/pooled_kv.hpp`）持有它。计划用 `model::plan_kv_floor` 与 `model::lay_kv_floor`（`model/memory_plan.hpp`）摆放它，给每卡其空闲内存、池的预算及其启动已持有的页。两者以同样的文字与同样放得下的计数拒绝一个下限（`core::kv_floor_refusal`）；一条对话放不下的上下文先被拒绝，无论有没有下限（`core::kv_pool_context_refusal`）。专家层级计为已放置的下限经 `TierAsk` 传给它。

拒绝点名的空间在两边是同一个和。启动在其缓冲放好后读卡的空闲内存；计划从它读到的空闲内存里减去同样的缓冲，各自经启动据以分配的同一个纯函数：

- 一个缓冲的设备内存是其尺寸的 `core::cuda_malloc_bytes`，启动每做一次分配就是一次调用（一个 arena 是一次分配，不是它切出的各块的总和）；
- 第一个之外的槽经一个计划也会调用的纯函数从池的预算里取其自有缓冲（`deepseek41` 与 `hy4flash` 的 `slot_buffer_bytes`、`gemma4` 的 `attach_bytes`），绝不经实测的空闲内存下降；
- 启动推迟到其 attach 的检查（`gemma4`：层级与会话放好之后的池预算）计划也检查，在层级之前那道检查之后；
- 池在预留旁保持空闲的量是两边都读的一条规则（`qwen4exp`：`serve::pool_graph_headroom`）。

留在外面的是一些没有形状的记忆体：CUDA 运行时自己的（流、图、内核模块、映射主机内存的页表）与启动的进程读卡之前已持有的。启动把它算在自己的空闲内存里读到；计划不能，于是点名的空间比它大出这些。`qwen4exp` 用两边都调用的一个函数为其启动在专家缓存之后分配的量定尺寸（`load/late_bytes.hpp`：验证窗口的 arena、槽的窗口缓冲、草稿器的 bound head、检查点备用、它锁定的主机内存的映射），从包的几何与标志；只有 CUDA 运行时的那份（窗口图、提示词路径的 handle）来自 `runtime_figures.hpp` 的实测数字。其 KV 下限的空间沿专家缓存自身的段（`ExpertCache::segments`）向下切到提示词借项保住的槽，如同启动的持有切它那样。

缓存整个在启动时分配的模型（`glm5next`、带 `--kv-resident` 的 `qwen35`）没有池也没有形状：其下限已被持有，`--kv-pool full|N` 什么都不改。

## 模型注册表

`src/models/registry_table.cpp` 是受支持模型的唯一直列清单，`src/program/model_registry.cpp` 对着它匹配一个包并读它的量化。包的显示名在何处都不被读。表放在 `src/models/` 之下是因为共享代码不得点名模型；它只是数据，无论构建有没有某个模型都列出每个模型，所以只构建一个模型的构建也用同样的方式读另一个的包。一个新模型需要：

- 表里的一行：社区名、架构（`general.architecture` 与可选的第二种拼法）、`gguf_kv` 前缀，以及形状指纹（层数、宽度与被路由专家数，没有则为 `0`）。用适配器与加载器检查的尺寸。匹配不到任何一行的包是 "Unknown"。
- 若多个发布版共享那些尺寸，把更具体的条目放在前面、并给它一个来自包 `hf_config` 的附加整数维度。Hy4.1-flash 用 logit 校正的秩。用同样的骨干形状测试具体条目与回退条目两者。
- 模型不接受 int8 或把它标为实验性时社区行传的 KV 格式，若有的话，写在同一行。
- 量化什么都不写。它从包的张量格式读取：`experts.layout` 里字节最多的被路由专家 gate/up 类型，否则字节最多的量化稠密类型。按层混合专家类型的转换器把主类型记在 `meta.quantized_from.expert_variant`、标签把它们全列出来（`Q6_K-Q5_K`）。新张量类型只有在其 ggml 名与格式的写法不同时才需要在 `format_label` 里给它一个标签。
- `tests/program/model_registry_test.cpp` 里的一个测试条目（形状，以及任何新量化规则的一个用例）。
- `tools/check_benchmarks.py` 的 `MODELS` 里的名字，以及 [models.json](../../docs/models/models.json) 里的名字；两者之一与表不同时 `tools/test_model_registry.py` 与 `tools/test_model_metadata.py` 失败。

用 `model_registry_test PACK` 检查一个真实的包，它打印读到的模型与量化。

## 夹具、标志与加载

- 基准 token id 放进 `data/bench/<arch>`。质量对着 BF16 参考用[质量套件](../precision/quality-suite.md)测（`basalt-bench --quality REF.safetensors`；`--kld --kld-base FILE` 运行 wikitext KLD 门槛）。
- 标志在 `data/flags.toml` 里声明：只属于部分模型的标志在 `models` 里点名它们，所有模型都接受但少数例外的标志在 `except` 里点名；`python3 tools/flags/gen.py` 随后写出由这张表生成的文件。解析器读值；适配器在 `apply_flag` 里存它自己的一个标志、在 `finish_flags` 里检查整个集合。模型缺的标志是正常的未知参数错误。token id 标志默认用包的 token。
- 启动（`ModelAdapter::start`）分三步运行。模型的 `plan` 决定并分派一切，按其定尺寸的依赖顺序（权重，然后是依据剩下内存定尺寸的东西：缓存、层级、副卡的提示词阶段），并把文件里它读的每个范围排进一个 `LoadPlan`（`basalt/core/loader.hpp`），把计划自己放置的字节的副本（第二个家、一个阶段的图像）作为内存来源；此时什么都还没放置。启动把计划的字节作为一个总量通告，在线程池上以一趟无缓冲的方式放置（先是要去某张卡的各范围，主卡然后其余卡，每个都经小的钉住暂存流式传输；然后是要去 RAM 的各范围；那一条进度条点名阶段与它自己的部分：`loading model weights: cuda0 3.1/12.5`，…，`ram`；每个目的地的份额从计划求和、结果行按它分割总量：`loaded 76.8GiB 30.1s  cuda0=12.5GiB ram=64.3GiB`），然后调用模型的 `attach`：需要已落地字节的东西（打包形式、检查、给副卡的卡计时）与会话，当它们之后没有再定尺寸的东西时。缓存或层级依据它们留下的内存给自己定尺寸时，模型改为在 `plan` 里做它的会话。`core/ram_load` 分派并钉住 RAM 层级：`plan` 分派它、读取填充它的页。共享同一个 `LoadItem::ready` 回调的主机文件范围在完成它们最后一块的那个 worker 上运行它一次。专家层级每层用一个组，这样注册可以与剩余的读取重叠。带共享注册预算或处于 CMA 压力下的层级等整趟结束。在主机 VMM 下，单卡上的层级由这趟之外的一个线程支撑、因而被钉住：每次读取等待它的层（`LoadItem::span`）。其他消费者可以在 `attach` 里或在 `LoadPlan::after_reads` 里钉住、在从 RAM 复制之前。定尺寸必须为卡上的映射留出空间（`pin_mapping_bytes`）。副卡的提示词阶段取共享的 `core::PromptStage` 与其启动行（`basalt/core/prompt_stage.hpp`）。
- 对话：`save_cells` 与 `restore_cells` 给 RAM 与磁盘层级它们需要的东西。
- 多块 GPU：`ModelAdapter::gpu_modes()` 说明每个 `gpu-mode` 接受的卡数上限（0：不运行；共享代码在加载之前拒绝它，列出模型运行的模式）。一个模式是加载后的模型派生自的钩子类，像批量一样：`model::PeerHooks`（副卡持有什么、它的空间、模型对共享交易做什么）与 `model::SplitHooks`（每层需要什么、每卡有什么；共享驱动器按份额切割）。模型在其 `LoadRequest` 里收到 `GpuCards` 并写启动行里每张卡的部分；它从不给模式定价或挑切割点。模型可以在给它的模式内部给第二卡的提示词份额定价——共享的 `peer_take` 定价，不是标志；一个布局门槛决定哪些层根本够格。专家散布到每一层的模型没有连续的副卡块。用 `--diag-gpu-check` 与 `tools/gpu_identity.py` 对着一块卡检查它（[多块 GPU](multi-gpu.md)）。
- 一趟过权重里的多个槽：把会话派生自 `model::BatchSession`、写它的钩子并运行批量检查，见[批量解码](batching.md#给模型加入批量解码)；然后让缓存由 KV 池支撑、在 `ModelAdapter::pooled_slots` 里说明并按 `model::batch_window_rows` 给批量窗口定尺寸，见[连续批处理](continuous.md#移植一个模型)。
- 自带快速路径的模型派生自 `serve::Runtime` 与 `serve::Request`；见 `src/models/qwen4exp/`。
- GDN 与门控注意力层的稠密模型（Qwen3.5 家族）只需要把它的包读进 `dense::Geometry` 与 `dense::Weights`（`include/basalt/dense/model.hpp`）：共享的稠密栈运行各层、草稿器（MTP 层或 DFlash 2 块草稿器）、图像与视频，并给会话引擎它的会话。见 `src/models/qwen35/`。
- Qwen 聊天模型取共享的 pre-tokenizer、工具形式与 token 名（`basalt/program/qwen_forms.hpp`）与共享的 Qwen 方言（`serve/models/qwen.py`）。
- 内核：共享内核留在 `src/kernels/`。每个新内核得到一个奇偶校验测试与一行微基准。