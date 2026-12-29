# Hy4.1-flash 精度

> 译自 [docs/precision/hy41-flash.md](../../docs/precision/hy41-flash.md)｜基线 commit `d5f512f9f`（2026-12-30 随上游 main 重译）｜2026-12-26 译｜[索引与约定](../INDEX.md)

Hy4.1-flash 如何对着它的 BF16 参考比较。指南：[Hy4.1-flash](../models/hy41-flash.md)。每个阶段在哪里舍入与
缓存行布局与 [Hy4-flash](hy4-flash.md) 共享。数字用 [wikitext KLD](quality.md#wikitext-kld)。

## 对 BF16 参考

用[标准包](../models/hy41-flash.md#从-bf16-转换)配合[Hy4.1 BF16 参考](https://huggingface.co/datasets/jabbatheduck/basalt-kld/tree/a9683535040db0329dc217f9b307b1bec4125136)。
[Hy4-flash 的结果](hy4-flash.md#对-bf16-参考)用的是另一个。

```sh
hf download jabbatheduck/basalt-kld hy41flash-bf16-base.kld hy41flash-bf16-base.kld.sha256 \
    --type dataset --revision a9683535040db0329dc217f9b307b1bec4125136 --local-dir .
sha256sum -c hy41flash-bf16-base.kld.sha256
bin/basalt-bench --model Hy4.1-flash-Q6_K-Q5_K.basalt --gpu 0,1 --gpu-mode peer \
    --kld 100 --kld-t 1 --kld-base hy41flash-bf16-base.kld --logs hy41-kld \
    -- --pool-workers 20 --peer-reserve-mib 1536
```

RTX 5090 与 RTX 5060 Ti 用了自动 peer 放置与 20 个 CPU worker。加载了五层的 BF16
草稿器。打分在 100 个 512 token 的块上每步用一个 teacher-forced token
（25,500 个预测）。这些结果测的是目标。专家放置随包尺寸变化。

| 被路由专家 | 引擎 | 加载的权重 | Top-1 | KLD 均值 | 中位 | p99 | PPL |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 41 Q6_K | `f1b3a4c4e` | 122.1 GiB | 89.39% | 0.14432 | 0.01294 | 2.7655 | 32.4719 |
| **17 Q6_K (17–33), 24 Q5_K (standard)** | `b39626760` | 111.3 GiB | **89.32%** | **0.15431** | 0.01399 | 2.9473 | 32.4142 |
| 41 Q5_K | `b39626760` | 103.7 GiB | 88.55% | 0.16255 | 0.01567 | 2.9064 | 32.3068 |
| 33 Q6_K, 8 NVFP4 | `f1b3a4c4e` | 115.1 GiB | 88.86% | 0.17103 | 0.01499 | 3.3309 | 32.4654 |
| 25 Q6_K, 16 NVFP4 | `f1b3a4c4e` | 108.2 GiB | 88.17% | 0.17364 | 0.01766 | 3.2073 | 32.4336 |
| 41 NVFP4 | `3f3ba3da0` | 86.4 GiB | 85.97% | 0.22734 | 0.02861 | 3.8803 | 32.6976 |

标准包匹配了 22,776 个 BF16 选择、全 Q6_K 匹配了 22,795 个。对着全 Q6_K，在第 9–16 层
用 NVFP4 省了 7 GiB 但丢了 136 个匹配。25 层实验在第 1–8 与 17–33 层用 Q6_K。
全 Q6_K 在 5090 上保持 3,608 个 GPU 副本、在 peer 上 697 个专家，NVFP4 为
5,289 与 1,107。转换只改变了被路由专家的精度。

标准包在 top-1 上留在与全 Q6_K（`--experts-q5k none`）的噪声内、但在平均 KLD 上不在。它的
速度介于全 Q6_K 与全 Q5_K 之间。每一行减去第二个包，带一个来自 2,000 次整块
自助采样（seed 0）的配对标准误。Q6_K 的分数来自表中较旧的引擎。

| 比较 | Top-1 变化（百分点） | KLD 均值变化 |
| --- | ---: | ---: |
| Mix minus Q6_K | −0.07 ± 0.18 | +0.00999 ± 0.00437 |
| Q5_K minus Q6_K | −0.84 ± 0.19 | +0.01823 ± 0.00426 |
| Mix minus Q5_K | +0.76 ± 0.21 | −0.00824 ± 0.00354 |

层范围来自上面的 NVFP4 混合，是唯一测过的 Q6_K 与 Q5_K 拆分。

存下的行的参考 PPL 是 31.7396。原来的 BF16 运行报告 32.7118，那是在 dump
把低于每行最大值 16 以上的 logits 钳制、并把它们编码为 16 位整数之前。

### 一块卡上的 NVFP4 与 Q6_K

上面两个包的第二次运行、用同样的命令、参考与引擎设置，在一块单独的 RTX 5090 上、
无 peer 卡、加载草稿器。它用引擎 `c7d05afe2` 与 `main` 合并。Q6_K 包以 Q6_K 持有
每个专家，如 `--experts-q5k none` 构建它的那样。那次运行期间另一个程序持有
32 GiB RAM，所以每层 512 个 Q6_K 专家中的 100 个留在盘上。NVFP4 运行把每个
专家保持在 RAM 或卡上。NVFP4 包来自检查点、带 `--nvfp4`。

| 被路由专家 | KV | Top-1 | KLD 均值 | 中位 | p99 | PPL |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| 41 Q6_K | FP16 | 89.61% | 0.14065 | 0.01254 | 2.6755 | 32.2144 |
| 41 NVFP4 | FP16 | 85.98% | 0.23050 | 0.02938 | 4.0675 | 32.2742 |
| 41 NVFP4 | FP8 | 85.36% | 0.25177 | 0.03129 | 4.1619 | 32.5760 |

FP16 行与上面的 Q6_K 与 NVFP4 行相差在 0.22 百分点内、平均 KLD 在 0.004 内。
NVFP4 包的被路由专家与 BF16 权重差 8.1% 的相对 L2 误差（第 29 层、专家 0、255
与 511）；那个数字不按输出为包排名。

## 放置检查

这是一个较短的 WikiText-2 检查，一块卡对 peer 模式、在 `86b32e230f` 上。两次运行
对上面的 Hy4.1 BF16 参考给前 20 个块中同样的 5,100 个预测打分。FP16 KV、
15 个 worker 与 3,444 个主专家副本被固定。peer 模式在 RTX 5060 Ti 上多了
861 个副本。功耗上限是 RTX 5090 上 475 W、RTX 5060 Ti 上 180 W。两次运行都
没有把专家溢到磁盘。

| 放置 | Top-1 匹配 | Top-1 | KLD 均值 | PPL / BF16 |
| --- | ---: | ---: | ---: | ---: |
| RTX 5090 | 4,535 | 88.92% | 0.16228 | 1.02466 |
| RTX 5090 + RTX 5060 Ti | 4,553 | 89.27% | 0.14744 | 1.03889 |
| Peer minus one card ± paired SE | +18 | +0.35 ± 0.42 pp | −0.01483 ± 0.01083 | +0.01424 ± 0.01685 |

误差用 2,000 次整块的配对自助抽取。peer 运行更常与 BF16 的首位选择一致、
并降低了平均 KLD，而它的 PPL 比上升了。top-1 与 PPL 的差别小于一个
标准误。这些数字不取代上面的 100 块比较或 BF16 对话套件。

```sh
for mode in solo peer; do
    if [ "$mode" = solo ]; then set -- --gpu 0; else set -- --gpu 0,1 --gpu-mode peer; fi
    bin/basalt-bench --model models/Hy4.1-flash-Q6_K.basalt "$@" --kld 20 --kld-t 1 \
        --kld-base hy41flash-bf16-base.kld --logs "wiki-$mode" -o json -- \
        --pool-workers 15 --kv fp16 --diag-tier-frozen --expert-cache 3444 || exit 1
done
```

## 缓存精度

FP16 仍是默认。INT8 每个稀疏行省 448 字节、在同样的 25,500 个 WikiText-2 预测上
丢了 84 个 top-1 匹配。FP8 省 496 字节、丢了 183 个匹配。窗口层保持
它们的 FP16 环。这些测量自始至终用同样的 Q6_K 权重。

| KV | 引擎 | 匹配 | Top-1 | KLD 均值 | p99 KLD | PPL / 基 |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| FP16 | `f1b3a4c4e` | 22,795 | 89.39% | 0.14432 | 2.7655 | 1.02307 |
| INT8 | `7fe22d3af` | 22,711 | 89.06% | 0.16250 | 3.2598 | 1.02349 |
| FP8 | `6f03950e3` | 22,612 | 88.67% | 0.16968 | 3.3533 | 1.02347 |
| NVFP4 | `7fe22d3af` | 22,265 | 87.31% | 0.20445 | 3.8040 | 0.99148 |

下面每个差值减去 FP16。不确定度是一个来自 2,000 次整块自助采样
（seed 0）的配对标准误。

| KV | Top-1 变化（百分点） | KLD 均值变化 | PPL 比变化 |
| --- | ---: | ---: | ---: |
| INT8 | −0.33 ± 0.26 | +0.01818 ± 0.00809 | +0.00042 ± 0.00824 |
| FP8 | −0.72 ± 0.27 | +0.02536 ± 0.00874 | +0.00040 ± 0.00804 |
| NVFP4 | −2.08 ± 0.24 | +0.06013 ± 0.00819 | −0.03159 ± 0.00946 |

带 Q5_K 专家的包上的 INT8，在 `b39626760` 自动放置下，对着同包的 FP16：

| 被路由专家 | INT8 top-1 | INT8 平均 KLD | Top-1 变化 | KLD 均值变化 |
| --- | ---: | ---: | ---: | ---: |
| 17 Q6_K (17–33), 24 Q5_K | 88.79% | 0.16814 | −0.53 ± 0.24 | +0.01383 ± 0.00692 |
| 41 Q5_K | 88.11% | 0.17295 | −0.44 ± 0.22 | +0.01040 ± 0.00751 |

NVFP4 每个稀疏行省 736 字节但丢了 530 个 top-1 匹配。它更低的 PPL 反映
记下的下一个 token 的似然。在 FP16 给记下的 token 负对数似然高于 10 的
2,835 个预测上，NVFP4 把负对数似然总量降低了 917.32。它在其余 22,665 个
预测上把总量提高了 117.49。这个拆分用 FP16 的结果选择分组。
它只描述这个样本。

要复现，用上面的 Q6_K 命令配单独的日志目录。在 `--` 之后传 `--kv MODE`
与 `--expert-cache 3608`，MODE 用小写的格式名。FP16 运行用了自动定尺寸，
它给出的每层计数与显式压缩运行相同。全部以 697 个 peer 专家开始并
允许晋升。配对前在两个 `rows.tsv` 文件里检查块、位置、目标、参考 NLL
与参考首位选择。这些检查覆盖短分块。长上下文检索需要单独测试。

## DFly2.1 的稀疏缓存计时

在 475 W 的 RTX 5090 上，`795df0e85` 的 `hy4flash_kernels_parity` 给 200 次调用
计时、带 32 个头与 2,048 个选中的单元。每个条目给每次注意力调用的微秒数
与有效 GB/s，跨头与查询把每个唯一缓存行只计一次。压缩的行省了容量、
但在这个测试里读取与解码更慢。

| KV | 一次查询（µs、GB/s） | 两次查询（µs、GB/s） | 六次查询（µs、GB/s） |
| --- | ---: | ---: | ---: |
| FP16 | 15.97, 148 | 27.56, 86 | 46.84, 50 |
| INT8 | 16.79, 86 | 28.38, 51 | 49.44, 29 |
| FP8 | 17.15, 78 | 27.62, 49 | 48.60, 28 |
| NVFP4 | 17.46, 49 | 28.55, 30 | 51.34, 17 |

`7fe22d3af` 的端到端运行加了一块 180 W 的 RTX 5060 Ti、带 861 个 peer
专家。每个进程用了 3,731 个主副本与活动的晋升。每次运行用一个
全新的日志目录。FP16 行夹着一个单独的调度实验。生成的长度与
接受的草稿有变化，所以单个压缩运行不确立吞吐收益。

```sh
bin/basalt-bench --model Hy4.1-flash-Q6_K.basalt --gpu 0,1 --gpu-mode peer \
    -t conv,prose --spec 8 --seed 1 --logs run-int8 -o json -- --suffix-draft 0 \
    --pool-workers 15 --peer-reserve-mib 768 --vram-reserve-mib 768 --kv int8 --expert-cache 3731
```

| KV | 对话 tok/s | ms/窗口 | 趟/s | 散文 tok/s | ms/窗口 | 趟/s |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| FP16 run 1 | 51.01 | 35.65 | 28.05 | 56.68 | 26.80 | 37.31 |
| FP16 run 2 | 49.18 | 36.08 | 27.71 | 53.87 | 26.68 | 37.49 |
| INT8 | 49.07 | 35.70 | 28.01 | 54.29 | 27.23 | 36.72 |
| FP8 | 48.82 | 37.41 | 26.73 | 52.92 | 26.40 | 37.88 |
| NVFP4 | 50.72 | 37.55 | 26.63 | 55.25 | 26.78 | 37.34 |

## 长上下文下检查 DFly2.1

先比较贪心 token ID。提示词用一个空格分隔 token ID 的文件，选一个加载草稿器
时**放得下**的缓存计数。Q6_K 冒烟测试在一块 RTX 5090（475 W）上用了
3,526 个副本。

```sh
for t in 0 8; do
    CUDA_VISIBLE_DEVICES=0 bin/basalt --model Hy4.1-flash-Q6_K.basalt --tokens-file "$PROMPT" \
        --max-context 16384 --max-new 256 --greedy --spec "$t" --suffix-draft 0 \
        --expert-cache 3526 --diag-tier-frozen > "tokens-$t.log" 2>&1 || exit 1
    grep '^T ' "tokens-$t.log" > "tokens-$t.ids" || exit 1
done
diff -u tokens-0.ids tokens-8.ids
```

检查两个日志里的每层副本计数。`--diag-tier-frozen` 在放置后停止晋升。
CLI 的 `--diag-logits` 强制单行解码，所以把它加进两个命令都会禁用
测试的草稿一侧。

Q6_K 在 `f1b3a4c4eb` 上，前 4,108 与 14,163 个 WikiText-2 token 各给出
256 个相同的贪心选择、带 3,526 个冻结副本。带 Q4_0 与 Q8_0 草稿器的
标准包在两个长度上同样、带 3,700 个副本。对 Q6_K，一个单独的
诊断构建在草稿启用时为每个接受的行复制 logits。全部 120,832 个 FP32
值在两个长度的每个输出行上逐位匹配。

NVFP4 变体在 `f1b3a4c4eb` 上，4,108 与 14,163 token 的 WikiText-2 前缀
都在匹配的放置下给出 256 个相同的选择。两次运行都禁用草稿时，
把容量从 5,289 提到 5,699 分别改动了从零起的第 2 与第 8 行的
logits。两个前缀都在第 10 行改了它们的首个贪心选择。

## STQ-Trellis (`PAIR1` v8) 包

[Hugging Face](https://huggingface.co/florian862-art/Hy4.1-flash-STQ-Basalt) 上的社区
STQ-Trellis 包用 Hessian 校准的 STQ-Trellis（`PAIR1` v8）编码，把全部 41 × 512 个被路由专家
直接量化、来自 `tencent/Hy4.1-flash` 的 BF16 检查点
（`e08355106a4203e212bc512c809912a28d2509ff`），保持 Q8_0 / BF16 稠密主干、SigLIP2
视觉塔、E4M3 Engram 表（`59.01 GiB`、默认经 `--ple-io direct` 按行读取）
与 DFly2.1 草稿器完好。

对着同一个 BF16 WikiText-2 参考测（`hy41flash-bf16-base.kld`、修订
`a9683535040db0329dc217f9b307b1bec4125136`、基 PPL `31.7396`、100 块 / 25,500 个预测、
`T 1`、`--kv fp16`），在 `split` 模式的两块 RTX PRO 6000 Blackwell 卡上、带 `--ple-io ram`
（100% 显存驻留、0% CPU 兜底、DFly2.1 加载；因此放置与上面的 RTX 5090 + RTX 5060 Ti
peer 运行不同）：

| 包（SHA-256 前缀） | 平均 bpw | 磁盘 | 加载（`--ple-io direct`） | Top-1 | KLD 均值 | 中位 | p99 | PPL |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `Hy4.1-Flash-STQ-4.000bpw-exp.basalt` (`fc8a68ba`) | 4.000 | 139.57 GiB | ~78.2 GiB | 87.36% | 0.19599 | 0.02147 | 3.6763 | 33.3018 |
| `Hy4.1-Flash-STQ-3.500bpw-exp.basalt` (`e493fa3a`) | 3.500 | 130.92 GiB | ~69.5 GiB | 86.32% | 0.22329 | 0.02695 | 3.6531 | 33.1552 |
| `Hy4.1-Flash-STQ-3.000bpw-exp.basalt` (`3b4586ab`) | 3.000 | 122.27 GiB | ~60.9 GiB | 83.79% | 0.28973 | 0.03854 | 4.6259 | 34.2807 |

```sh
bin/basalt-bench --model Hy4.1-Flash-STQ-4.000bpw-exp.basalt --kld 100 --kld-t 1 --kld-base hy41flash-bf16-base.kld \
    -- --kv fp16 --gpu 0,1 --gpu-mode split --ple-io ram
```

同样两块 RTX PRO 6000 卡上 DFly2.1 激活的解码冒烟检查（`basalt-bench --model Hy4.1-Flash-STQ-4.000bpw-exp.basalt -t conv,struct,prose --seed 1 -- --kv fp16 --gpu 0,1 --gpu-mode split --ple-io ram`）：

| 包 | 对话（tok/s、接受 %、草稿长） | 结构化（tok/s、接受 %、草稿长） | 散文（tok/s、接受 %、草稿长） |
| --- | ---: | ---: | ---: |
| `Hy4.1-Flash-STQ-4.000bpw-exp.basalt` | 147 (57.0%, 2.32) | 353 (99.2%, 6.95) | 118 (48.2%, 1.37) |
| `Hy4.1-Flash-STQ-3.500bpw-exp.basalt` | 142 (49.2%, 2.76) | 367 (99.1%, 6.96) | 122 (45.5%, 1.47) |
| `Hy4.1-Flash-STQ-3.000bpw-exp.basalt` | 113 (57.6%, 2.19) | 286 (99.1%, 6.95) | 94 (50.8%, 1.29) |

### 分页驱动上的提示词分块缩减

在分页驱动上，把提示词分块宽度减半以容纳物理显存会执行与 `--diag-rows` 及非分页 `cudaMalloc` 减半相同的多分块循环。在一条 14,336 token 的 WikiText-2 流上（`score=14079`、256 个完整词表 `score_top=0` 行、`--diag-tier-frozen --reproducible`），`e5ae586d5d` 上自动缩减的 `4,096` 行（`--expert-cache 5740`）与 `8,192` 行（`--expert-cache 4920`）路径与基线 `ad2b9db880`（带 `--diag-rows 4096` 与 `--diag-rows 8192`）逐位匹配（`256/256` top-1、全部 30.9M 条目上 `0.000000e+00` 的平均 KL 与最大绝对 logprob 差）。

因为 `hy41flash-bf16-base.kld` 用 512 token 分块（257 token 提示词、它们总是各自装得进显存），配对的 BF16 检查在 `Hy4.1-Flash-STQ-3.500bpw-exp.basalt`（`e493fa3a`）上以相同放置（`5,330` 显存槽 = `130` 家 / `240` RAM / `142` 文件 = `5,822` 溢出、`--kv fp8`、`--vram-reserve-mib 1536`、`--resident-budget-gib 32`、`--gpu 0`、参考 `hy41flash-bf16-base.kld` rev `a9683535040db0329dc217f9b307b1bec4125136`、SHA-256 `39cf1147c0f7f54b4ce370c27a9974af1681c9c24d01cabb1598cc8495c0c2bf`、基 PPL `31.7396`、100 块 / 25,500 预测、`T=1`）对照单分块 prefill 演练了一个 4 路分块拆分（`--diag-rows 64`、257 -> 64 行分块）：

| 提示词路径 | 匹配 | Top-1 | KLD 均值 | 中位 | p99 | PPL / BF16 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 基线 `ad2b9db880`（单个 257 行分块） | 21,981 | 86.20% ± 0.42% | 0.23879 ± 0.01483 | 0.02753 | 4.0941 | 1.03613 ± 0.01134 |
| 候选 `e5ae586d5d`（`--diag-rows 64` 分块） | 21,932 | 86.01% ± 0.42% | 0.24090 ± 0.01502 | 0.02773 | 4.2153 | 1.03488 ± 0.01280 |
| 分块减单分块 ± 配对标准误 | −49 | −0.19 ± 0.16 pp | +0.00210 ± 0.00444 | +0.00020 | +0.1212 | −0.00125 ± 0.00830 |

不确定度是一个来自 2,000 次整块的配对自助抽取的标准误（seed 0；95% CI：top-1 `[-0.50, +0.13]` pp、KLD 均值 `[-0.00618, +0.01112]`、PPL 比 `[-0.01756, +0.01439]`）。KLD 均值（`+0.47 SE`）与 PPL 比（`−0.15 SE`）留在一个配对标准误内、且所有 95% CI 都包含零。

### 溢出模式的 RAM 命中暂存（`fetch_spill_hits`）

STQ 包把专家溢到磁盘时（`file > 0`），把就绪的 RAM 命中经总线暂存进不可逐出的取回暂存会把这些被路由专家从 CPU 执行移到 GPU 执行（`0.0% -> 16.1%` 总线拷贝、CPU 份额 `27.4% -> 11.6%`），这改变了浮点累加顺序。

在 `Hy4.1-Flash-STQ-3.500bpw-exp.basalt`（`e493fa3a`）上对着同样的 BF16 WikiText-2 参考（`hy41flash-bf16-base.kld`、rev `a9683535040db0329dc217f9b307b1bec4125136`、SHA-256 `39cf1147c0f7f54b4ce370c27a9974af1681c9c24d01cabb1598cc8495c0c2bf`、基 PPL `31.7396`、100 块 / 25,500 预测、`T=1`、`--kv fp8`、`--expert-cache 5330`、`--resident-budget-gib 32`、`--vram-reserve-mib 1536`、`--gpu 0`、两次运行都有 `2.8%` 文件查找的活跃 SSD 溢出）的配对检查：

| 构建 | 总线拷贝 | 匹配 | Top-1 | KLD 均值 | 中位 | p99 | PPL / BF16 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 基线（`ad2b9db880`、溢出期间仅 CPU） | 0.0% | 21,981 | 86.20% ± 0.42% | 0.23879 ± 0.01483 | 0.02753 | 4.0941 | 1.03613 ± 0.01134 |
| 候选（`b83bb0d9ad`、`fetch_spill_hits`） | 16.1% | 21,968 | 86.15% ± 0.41% | 0.24236 ± 0.01526 | 0.02749 | 4.2303 | 1.03683 ± 0.01168 |
| 候选减基线 ± 配对标准误 | +16.1 pp | −13 | −0.05 ± 0.18 pp | +0.00357 ± 0.00364 | −0.00004 | +0.1362 | +0.00070 ± 0.00401 |

不确定度是一个来自 2,000 次整块的配对自助抽取的标准误（seed 0；95% CI：top-1 `[-0.42, +0.29]` pp、KLD 均值 `[-0.00379, +0.01032]`、PPL 比 `[-0.00673, +0.00884]`）。top-1 一致率、KLD 均值与 PPL 比都留在基线的一个配对标准误内。

### STQ 提示词预填充与 peer 执行

全 STQ 提示词分块在 `--max-context 262144` 之上与之下使用同样的 16K/32K 分块阶梯（8K 上限只适用于 NVFP4 层）。在 `--gpu-mode peer` 下，`StqPeerPrefill` 用 `exl3_expert_grouped_v8` 批处理 peer 驻留的小专家（`<= 24` 行）、让更大的专家走与主卡相同的 FP16 反量化 GEMM 路径、并经加权和返回 FP32 输出（直接 P2P 不可用时经双缓冲钉住主机内存暂存）。主卡与 peer/split 的 STQ FP16 专家 GEMM 都经 `cublasLtMatmul`（`stq_gemm_lt.{hpp,cpp}`）执行、带显式零工作区（`split-K = 1`、`REDUCTION_SCHEME = NONE`）、匹配子分块切片（`std::min(kStqChunkRows, sp->chunk_rows())`），且每桶的 `cublasLtMatmulAlgo_t` 在主卡上于单个 `algoId` 族内只选一次、并在两卡上经 `cublasLtMatmulAlgoCheck` 检查（`StqPeerTuner` 在 `--reproducible` 下禁用）。

- **配对的 WikiText-2 检查（`hy41flash-bf16-base.kld`、100 块 / 25,500 预测、`T 1`、`--kv fp16`）：** 在一个不对称 peer 配置上（RTX 5090 + RTX 5060 Ti、匹配的 `4,920` 主卡槽与 `1,025` peer 专家、零溢出），在 `cublasLt` 钉住修复之前在卡间移动专家移动了 K 归约顺序而没有移动质量：KLD 均值 `−0.00217 ± 0.00449`、top-1 `+0.071 ± 0.158` 百分点、PPL/BF16 `−0.00179 ± 0.00674`（都在 1 个配对自助标准误内）。
- **长提示词、peer 调参器与分块预算不变性（`Hy4.1-Flash-STQ-4.000bpw-exp.basalt`、`14,151` token 提示词、`256` 贪心 token、两块 RTX 5070 Ti、CUDA 13.1、匹配放置）：** 带钉住的零工作区 `cublasLtMatmul`，`peer`（`--kv int8`、`1,271` 主卡副本 + `4,100` peer 专家）在 `--max-context 262144`（`--reproducible`）、`--max-context 524288`（`--reproducible`）与 `StqPeerTuner` 活动的 `--max-context 524288`（`23,742` 专家行 / `213` 专家在卡间移动）下产生 **0 / 30,932,992** 个不同的 logit 浮点（`sha256` `69a4c460f7b48678`、`256 / 256` 相同贪心 token），逐位匹配 `98e36aad2`。`split`（`--kv fp16`、匹配的 `191 + 118` 副本/层）在 `--max-context 262144` 与 `524288` 之间同样产生 **0 / 30,932,992** 个不同的 logit 浮点（`sha256` `964fbec439224031`）。独立的多 GPU `stq_gemm_lt` 检查确认在 `N = 1..2048`、跨 GPU 执行、`600` 对 `256+256+88` 切片与并发双线程派发下 0 个不同的位，且同会话 ABBA 吞吐量对 `98e36aad2` 持平（`pp65536` `2,055.0 → 2,053.5` t/s、`−0.07%`；`pp16384` `2,037.6 → 2,033.8` t/s、`−0.19%`；`conv` 在 `300 W` 下 `63.26 → 62.11` ms/窗口）。SM 数不同的验证（如 CUDA 13.3 上的 RTX 5090 + RTX 5060 Ti）需要在异构硬件上测试。