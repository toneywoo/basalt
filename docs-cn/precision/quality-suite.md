# 质量套件

> 译自 [docs/precision/quality-suite.md](../../docs/precision/quality-suite.md)｜基线 commit `be8125f3b`｜2026-12-12 译｜[索引与约定](../INDEX.md)

质量套件是 Basalt 测量模型权重、kernel 与选项质量的方式：对着存储的 BF16 参考、在聊天对话上、
经由服务请求的同一条解码路径的平均 KLD、top-1 一致与 PPL 比率。它的脚本
在 `tools/quality_suite/`。一些模型页上的 KLD 数字来自 [wikitext KLD](quality.md#wikitext-kld)。

## 它是什么

- **语料：** 来自许可宽松的公开数据集的 417 条对话、416,134 token。提示词是固定的（来源、id、
  种子与 token 上限在 `gen.py` 里），所以每个模型在同样的提示词上打分。只有写助手轮的模型
  变化。
- **助手轮：** BF16 模型自己经 vLLM 贪心写它们。一条对话是模型会产生的文本，这正是
  分数要描述的场景。
- **参考：** vLLM `prompt_logprobs` 在完成的对话上的一遍，为每个被打分位置存储
  最可能的 token 与它们的 fp32 对数概率，以及所有其余的剩余概率。
- **测试：** 被测模型在同样的 token 流上运行（teacher-forced）、它在存储 id 处的对数概率
  与参考的比较。

| 种类 | 对话 | 来源 |
| --- | --- | --- |
| chat | 150 | `HuggingFaceH4/ultrachat_200k`（MIT）、带第二个用户轮的一半 |
| code | 80 | `ise-uiuc/Magicoder-OSS-Instruct-75K`（MIT） |
| reasoning | 60 | `openai/gsm8k`（MIT）、"Think step by step." |
| multilingual | 70 | `OpenAssistant/oasst1`（Apache-2.0）、20 种语言的英语之外根提示词 |
| tools | 50 | `glaiveai/glaive-function-calling-v2`（Apache-2.0）、按检查点的工具格式渲染 |
| long | 7 | `abisee/cnn_dailymail` 3.0.0（Apache-2.0）、8K 到 31K token：多篇文章与一个问题 |

token id 是精确的。提示词 id 来自聊天模板（思考关，所以空的思考头是提示词的一部分）、
生成的 id 按 vLLM 产生它们的那样追加；什么都不重新分词。助手轮限于 500 到 900 个新 token，所以
一些在没有轮结束 token 的情况下结束。工具对话保留模型的工具调用并在模型继续之前
追加数据集的现成工具响应。

## 设计

- **只有助手行。** 每个 token 有一个角色：助手（生成的，含轮结束 token 与工具调用停止
  token）、其他（system、user、模板标记、注入的工具响应）或 BOS。头条数字用助手行。其余
  行像 wikitext（模型没写的文本）；它们被存储但被标记，不用于门槛。
- **诚实的误差条。** 一条对话内的行是相关的，所以按 token 的标准误小得多。评分器
  对整条对话自助；它的误差条是天真的那个的数倍。
- **配对 A/B 模式。** 在同样行上打分的两个包逐行比较，差的配对误差条比
  两个非配对的紧。
- **截断偏置。** 文件按降序存储每行的 token 直到累计概率达到 1 - 1e-6（至多
  256 个 token），其余作为 KLD 两侧的单个剩余桶。切掉丢掉一点概率质量，它把 KLD
  偏置得低。平面文本有高熵行触及 256 上限，所以那里的偏置大；助手文本是
  尖的，偏置是误差条的一小部分。这就是套件给助手行打分并保留
  [偏置检查](#偏置检查)的原因。

## 它报告什么

`score.py` 在选定的行上打印，各带对话自助误差条：

- 参考到测试的平均 KLD，及它的中位数、p90、p95、p99、p99.9 与最大值；
- top-1 一致（"same top"），及参考 top token 概率的平均与 RMS 变化；
- 在下一个 token 属于存储 id 的行上，测试的 PPL、参考的 PPL、它们比率的 ln 与比率。

测试模型的输入是它在存储 id 处的对数概率、它的剩余（1 减去那些 id 处概率之和）与它的
argmax；那就是带剩余桶的 KLD 所需的全部。

## 参考文件

一个 safetensors 文件：`tokens`（int32）、`roles`（uint8）、`conv_off`（对话偏移）、`row_off`（行偏移）、`topk_ids`（int32）、
`topk_lp`（fp32、每行降序）与 `leftover`（fp32）。行 i 是给定 token 0 到 i 时 token i+1 上的分布、
且当 token i+1 有大于 0 的角色时存在。元数据持有 vLLM 版本、生成与提取设置（dtype、CPU offload、
上下文长度、logprobs 模式、切）、模型路径、检查点索引的 SHA-256，以及对话 id 与来源。

`slim_ref.py --roles 1` 只保留助手行（约完整文件的五分之一）；1e-5 的切把它再减半、在这个语料上没有
可测的偏置。评分器两者都接受。

## 构建一个参考

一块 NVIDIA GPU 与 BF16 检查点。vLLM 是唯一的参考引擎、它不是 Basalt 的依赖：只为构建
参考安装它。放不进卡的模型带 CPU offload 运行；设置记录在文件的元数据里。

脚本什么都不下载、仓库不带数据。来源是 MIT 或 Apache-2.0 下的公开数据集
（上表）；用 hf CLI 取到同一个目录、按 `gen.py` 读的布局：

```sh
D=data
hf download HuggingFaceH4/ultrachat_200k --repo-type dataset --include "data/test_sft*" --local-dir $D/ultrachat
hf download ise-uiuc/Magicoder-OSS-Instruct-75K --repo-type dataset --include "data-oss_instruct-decontaminated.jsonl" --local-dir $D/magicoder
hf download openai/gsm8k --repo-type dataset --include "main/test*" --local-dir $D/gsm8k
hf download OpenAssistant/oasst1 --repo-type dataset --include "data/train*" --local-dir $D/oasst1
hf download glaiveai/glaive-function-calling-v2 --repo-type dataset --include "glaive-function-calling-v2.json" --local-dir $D/glaive
hf download abisee/cnn_dailymail --repo-type dataset --include "3.0.0/validation*" --local-dir $D/cnn
```

```sh
pip install vllm transformers pandas safetensors numpy      # vLLM 0.34.0 built the published references
python3 tools/quality_suite/gen.py --model CHECKPOINT_DIR --data $D --out WORK [--offload-gb N] [--max-model-len 34000] [--max-seqs 320]
python3 tools/quality_suite/extract.py WORK/corpus.jsonl WORK/ref.safetensors --model CHECKPOINT_DIR [--offload-gb N]
python3 tools/quality_suite/slim_ref.py WORK/ref.safetensors WORK/ref_assistant.safetensors --roles 1
```

`--offload-gb` 是 vLLM 的 `cpu_offload_gb`、`--max-seqs` 是它的 `max_num_seqs`。混合专家模型需要一个
避开 fused-MoE JIT 的 vLLM MoE 后端（它可以启动许多编译器进程并填满 RAM）：`--moe-backend triton`。稠密模型不需要。
生成受 KV 缓存限制、带 offload 时受 PCIe 限制；提取只是 prefill 且每 token 跑得更快。
`extract.py --model-name` 与 `--model-sha` 设置记录在元数据里的名与检查点哈希。

语料构建器与角色掩码读检查点家族的聊天标记、从它的 `config.json` `model_type` 挑选：
Gemma 4（轮、思考通道与工具响应 token，及它的工具调用格式，来自聊天模板）与 Qwen4（
检查点自己的编码器 `encoding_qwen4.py`、推理档关：空的 `<think></think>` 是提示词的一部分、工具
调用以 `<|im_end|>` 结束它的轮、现成响应是一个 `tool` 轮）。另一个模型家族需要它自己的标记在
`common.py` 与 `gen.py` 里才能有一个参考。Qwen4 检查点需要带 Qwen4 支持的 vLLM（vLLM PR #71659 或之后）、
用 `VLLM_ENABLE_V1_MULTIPROCESSING=0` 运行（它的引擎进程会被 fork 时 CUDA 已经初始化）。

## 给一个 Basalt 包打分

直接经 `basalt-bench` 运行质量套件：

```sh
basalt-bench --model PACK.basalt --quality ref.safetensors [--smoke] [--quality-top 256] [--quality-role assistant] [--quality-max-context 5120] [--quality-boot 2000]
```

单独时 `--quality` 只运行质量套件；带 `-p` 或 `-t` 它在它们之后运行。`--quality-max-context`（默认 5,120）为引擎设定
`--max-context`（除非在 `--` 之后覆盖）并跳过长于它的对话；调高它来覆盖长的。
加 `-o json` 得到 `"quality"` 键下的机器可读输出。

底层里，引擎自己给每条对话打分：`--ppl-out FILE` 命名行文件、`--serve` 上的 `GEN 1 score=N score_top=K IDS`
teacher-force 整个流（id 0 到 N 是提示词、之后的每一行用它的 K 个最可能 id 写、K 在
0..256；0 写整行、二进制）。对离线打分或配对 A/B 比较，`basalt_score.py` 与 `score.py` 驱动
同样的协议并保存按对话的行文件：

```sh
python3 tools/quality_suite/basalt_score.py --pack PACK.basalt --ref ref.safetensors --out DIR [--smoke]
python3 tools/quality_suite/score.py ref.safetensors --basalt DIR/conv_*.txt [--smoke]
```

`basalt_score.py` 跳过长于它的 `--max-context`（默认 5,120 token）的对话。`score.py` 从
每个文件的文件名读对话、`conv_N.txt`，所以它给运行了的对话打分。带 `--smoke` 时文件必须恰好是冒烟
切片。配对比较中两个构建必须覆盖同样的对话，所以用同样的 `--max-context` 给两者打分。

评分器把每个被打分行的目标 token 对着参考检查。重复 token 使位置约定有歧义时，
传 `--basalt-position source` 取目标之前的位置或 `--basalt-position target` 取目标的位置。

哪些模型：任何会话返回 head logits 的模型（`copy_logits`），树里每个模型都如此。请求走
共享服务循环与 wikitext 门槛同样的 teacher-forced 路径（`ppl=K`），所以模型什么都不用自己插。流被逐 token force、没有草稿。带词表外 token 的流、
流外的被打分位置、高于 256 的 `score_top` 或请求中的图像被拒绝并给一行 `ERR`。

## 给一个 GGUF 打分

`tools/quality_suite/llama_project.cpp` 链接到一个 llama.cpp 构建并把一个 GGUF 投影到参考的 token 流上。它
不是 Basalt 构建的一部分。把 llama.cpp 构建为带 CUDA 的共享库，然后、从检出 `$LLAMA` 与它的构建目录
`$LLAMA/build`：

```sh
g++ -O2 -std=c++17 tools/quality_suite/llama_project.cpp -o llama_project -I$LLAMA/include -I$LLAMA/ggml/include \
    -L$LLAMA/build/bin -lllama -lggml -lggml-base -Wl,-rpath,$LLAMA/build/bin
```

用支持模型架构的 llama.cpp commit；投影只与那个移植一样好。

```sh
python3 tools/quality_suite/make_req.py ref.safetensors req.bin [--smoke]
llama_project project MODEL.gguf req.bin test.bin 99 2048
python3 tools/quality_suite/score.py ref.safetensors test.bin [--role assistant|other|all] [--boot 2000] [--json out.json]
```

`project` 为每个请求的行写每个存储 id 的对数概率、剩余与完整词表上的 argmax。

## 配对 A/B

```sh
python3 tools/quality_suite/score.py ref.safetensors a.bin --test2 b.bin
python3 tools/quality_suite/score.py ref.safetensors --basalt A/conv_*.txt --basalt2 B/conv_*.txt [--smoke]
```

`--basalt2` 像 `--basalt` 取第一个的那样取第二个构建的 `basalt_score.py` 行文件；A 的任一形式与
B 的任一形式配对。报告同样位置上的 A、B 与 A 减 B，带配对与非配对误差条。小于
配对误差条的差异是噪声。

## 偏置检查

`llama_project check A.gguf B.gguf req.bin out.bin` 在一个引擎里运行两个模型于同样的行并计算它们对
完整词表与带存储切（上限 64、256、1024 与 4096）的 KLD。截断偏置就是这个差距；参考发布之前它必须是
对话自助误差条的一小部分。`analysis.py` 从存储的文件重复检查并
在更小的子样本上测量误差条。

## 冒烟切片

`--smoke`（在 `basalt-bench --quality`、`score.py`、`make_req.py` 与 `basalt_score.py` 中）选出每第 20 条短于 5,000 token 的对话：21
条对话、14,226 token、11,864 助手行、聊天、代码、推理、多语言与工具对话的混合。测试输入
必须恰好覆盖那些对话。它是对一次改动的快速检查、不是门槛。`gen.py --smoke` 写一个每类两条
对话（无长的）的语料来试设置与速度。

## 门槛

数值改动由 [contributing](../../CONTRIBUTING.md) 里的门槛判定：完整集的助手行 KLD 与 top-1
与前一个构建的相同或更好、在误差条内（用配对模式）。报告 KLD、top-1 与 PPL 比率及它们的
误差条、参考文件的模型与校验和，以及命令。