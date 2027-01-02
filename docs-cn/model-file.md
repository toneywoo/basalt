# `.basalt` 模型文件

> 译自 [docs/model-file.md](../docs/model-file.md)｜基线 commit `cf67a365`（2027-01-02 随上游 main 重译）｜2026-12-12 译｜[索引与约定](INDEX.md)

一个文件装着引擎、服务器与视觉 sidecar 要加载的一切：权重、分词器与聊天模板、MTP 或 DSpark 草稿器、8 位 hyper-connection 副本、视觉投影器，以及带默认采样的 GGUF 元数据。参数与专家 profile 不在其中。

- **布局：** 64 KiB 头部（magic `BASALTMF`、一个文件为版本 2、分片为版本 3、至多 511 个具名节，各带偏移、大小与 SHA-256），其后是按 2 MiB 对齐的节；太大而放不进一个文件的包在[分片](#包的分片)里。权威定义：[model_format.hpp](../include/basalt/core/model_format.hpp)。
- **版本：** 一个文件的包写为版本 2，旧引擎能读它；分片的包每个文件都是版本 3，旧引擎以版本错误拒绝它。版本 1 的文件可用 [tools/migrations/basalt_v1_to_v2.py](../tools/migrations/README.md) 转换，无需下载。变更内容：[文件格式变更](basalt-file-changelog.md)。

## 包的分片

Hugging Face 接受至多 500 GB 的文件，所以更大的包在分片里：`NAME-01.basalt`、`NAME-02.basalt`，以此类推。放得进一个文件的包仍是普通的 `NAME.basalt`；引擎把它读作一个分片的包。

- **运行第 1 片。** `--model NAME-01.basalt` 是 `--model` 接受的唯一分片；引擎把尾部 `-01` 换成 `-02`、`-03`、…在同一文件夹里找其余的，别的都不找。传给 `--model` 别的分片会失败并报 `NAME-02.basalt: not part 1`。下载或移动分片时把它们放在一起并保持这些名字。
- **一片持有什么。** 小节从不拆分，所以每片持有完整的小节。第 1 片持有头部与索引：每个小节的片与它在该片文件里的偏移，以及其后每片的大小与包的 id。其余每片有自己的短头部（它的片号、包的 id 与它自己的小节），所以引擎能把别个包的文件与本包的分片区分开。缺一片失败并报 `NAME-02.basalt: missing`，别个包的分片报 `NAME-02.basalt: not this pack`，短了一片的报 `NAME-02.basalt: truncated`。布局在 [model_format.hpp](../include/basalt/core/model_format.hpp) 里。
- **转换。** `tools/convert/convert.py --max-part-gb N`（默认 480，以 10^9 字节计的 GB）把大于 N 的包在小节边界上切成片，按小节顺序填满每片。大于 N 的单个小节是错误，点名它。
- **重新拆分既有的包**而无需重新转换；每个小节逐字节到达并对着它的哈希检查：

```sh
python3 tools/resplit.py PACK-01.basalt --out DIR --max-part-gb 480     # 新文件在 DIR 里；大的上限把片合并
python3 tools/resplit.py PACK.basalt --in-place --max-part-gb 480       # 就地切，没有第二份副本
```

  `--in-place` 把其后的片从文件的尾部一块一块移出，每块先从磁盘读回再缩短文件；中断后再运行该命令即继续。
- **工具。** `verify_pack.py`、`tools/model_file.py` 与服务器经第 1 片读分片的包并把它计为一个，大小是各片之和。向包添加小节（`--into`）或拿包作输入（`--sections-from`、`--splice`）的工具读一个文件：先用 `resplit.py` 把片接起来。[PLE 拼接](#替换-qwen-的-n-gram-表)直接接受第 1 片。
- **校验内存。** 标准校验器以有界读取检查张量字节。它用 `python3 tools/convert/verify_pack.py PACK.basalt --gguf SOURCE.gguf --max-ram 4G` 接受一个可选的内存预算。预算限制工作缓冲（至少 `64M`），解释器与元数据开销另计。在 Windows 上该选项还限制进程工作集；token 拒绝该上限时工具警告、运行在 worker 预算下继续。从特殊 BF16 源格式转换的包用单独的校验器，且必须省略 `--max-ram`。当 GGUF 缺少来自检查点的张量时，它们需要 `--hf-dir`。

## 从 GGUF 构建包

```sh
python3 tools/convert/convert.py --gguf MODEL-00001-of-0000N.gguf --mmproj MMPROJ.gguf --out MODEL.basalt \
    [--mtp-source DIR [--mtp-dense FILE]] [--draft-vocab FILE] [--compat-bf16] [--name NAME]
```

`--help` 描述每个输入。`--compat-bf16` 转换以 BF16 存储、存为其他类型的 GGUF 投影。这样构建的包若没有官方调好的草稿器，会比官方文件慢。`--mmproj` 拿 llama.cpp 转换器写出的投影：编码器按 BF16 或 F32 读矩阵的模型（qwen4exp）在进包的路上被重写它们（`pack_vision.projector_target_type`），所以 F16 投影不是问题。

每个包的节、输入与转换器命令在其模型页上。

## DeepSeek 包

节、DSpark 草稿器及其挂载方式：[DeepSeek 包](model-file/deepseek.md#deepseek-包)。

## DeepSeek 原生包

由 DeepSeek 的发布构建：[DeepSeek 包](model-file/deepseek.md#deepseek-原生包)。

## Flash-Next 包

NVFP4、QAD 与 FP4-Local：[Flash-Next 包](model-file/qwen38-flash-next.md)。

EXL3（由 ExLlamaV3 检查点转换）：[Flash-Next EXL3 包](model-file/qwen38-flash-next.md#flash-next-exl3-包)。

## 替换 Qwen 的 n-gram 表

对 Flash-Next 与 Qwen4 MoE，从同一训练模型的 GGUF 或另一个包取 `per_layer_token_embd.weight`。专家可以用不同的格式。用 `--dry-run` 检查旧表与新表的类型与字节差：

```sh
python3 tools/convert/convert.py --splice BASE.basalt --ple TABLE.gguf --out NEW.basalt --dry-run
python3 tools/convert/convert.py --splice BASE.basalt --ple DONOR.basalt --out NEW.basalt
```

两种供体配两种命令都行。分片的包用第 1 片。头部检查比较形状与可用的 lookup 与词表元数据。仅头部匹配不能辨识微调。写入不经舍入地复制存储的行、更新偏移与校验和、并逐字节保持其他每个张量。为完整的新包留出空间。safetensors 源改用 [`--ple-q`](model-file/qwen4-35b-a3b.md)。

## Qwen3.8-27B 包

节、两个检查点与 `NVFP4_PLANES` 张量类型：[Qwen3.8-27B 包](model-file/qwen38-27b.md)。

## Qwen3.6-35B-A3B 包

由 BF16 检查点构建、GPU 量化的 NVFP4 被路由专家：[Qwen3.6-35B-A3B 包](model-file/qwen36-35b-a3b.md)。

## Qwen4-35B-A3B 包

节、校准过的专家与 int8 稠密副本：[Qwen4-35B-A3B 包](model-file/qwen4-35b-a3b.md)。发布的包：[Hugging Face](https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt)；运行方式：[指南](models/qwen4-35b-a3b.md)。

## Hy4-flash NVFP4 包

NVFP4 包：[Hy4-flash 包](model-file/hy4-flash.md#hy4-flash-nvfp4-包)。由 Q4_K_M GGUF 构建的测试包在同一页。

## Inkling 2 Mini 包

[Inkling 2 Mini 包](model-file/inkling2.md)。

## Gemma 4 包

[Gemma 4 包](model-file/gemma4.md)。

## ERNIE-5.5-Flash 包

[ERNIE-5.5-Flash 包](model-file/ernie55.md)。

## Mistral 5 Nano 包

[Mistral 5 Nano 包](model-file/mistral5.md)。

## Muse Glimmer 1.5 包

[Muse Glimmer 1.5 包](model-file/museglimmer.md)。