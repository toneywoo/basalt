# Qwen4-35B-A3B 精度

> 译自 [docs/precision/qwen4-35b-a3b.md](../../docs/precision/qwen4-35b-a3b.md)｜基线 commit `cf67a365`（2027-01-02 随上游 main 重译）｜2026-12-12 译｜[索引与约定](../INDEX.md)

Qwen4-35B-A3B 的 `qwen4exp` 包对 BF16 模型花什么代价。每个阶段在哪里舍入是 Flash-Next 的
（[计算细节](qwen38-flash-next.md#每个阶段在哪里舍入)）、按本模型的宽度；方法是
[质量套件](quality-suite.md)。

- **草稿：** 带任一草稿器的贪心输出逐位与普通解码相同。带包的草稿词表的 DFlash 2 草稿器
  只提议列出的与上下文行的 token：在 int8 head 上，一个 2 位副本筛选那些行、且每个位置最佳近似分数附近的行对着 int8 head 精确打分（副本放不下时回退到精确遍）；只有草稿变、验证保留的从不变。MTP 草稿器与 `--draft-vocab` 给出的词表同样成立（精确验证下：贪心文本相同，采样文本保持其分布但带种子的回复可能不同；`--relaxed-drafting` 不给这种保证）。请求从另一个槽的检查点开始时，DFlash 2 略去
  没有复制的草稿历史；只提交自己尾部的提示词分块把那个地板移过缺口。单槽
  服务为检查点恢复与对话恢复保留通常的草稿窗口。
  一块 GPU 上带 DFlash 2、提示词查找（`--suffix-draft`、默认开）与 GPU KV 时、`--spec 32` 让一个单独的请求在至多 32 行的窗口里验证重复序列、
  即使配置了多个槽。批量窗口允许每请求至多 16 行。DFlash 2 保持它的八行块。验证器检查每个提议的 token、只提交被接受的前缀。
- **MTP 提示词 K/V：** 需要至少 64 个草稿器单元的提示词分块按提示词工作区定尺寸的批量遍
  计算它们的 K/V；更小的分块拿草稿器自己的解码遍。MMQ 构建且放得下之处，
  批量遍的输入分支与 K/V 投影经 MMQ 用草稿器的 Q8_0 矩阵，而草稿器
  自己的解码用 mmvq，所以单元接近解码的、不是逐位相等。注意力的 hyper-connection 读取用
  包的 E4M3 `hc_fp8` 行经草稿器自己的 FP8 读取，它给每个 token 在任何窗口
  宽度下同样的位；带 BF16 hc 矩阵的包拿它的 BF16 读取。只有草稿依赖这些单元：目标验证
  每个草稿，所以输出不变。
- **空闲槽复用：** 单卡 INT8 KV 与 MTP 批量草稿时，匹配的检查点也可以从它的空闲槽供给其后的已提交文本。这要求同样的下一 pick 与有效的草稿窗口。当原始后缀超出 `--short-read` 时，恢复仍从检查点开始：在批量提示词里重放那些行可能与产出该回复的解码窗口舍入不同。
- **提示词 GDN：** 分块的 16-token delta 规则递归把块内三角求解与掩码 QK 控制矩阵打包为带 FP32 累加的 BF16 MMA 片段（`gdn_prompt.cu`）、状态与门前缀保持 FP32。用发布的 NVFP4 包、FP16 KV 与草稿关，完整的配对套件（417 条对话、205,459 个 assistant 位置）对着先前的 TF32 控制路径测得平均 KLD 变化 +0.000050 ± 0.000282、top-1 一致变化 −0.0535 ± 0.0351 百分点（以及带 NVFP4 KV 在 28 条对话的 smoke + 长片段上 +0.000031 ± 0.000729 KLD、+0.0751 ± 0.1649 pp top-1）。
- **提示词注意力：** 八个相邻 query 在其所选块的并集至多 2,048 块时，一次走过它们的并集（FP16 MMA、FP32 累加）；其余 tile 按 query 走 split-D，其求和顺序不同。一个 query 的位只取决于它所在的 tile；`qsa_prompt_union_parity` 对着 FP64 约束两个 kernel。
- **验证注意力：** 对 INT8 与 NVFP4 KV，融合 kernel 与单独的合并都按顺序拼接跨距。每一步把运行中的 FP32 和与下一个跨距重缩放到它们的公共最大值。三个或更多跨距时，这可能与把每个跨距缩放到一个全局最大值舍入不同。奇偶测试把批量行与单独的行逐位比较，包括 256 行的稀疏窗口。在 Unbound NVFP4 包、NVFP4 KV 且关草稿时，完整配对套件（417 条对话、205,459 个助手位置）对着先前的合并顺序测得平均 KLD 变化 −0.000344 ± 0.000342、top-1 一致变化 +0.0248 ± 0.0289 个百分点。
- **批量：** 每个槽的 token 逐位是它单独的 token（`tools/batch_identity.py` 在 2、8、16 与 64 槽）。

## 每个阶段在哪里舍入

| 阶段 | 格式 |
| --- | --- |
| 被路由专家 | NVFP4（E2M1 码、每 16 值一个 UE4M3 规模、每矩阵一个 FP32 规模）：从 BF16、对着每个专家输入的统计量舍入（`--expert-stats`：加权规模与 GPTQ 误差反馈，发布的包）、否则每 16 值取最小平方误差的规模；或 NVFP4 检查点的检查点自己的码与规模 |
| 被路由专家、MXFP8 包（`--experts-mxfp8`） | MXFP8（E4M3 码、每 32 值一个 UE8M0 规模）、从 BF16 舍入一次、规模把每块的最大幅度带进 448：每矩阵对 BF16 的相对 RMS 2.66%（Q8_0 0.56%、发布的 NVFP4 9.2%）；最小平方误差的规模搜索给同样的码。解码以 bf16 激活读它们、提示词路径以 MXFP8 激活 |
| 被路由专家（STQ PAIR1、布局 v8） | 16x16 Hadamard-128 旋转的 PAIR1 trellis tile（类型 192..212 与 213..216、1.00 到 4.00 bpw）：GPU 上 fp32 激活带 fp16x2 码本解码与 fp32 累加（`exl3_expert_grouped_v8_dev`）、CPU 上 Hadamard-128 旋转的整数激活、提示词上融合的即时内基 FP16 块 MMA（`kExpShift = 6`、FP32 外块折叠与 FP32 SwiGLU）（[prefill 细节](qwen4-35b-a3b-prefill.md#stq-pair1-融合提示词路径)） |
| 被路由专家（GGUF 包） | GGUF 块按存储保留（如 `IQ4_XS` / `Q4_K` / `Q5_K` / `Q6_K` / `Q8_0`）：GPU 上 `q8_1` 激活带分组与设备计划的解码尾部 kernel（尾部在 `2048 x 512` 处覆盖 `Q4_K` down）、提示词上融合 int8 v2 kernel（`IQ2`..`IQ4_XS`、`Q4_K`、`Q8_0` 的 gate/up 与 `Q2_0`、`IQ4_NL`、`Q4_K`、`Q8_0` 的 down）或 MMQ、CPU 层级上 `ggml` 点积 |
| 稠密投影（注意力、GDN、QSA、共享专家）、索引器 q 与 k | int8 行、每行一个 FP32 规模（amax / 127）、各层注意力、GDN 与共享专家投影的唯一副本（`--dense-i8 only`）；不带它构建的包持有 Q6_K 或 Q8_0。提示词路径在 int8 张量核上运行 Q8_0、它的 16 位激活每 32 值舍入（amax / 127）、Q6_K 作 FP16 乘积 |
| 稠密投影（STQ PAIR1、选装 `meta.dense_stq`） | 选装的包门控 STQ-PAIR1 稠密主干（`attn_qkv`、`attn_gate`、`ssm_out`、`attn_q`、`attn_output`、`ffn_gate_shexp`、`ffn_up_shexp`、`ffn_down_shexp`、W16/W18）共享 `libstq_dense_kernels`：解码与验证 FP32/BF16、提示词上 FP16 反量化 + FP16 GEMM；把稠密主干权重减少 `658.0 MiB`（`2,606.0 -> 1,948.0 MiB`），在 417 条对话套件上对 `dense_i8` 测得配对代价 `+0.00565 ± 0.00059` KLD 与 `-0.263 ± 0.048` pp top-1（`--kv fp16`、同样的 `3.000 bpw` STQ 专家）。在 `--gpu-mode tensor` 下被拒绝；单 GPU 与 `--gpu-mode peer` 受支持 |
| 路由器、GDN alpha/beta、索引器、PLE key/value | BF16 按存储 |
| hyper-connection down 与 up 矩阵 | E4M3 行、每行一个 BF16 规模（`hc_fp8`）、从 BF16 舍入一次、它们的唯一副本；提示词路径把它的激活每 token 舍入为 E4M3（amax / 448） |
| n-gram 表（PLE） | IQ4_NL（`--ple-q iq4_nl`）：每 32 值一个带符号 fp16 规模、按 x² 加权最小平方的 16 个候选中最佳、所以一个正峰可以拿码本的 -127 端；否则 Q8_0 |
| 输出 head | int8 行、每行一个 FP32 规模（amax / 127）、从 BF16 舍入一次（`head_i8`）、它的唯一副本 |
| token 嵌入 | Q8_0 |
| MTP 草稿器 | Q8_0 与 BF16 稠密；Q2_0 专家 |
| DFlash 2 草稿器 | fc、q、k、v、o、gate、up、down Q8_0；卷积的 kernel 投影与选择器 BF16；在 int8 head 上，草稿词表经一个 2 位副本筛选、每个位置最佳分数附近的行被精确打分（仅草稿：目标验证每个草稿） |
| KV 缓存 | fp16（默认）、int8 或 nvfp4（经 FWHT-256 旋转、然后 E2M1 码带每 16 值一个 E4M3 规模；[KV 缓存](#kv-缓存)）；`k8v4` 与 `k8v5` 被接受、在本模型上未测 |

## 张量模式

`--gpu-mode tensor` 如何把两块卡的加总舍入、以及它的代价：[张量模式](qwen4-35b-a3b-tensor.md)。

## 对 BF16 的质量

### 专家舍入

参考是 vLLM 里的 BF16 模型、teacher-forced 过 [质量套件](quality-suite.md) 的对话（这里是聊天与
多语言集加 20 条代码对话、139,711 条助手行）：它在每个助手行的 top-K 对数概率。包
经 RTX 5090 上的解码路径打分、`--ple-io ram`。它们只在被路由专家如何舍入与
n-gram 表的格式上不同；它们的稠密投影是 Q6_K 或 Q8_0，而发布的包持有 int8 行。

| 专家 | n-gram 表 | KLD 均值 | Top-1 | chat KLD | multi KLD | code KLD |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Model Optimizer 的规则（规模 amax / 6） | Q8_0 | 0.1191 | 90.87% | 0.1230 | 0.1488 | 0.0197 |
| 最小平方规模 | Q8_0 | 0.1037 | 91.43% | 0.1074 | 0.1288 | 0.0178 |
| 加权规模 | Q8_0 | 0.1016 | 91.56% | 0.1055 | 0.1255 | 0.0171 |
| 加权规模 | IQ4_NL | 0.1029 | 91.56% | 0.1064 | 0.1281 | 0.0176 |
| 误差反馈（gate 与 up：层的输入相关、down：专家自己的） | IQ4_NL | 0.0966 | 91.86% | 0.0980 | 0.1256 | 0.0157 |

对着第一行配对，误差反馈把 KLD 降 0.0225 ± 0.0013、top-1 升 0.99 ± 0.08 点。最后一行
是发布的包的专家舍入与表格式。校准对话来自 smoltalk（聊天）、aya_dataset（它的
非英语行）与 self-oss-instruct-sc2（代码），它们都不是质量套件的来源。

### 发布的包、每个种类

整个质量套件（417 条对话、205,459 条助手行）上发布的包、同一参考、`--kv int8`、
`--ple-io ram`：

| 种类 | 行 | KLD 均值 | Top-1 | PPL 比率 |
| --- | ---: | ---: | ---: | ---: |
| chat | 92,124 | 0.0970 ± 0.0055 | 91.44 ± 0.36% | 1.0661 |
| multilingual | 33,823 | 0.1273 ± 0.0089 | 91.18 ± 0.47% | 1.0834 |
| code | 59,558 | 0.0144 ± 0.0008 | 97.63 ± 0.11% | 1.0087 |
| reasoning | 10,732 | 0.0188 ± 0.0016 | 97.76 ± 0.18% | 1.0090 |
| tools | 5,211 | 0.0525 ± 0.0039 | 96.60 ± 0.27% | 1.0235 |
| long | 4,011 | 0.0590 ± 0.0027 | 94.54 ± 0.19% | 1.0404 |
| all | 205,459 | 0.0721 ± 0.0037 | 93.71 ± 0.25% | 1.0473 |

### 消息内的检查点（`--prompt-cache-every`）

套件的打分请求不取检查点，所以每条对话先把它的打分提示词当作一次普通的贪心请求发出
（一个新 token）：那次读取取得服务请求所取的停留点、留下它的检查点，打分请求从
它们恢复。在"编辑"运行里，预热提示词末尾前第 300 个 token 被替换，所以打分请求从编辑
之前的停留点（第 6,144 到 28,672 个 token 之间）恢复并读其余部分。全部 417 条对话、205,459 条助手行、自转换的
NVFP4 包（SHA-256 `09bc931b1a7b8e2544fcc2b9d8c567f72e778fd4b4cbad0d7c21f7a74e3d07c0`）、`--max-context 32768`、600 W 的 RTX 5090：

| 运行 | KLD 均值 | Top-1 | PPL 比率 |
| --- | ---: | ---: | ---: |
| 套件的请求、main | 0.0711 ± 0.0038 | 93.66 ± 0.25% | 1.0467 |
| 预热、`--prompt-cache-every 0` | 0.0712 ± 0.0038 | 93.69 ± 0.25% | 1.0467 |
| 预热、`--prompt-cache-every 2048` | 0.0711 ± 0.0038 | 93.69 ± 0.25% | 1.0469 |
| 预热并编辑、`--prompt-cache-every 2048` | 0.0711 ± 0.0038 | 93.69 ± 0.25% | 1.0469 |
| 预热、`--prompt-cache-every 512` | 0.0711 ± 0.0038 | 93.69 ± 0.25% | 1.0468 |

对着 0 处的预热运行配对，KLD 在 2048 处移动 -0.00001 ± 0.00005、在 512 处移动 -0.00002 ± 0.00003。编辑运行的行
与未编辑运行的行逐位相同：在停留点恢复的读取给出带同样停留点的全新读取所给出的东西。只有 long
种类的七条对话在两种间隔下取停留点（它们都不在根的半间隔内、也不在读取末尾的半间隔内）。在
它们的 4,011 行上，KLD 对套件的请求是 0.0609 ± 0.0025、0 处预热是 0.0587 ± 0.0027、2048 处是 0.0581 ± 0.0029、
512 处是 0.0574 ± 0.0026；逐行看，2048 在 96.96% 的行上保留 0 处预热运行的 top-1 id、512 在 97.43% 上。把
提示词当作服务请求而不是打分请求读取也移动行（全部行上 97.60% 相同 top-1），同样没有可测的代价。

### 8 位的包在同一把尺上

Unsloth 为它的这个模型的 UD-Q8_K_XL GGUF 引 KLD 0.0171、作为它自己的评估集对着它自己的参考的均值。同一文件经 llama.cpp 在质量套件上打分（每条对话的提示词与助手轮以
2,048 的 ubatch 读取、`--kv f16`、专家与 n-gram 表在主机内存、RTX 5060 Ti）落在 8 位 Basalt 包所在之处，所以
与引用数字的差是方法、不是权重。上面的表那样的 Basalt 包（`--kv int8`、
`--ple-io ram`、RTX 5090）：

| 包 | 被路由专家 | 稠密投影 | hyper-connection | 输出 head | KLD 均值 | Top-1 |
| --- | --- | --- | --- | --- | ---: | ---: |
| Unsloth UD-Q8_K_XL（llama.cpp） | Q8_0 | BF16 | BF16 up、Q8_0 down | Q8_0 | 0.0330 ± 0.0019 | 95.78 ± 0.17% |
| Basalt Q8_0 稠密 | Q8_0 | Q8_0 | int8、每 32 值一个 fp16 规模 | int8 行 | 0.0345 ± 0.0018 | 95.69 ± 0.17% |
| Basalt int8 行稠密 | Q8_0 | int8 行 | E4M3 行 | int8 行 | 0.0401 ± 0.0021 | 95.27% |
| Basalt MXFP8 专家、Q8_0 稠密 | MXFP8 | Q8_0 | int8、每 32 值一个 fp16 规模 | int8 行 | 0.0390 ± 0.0020 | 95.37 ± 0.19% |

最后一行是 `convert.py --experts-mxfp8 0-39 --dense-q8-0 --ple-q q8_0 --head-i8` 构建的 8 位包（[模型文件](../model-file/qwen4-35b-a3b.md)）；
在同样行上对着它上面的 Q8_0 专家包配对，MXFP8 专家花 KLD +0.0046 ± 0.0004（chat +0.0065、
multilingual +0.0069、tools +0.0087 ± 0.0036、code +0.0009）、换来比 Q8_0 专家包的提示词读取快约 16%（32,768 token 时 21.3K 对 18.4K token/s、RTX 5090）。

在同样行上配对，稠密投影单独用 int8 行对 Q8_0 块花 KLD +0.0035 ± 0.0004；输出 head
int8 行对 Q8_0 +0.0001 ± 0.0002；E4M3 hyper-connection 对 int8 块约 +0.002。套件重打 chat 与
multilingual 轮（它们的 KLD 跑 code 的四到八倍）、那是对着另一种文本混合取的数字的距离的大部。

### 激活

解码窗口以 16 位激活喂卡上的专家（张量核 tile、主卡的与 peer 的）、而
CPU 计算的专家以 8 位激活（q8_1、每 32 值一个规模），专家溢出时主卡在 peer 旁边或
层拆分的份额也一样：两者在整个套件上测得相同（8 位 KLD 0.0713、16 位 0.0708、
top-1 两者都约 93.65%）。把它们也量化为 FP4（W4A4、按层校准的规模）
把整个套件的 KLD 从 0.0718 提到 0.1074、top-1 从 93.62% 降到 92.08%、大部在 chat 与
multilingual 上，所以解码保留 A16。1,024 token 或更多的提示词读取以 FP4 乘积运行专家，这在短种类上
不花可测的代价；在长对话的提示词读取上它是 KLD 0.0611 对 16 位
激活的 0.0537、约两倍提示词读取速度。

### peer 上的提示词行

`--gpu-mode peer` 下，仅被路由的提示词分块（至多 6,143 token）的每一层把 peer 的专家在两块卡之间分掉。NVFP4 专家时，专家的卡在 1,024 token 或更大的分块里设定它的激活精度：peer 以 8 位激活（q8_1）计算，主卡以 FP4 激活（W4A4）。低于 1,024 token 时两块卡都用 8 位激活。移到另一块卡的专家随后只能改变舍入。解码不改变。

发布的 NVFP4 包在整个质量套件上（417 条对话、205,459 条助手行）、`--kv fp16`、`--prefill 2048`、RTX 5090 配一块 RTX 4090 peer、每卡一半专家。基线（`62a3710b7`）在至多 767 token 的分块里给 peer 全部它的专家、在更大的分块里一个也不给。均衡构建用硬件派生的解析速率：

| peer 上的提示词行 | KLD 均值 | Top-1 | PPL 比 |
| --- | ---: | ---: | ---: |
| fixed limit, 767 tokens | 0.07188 ± 0.00364 | 93.625 ± 0.243% | 1.04716 ± 0.00259 |
| balanced per layer | 0.07159 ± 0.00364 | 93.642 ± 0.249% | 1.04761 ± 0.00263 |

在同一批行上配对（2,000 次对话 bootstrap 重采样、1 个标准误），均衡构建把 KLD 改变 -0.00029 ± 0.00025、top-1 改变 +0.017 ± 0.034 点：没有可测的差别。只有 7 条长对话（4,011 行）有 1,024 token 或更大的提示词、那里精度可能改变。在那些上，KLD 改变 -0.00336 ± 0.00195、top-1 改变 +0.025 ± 0.410 点（4 条更低、3 条更高，都在 95% 区间内），所以套件在那里显示不出小效应。

速率派生自硬件属性与启动时主机链路测量（`--reproducible` 下仅驱动链路事实），没有启动 kernel 微探测，所以按层的拆分跨启动是确定的。

在 peer 侧 FP32 归约（`PeerShare::Reduce`）在固定的原始返回专家拆分下严格降低建模层级时间的层上，
peer 在交回之前加总它的加权专家输出、改变 FP32 加总次序而不移动卡之间的专家；417 条对话的配对质量套件
结果在 [peer 侧提示词归约](qwen4-35b-a3b-peer-reduce.md)。

```sh
basalt-bench --model Qwen4-35B-A3B-NVFP4.basalt --quality ref_qwen4_35b_assistant.safetensors --quality-max-context 36864 -o json -- --gpu 0,1 --gpu-mode peer --expert-cache 5120 --prefill 2048 --adapt-swaps 0 --peer-adapt-swaps 0
```

### KV 缓存

同一包上 `--kv int8` 对 `--kv fp16`、在聊天（每第三条对话）与多语言集上配对：KLD
chat +0.0016 ± 0.0012、multilingual +0.0006 ± 0.0015、top-1 +0.05 ± 0.11 与 +0.08 ± 0.11 点。multilingual 对
BF16 的差距来自 NVFP4 权重、不是缓存。

在发布的包的格式（Q6_K 与 Q8_0 稠密投影）之前从 RadixArk 的 NVFP4 检查点转换的一个包上、`--kv nvfp4` 对 `--kv int8`、
[jesdga/basalt-quality-v2](https://huggingface.co/datasets/jesdga/basalt-quality-v2) 里质量套件的 `qwen4-35b-a3b/` 参考上（至多 5,120 token 的
410 条对话、201,448 条助手行）、经解码路径且每条对话的提示词经提示词路径读取、200 W 的 RTX PRO 4500 Blackwell、
全部专家在显存：

| `--kv` | KLD 均值 | KLD 中位 | KLD p99 | Top-1 | PPL 比率 |
| --- | ---: | ---: | ---: | ---: | ---: |
| int8 | 0.0773 ± 0.0039 | 0.00045 | 1.265 | 93.24 ± 0.26% | 1.0531 ± 0.0029 |
| nvfp4 | 0.0836 ± 0.0043 | 0.00051 | 1.354 | 93.02 ± 0.27% | 1.0593 ± 0.0032 |

在同样行上配对，nvfp4 对 int8 花 KLD +0.0063 ± 0.0005 与 top-1 -0.23 ± 0.04 点：那是它
半尺寸缓存的代价。nvfp4 因此是选装的。质量套件 v2 上带发布的包对 int8 的代价约 +0.004 到 +0.008 KLD（int8 在那里几乎免费）；它的速度在[指南](../models/qwen4-35b-a3b.md#kv-缓存格式)。

### 发布的包：INT8、NVFP4 与 K8V5

发布的 `Qwen4-35B-A3B-NVFP4.basalt` 包、对着 `Qwen/Qwen4-35B-A3B` BF16 助手参考
`ref_qwen4_35b_assistant.safetensors`（SHA-256 `6ad492ae43420865c5fa0fb73b1fab16a71a2c285f7ed9028a2293cf3dee3957`）
打分：410 条对话、201,448 条助手行、475 W 的 RTX 5090 上 5,120-token 上下文。长于上下文限制的七条
对话被跳过。全部专家放进显存。这是 `403d679576` 的发布构建；打分用
解码路径带提示词路径读取、仅助手行、2,000 次对话自助重采样、`--spec 0`。

| `--kv` | KLD 均值 | KLD 中位 | KLD p99 | Top-1 | PPL 比率 |
| --- | ---: | ---: | ---: | ---: | ---: |
| int8 | 0.07141 ± 0.00381 | 0.000409 | 1.188 | 93.66 ± 0.26% | 1.0468 ± 0.0027 |
| nvfp4 | 0.07862 ± 0.00408 | 0.000466 | 1.286 | 93.38 ± 0.26% | 1.0544 ± 0.0030 |
| k8v5 | 0.07165 ± 0.00378 | 0.000416 | 1.194 | 93.62 ± 0.25% | 1.0475 ± 0.0028 |

INT8 与 K8V5 在这里的点分数几乎相同；NVFP4 的均值比 INT8 的高 0.00720。每模式的误差条
是边际的对话自助误差、不是差的配对区间。引擎给
参考的 top 256 个 id 加一个剩余桶打分；测试行的 top 256 里缺的 id 用那行的最低的列出的对数概率
作界（INT8 3,673,475 个缺失 id、NVFP4 3,834,857、K8V5 3,682,961）。

三条精确命令是：

```sh
bin/basalt-bench --model models/Qwen4-35B-A3B-NVFP4.basalt --quality /mnt/storage/kld/qwen4-35b/qwen4-35b-a3b/ref_qwen4_35b_assistant.safetensors --quality-role assistant --quality-max-context 5120 --quality-boot 2000 --logs /mnt/storage/kld/qwen4-kv-20261209/int8-rerun -o json -- --kv int8 --spec 0 --max-context 5120
bin/basalt-bench --model models/Qwen4-35B-A3B-NVFP4.basalt --quality /mnt/storage/kld/qwen4-35b/qwen4-35b-a3b/ref_qwen4_35b_assistant.safetensors --quality-role assistant --quality-max-context 5120 --quality-boot 2000 --logs /mnt/storage/kld/qwen4-kv-20261209/nvfp4 -o json -- --kv nvfp4 --spec 0 --max-context 5120
bin/basalt-bench --model models/Qwen4-35B-A3B-NVFP4.basalt --quality /mnt/storage/kld/qwen4-35b/qwen4-35b-a3b/ref_qwen4_35b_assistant.safetensors --quality-role assistant --quality-max-context 5120 --quality-boot 2000 --logs /mnt/storage/kld/qwen4-kv-20261209/k8v5 -o json -- --kv k8v5 --spec 0 --max-context 5120
```

包的 SHA-256 是 `82d6bdee6ec49ecf56ba38c55265d698d0954070ca8089c368820c14bfdd9371`；原始日志与逐行输出留在测量机的 `/mnt/storage/kld/qwen4-kv-20261209/` 下。

### transformers 里写成的对话

28 条写成的对话（聊天、代码与推理轮、思考关、经 Qwen 的编码器渲染）上 teacher-forced、
参考是 transformers 里的 BF16 模型、`--kv fp16`、单独的 RTX 5090。这些包持有 Model Optimizer 规则的专家
与 Q8_0 n-gram 表。

| 包 | 对话、行 | KLD 均值 | KLD 中位 | KLD p99 | Top-1 | PPL 比率 |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| 从 Qwen 的 BF16 检查点 | 28、12,383 | 0.0230 ± 0.0028 | 0.0033 | 0.260 | 95.19 ± 0.29% | 1.0015 |
| 从 RadixArk 的 NVFP4 检查点（校准的专家规模） | 28、12,383 | 0.0196 ± 0.0022 | 0.0027 | 0.223 | 95.69 ± 0.28% | 1.0009 |

Qwen 的 FP8 检查点（[Qwen/Qwen4-35B-A3B-FP8](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8)）转换成一个在误差条内与 BF16 路线打分相同的包：
它的专家从块 FP8 反量化并舍入为 NVFP4 一次、所以它们
也带着 FP8 发布的舍入。对着 BF16 路线的包在同一次参考运行上测（同样的 28 条写成的
对话、12,975 条被打分行）：KLD 0.0235 ± 0.0022 对 0.0235 ± 0.0029、top-1 95.13 ± 0.39% 对 95.36 ± 0.28%。

这些对话是写成的文本被 teacher-forced 读取、不是模型自己的贪心轮，所以它们的 KLD 跑得上面的 vLLM
集低、那些的聊天与 multilingual 轮权重很大；在一个表内比较行、不要跨表或与另一个
模型的页比。

## EXL3 包

RTX 5080 16 GB（功率限制 396 W）上 6.08 bpw 的 [EXL3 包](../model-file/qwen4-35b-a3b.md#qwen4-35b-a3b-exl3-包)、
按 n-gram 表。KLD 是 [wikitext KLD](quality.md#wikitext-kld) 门槛、100 块、对着 Unsloth 的 Q8_0 GGUF、它自己的 n-gram 表
是 Q8_0 的；EXL3 舍入在全部三者中相同、所以差是 n-gram 表。± 是块上的 95% 区间。

| n-gram 表 | 来自 | 包 | KLD、草稿关 / DFlash 2 | 相同 top-1、草稿关 / DFlash 2 |
|---|---|---|---|---|
| `EXL3R_8`、19.4 GiB | 检查点 | 47.7 GiB、以发布的包为 BASE | 0.0316 ± 0.0019 / 0.0316 ± 0.0020 | 92.49% / 92.52% |
| IQ4_NL、10.7 GiB | 发布的包 | 39.0 GiB | 0.0360 ± 0.0023 / 0.0357 ± 0.0021 | 92.30% / 92.17% |
| Q8_0、20.3 GiB | GGUF | 48.6 GiB | 0.0321 ± 0.0021 / 0.0314 ± 0.0018 | 92.50% / 92.84% |

在同样块上以草稿关配对，`EXL3R_8` 比 Q8_0 表低 0.0005 ± 0.0009 KLD、比 IQ4_NL 低
0.0045 ± 0.0011。不带草稿的解码对全部三者相同：短提示词 179-180 tok/s、126K token 后
161-163。带 DFlash 2 时 `EXL3R_8` 从短提示词解码 236 tok/s、IQ4_NL 是 243、Q8_0 是 256
（草稿接受 65%、66% 与 71%）；126K token 后三者都是 200-208 tok/s、在运行间噪声内。
解码是温度 0 的 800 个 token、每个包两次运行、在一个构建上按 ABCCBA 次序、
同样的专家放置。

### STQ 包

社区的 [STQ-Trellis `v8` 包](https://huggingface.co/florian862-art/Qwen4-35B-A3B-STQ-Basalt)（`v3` 阵容）
保留发布的包的非专家权重（`dense_i8`、`head_i8`、`hc_fp8`、`IQ4_NL` PLE、DFlash 2、MTP）并在单块 GPU 上直接从 BF16 按专家把被路由专家量化为 PAIR1 格式（2.00 到 4.00 bpw）。在 `4.000 bpw`，STQ 对着发布的 NVFP4 包在 KLD（`0.0628` 对 `0.0721`）与被路由专家显存占用（`15.15` 对 `16.88 GiB`）上都更好，而 `2.000–3.000 bpw` 层级拿 KLD 换 `6–16 GB` 的单卡占用。用 `--kv fp16` 打分以把权重量化误差从 KV 缓存舍入中隔离出来（服务时[模型指南](../models/qwen4-35b-a3b.md#社区-stq-包)推荐 `--kv int8`），在整个[质量套件](quality-suite.md)上（`417` 条对话、`205,459` 条助手行、[jesdga/basalt-quality-v2](https://huggingface.co/datasets/jesdga/basalt-quality-v2) 里同一 BF16 参考）：

| 包 | 平均 bpw | 专家 | KLD 均值 | KLD 中位 | KLD p99 | Top-1 | PPL 比率 |
|---|---:|---:|---:|---:|---:|---:|---:|
| 发布的 `NVFP4` 包（上） | ~4.5 | 16.88 GiB | 0.0721 ± 0.0037 | — | — | 93.71 ± 0.25% | 1.0473 |
| `Qwen4-35B-A3B-STQ-4.000bpw-24GB.basalt` | 4.000 | 15.15 GiB | 0.0628 ± 0.0031 | 0.0004 | — | 94.03% | 1.0384 |
| `Qwen4-35B-A3B-STQ-3.000bpw-16GB.basalt` | 3.000 | 11.40 GiB | 0.1117 ± 0.0055 | 0.0007 | — | 91.95% | 1.0928 |
| `Qwen4-35B-A3B-STQ-2.750bpw-12GB.basalt` | 2.750 | 10.46 GiB | 0.1334 ± 0.0064 | 0.0009 | — | 91.14% | 1.1199 |
| `Qwen4-35B-A3B-STQ-2.500bpw-8GB.basalt` | 2.500 | 9.52 GiB | 0.1656 ± 0.0080 | 0.0012 | — | 90.15% | 1.1584 |
| `Qwen4-35B-A3B-STQ-2.000bpw-6GB-8GB.basalt` | 2.000 | 7.65 GiB | 0.2624 ± 0.0120 | 0.0027 | — | 87.32% | 1.2834 |

对 `ref_qwen4_35b_assistant.safetensors` 复现任何一行用：

```sh
basalt-bench --model Qwen4-35B-A3B-STQ-4.000bpw-24GB.basalt --kv fp16 --ple-io ram --quality ref_qwen4_35b_assistant.safetensors --quality-max-context 36864 --quality-role assistant --quality-boot 2000
```

### 原生 GGUF `UD-IQ4_XS`（融合 int8 v2 prefill 与 `Q4_K` 解码尾部）

在整个[质量套件](quality-suite.md)上打分（`417` 条对话、`205,459` 条助手行、`--max-context 36864`、全部专家驻留、`2,000` 次对话 bootstrap 重采样），对 `ref_qwen4_35b_assistant.safetensors`（SHA-256 `6ad492ae43420865c5fa0fb73b1fab16a71a2c285f7ed9028a2293cf3dee3957`），在同一个 `UD-IQ4_XS` 包（全部 40 层 `IQ4_XS` gate/up、`Q4_K` down）上比较融合 int8 v2 提示词路径与 `Q4_K` 设备计划解码尾部、对 MMQ 提示词路径与主机计划尾部：

| 路径 | 范围 | KLD 均值 | Top-1 | PPL 比率 |
| --- | --- | ---: | ---: | ---: |
| MMQ prefill + 分组解码 | 全部 417 条对话（205,459 行） | 0.06702 ± 0.00357 | 93.85 ± 0.25% | 1.04326 ± 0.00253 |
| 融合 int8 v2 prefill + `Q4_K` 尾部 | 全部 417 条对话（205,459 行） | 0.06706 ± 0.00357 | 93.85 ± 0.25% | 1.04337 ± 0.00253 |
| MMQ prefill（提示词 >= 2,048） | 7 条长对话（4,011 行） | 0.05056 ± 0.00426 | 94.71 ± 0.28% | 1.02763 ± 0.00416 |
| 融合 int8 v2 prefill（提示词 >= 2,048） | 7 条长对话（4,011 行） | 0.05258 ± 0.00403 | 94.47 ± 0.24% | — |

在相同行上配对，融合 int8 v2 对 MMQ 在全部 417 条对话上是 `dKLD +0.000039 ± 0.000032` 与 `dtop-1 -0.005 ± 0.004` 点（7 条长提示词对话上 KLD `+0.0020 ± 0.0013`、`-0.25 ± 0.18` 点，3 低 4 高，在 95% CI 内）；410 条较短的对话逐位相同。

### 原生 GGUF `UD-IQ3_XXS`（无 VBMI 的 AVX-512 IQ gate/up 行）

在整个[质量套件](quality-suite.md)上打分（`417` 条中的 `410` 条对话、放得进 `--max-context 5120` 的那些、`201,448` 条助手行、`2,000` 次对话 bootstrap 重采样），对 `ref_qwen4_35b_assistant.safetensors`（SHA-256 `6ad492ae43420865c5fa0fb73b1fab16a71a2c285f7ed9028a2293cf3dee3957`），在同一个 `UD-IQ3_XXS` 包上比较 `main`（`d45ef318c`）与本改动（`3e3c3912e`），CPU 带 AVX-512 F/BW/VL/DQ/VNNI 且无 VBMI。gate/up 行在 0-23 层是 `IQ3_XXS`、在 32-39 层是 `IQ3_S`（24-31 层的 `IQ4_XS` 不变）。专家缓存封顶在 `3,000` MiB，所以非驻留专家在 CPU 层级上跑：`main` 上经 AVX2 行、本改动上经 AVX-512 行。

| 路径 | 范围 | KLD 均值 | Top-1 | PPL 比率 |
| --- | --- | ---: | ---: | ---: |
| `main`、AVX2 IQ 行 | 410 条对话（201,448 行） | 0.09897 ± 0.00500 | 91.96 ± 0.31% | 1.09643 ± 0.00488 |
| 无 VBMI 的 AVX-512 IQ 行 | 410 条对话（201,448 行） | 0.09923 ± 0.00501 | 91.93 ± 0.31% | 1.09727 ± 0.00508 |

在相同行上配对，AVX-512 行对 `main` 是 `dKLD +0.00026 ± 0.00024` 与 `dtop-1 -0.036 ± 0.035` 点、都在零的 95% CI 内。`IQ2_XXS` 与 `IQ2_S` 只由行奇偶测试覆盖。

```sh
basalt-bench --model Qwen4-35B-A3B-UD-IQ3_XXS.basalt --quality ref_qwen4_35b_assistant.safetensors \
  --quality-role assistant --quality-max-context 5120 --quality-boot 2000 -o json -- \
  --kv int8 --spec 0 --max-context 5120 --expert-cache 3000 --adapt-swaps 0
python tools/quality_suite/score.py ref_qwen4_35b_assistant.safetensors \
  --basalt main/conv_*.txt --basalt2 head/conv_*.txt --role assistant --boot 2000
```

### SSD 感知的 `--route-tail-skip`（NVFP4、0% 到约 82% 磁盘溢出）

所有 GPU 外专家都放得进 RAM 时（`--resident-budget-gib` 未设、0% 磁盘溢出），`--route-tail-skip` 运行精确的 `rank >= R` 规则（`R=7` 与 `R=5` 时 `GREEDY IDENTICAL`、平坦的 4 腿 RAM ABBA 在 `+0.4%..+1.4%` 内）。GPU 外专家溢出到磁盘时（`--expert-cache 100 --resident-budget-gib 3 --adapt-swaps 0` 下约 82% 溢出、511 行 teacher-forced `--serve score_top=256` 对标志关），渐进的 SSD 优先预算降低所有排名上的平均 KLD 与最坏尾部误差（`skip 7`：`0.4908 -> 0.3838`、`p99 8.22 -> 6.70`、`max 17.87 -> 9.67`、`top-1 78.9% -> 81.6%`；`skip 6`：`0.7085 -> 0.4449`、`p99 9.62 -> 5.40`、`max 18.14 -> 13.28`、`top-1 74.8% -> 78.9%`；`skip 5`：`0.7844 -> 0.7275`、`top-1 72.2% -> 74.6%`），其中 `skip 6` 在平均 KLD、`p99`、`max KLD` 与冷 SSD `prose`（`+24.7%` 交错 ABBA）上胜过只看排名的 `skip 7`。