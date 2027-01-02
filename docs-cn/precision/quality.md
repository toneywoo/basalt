# 质量如何测量

> 译自 [docs/precision/quality.md](../../docs/precision/quality.md)｜基线 commit `cf67a365`（2027-01-02 随上游 main 重译）｜2026-12-12 译｜[索引与约定](../INDEX.md)

Basalt 对着存储的全精度参考给模型打分，经由生成 token 的解码路径。

## 质量套件

质量用[质量套件](quality-suite.md)测量：BF16 模型自己写的聊天对话上存储的 BF16
top-K 对数概率，经由引擎的 teacher-forced 服务路径打分（GGUF 则用 llama.cpp）。它报告带
百分位数的平均 KLD、top-1 一致、top token 概率的变化与 PPL 比率，各带对话自助
误差条，并在配对模式下在同样的行上比较两个构建。

数值改动：把这些与前一个构建的并列报告，带配对误差条。逐位中性的改动：展示
[贪心一致](#贪心一致)。

## 有损路由标志

每个混合专家模型上的两个选装标志以精度换没有 GPU 持有的更少专家。每给一个都会在
启动的唯一有损警告中点名、`--serve` 报告它（`INFO lossy=`）、`basalt-bench` 把运行标为 LOSSY、
`--community` 拒绝它。

- `--route-tail-skip [R]`：在解码窗口中，没有 GPU 持有的专家在窗口里点名它的每个条目按路由器权重排名
  R 或更低（模型 k 个被路由专家的 0 基）时既不复制也不计算。它的条目得权重 0；其余
  权重保持路由器给出的（不重新归一化）。R 为 1 到 k-1，更低丢掉更多；标志单独时为 k-1。当所有
  GPU 外专家都放进 RAM（`file_frac == 0`）时，这条规则是精确的。当 GPU 外专家溢出到磁盘（`file_frac > 0`）时，它
  渐进地把每 token 的线性与 L2 能量预算（单一常数 `0.5`、对着 `w_R` 与 `sum_{r>=R} w_r^2` 有界）
  从 RAM 未命中（`rank >= R`）移向较弱的磁盘未命中（`rank > 0`、最轻的先），总是保留 rank 0、
  并在已经丢掉磁盘未命中的 token 里对 RAM 丢弃退让。
- `--route-prior [LAMBDA]`：解码窗口挑它的 top k 时如同每个 GPU 持有的专家在路由器排名的分数上
  加了 LAMBDA：softmax 路由器的对数概率（Flash-Next）、sqrt-softplus 或
  sigmoid 路由器的带偏分数 `s + bias`（DeepSeek、Hy4、ERNIE-5.5）。权重保持路由器对选中专家自己的分数，如
  模型归一化它们那样在选中者上归一化。LAMBDA 在 (0, 16]；标志单独时为每个模型自己的默认（Flash-Next 0.5、
  DeepSeek 0.1、Hy4 0.01、ERNIE-5.5 0.05），因为分数的尺度不同。

“持有”指主卡的槽或第二卡的槽。两个标志对提示词与草稿器自己的路由为关，且每个
专家都被 GPU 持有时为关（没有可跳的）。DeepSeek 与 Hy4 在每个解码窗口的开头读哪些专家被持有，
所以窗口期间落地的副本从下一个窗口起计数。路由于是跟随放置、放置跟随历史，所以
同样的提示词在不同运行上可以给出不同的文本。它们最终的 `TIER` 行计数 `--route-tail-skip` 丢掉了什么。
每个模型的页上有测到的代价与速度：[Flash-Next](qwen38-flash-next.md#有损路由标志)、
[DeepSeek](deepseek41.md#有损路由标志)、[Hy4-flash](hy4-flash.md#有损路由标志)。

## 贪心一致

先固定放置，否则在 CPU 池与 GPU 之间移动的专家会舍入不同：`--adapt-swaps 0 --peer-adapt-swaps 0`、
固定的 `--expert-cache N` 与固定的 peer 层级。在 Flash-Next 上固定的设置还在下一个解码窗口之前归还提示词的专家缓存借贷。

强制窗口一致（同样的窗口宽度必须给出同样的行）：

```sh
python3 tools/ppl_gate.py --model PACK.basalt --architecture qwen4exp --engine-bin bin/basalt --base flashnext-bf16-base.kld \
    --chunks 20 --t {1|3|7} --out DIR --expert-cache N --kv int8 --resident-experts --peer-exclusive --prefill auto
python3 tools/ppl_gate.py --diff DIR1/rows.tsv DIR7/rows.tsv
```

MTP 开与关、逐 token：每个配置一个引擎会话、经 `--serve`：

```sh
bin/basalt --serve --model MODEL.basalt {--spec 0 | --spec 7} --expert-cache N --prefill auto --kv int8 \
    --vram-reserve-mib 700 --resident-experts --peer-exclusive --gpu 0,1 --gpu-mode peer --max-context 8192 \
    --adapt-swaps 0 --peer-adapt-swaps 0 --exp concur9_logit_hash=1
```

`READY` 之后，stdin 上的 `GEN 256 temperature=0 ID,ID,...` 返回 `T ID` 行并以 `DONE` 结束；`QUIT` 结束会话。stderr 上有 `LH` 哈希行。按位置比较，按位置匹配行。

批量槽对单独请求、一个构建：每个夹具提示词单独、在每个槽里单独，以及所有提示词在一处、
提示词到槽的次序轮换，逐 token 对单独运行（草稿关）：

```sh
python3 tools/greedy_identity.py --slots bin/basalt --model PACK.basalt -- --expert-cache N --kv int8
```

一行的位不依赖它的槽、它在窗口中的位置或窗口的宽度、单独还是批量。可能不同的是
提示词读取：单独请求按至多 `--short-read` 个 token 的部分经解码窗口读取、槽按批量读它、
两者是不同的计算（[prefill](qwen38-flash-next.md#prefill)）。所以检查带 `--short-read 0` 运行。

`--prompt-cache-every` 在一条长消息内加停留点、读取在哪里被切决定它如何舍入。在停留点恢复的读取
给出与带同样停留点的全新读取相同的行、不总是一次读完整条的行；一个读取得到哪些停留点取决于
它之前缓存了什么。它测得的代价：[Qwen4-35B-A3B](qwen4-35b-a3b.md#消息内的检查点--prompt-cache-every)。

## Wikitext KLD

模型精度页上的 KLD 与 PPL 数字来自 wikitext KLD：对着 llama.cpp KL 散度基的 wikitext-2。
[质量套件](quality-suite.md)是测量模型质量的首选方法，而 wikitext KLD 仍对快速检查
与复现那些数字有效。

### 门槛

`basalt-bench --kld --kld-base FILE` 运行门槛。`tools/ppl_gate.py` 对已构建的引擎离线运行它（[命令](#复现参考)）。

- **文本：** 512 token 块的 wikitext-2。每块的前 256 个 token 被 prefill。
- **被打分的行：** 256 到 510，经解码路径、在 `--kld-t` token（默认 3）的验证窗口中。窗口的 token 是
  参考文本，所以草稿器的输出不使用。
- **参考：** 一个 llama.cpp KL 散度基文件（`--kl-divergence-base`）。
- **KLD** 是完整词表上的 KL(base || test)、从 fp32 log-softmax、在双精度中求和。对数概率 -16 或
  更低的基项被跳过，一个极小的低估。
- **报告的：** PPL、平均 KLD（表还给出中位数与 p99）与 top-1 一致。
- **长度：** 快速检查用 20 块。数值改动需要 100。
- **覆盖：** 256-token 的 prefill 半跑运行每个模型的提示词路径到这个长度：Flash-Next 是 MMQ，它的 FP4 提示词路径
  （从 1,024-token 块起使用）与跨卡的拆分提示词门槛达不到；那些单独测量
  （[Flash-Next prefill](qwen38-flash-next.md#prefill)）。Inkling 2 Mini 的半跑运行它的 FP4 专家。
- **确定性：** 一个构建的两次运行逐行相符，层级钉住时（见[贪心一致](#贪心一致)）。
- **批量槽：** `tools/ppl_gate.py --parallel N` 在批量槽里一次给 N 块打分（带 `--max-running N` 的一波
  `BGEN` 请求）。得到 `BWAIT` 的请求在已准入的槽跑完后按提交顺序重试。整轮等待、五分钟没有准入或槽
  完成、或分数缺失或重复都会让运行失败。每块在 `rows.tsv` 里必须覆盖与单独运行相同的位置，每趟一次。
  只有 `ppl=K` 行标明它们的块。`score=N` 用单独的 `GEN`。批量槽在写任何文本或二进制行之前拒绝它。
- **配对报告：** `tools/concurrent_kld.py suite OUT.json` 写出固定窗口清单（bench 夹具加退化对照、
  按种子确定），`concurrent_kld.py report --base DIR --arm NAME=DIR` 把每臂的 `rows.tsv` 对着基运行
  在它们的公共行上配对总结（配对行数、平均配对 |ΔKLD|、相同行百分比，附在每臂自己的摘要旁）。
  重复的趟按顺序配对。报告与 `ppl_gate.py --diff` 在一对有不同的目标 token 或不同的参考时停止。

### BF16 参考

每个分数都对着 BF16 里的原始模型：

| 模型 | 基 | 基 PPL |
| --- | --- | --- |
| Qwen3.8-Flash-Next | unsloth 的 BF16 GGUF 经 `llama-perplexity`（llama.cpp commit 436f6f89e）、100 个 512 块、`-b 8192 -ub 8192` | 3.2749（被打分行上 3.2733） |
| DeepSeek-V4.1-Flash | 用 `convert_hf_to_gguf --outtype bf16` 制作的 BF16 GGUF（llama.cpp 330f0189）、wikitext-2、100 个 512 块 | 2.7394（从存储的行 2.7314） |
| Qwen3.8-27B | unsloth 的 BF16 GGUF 经 `llama-perplexity`（llama.cpp 5676dfbe）、wikitext-2、100 个 512 块、`-b 8192 -ub 8192` | 6.7437（被打分行上 6.7411） |
| Hy4-flash | 腾讯的 BF16 检查点转成 BF16 GGUF（llama.cpp 0a054d0b0）、经 `llama-perplexity`、llama.cpp 移植的 Engram 门范数 epsilon 设为 FP32 的且 `add_bos_token=true`、wikitext-2、100 个 512 块；`hy4flash-bf16-base.kld` | 18.416（25,500 被打分行上） |
| Inkling 2 Mini | 官方发布、专家反量化为 BF16（没有 BF16 检查点；发布带 NVFP4 与 MXFP8 专家）：`convert_hf_to_gguf --outtype bf16` 的 BF16 GGUF（llama.cpp 29b52d398）、经 `llama-perplexity`、wikitext-2、100 个 512 块、`-b 8192 -ub 8192`；`inkling2-bf16-base.kld`。不能与其他模型的真 BF16 基比较 | 7.0714 |
| GLM-5.3-Flash | unsloth 的 BF16 GGUF（14 分片、597.6 GiB）经 `llama-perplexity`、wikitext-2、100 个 512 块、`-c 512 -b 2048 -ub 2048 -ngl 2 --n-cpu-moe 99`：597.6 GiB 的权重既放不进 16 GB 卡也放不进 128 GB 主机 RAM，所以它们以 3.2 tok/s 从 NVMe 调页、运行花 4 h 31 m；`glm5-bf16-base.kld`（[yomgui1/GLM-5.3-Flash-Basalt](https://huggingface.co/yomgui1/GLM-5.3-Flash-Basalt)）、sha256 `374d93d6e2719f2de50cfb0076d2c040f9039f1ad6fb0e029cf8bc073f98de48` | 3.2276（被打分行上 3.2260） |
| ERNIE-5.5-Flash | 百度发布官方 BF16 检查点（`baidu/ERNIE-5.5-Flash-Preview-BF16`、约 560 GB）；wikitext-2 100 块的 BF16 KLD 基需要放得下检查点的机器 | 无 |

官方 Flash-Next 包在它们的
[Hugging Face 卡](https://huggingface.co/jesdga/Qwen3.8-Flash-Next-Basalt#quality)上对着 Flash-Next 基打分。那个门槛是 100 块、T 3、int8 KV、驻留
专家与层级钉住、在一块 400 W 的 RTX 5090 与一块 180 W 的 RTX 5060 Ti 上。

基作为 Hugging Face 上的 [basalt-kld-bases](https://huggingface.co/datasets/jesdga/basalt-kld-bases) 数据集发布、
带校验和：把一个传给 `basalt-bench --kld --kld-base FILE` 就给一个构建或自转换的包打分。

量化的基不是参考。llama.cpp 的 Q8_0 GGUF 加上它自己的舍入，所以每个包对着 Q8_0 基比对着 BF16 读高
0.003 到 0.010 KLD（见 [Flash-Next](qwen38-flash-next.md#摘要)）。

### 复现参考

Flash-Next 基（模型放不进 RAM 与显存，所以专家从磁盘流式传输）：

```sh
llama-perplexity -m Qwen3.8-Flash-Next-BF16-00001-of-00008.gguf -f wikitext-2-raw/wiki.test.raw \
    --kl-divergence-base flashnext-bf16-base.kld -c 512 -b 8192 -ub 8192 --chunks 100 -ngl 99 --n-cpu-moe 99 -t 16
```

用同样的命令加 `-m PACK.gguf --kl-divergence` 对着它给一个包打分。