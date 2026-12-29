# ERNIE-5.5-Flash 包

> 译自 [docs/model-file/ernie55.md](../../docs/model-file/ernie55.md)｜基线 commit `d5f512f9f`（2026-12-30 随上游 main 重译）｜2026-12-12 译｜[索引与约定](../INDEX.md)

包（`ERNIE-5.5-Flash-Preview-MXFP4.basalt`）直接从百度的官方 Hugging Face 发布构建（[baidu/ERNIE-5.5-Flash-Preview](https://huggingface.co/baidu/ERNIE-5.5-Flash-Preview)，Apache-2.0 预览权重）：safetensors 分片、`config.json`、`generation_config.json`、分词器文件，与随包的 `model.mtp.*` DSpark 草稿器张量。[checkpoint_ernie55.py](../../tools/convert/checkpoint_ernie55.py) 是 `convert.py --checkpoint` 在模型类型 `ernie5_5_moe` 的检查点上运行的东西；[dspark_ernie55_attach.py](../../tools/convert/dspark_ernie55_attach.py) 事后追加 `dspark` 节而不重新转换主权重。

```sh
hf download baidu/ERNIE-5.5-Flash-Preview --local-dir ERNIE-5.5-Flash-Preview
python3 tools/convert/convert.py --checkpoint ERNIE-5.5-Flash-Preview --out ERNIE-5.5-Flash-Preview-MXFP4.basalt --workers 16
python3 tools/convert/dspark_ernie55_attach.py --checkpoint ERNIE-5.5-Flash-Preview --into ERNIE-5.5-Flash-Preview-MXFP4.basalt --workers 16
```

- `experts` 与 `experts.layout`：42 个 MoE 层（层 1 到 42）的被路由专家，每层 512 个，每专家一个
  MXFP4（类型 39）blob、按 `[w1 (gate) | w3 (up) | w2 (down)]` 次序，从发布的成对 E2M1 半字节与 UE8M0 块规模逐位打包（每 32 值 17 字节）。`experts.layout` 每 MoE 层带一行
  `layer 39 39 offset blob_bytes`。社区 STQ-Trellis 包（`# experts v8`；[文件改动](../basalt-file-changelog.md)）只替换
  `experts` 与 `experts.layout`，换成从 `baidu/ERNIE-5.5-Flash-Preview-BF16`
  量化的每专家混合速率 STQ `PAIR1` blob（`type = 192 + (n - 24) / 2`），`gguf`、`dspark`、`tokenizer/*` 与 `meta` 保持不动。
- `gguf`：其余每个语言模型张量，用 Basalt 的 `ernie55` 名。128×128 块状 FP8 投影反量化为 F32 并一次性舍入为 Q8_0（ggml 的参考舍入）；`token_embd.weight`、`output.weight`、压缩器
  投影与索引器 `wk` / `weights_proj` / `flash_gate` 保留为 BF16；范数、mHC 混合器（转置为 `[out, in]`）/
  偏置 / 堆叠的 `[pre, post, res]` 规模、折叠的 VHA PostMix（`I + V @ U^T`）、注意力 sink、压缩器 APE、分裂特征
  路由器（`[w0; w1]`）、路由器偏置与每专家规模，以及 lm_head 的 multimax 参数为 F32。选装的 FlashIndexer 张量
  （`flashindexer/flashindexer.safetensors`）存在时自动包含。
- `dspark`：3 段 SWA-mHC DSpark 草稿器（`model.mtp.*`）：64 字节对齐的稠密、注意力、mHC、Markov
  （`markov_w1` 转置 BF16、`markov_w2` Q8_0）与置信度 head 张量，随后在一个 4096 字节边界上是按 `[w1 | w3 | w2]` 次序连续的
  MXFP4 被路由专家 blob，由 `meta["dspark"]` 索引。追加让更早的每个节
  不动，且 `--roll-back` 逐位恢复包。
- `tokenizer/*` 与 `meta`：发布的 BPE 词表、合并、token 类型、元数据与许可证。
- 每个张量如何舍入及其质量代价：[精度](../precision/ernie55.md)。