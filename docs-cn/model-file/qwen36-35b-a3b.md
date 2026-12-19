# Qwen3.6-35B-A3B 包

> 译自 [docs/model-file/qwen36-35b-a3b.md](../../docs/model-file/qwen36-35b-a3b.md)｜基线 commit `be8125f3b`｜2026-12-12 译｜[索引与约定](../INDEX.md)

`Qwen3.6-35B-A3B-NVFP4.basalt`（21.1 GiB）直接从官方 BF16 safetensors 检查点构建（[Qwen/Qwen3.6-35B-A3B](https://huggingface.co/Qwen/Qwen3.6-35B-A3B)，修订 `345d467b`）：

```sh
hf download Qwen/Qwen3.6-35B-A3B --revision 345d467b --local-dir qwen36
python3 tools/convert/convert.py --checkpoint qwen36 --out Qwen3.6-35B-A3B-NVFP4.basalt --name "Qwen3.6-35B-A3B NVFP4"
```

`convert.py` 检测 `model_type == "qwen3_5_moe"` 并运行 `tools/convert/checkpoint_qwen35moe.py`，它在 GPU 上把每层 256 个被路由专家舍入为 4 位 NVFP4，并把稠密投影、MTP 草稿器、分词器、聊天模板与视觉塔打包进一个 v2 `.basalt` 文件。