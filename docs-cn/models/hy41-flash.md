# Hy4.1-flash

> 译自 [docs/models/hy41-flash.md](../../docs/models/hy41-flash.md)｜基线 commit `d5f512f9f`（2026-12-30 随上游 main 重译）｜2026-12-26 译｜[索引与约定](../INDEX.md)

腾讯的 Hy4.1-flash（`tencent/Hy4.1-flash`）运行在 `hy4flash` 架构上。它的架构、内存、卡、槽
与工具同 [Hy4-flash](hy4-flash.md) 一样工作。本页覆盖不同的部分：包、DFly2.1 草稿器与思考档位。

- [精度](../precision/hy41-flash.md)：对 BF16 的质量、KV 缓存格式与长上下文检查。
- [速度](#速度)：一块与两块卡上的解码与提示词读取。

## 选择包

放不进显存的专家从系统 RAM 运行，那更慢。NVFP4 放得下你的卡时，它避开了那一点。若专家
用哪个包都从 RAM 运行，标准包保持更多质量。

| 你的机器 | 包 | 转换选项 / 来源 | 加载的权重 | 对 BF16 的 Top-1 |
| --- | --- | --- | ---: | ---: |
| One 96 GB card (more context headroom) or 96–128 GB RAM + smaller cards | [STQ-Trellis 4.000 bpw](#社区-stq-包) | [Hugging Face](https://huggingface.co/florian862-art/Hy4.1-flash-STQ-Basalt) | about 78.2 GiB | 87.36% |
| One 96 GB card (more context headroom) or 96 GB RAM + smaller cards | [STQ-Trellis 3.500 bpw](#社区-stq-包) | [Hugging Face](https://huggingface.co/florian862-art/Hy4.1-flash-STQ-Basalt) | about 69.5 GiB | 86.32% |
| One 96 GB card (maximum context headroom) or 64–96 GB RAM + smaller cards | [STQ-Trellis 3.000 bpw](#社区-stq-包) | [Hugging Face](https://huggingface.co/florian862-art/Hy4.1-flash-STQ-Basalt) | about 60.9 GiB | 83.79% |
| One 96 GB card | NVFP4 | `--nvfp4` | about 85.4 GiB | 85.97% |
| Smaller cards with the experts mostly in RAM | Q6_K and Q5_K (standard) | none | 110.3 GiB | 89.32% |

标准包装不下一块 96 GB 卡，所以它的一部分专家在那里会从 RAM 运行。用 NVFP4，一块 RTX PRO 6000
在 8K 上下文下[装下了每个专家](https://github.com/jesdga95/basalt/pull/4492#issuecomment-8042188543)，
用的是一个改动过的 Hy4.1-flash 的包。更长的上下文从专家拿走显存。社区 STQ-Trellis 包在 96 GB
卡上留下额外的显存余量（并在较小 GPU 的主机上把活动 RAM + 显存保持得更低），同时在
[WikiText-2 检查](../precision/hy41-flash.md#stq-trellis-pair1-v8-包)里打出比 NVFP4 更高的
top-1 一致。NVFP4 在较小卡上也是比 Q6_K/Q5_K 更快的选择，代价是[与 BF16 更低的一致](../precision/hy41-flash.md#对-bf16-参考)。
NVFP4 的尺寸是它实测的 86.4 GiB 减去[更小的草稿器](#草稿)省下的。两种包的长上下文解码速度都未实测。

NVFP4 包在 [Hugging Face](https://huggingface.co/jesdga/Hy4.1-flash-Basalt) 上。标准包[从 BF16](#从-bf16-转换)构建。

```sh
hf download jesdga/Hy4.1-flash-Basalt Hy4.1-flash-NVFP4.basalt --local-dir models
```

### 社区 STQ 包

STQ-Trellis（`PAIR1`、`experts.layout` v8）包把 41 × 512 个被路由专家逐个单独量化——经
Hadamard 旋转 tile 的 Hessian 校准网格编码——直接来自
[腾讯的 BF16 检查点](https://huggingface.co/tencent/Hy4.1-flash/tree/e08355106a4203e212bc512c809912a28d2509ff)。
稠密主干（Q8_0 / BF16）、E4M3 Engram 表（`59.01 GiB`、留在文件里、默认经
`--ple-io direct` 按行读取）、SigLIP2 视觉塔与 DFly2.1 草稿器保持发布的样子。发布于
[Hugging Face](https://huggingface.co/florian862-art/Hy4.1-flash-STQ-Basalt)
（[精度](../precision/hy41-flash.md#stq-trellis-pair1-v8-包)）：

| 包 | 被路由专家平均 bpw | 被路由专家 | 磁盘 | 加载（`--ple-io direct`） | 系统 RAM |
| --- | ---: | ---: | ---: | ---: | --- |
| `Hy4.1-Flash-STQ-4.000bpw-exp.basalt` | 4.000 | 69.55 GiB | 139.57 GiB | ~78.2 GiB (`137.2 GiB` with `--ple-io ram`) | 96 to 128 GB (or 1× 96 GB VRAM) |
| `Hy4.1-Flash-STQ-3.500bpw-exp.basalt` | 3.500 | 60.90 GiB | 130.92 GiB | ~69.5 GiB (`128.5 GiB` with `--ple-io ram`) | 96 GB (or 1× 96 GB VRAM) |
| `Hy4.1-Flash-STQ-3.000bpw-exp.basalt` | 3.000 | 52.25 GiB | 122.27 GiB | ~60.9 GiB (`119.9 GiB` with `--ple-io ram`) | 64 to 96 GB (or 1× 96 GB VRAM) |

SHA-256 校验和：
- `Hy4.1-Flash-STQ-4.000bpw-exp.basalt`: `fc8a68baeb5908e95226367b7f31e92d17c5c2efb420d5bcde4eefb9ac0f8178`
- `Hy4.1-Flash-STQ-3.500bpw-exp.basalt`: `e493fa3a3b9baebdf66f2e29f95cc6f5595b778b48ee90e6e1f8969e5b7b73f1`
- `Hy4.1-Flash-STQ-3.000bpw-exp.basalt`: `3b4586ab65f61f8952434ae34e5720f5a1eae97e5207e3a3f81298081285bf10`

```sh
hf download florian862-art/Hy4.1-flash-STQ-Basalt \
    Hy4.1-Flash-STQ-4.000bpw-exp.basalt Hy4.1-Flash-STQ-4.000bpw-exp.basalt.sha256 --local-dir models
(cd models && sha256sum -c Hy4.1-Flash-STQ-4.000bpw-exp.basalt.sha256)
```

在一块 GPU、`split` 模式的两块 GPU、或多 GPU `peer` 模式上运行——在 `peer` 上，紧凑的
按专家槽以每个专家自己的尺寸持有它，64 行及以上的提示词分块在主卡旁边经 `StqPeerPrefill` 运行：

```sh
bin/basalt serve models/Hy4.1-Flash-STQ-4.000bpw-exp.basalt
bin/basalt serve models/Hy4.1-Flash-STQ-4.000bpw-exp.basalt --gpu 0,1 --gpu-mode split
bin/basalt serve models/Hy4.1-Flash-STQ-4.000bpw-exp.basalt --gpu 0,1 --gpu-mode peer
```

## 从 BF16 转换

**默认把被路由专家保持在第 17–33 层的 Q6_K、其余 24 个专家层存为 Q5_K。**在一块 RTX 5090
配一块 8 GB 的 RTX 5060 Ti 上，它解码比全 Q6_K 快约 13 至 17%。两者在不同的会话里运行，
且后一个会话里一个包的速度移动了至多 15%。Top-1 一致留在
[噪声之内](../precision/hy41-flash.md#对-bf16-参考)、KLD 略高。稠密投影保持 Q8_0、
Engram 表用 E4M3、DFly2.1 草稿器在文件里保持 BF16。引擎加载时把它舍入为
[Q4_0 与 Q8_0](#草稿)，所以它不需要转换选项。标准包在磁盘上约占 172.8 GiB、
加载 110.3 GiB 权重。在 [WikiText-2 比较](../precision/hy41-flash.md#对-bf16-参考)里它加载了
111.3 GiB、带一个 BF16 草稿器。为上下文与工作缓冲留出额外的空间。KV 缓存默认为 FP16。
要更小的稀疏缓存，实验性的 `--kv int8` 在短的 WikiText-2 检查上保持了 88.79% 的 top-1 一致。
`--kv fp8` 与 `--kv nvfp4` 省更多内存、[一致损失更大](../precision/hy41-flash.md#缓存精度)。
图像预处理与编码器运行，但投影器输出未与 BF16 比较过。

从 Basalt 检出里，把 `LLAMA` 设为带 Hy4.1 支持的 llama.cpp 检出（用
`3a4d30417` 测过）。为两个转换器安装 Python 依赖。从
[腾讯的 BF16 张量](https://huggingface.co/tencent/Hy4.1-flash/tree/e08355106a4203e212bc512c809912a28d2509ff)开始。
完整的 BF16 GGUF 另占 409 GiB。有那些输入时跳过下载或 GGUF 导出。

```sh
HF="$PWD/Hy4.1-flash"
hf download tencent/Hy4.1-flash --revision e08355106a4203e212bc512c809912a28d2509ff --local-dir "$HF"
python3 "$LLAMA/convert_hf_to_gguf.py" "$HF" --outtype bf16 --outfile Hy4.1-flash-BF16.gguf
python3 "$LLAMA/convert_hf_to_gguf.py" "$HF" --outtype bf16 --mmproj --outfile mmproj-Hy4.1-flash.gguf
python3 tools/convert/convert.py --gguf Hy4.1-flash-BF16.gguf --hf-dir "$HF" \
    --mmproj mmproj-Hy4.1-flash.gguf --dfly "$HF/model-00132-of-00132.safetensors" \
    --workers 16 --out Hy4.1-flash-Q6_K-Q5_K.basalt
python3 tools/convert/convert.py --verify Hy4.1-flash-Q6_K-Q5_K.basalt --gguf Hy4.1-flash-BF16.gguf \
    --hf-dir "$HF" --workers 16
```

转换器认得 BF16 GGUF 名字或文件名里的 `Hy4.1-flash` 前缀。通用文件名时
传 `--name "Hy4.1-flash Q6_K-Q5_K"`。要只含目标的包时省略 `--dfly`。只要文本时跳过
投影器导出、把 `--mmproj mmproj-Hy4.1-flash.gguf` 换成 `--no-vision`。[NVFP4 包](#选择包)
加 `--nvfp4` 并改动输出与验证两个文件名。单独的 `--dense-q6k` 选项改动 NVFP4 路径上的
稠密投影。全 Q6_K 时加 `--experts-q5k none`。`--experts-q5k LAYERS` 指名其他 Q5_K 层
（`1-41` 为全部）。用哪个都改动输出文件名。要改专家精度时从 BF16 重建。

## 给现有 INT4 包附加 DFly2.1

对于配置描述了一个单独 FP8 草稿器 head 的只含目标的 Hy4.1 INT4 包，改用 BF16
检查点的共享 head 草稿器。把 `HF` 设为 BF16 检查点目录。这会就地改动
包，所以用一个工作副本。保留 undo 目录供回滚。

```sh
python3 tools/convert/convert.py --into Hy4.1-INT4-copy.basalt --undo-dir undo-dfly21 \
  --dfly "$HF/model-00132-of-00132.safetensors" --hf-dir "$HF"
```

转换器比较目标与供体的草稿器设置、允许 head 及其来源不同。它保留原来的
目标配置。独立的 FP8 草稿器 head 仍不受支持。

如果引擎报告缺少校正投影，检查引擎与转换器是否都支持 DFly2.1。包的 `meta` 节里的
`dfly2` 记录应有 `logit_correction_rank` 128 与 `vocab_size` 120832。缺任何一个，就用
带匹配 BF16 分片与配置的目标专用副本重建。保留 `logit_correction.*` 名。DFly2 的
`hidden_correction.*` 用不同的形状，且 DFly2.1 仍需要融合与置信度张量。

## 更小的中间 GGUF

为在两种转换中省中间磁盘空间，BF16 GGUF 可以省略**全部**被路由专家
矩阵、Engram 表、或两者。保留路由器与共享专家。转换与 `--verify` 都把
原始 BF16 检查点作为 `--hf-dir` 传入。Basalt 从融合的 `gate_up_proj` 读每个专家的
gate 与 up 两半、从检查点读配套的 `down_proj`，然后应用与完整 GGUF 相同的舍入。
源文件必须来自同一检查点修订。部分填充的专家集使转换失败。

对钉住的 Hy4.1 检查点，82 个被路由专家张量各占自己的 shard。要准备一个
更小的 GGUF，建一个单独的目录、放进 tokenizer、配置文件与所有 shard 的链接、
除了持有 `model.layers.*.mlp.experts.*` 或 `model.dfly_layers.*` 的那些。给那个
目录一份只列出被链接 shard 的 safetensors 索引副本。保持原始检查点完好。
对那个单独目录运行 llama.cpp 的 `convert_hf_to_gguf.py`、带 `--outtype bf16 --no-ple`。
这使 Engram 元数据留在 GGUF 里。Basalt 按层序从原始检查点读四张 BF16 表。

## 构建 BF16 参考

[WikiText KLD 参考](../precision/quality.md)用第一个例子里的**完整** GGUF。
上面那个更小的 GGUF 需要 Basalt 的检查点读取器、不能独自在 llama.cpp 里运行。
用 llama.cpp `3a4d30417`，检查 dry run 是否为 1,380 个张量（约 438.8 GB），
含 41 组 gate、up 与 down 专家权重以及合并的 Engram 表。用与 Hy4-flash
分开的输出。保持自动 BOS 插入关闭，使每个分块用 Basalt 从基座读的
同一个首 token。

```sh
llama-perplexity -m Hy4.1-flash-BF16.gguf -f wikitext-2-raw/wiki.test.raw --no-escape \
    --kl-divergence-base hy41flash-bf16-base.kld -c 512 -b 2048 -ub 2048 --chunks 100 \
    --override-kv tokenizer.ggml.add_bos_token=bool:false --cpu-moe -ot per_layer_token_embd=CPU \
    --load-mode mmap --no-repack
```

## 草稿

Hy4.1-flash 用 DFly2.1。它从锚起草至多七个 token，带一个八 token 的
验证窗口。带 `--suffix-draft 0` 时，默认窗口对 DFly2.1 仍是八行、
对 DFly2 是六行。用 `--spec 6` 把 DFly2.1 封顶在五个草稿加锚。

草稿策略从被路由专家在显存之外的比例估计一个验证窗口的代价。它在
peer 或 split 模式下数两块卡上的专家槽、并排除稠密层。这使专家
溢到 RAM 时更宽的窗口有更高的起始代价。除非设了 `--reproducible`，
实测窗口时间细化这个估计。

三个门把同一个投影混进前三行。每一步一个为该槽定标的
秩 128 校正在贪心选取前改动词表分数。置信度同时用隐行与
定标后的校正。第一个槽通过置信度检查后，DFly2.1 一起为所有
请求的行打完整词表的分数。它按序应用校正，因为每一个都用
前一个 token。更晚的提前停止跳过剩余的校正。共享的目标 head 保持 Q8_0。

如 DFly2，注意力的 gate 与输出及 MLP 矩阵在加载时舍入为 Q4_0、其余投影
舍入为 Q8_0。KV 展开保持 BF16。草稿器随后占 0.56 GiB 显存、而非 BF16 里的
1.59 GiB，这使解码快了约 7%、接受率没有可测的损失。
目标检查每个草稿，所以草稿器的舍入只影响速度。更早转换的包不需要重建。

## 速度

`basalt-bench -t conv,struct,prose --seed 1`、FP16 KV、DFly2.1 开与 `--suffix-draft 0`，
在一块 RTX 5090 上、或配一块 180 W 的 RTX 5060 Ti 作 `--gpu-mode peer`。tok/s；
一个范围是两次的最低与最高：

| 包 | 卡 | 对话 | 结构化 | 散文 | 提示词读取，16K |
| --- | --- | ---: | ---: | ---: | ---: |
| Q6_K and Q5_K (standard) | RTX 5090 + RTX 5060 Ti 8 GB | 60.8 | 96.7 | 67.5 | not measured |
| NVFP4 | RTX 5090 | 51 to 58 | 95 | 62 to 64 | 3,679 |
| NVFP4 | RTX 5090 + RTX 5060 Ti 16 GB | 87 to 89 | 169 | 87 to 88 | 3,903 |

标准行是 RTX 5090 在 475 W 的四次运行的均值。NVFP4 行来自另一台机器、
RTX 5090 在 400 W 与 121 GiB RAM、引擎 `c7d05afe2`，所以这些包不精确可比。
NVFP4 运行里每个专家都在 RAM 或卡上。120K 时，NVFP4 单卡读 4,691 token/s、
配副卡读 4,199。

## 聊天

发布的 Hy4.1 模板支持 `high`（默认）与 `none`。`low`、`medium`、`xhigh`
与 `max` 渲染为 `high`。在 Hy4 发布版之间切换时从 `/v1/models`
读支持的档位。原来的 Hy4-flash 模板也支持 `max`。