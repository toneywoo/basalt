# DeepSeek 包

> 译自 [docs/model-file/deepseek.md](../../docs/model-file/deepseek.md)｜基线 commit `d5f512f9f`（2026-12-30 随上游 main 重译）｜2026-12-12 译｜[索引与约定](../INDEX.md)

## DeepSeek 包

- `dense`：F32 与 BF16 张量。`gguf`：量化的非专家张量。`experts`：每层的被路由专家。
- `engram`：仅 Engram 表（IQ4_NL 的 144 字节行、Q2_0 的 72、Q4_K 的 144、Q5_K 的 176、Q6_K 的 210，
  NVFP4 包中为 MXFP4 的 136 行，或 MXFP8 的 264 行：类型 43、一个 E8M0 规模然后每 32 值 32 个 E4M3 码），2 MiB 对齐。
- `vision/mmproj`：仅当带 `--mmproj` 构建时存在；引擎与 `basalt-vision --model FILE.basalt` 就地读它。
- `dspark/gguf`：DeepSeek 的 DSpark 草稿器。把它接到既有包上而不复制权重：

```sh
python3 tools/convert/convert.py --dspark DRAFTER.gguf --into PACK.basalt --undo-dir DIR
```

`--roll-back --into PACK.basalt --undo-dir DIR` 撤销它。

## 分开的 Engram GGUF 输入

对于拆成 N 个 GGUF 分片的骨架、加上一个自称 N+1 个中的第 N+1 片的架构自有 Engram 伴随文件，
用重复的 `--gguf` 参数按顺序传入每个骨架分片、随后是伴随文件。例如：

```sh
python3 tools/convert/convert.py \
    --gguf backbone-00001-of-00002.gguf --gguf backbone-00002-of-00002.gguf \
    --gguf engram.gguf --out model.basalt
```

转换器分别校验骨架的拆分元数据、只接受伴随文件里架构自有的张量、并核对它的合并张量计数。该表被复制
进包既有的 `engram` 节；这不增加外部表的运行时选项、也不改变它的行值。

## DeepSeek 原生包

仅从 DeepSeek 的发布（[deepseek-ai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214)
或 `-1017`），带 `--checkpoint`。每个张量精确持有发布的值：

| 发布 | 包 |
|---|---|
| 被路由专家：MXFP4（I8 E2M1 对，每 32 一个 E8M0 规模） | `experts`：ggml MXFP4（类型 39），逐位相同；布局 v5 |
| FP8 投影：E4M3，每 32 x 32 块一个 UE8M0 规模 | `gguf`：MXFP8（类型 46），码按存储原样、每块的规模写到它的 32 行上；引擎读 BF16 处为 BF16（索引器的 `attn_q_b`） |
| 嵌入、输出头、其余 BF16 | `gguf`：BF16 按存储原样；引擎读 F32 处为 F32（加宽；范数、路由器、hyper-connection 权重） |
| Engram 表：E4M3，每 32 一个 E8M0 规模 | `engram`：类型 43 的 264 字节行（每 32 值先规模、后码）；gate 是其 query 与 key 权重之积，F32 |
| DSpark 草稿器 `mtp.*` | `dspark/gguf`：带与 llama.cpp 草稿器相同张量的 `dflash` GGUF；投影 MXFP8、专家 MXFP4、Markov 表 BF16 |
| `vision.*`、`aligner.*`、`image_*` | `vision/mmproj`：`deepseek41v` clip GGUF，BF16 矩阵与 F32 向量（融合的 `mlp.w1` 拆成 gate 与 up） |

元数据、分词器与 Engram 哈希常数（素数、层乘数、压缩 token 映射）来自 `config.json`、
`tokenizer.json`、`tokenizer_config.json` 与 `chat_template.jinja`，按 llama.cpp 转换器计算它们的方式。
引擎在张量核上运行 MXFP8 投影：解码走 `native_mmvq`（每个 32 值块对 Q8_1 激活是精确的 f16 MMA），
提示词走 FP8 块规模 GEMM（`mxf8f6f4`、MXFP8 激活）；BF16 输出头走 `native_mmvq` 的 BF16 行
（bf16 MMA），BF16 嵌入行按存储原样读取。

`--stream-shards` 让分片在其运行时到达（另一进程按文件顺序下载）并在用过后删除每个，
于是磁盘只持有输出与一两个分片：全部 48 个分片都被读取，两个 Engram 分片最后。
对 1214 包约 476 GiB：experts 268.9、Engram 188.8、`gguf` 9.5、`dspark/gguf` 7.4、`vision/mmproj` 0.9。

```sh
python3 tools/convert/convert.py --checkpoint DeepSeek-V4.1-Flash-1214 --stream-shards \
    --out DeepSeek-V4.1-Flash-1214.basalt --name DeepSeek-V4.1-Flash-1214
```