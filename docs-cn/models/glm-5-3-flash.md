# GLM-5.3-Flash

> 译自 [docs/models/glm-5-3-flash.md](../../docs/models/glm-5-3-flash.md)｜基线 commit `a17557a0a`（2026-12-26 随上游 main 重译）｜2026-12-12 译｜[索引与约定](../INDEX.md)

架构 id `glm5next`，文件架构 `glm5-next`。一个 `.basalt` 文件：45 个模型块加包自带的 next-n 草稿器作为最后一块，KDA（线性注意力）块之间夹稀疏 MLA 块，每层 288 个被路由专家外加一个共享专家，四条流上的 mHC hyper-connections。它与其他模型支持的对比：[模型](index.md)。

## 包

无发布包。包由 Unsloth 的 GGUF 转换：

```sh
python3 tools/convert/convert.py --gguf GLM-5.3-Flash-UD-IQ1_S-00001-of-0000N.gguf --out GLM5.3-Flash-UD-IQ1_S.basalt
```

（第一之后的分片按名字找到，架构从 GGUF 读取，next-n 块保留为最后一块。）本页数字所出的量化是 UD-IQ1_S（整文件 93,332,244,714 字节）与 UD-IQ2_XXS。测试用的极小可运行包——28 MiB、四个隐藏 256 的块、其被路由专家 IQ2_XXS 对 IQ3_XXS down：

```sh
python3 tools/convert/glm5next_tiny_pack.py
```

包在它的 `gguf_kv` 里保留源 GGUF 的 `general.architecture`，即 `glm5-next`。`basalt-bench` 按引擎的名字查找模型自带的夹具，所以它们在 `data/bench/glm5next`。

几何：隐藏 4,096；词表 154,880；每层 288 专家、8 被路由外加一个 2,048 宽的共享；索引器 32 个 128 的单元、池为 4、top-2,048；mHC 4 流、20 步 Sinkhorn；SwiGLU clamp 10；前三块稠密。稠密部分 1,282 个张量、5.88 GiB（加载行的 6,021 MiB），留在卡上；被路由专家 78.0 GiB（每个约 6 MiB）、住在 RAM，卡默认持有每层 288 中 26 个的副本（7.04 GiB）。

## 草稿

该模型不提高 `--spec`：它保持 0，故包的 next-n 块（`blk.45`）只在被要求时草稿，如 `--spec 5`。它读模型自己的索引器单元与自己的 latents，其专家有自己的层级；算不了它们的卡在加载时警告、并把每个 token 按完整前向运行，而不是让启动失败。该模型只跑一个槽：没有批量窗口，KDA 状态与 conv 窗口属于一个序列，故它不接受槽数参数（`--max-running`）。

被路由专家住在 CPU RAM 时草稿不划算。UD-IQ3_XXS 包、`--gpu-mode peer`、`--max-context 32768` 下，`--spec 2` 在 `conv` / `prose` 夹具上给 31.7 / 35.6 tok/s，对不草稿的 35.5 / 40.7，草稿接受 84-87%：草稿窗口的第二行路由到别的专家，于是该窗口读的 RAM 驻留专家约为普通 token 的两倍，只有稠密部分与 per-layer 握手是共享的。被拒的草稿把 KDA 状态与 conv 窗口带回窗口首行离开处，但两行窗口的算术仍可能与单步不同，故草稿输出对普通解码不是逐 token 精确的。

## 对话

驻留对话（`--conversation-cache-mib`、`--conversation-cache-disk-mib`）与提示词缓存检查点把 KDA 循环状态、conv 窗口与索引器的待决窗口作为运行状态保存，把 MLA latents、草稿器 latents 与索引器的池化 key 按位置保存。读回的对话与从未离开卡的对话完全一样地继续：冻结层级下，驻留到 RAM 后与不驻留的贪心选择相同。磁盘层级从 2,048 token 起保存对话。

## 内存与专家层级

