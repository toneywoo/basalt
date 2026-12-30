# Qwen4-35B-A3B 包

> 译自 [docs/model-file/qwen4-35b-a3b.md](../../docs/model-file/qwen4-35b-a3b.md)｜基线 commit `7f3f2584a`（2026-12-30 随上游 main 重译）｜2026-12-12 译｜[索引与约定](../INDEX.md)

`Qwen4-35B-A3B-NVFP4.basalt` 从 Qwen 的官方 BF16 检查点（[Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)）与
RadixArk 的 DFlash 2 块草稿器（[RadixArk/Qwen4-35B-A3B-Dflash2](https://huggingface.co/RadixArk/Qwen4-35B-A3B-Dflash2)）构建。五步，
每步读上一步写下的东西：

```sh
hf download Qwen/Qwen4-35B-A3B --local-dir Qwen4-35B-A3B
hf download RadixArk/Qwen4-35B-A3B-Dflash2 --local-dir Qwen4-35B-A3B-Dflash2

# 1. statistics of the inputs each routed expert sees (vLLM over calibration conversations)
python3 tools/convert/qwen4_expert_stats.py --model Qwen4-35B-A3B --data DATA_DIR --out stats.npz

# 2. the pack: calibrated NVFP4 experts, an IQ4_NL n-gram table, the vision tower, the MTP drafter and its draft vocabulary
python3 tools/convert/convert.py --checkpoint Qwen4-35B-A3B --out BASE.basalt \
    --expert-stats stats.npz --expert-device cuda --ple-q iq4_nl

# 3. the dense projections as int8 rows, the only copy of them
python3 tools/convert/convert.py --checkpoint Qwen4-35B-A3B --dense-i8 only --splice BASE.basalt --out I8.basalt

# 4. the output head's int8 rows, the hyper-connections' FP8 rows and the DFlash 2 drafter; every other section is copied
python3 tools/convert/convert.py --checkpoint Qwen4-35B-A3B --splice I8.basalt --head-i8 --hc-fp8 \
    --drafter Qwen4-35B-A3B-Dflash2 --out HEAD.basalt

# 5. every tensor in one form: the copies the int8 and FP8 sections replace leave the other sections
python3 tools/convert/convert.py --one-copy --splice HEAD.basalt --out Qwen4-35B-A3B-NVFP4.basalt
```

要略去检查点内嵌的 MTP 起草器，给第 2 步的单独转换加 `--no-checkpoint-mtp`。
包的 `meta.sources` 略去像 `draft.safetensors` 这样只供草稿的单独文件、保留任何也
供应目标权重的模型分片。

不带 `--expert-stats` 时专家在没有校准数据的情况下舍入（每 16 值取平方误差最小的 UE4M3 规模）；
`--expert-device cpu`（默认）在 CPU worker 上运行同样的规则，带误差反馈时慢得多。包把
规则记在 `meta.checkpoint.experts.repack`。
`--expert-device cuda` 需要转换器环境里带 CUDA 的 PyTorch；`uv.lock` 只覆盖 CPU 路径。

`--splice PACK --ple-q iq4_nl --checkpoint Qwen4-35B-A3B --out NEW.basalt` 用转换器当前的规则重新舍入一个从同一检查点构建的包的 n-gram 表：表保留它在 `gguf` 里的位置、`meta` 记录新规则、其余每个节逐字节复制。`--ple-q q8_0` 以同样的方式构建表为 Q8_0 行的包（大约大 10 GB，`--ple-io ram` 时 20.3 GiB 的 RAM）；`gguf` 的其余张量保留它们的字节并随更大的表一起移动。

`--splice PACK --experts-mxfp8 0-39 --checkpoint Qwen4-35B-A3B --out NEW.basalt` 从检查点的 BF16 权重把所列层的被路由专家一次性舍入为 MXFP8（类型 46：每 32 值取把最大幅度带进 448 以内的 UE8M0 规模，E4M3 码舍入到最近；gate、up 与 down 一样，无尾部；每专家 3,244,032 字节、全部 40 层 33.2 GB）。其余
层保留 PACK 的专家、其余每个节逐字节复制；Q8_0 的 n-gram 表是单独的 `--ple-q q8_0`
拼接。解码在每个窗口于张量核 tile 上跑 MXFP8 层（W8A16、bf16 激活），提示词路径在 FP8
块规模张量核上；这样的包在一块 GPU 上运行（peer 卡或层拆分在启动时被拒绝）。

`--splice PACK --mtp --checkpoint DIR --out NEW.basalt` 从 DIR 的 `mtp.*`
张量重新转换一个 `--one-copy` 包的草稿层，用于只改动其 MTP 权重的检查点修订：`mtp/dense`、`mtp/experts` 与
`hc_fp8` 里草稿层的矩阵按五步写它们的方式写出，`meta.sources` 跟随 DIR 的分片，其余每个节逐字节
复制。DIR 只需要 `config.json` 与持有 `mtp.*` 张量的分片；它们的形状必须是包的形状。
对新转换，`meta.mtp.source_sha256` 以与抓取的
MTP 清单相同的格式哈希源张量的字节与名。较旧的检查点构建记录张量布局的摘要。

## 8 位包

给显存足够的卡（96 GB 卡放得下每个专家），一条命令从 BF16
检查点与 DFlash 2 草稿器直接构建 8 位包（仅 CPU；被路由专家花掉大部分时间）：

```sh
python3 tools/convert/convert.py --checkpoint Qwen4-35B-A3B --experts-mxfp8 0-39 --dense-q8-0 --ple-q q8_0 --head-i8 \
    --drafter Qwen4-35B-A3B-Dflash2 --out Qwen4-35B-A3B-MXFP8.basalt
```

| 部分 | 形式 |
| --- | --- |
| 被路由专家 | MXFP8（类型 46）、每层、从 BF16 舍入一次（如上面的 `--splice --experts-mxfp8`） |
| 注意力、GDN 与共享专家投影 | `gguf` 里的 Q8_0 块（`--dense-q8-0`），提示词路径在 int8 张量核上、每 32 激活舍入 |
| Hyper-connection | `hc8`：int8 码、每 32 值一个 fp16 规模，来自 BF16 矩阵 |
| 输出 head | `head_i8`（`--head-i8`），Q8_0 的 `output.weight` 在旁 |
| n-gram 表 | Q8_0（`--ple-q q8_0`） |
| 草稿器 | 来自检查点 `mtp.*` 张量的 MTP 层，DFlash 2 作 `dflash2`（`--drafter`） |

只改动 MTP 权重的检查点修订从一个链接基础分片并持有新分片的目录构建。包在一块 GPU 上或跨 peer GPU（`--gpu-mode peer`）运行；它的专家是 33.2 GB，放得进 peer GPU 或 RAM 的部分在 SSD 之外，未缓存的专家经 PCIe 流式传输。

## 节

- `experts`、`experts.layout`：每层 256 个被路由专家，NVFP4 blob 以 FP32 尾部 `{s_gate, s_up, s_down, 0}` 结束。
  码来自 BF16 权重对着统计文件的误差反馈（GPTQ）舍入。
- `dense_i8`：各层的每个稠密投影（注意力、GDN、QSA、共享专家）、索引器的 q 与 k，作 int8
  码 `[out][in]`、然后每行一个 FP32 规模（amax / 127）。它是各层注意力、GDN 与共享专家投影的
  唯一副本；提示词与解码路径读它。
- `gguf`：IQ4_NL 的 n-gram 表与 Q8_0 的 token 嵌入，用 llama.cpp 风格的名。
- `hc_fp8`：hyper-connection 的 down 与 up 矩阵（以及草稿层的），作每行一个 BF16 规模的 E4M3 码、
  从 BF16 舍入一次，是它们的唯一副本；提示词与解码路径读它。
- `head_i8`：输出 head，作每行一个 FP32 规模（amax / 127）的 int8 行、从 BF16 的 `lm_head` 舍入一次，是它的
  唯一副本。
- `dense`、`dense.index`：解码路径从一个池读的小张量（路由器、卷积与范数），它们的唯一副本。
- `mtp/dense`、`mtp/experts`、`mtp/draft_vocab`：模型的 MTP 层（Q8_0 与 BF16 稠密、Q2_0 专家）与它的草稿词表。
- `dflash2`：RadixArk 的草稿器，它的 fc、注意力与 MLP 投影在维度放得下处为 NVFP4_PLANES（行数是
  128 的倍数、K 为 64；一层的 q、k 与 v，以及它的 gate 与 up，只能一起），否则为 Q8_0；卷积的核投影与
  候选选择器为 BF16。
- `vision/mmproj`、`vision/text_vocab`、`tokenizer/*`、`meta`：视觉塔、分词器与聊天协议、检查点的
  几何与 Apache License 2.0。

没有 `hc_fp8`、`head_i8` 或 `dense_i8` 的包也能运行：引擎按包持有的形式读每个张量（hyper-connection
来自 `hc8` 的 int8 副本、head 来自 GGUF 的 `output.weight`、稠密投影来自 GGUF 的 Q6_K 或 Q8_0 张量），在加载时选定一次、从不按窗口大小。

每个阶段如何舍入及其质量代价：[精度](../precision/qwen4-35b-a3b.md)。

## Qwen4-35B-A3B EXL3 包

来自 ExLlamaV3 检查点（[Qwen4-35B-A3B-exl3](https://huggingface.co/turboderp/Qwen4-35B-A3B-exl3)，每个码率一个分支），
如 [Flash-Next EXL3 包](qwen38-flash-next.md#flash-next-exl3-包)；分词器、聊天协议、草稿器与视觉
来自 BASE，n-gram 表来自检查点（`--ngram-from-base` 时来自 BASE）。BASE 要么是发布的包
（不需要其他下载），要么是从 GGUF 转换的 Q8_0 包
（[Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)）：

```sh
hf download turboderp/Qwen4-35B-A3B-exl3 --revision 6.08bpw_h6_ng8 --local-dir exl3-608 --exclude "cal_trace.*"

# BASE: the published pack
python3 tools/convert/convert.py --sections-from Qwen4-35B-A3B-NVFP4.basalt --exl3 exl3-608 \
    --out Qwen4-35B-A3B-EXL3-6.08.basalt

# or BASE: a Q8_0 pack from the GGUF, with the published pack's DFlash 2 drafter and vision, and its Q8_0 n-gram table
hf download unsloth/Qwen4-35B-A3B-GGUF --include "Q8_0/*" --local-dir gguf
python3 tools/convert/convert.py --gguf gguf/Q8_0/Qwen4-35B-A3B-Q8_0-00001-of-00002.gguf --compat-bf16 \
    --sections-from Qwen4-35B-A3B-NVFP4.basalt --name "Qwen4-35B-A3B Q8_0" --out Qwen4-35B-A3B-Q8_0.basalt
python3 tools/convert/convert.py --sections-from Qwen4-35B-A3B-Q8_0.basalt --exl3 exl3-608 --ngram-from-base \
    --out Qwen4-35B-A3B-EXL3-6.08.basalt
```

n-gram 表是检查点的 `ngram_embedding.safetensors`：128 值的 8 位 EXL3 行（`n_embd` 2048 / 16）、
`EXL3R_8`、19.4 GiB。`--ngram-from-base` 改为保留 BASE 的：发布包的 IQ4_NL 表（10.7 GiB）或
GGUF 的 Q8_0 表（20.3 GiB）。用检查点的 KLD 0.0316、IQ4_NL 的 0.0360、Q8_0 的 0.0321。三者
不带草稿时解码速度相同；带 DFlash 2 时检查点的从短提示词起慢 3-8%
（[精度](../precision/qwen4-35b-a3b.md#exl3-包)）。

- 下载时不要把 `cal_trace.safetensors`（校准输入 id）放进来：转换器拒绝不是模型文件的
  非分片文件。
- 发布的包把未用的 id 248077 及以上命名为 `<|reserved_token_n|>`，并把每个 `tiktoken.model`
  条目的每种划分都列为一个合并（500,709）；检查点的 `merges.txt` 每种划分一个（247,587）。`--exl3` 把两者都当作
  检查点的分词器接受。GGUF 把那些 id 命名为 `[PADn]` 且没有 `bos_token_id`，`--sections-from` 与 `--exl3`
  接受它（两边都不加 BOS）。
- 草稿器是 BASE 的 `dflash2`，带 `mtp/draft_vocab`。`hc_fp8`、`dense_i8` 与 `head_i8` 是发布包对它权重的
  自有舍入、不被复制。发布包是 `--one-copy`，所以没有 `hc_fp8` 它的 MTP 层不能跑：
  它被连同一条说明留下（经 `--exl3`，或经带 `--gguf` 或 `--checkpoint` 的 `--sections-from`），包只用 DFlash 2 草稿，
  所以层拆分在没有草稿器的情况下运行（[草稿](../models/qwen4-35b-a3b.md#草稿)）。