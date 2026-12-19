# 配置示例

> 译自 [docs/configuration/examples.md](../../docs/configuration/examples.md)｜基线 commit `986919fed`（2026-12-13 随上游 main 重译）｜2026-12-12 译｜[索引与约定](../INDEX.md)

启动命令：`bin/basalt serve --config basalt_config.json`。模型路径相对于该文件。配置项总览：[配置](index.md)。

## 单 GPU（32 GB）加 RAM

```json
{
  "version": 2,
  "models": [{ "model": "model.basalt", "gpu": "0", "max-context": 262144, "kv": "int8" }],
  "engine": { "resident-experts": true, "vram-reserve-mib": 700 },
  "server": { "host": "127.0.0.1", "port": 8080 }
}
```

## 一块 GPU 加一块较小的副卡（对等专家层级）

与第一个相同，另加 `"gpu": "0,1"`、`"gpu-mode": "peer"` 与 `"vision": 1`，后者让图像编码器也在第二块卡上运行。

## 单卡上的 Inkling 2 Mini

整个模型放进卡里；上下文大小取权重剩余的空间（见[指南](../models/inkling2.md#内存)）。

```json
{
  "version": 2,
  "models": [{ "model": "Inkling-2-Mini-NVFP4-MX8.basalt", "gpu": "0", "max-context": 262144, "vision": "dynamic" }],
  "server": { "host": "127.0.0.1", "port": 8080 }
}
```

## 低显存的卡

与第一个相同，另加 `"max-context": 65536`、`"kv": "nvfp4"` 与 `"vram-reserve-mib": 1024`。

多模型：[模型与路由](models.md)。条目里的 `"relaxed-drafting": 0.5` 用采样下的精确度换速度（见[精度](../precision/qwen38-flash-next.md#宽松草稿)）。