该层级是模型自己的、不是变体：RAM 装得下全部专家时专家安家在 RAM，主卡用其余空闲内存填副本（`expert homes of 288 per layer: main card 0, ... RAM 288`、`VRAM expert tier 7.04 GiB, 26 of 288 experts per layer`）。解码窗口的被路由专家于是分给卡的分组内核与 CPU 池，`TIER final: N lookups: A% VRAM, B% bus copy, C% CPU` 一行说明它是如何分的。请求结束时 `ModelSession::expert_counts()` 还报告每请求的显存、peer/PCIe 与 CPU 被路由专家计数。

提示词分块（超过八个 token 的窗口）不经层级的查找：它的配对按专家分组，每个专家在卡上暂存一次、对其所有行经 MMQ 乘积相乘（`prompt_moe.hpp`），故无论层级如何放置，每个提示词行都是卡行。1,024 token 及以上的提示词经一个两层级槽的环读其专家：本层相乘时复制下一层；环与一个 8,192-token 分块的空间从层级的副本借、提示词结束时收回（`VRAM expert tier lends ...`，随后 `takes back ...`）。窗口一次读 64 行的稀疏注意力、每次启动 256 个 token 的 KDA 递推，每行的算术与单独一次启动相同。

**两条路径的数不相同，且层级在两者之间的选择不是输入的函数。**
卡相乘的是设备上量化的 `q8_1` 激活；池相乘的是主机上 `kernels::cpu::native_quant_act` 做出的激活。两者各距浮点参考几个 `1e-3`、方向不同（[`tests/kernels/native_expert_parity.cpp`](../../tests/kernels/native_expert_parity.cpp)），模型自身的前向测试在 logits 上量出后果：**首 token 0.4%，两个位置后 2.5%**——对照把卡封顶在 `--diag-tier-vram n_used`、让池算其余的做法（[`tests/models/glm5next/forward_test.cpp`](../../tests/models/glm5next/forward_test.cpp)）。专家走哪条路径取决于哪个专家持有卡的一个槽，而层级边走边换槽，故贪心运行不可复现：同一条 128-token 命令的两次运行在第 6 个选择处分岔，`TIER final` 一次读 26.9%/14.7%/58.4%、另一次 33.6%/14.7%/51.7%。

需要跨运行读数时把它钉住：

- `--diag-tier-vram 8`（包的 `n_used`，也是层级强制的下限：更少被拒绝）恰好留下一个 token 的槽，什么都不给时钟去决定。实测确定：128 个选择 128 个相同，且 71.8% 的查找仍去 CPU：封顶去掉的是余量，不是池。
- `--diag-tier-frozen` 启动后不再交换（`9.3% VRAM, 0.0% bus copy, 90.7% CPU; promoted 0`）。实测同样确定。

每个分层模型皆然；GLM 只是因其专家量化得如此狠而更显眼。

同一进程内，钉住只固定*起始*放置——层级边走边继续自适应——故对一次运行内比较两个请求不够。开着封顶实测：同一进程内对同一个 512-token 分块的两次 prefill，在 255 个打分行的 162 行上相差超过 0.01 nats（最差 1.23），而它们的均值一致到 0.01 nats；聚合是稳定的、单行不是。两个各自钉住的独立进程逐选择一致，这就是本页每个数字都注明用其一的原因。

## 两块卡

`--gpu 0,1 --gpu-mode peer` 发给第二卡一段层的专家之家，用的是其他 MoE 模型共用的层级（[多 GPU](../configuration/gpus.md)）。启动加上 `peer GPU 1: 2205 experts`——副卡的 CUDA 序号，在收窄视图内总是 1，无论 `nvidia-smi` 怎么编号、两卡以什么顺序给出——并读 `expert homes of 288 per layer: main card A, second card B, RAM C, file D`；`TIER final` 在显存与总线拷贝之间多一项 `B% second card`。

副卡用它自己的分组内核计算其专家，跑在卡于设备上量化的同一块激活的 `q8_1` 副本上，故它的行是卡行而非池行：上面两条路径之差是卡对池，而不是一张卡对另一张。它的一份份额在查找之前发出，故副卡在主卡的启动与池的行在途时工作，其行落进池写入的同一钉住块：消费级卡之间 `cudaDeviceCanAccessPeer` 为 0（在 GeForce RTX 4070 Ti SUPER 与 5080 上双向核过），故副卡计算的每一行都经主机回家。提示词分块中副卡接走它自己的专家、以及按链路定价后 RAM 专家的一份份额，走其他专家模型所用的提示词份额（`prefill::PeerShare`）；其行在加权和之前并入主卡的。

