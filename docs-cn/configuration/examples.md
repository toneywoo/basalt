# 配置示例

> 译自 [docs/configuration/examples.md](../../docs/configuration/examples.md)｜基线 commit `cf67a365`（2027-01-02 随上游 main 重译）｜2026-12-12 译｜[索引与约定](../INDEX.md)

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

## 一块 16 GB 卡上的 Glimmer（Windows）

按[安装指南](../install.md)装好发布压缩包后，用[模型指南](../models/museglimmer.md#stq-包)里的 3.00 bpw STQ 包、不用更大的 NVFP4 包。它包含 DFlash 2 草稿器与视觉编码器。在解压出的发布文件夹里、于 PowerShell 中：

```powershell
uv tool run --from huggingface-hub hf download florian862-art/Muse-Glimmer-1.5-30B-STQ-Basalt Muse-Glimmer-1.5-30B-STQ-3.00bpw-Attn3.50.basalt --local-dir models
```

把它存为 `pyproject.toml` 旁的 `basalt_glimmer.json`（用 0.12.0 发布版与 32 GB 系统 RAM 测过）：

```json
{
  "version": 2,
  "models": [{
    "model": "models/Muse-Glimmer-1.5-30B-STQ-3.00bpw-Attn3.50.basalt",
    "alias": "muse-glimmer-1.5-30b",
    "gpu": "0",
    "max-context": 131072,
    "kv": "int8",
    "kv-resident": "auto",
    "vision": "dynamic",
    "spec": 16,
    "max-running": 1,
    "ram-reserve-mib": 6144,
    "checkpoint-pool-mib": 1024,
    "vram-reserve-mib": 300
  }],
  "server": { "host": "127.0.0.1", "port": 8080, "max-loaded-models": 1 }
}
```

加载前让 GPU 空闲。300 MiB 的显存预留是这个包的起始值、不是放得下的保证：Windows 桌面应用可能用掉剩余的内存。若服务器加载不了，先关掉重 GPU 的应用，再减小上下文或选更小的包。为这个内存预算留一个运行槽。

把生成的 API key 留在仓库外的私有文件里。把下面的路径占位符换成那个文件（第一行持有 key）。key 不进入服务器的命令行与 JSON 配置：

```powershell
.\bin\basalt.exe config check basalt_glimmer.json
.\bin\basalt.exe serve --config basalt_glimmer.json --api-key-file "<private-key-file>"
```

在第二个 PowerShell 终端里，为客户端进程设 key 并检查服务器通告的别名：

```powershell
$env:BASALT_LOCAL_API_KEY = (Get-Content -LiteralPath "<private-key-file>" -TotalCount 1)
(Invoke-RestMethod -Uri "http://127.0.0.1:8080/v1/models" -Headers @{Authorization="Bearer $env:BASALT_LOCAL_API_KEY"}).data | Select-Object id, context_length
```

对[Hermes Agent](https://github.com/NousResearch/hermes-agent/blob/main/apps/docs/content/en/integrations/providers.md)这样的 agent，把一个点名的自定义 provider 合并进它已有的 `config.yaml`：

```yaml
providers:
  local-basalt:
    name: Local Basalt
    base_url: http://127.0.0.1:8080/v1
    key_env: BASALT_LOCAL_API_KEY
    transport: chat_completions
    default_model: muse-glimmer-1.5-30b
    context_length: 131072
    models:
      muse-glimmer-1.5-30b:
        context_length: 131072
```

在设了 key 的终端里，用 `hermes model` 选 Local Basalt 与通告的模型别名。把 agent 的总上下文长度保持为等于服务器配置的（或更低的有效）限制、包括输出与工具消息；不要把它设为模型的理论最大值。不要提交 key、也不要把本地服务器暴露在一个公共接口上。要分享可比的吞吐数字，用[社区预设](../community.md)、而不是引用一次短聊天的每秒 token。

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