sm_89（Ada）卡作为 `-DPEER_ADA=ON` 构建的副卡被接受，sm_86 或 sm_80（Ampere）卡在 `-DPEER_AMPERE=ON` 构建中被接受（[较老的副卡](../configuration/gpus.md#较老的副卡)）；该路径用的层级内核在其为该较老副卡编译之列。无论什么卡，草稿器的层级留在主卡：一个草稿是一行，它的块会与 45 个模型层争副卡的槽。

peer 速度，与单块 RTX 5080 配 GeForce RTX 4070 Ti SUPER 作副卡实测——IQ1_S 包、`--max-context 4096 --max-new 128 --diag-tier-frozen`、一个 6-token 提示词：128 个 token **8,288 ms**，带副卡 **7,369 ms**，15.4 对 **17.4 tok/s（+12.5%）**，那五个提示词行 323 对 295 ms。副卡接了 `peer GPU 1: 2205 experts`：第 0-44 层每层 288 中的 49 个，默认 `--peer-reserve-mib 600` 下占其 16 GiB 中的 12.9 GiB。`TIER final` 单卡读 `10.4% VRAM, 0.0% second card, 89.6% CPU`、带副卡 `10.6% VRAM, 15.5% second card, 73.8% CPU`——副卡接走的 6,977 次查找正是池放弃的，而池是瓶颈路径，故这次移动收益几乎与成本相当：理想增益的三分之二。差在 per-block 握手——激活拷入钉住内存及随行的 `arm`/`raise`/`run_fetched`/`finish` 启动——而不在主机对写方的等待：块的求和现在排在一个词后面，那些行落地时主机摇一次它（`core::JoinWord`），而该趟每窗口只跑一个流一块，等待能藏的就只有这么多。

需要跨运行读数时钉住层级；两臂从不逐选择一致，因为副卡拿走了主卡或 RAM 本会有的家：

```
bin/basalt --model GLM5.3-Flash-UD-IQ1_S.basalt --gpu 0              --diag-tier-frozen ...
bin/basalt --model GLM5.3-Flash-UD-IQ1_S.basalt --gpu 0,1 --gpu-mode peer --diag-tier-frozen ...
```

两臂都把主卡放在第一位。Blackwell 卡不是序号 0 时，它的序号在前：这种机器上 `--gpu 1` 单独与 `--gpu 1,0 --gpu-mode peer` 达到同样两臂。

`--diag-tier-vram` 是另一种钉法，但它只封顶主卡的槽：副卡之家的分发不受影响，故跨 peer 比较时用 `--diag-tier-frozen`。它也是另一种状态，因为冻结关掉了提升——连同副卡的暂存槽（它在不持有的专家处计算）。活跃提升下副卡做的远多于冻结运行的 15.5%：[困惑度门](#一致性)的 20 个分块上，主卡封顶每层 8 个副本时，`TIER final` 单卡读 `2691066 lookups: 20.9% VRAM, 0.0% second card, 12.2% bus copy, 66.9% CPU`、带副卡 `2691027: 8.2% VRAM, 51.6% second card, 8.1% bus copy, 32.1% CPU`。墙钟 586.5 s 对 **422.4 s**：256-token 提示词每分块 8,325 对 5,259 ms，打分的解码 20,999 对 15,858。困惑度没有动（一致性），这正是该卸载值得做的原因；封顶是否偏袒副卡在下文实测。

**什么都不钉——这才是用户运行的样子——副卡值约门的 28%，远多于冻结运行的 12.5%。** `bin/basalt-bench -t conv,prose --seed 7` 跑两个 1,200-token 夹具，每次测量一个进程，两臂交替（单卡、peer、peer、单卡），都在引擎默认值（`--max-context 8192`、无层级参数）：

| 夹具 | 单卡 | peer | | 每窗口 ms |
| --- | ---: | ---: | ---: | ---: |
| tg conv | 15.22 (15.20, 15.25) | **20.11** (20.07, 20.15) | +32.1% | 65.7 → 49.7 |
| tg prose | 16.78 (16.67, 16.90) | **23.16** (22.85, 23.47) | +38.0% | 59.6 → 43.2 |

`TIER final` 单卡读 `46.9% VRAM, 0.0% second card, 18.1% bus copy, 35.0% CPU`、带副卡 `24.9% VRAM, 48.3% second card, 10.0% bus copy, 16.8% CPU`，副卡接了 `peer GPU 1: 2430 experts`——第 0-44 层每层 288 中的 54 个——RAM 层级从 78.0 降到 63.4 GiB。这些行里 tok/s 与每秒趟数是同一个数：该架构 `--spec` 为 0（[草稿](#草稿)），故一个窗口是一行。

钉住的臂，`--diag-tier-vram 8`，读法相同：conv 12.53 对 **16.72**、prose 13.21 对 **19.74**，+33.5% 与 +49.4%，同一臂的两个进程相差 0.3%、`TIER final` 行逐字节相同。所以封顶不是让副卡好看的原因；prose 读数更大只是因为封顶让单卡运行亏 18-21%。

## 一致性

- 对原始检查点、逐张量：全部 46 块的每个 F32 张量（norm、conv tap、偏置、`A_log`、`dt_bias`、router 与索引器权重、mHC 基与规模）相对 rms 0.0000%、无一未映射——检查点的张量经 HTTP 读取、各对包中存储的行。`tools/convert/verify_pack.py` 报告 IQ2_XXS 的 1412 个张量中 1412 个与源 GGUF 相等。被路由专家之外，包与其来源 GGUF 逐字节相同。
- 损失在被路由专家上：对检查点的 FP8 权重乘 `weight_scale_inv`，IQ1_S 包的 gate/up 行相对 rms 差 48.8%（相关 0.891）、IQ2_XXS 包 34.5%（0.943）；共享专家、IQ3_XXS down，18.8%（0.983）。
- 每个内核对着模型自身几何上的双精度 CPU 参考，在 [`tests/models/glm5next/kernels/`](../../tests/models/glm5next/kernels)：KDA 递推及其前置与输出 norm、key 池化、索引器的分数与选择、稀疏 MLA 读取、单元展开。引擎对检查点自身在极小包上的前向、以参考自己喂入的 id 做 teacher-forcing：prefill 行的 logits 余弦 0.9998、top-5 相同，故 KDA、索引器、MoE、mHC 与 head 跨一个窗口都是对的（[`tests/models/glm5next/forward_test.cpp`](../../tests/models/glm5next/forward_test.cpp)）。
- 引擎对 **llama.cpp 用同样的 IQ1_S 字节**——两个引擎、一套权重，故这测的是 Basalt 的解码路径而非量化。`tools/ppl_gate.py`，wikitext-2 的 20 个分块、每块 255 个打分行，层级钉住（`--diag-tier-vram 8`）、草稿器对打分行关闭：

  | | PPL | KLD 均值（中位、p99） | top-1 对基线 |
  | --- | --- | --- | --- |
  | llama.cpp 自己的行（基线文件） | 5.5144 ± 0.1813 | - | - |
  | Basalt，IQ1_S 包 | **5.5217 ± 0.1821** | 0.0447 (0.0179, 0.378) | 91.84% |
  | Basalt，IQ1_S 包，RTX 4070 Ti SUPER 上带 peer | 5.5328 ± 0.1827 | 0.0464 (0.0198, 0.3688) | 91.57% |

  困惑度距 llama.cpp 0.13%，逐块在 ×0.94 至 ×1.04 之间、无趋势：解码路径在同一权重上复现了另一引擎的分布。91.84% 是两个引擎之间的一致、不是准确率——llama.cpp 自己的 top-1 对这些语料 token 是 60.06%。包距原始模型多远是另一项对 BF16 基线的测量：[对 BF16 参考](#对-bf16-参考)。

  peer 那行是门对*专家在哪里被计算*的对照：第二卡接了主层级 269 万次查找的 51.6%（[两块卡](#两块卡)），而困惑度留在层级自身的噪声内。这些行的两次单卡运行——新进程、同样参数——在第 0 块的选择上 92.55% 一致、平均每行差 0.137 nats；peer 臂对单卡臂 94.90% 一致、差 0.110。副卡计算的一行是 q8_1 激活上的分组卡内核，池的是 fp32 CPU 算术，故每行的小差异是预期结果；接到错误专家、或求和没过 SwiGLU clamp 的行才会让困惑度动倍数，而它没有。复现用
  `python3 tools/ppl_gate.py --model GLM5.3-Flash-UD-IQ1_S.basalt --base <llama.cpp 的 .kld> --out <dir> --architecture other --chunks 20`
  及其后引擎自己的参数（门把它们交给引擎）：上行为 `--gpu 0 --vram-reserve-mib 512 --diag-tier-vram 8`。即使一块卡够也要指名卡：门见到两块卡会自己把模型放上 `--gpu 0,1 --gpu-mode peer`。上面的行给第一个 Basalt 臂单独的主卡，peer 臂则把该卡放第一位配 `--gpu-mode peer`，都带 `--vram-reserve-mib 512`。

## 对 BF16 参考

参考是 BF16 的模型：unsloth 的 BF16 GGUF（14 分片、597.6 GiB），`llama-perplexity` 对 wikitext-2 的 100 个分块打分，`glm5-bf16-base.kld`（[Hugging Face](https://huggingface.co/yomgui1/GLM-5.3-Flash-Basalt)，sha256 `374d93d6e2719f2de50cfb0076d2c040f9039f1ad6fb0e029cf8bc073f98de48`）。其困惑度 3.2276，在门打分的 25,500 行上 3.2260：`tools/ppl_gate.py --base-stats` 自己读该文件，即引擎自己的基线列所复现的数字。

| 包 | PPL | KLD 均值 | KLD 中位 | KLD p99 | Top-1 |
| --- | ---: | ---: | ---: | ---: | ---: |
| UD-IQ1_S（100 块，基线 3.2260） | 6.3141 ± 0.0958 | 0.75052 | 0.26630 | 6.0599 | 69.35% |
| UD-IQ3_XXS（20 块，基线 2.2714，peer、`--diag-tier-frozen`） | 2.9342 ± 0.0821 | 0.34626 | 0.05611 | 3.9366 | 83.10% |
| Q4_K_M（20 块，基线 2.2714） | 2.3693 ± 0.0609 | 0.08056 | 0.00806 | 1.1767 | 92.75% |
| NVFP4（`nvidia/GLM-5.3-Flash-NVFP4`，20 块，基线 2.2714） | 2.4069 ± 0.0618 | 0.10742 | 0.01206 | 1.4997 | 91.49% |

NVFP4 包（170.1 GiB、159.5 GiB 被路由专家）可由 `nvidia/GLM-5.3-Flash-NVFP4` 对任何现有 `glm5next` 基础包构建：

```sh
python3 tools/convert/convert.py --sections-from BASE.basalt --checkpoint NVFP4_DIR --out GLM-5.3-Flash-NVFP4.basalt
```

T 为 1、100 块、层级钉住（`--diag-tier-vram 8`：卡上一个 token 的槽、每层 288 专家中的 8 个共 2.17 GiB，整个 78.0 GiB 池在 RAM），RTX 5080 上 `--gpu 0 --vram-reserve-mib 512` 为 18.5 token/s，`TIER final` 读 20.5% 显存、12.1% 总线拷贝、67.4% CPU。它是[门](../precision/quality.md)中任何包的最大差距：对基线每行 0.671 nats，而发布包在 0.003（Inkling 2 Mini 的 NVFP4）、0.020（Flash-Next 的 Q8_0）、0.209（Hy4-flash）与 0.278（DeepSeek-V4.1-Flash）。IQ1_S 是那张表上最激进的量化，该数与上面的张量审计一致：同包专家的 gate/up 行对 FP8 源相对 rms 48.8%、相关 0.891。

差距是量化，不是请求之间携带的状态，这些行把两种特征分开。超出基线的 nll 在打分窗口内平坦：位置 256-287 处 +0.639、288-319 处 +0.724、480-511 处 +0.668。携带的状态在首个打分行最糟并衰减，而它没有出现。逐块 KL 对基线自身的置信度跑而非对分块序号：对基线的 nll r = -0.72：第 43 块 ×1.15（基线自身 nll 1.765 处）、第 8 块 ×4.93（基线 0.617 处）。KL 加权基线的高概率区，故有损专家层恰在基线确定处显示最大。

复现用
`python3 tools/ppl_gate.py --model GLM5.3-Flash-UD-IQ1_S.basalt --base glm5-bf16-base.kld --out <dir> --architecture other --chunks 100`
及其后引擎自己的参数 `--gpu 0 --vram-reserve-mib 512 --diag-tier-vram 8`。头 20 块上这些同样的行给出 PPL 5.5217，即上表对 llama.cpp IQ1_S 基线的包得分：包自身的 nll 不取决于对着哪个基线读，故两次运行复现到最后一位。

## 速度

`GLM5.3-Flash-UD-IQ3_XXS.basalt` 上的 `basalt-bench`，RTX 5090 400 W 配 180 W 的 RTX 5060 Ti 作 `--gpu-mode peer`，`--max-context 32768 -p 16384 -t conv,prose --seed 7`，一次运行，被路由专家在解码夹具上 52.6% 主卡、24.6% 第二卡、8.5% 总线拷贝、14.3% CPU：

| 测试 | t/s |
| --- | ---: |
| pp16384 | 1275 |
| tg conv | 35.2 |
| tg prose | 40.2 |

单块 RTX 5090 475 W 上的 `GLM-5.3-Flash-NVFP4.basalt`，`-t conv,struct,prose -r 1 --seed 7`，仅解码（其上面提示词路径的提示词速度此处未测）：

| 测试 | t/s | 每窗口 ms |
| --- | ---: | ---: |
| tg conv | 16.6 | 60.2 |
| tg struct | 16.8 | 59.5 |
| tg prose | 19.0 | 52.6 |

解码受住在 RAM 的专家限制、不受卡限制。NVFP4 包上一个 token 58.1 ms 墙钟，其中 17.9 ms 是内核、其余多是主机等在专家拷贝后面：一个 token 经持续 18.6 GB/s 的总线提升 1.53 GiB，故压缩等待缩短不了一次传输；把合并拷贝封顶在 4 MB 让放置偏向 CPU、每 token 亏 0.7 ms，故一个 12.58 MB 的专家一次传输。动的是主机内存：该包每 token 2.96 GB（CPU 池读 1.36 GB、链路 1.6 GB）约 51 GB/s；IQ3_XXS 包带副卡时每 token 约 700 MB 的 RAM 驻留专家、无论哪条路径计算，对 CPU 88 W 封顶下约 55 GB/s 的主机读取。那个共享上限就是重新切分池与总线为平坦的原因（池占三分之二慢 9%），也是这些为平坦的原因：提升只在读它的查找处落地、在求和间隙前开始提升、或每 token 认领封顶 256，实测都更慢。凡是拷贝恰好落地就跳过等待更快，但其放置、进而其采样 token 逐运行移动。

CPU 池的份额是层级的第二条链路、不是泄漏：`bus_count` 把卡的未命中一半交给链路、一半交给池，每 token 认领封顶拒绝的拷贝也落到池。NVFP4 包上它每 token 108 个专家，在启动选定的 15 个 worker 下约 3.4 ms 墙钟；4 个 worker 每 token 亏 9.3 ms，23 个无益。

把 RMS norm 与其后的 q8_1 量化融合是精确的、仍不划算：norm 内的屏障与行的重读比它们去掉的那次单独量化启动每 token 多花 0.9 ms。`row_norm_parity` 保留"设备 LayerNorm 与主机循环逐位一致"的检查。

一层的多个输入投影共享一次 q8_1 量化，且它的每个读者在任何把自己输入量化进同一块的乘积之前运行；中间夹一个乘积会把另一份激活的块递给下一个读者。

## 未实测

该模型没有 `gpu-mode split`、空闲休眠、`--kv`、图片或提示词跳过。带 `K` 的 `--logprobs` 被拒绝：会话为困惑度门读窗口的行（`copy_logits`）但不实现 `row_logprobs`，故索要 `K` 的请求得到"该模型不保留 logits"。