# 定容服务器的指标

> 译自 [docs/metrics.md](../docs/metrics.md)｜基线 commit `cf67a365`（2027-01-02 随上游 main 重译）｜2026-12-15 译｜[索引与约定](INDEX.md)

`GET /metrics?format=prometheus`（或 `Accept: text/plain` 的抓取）以 Prometheus 文本回答服务器的数字（[统计页](running.md#统计页)）。本页列出定容一台共享服务器的数字：多少请求在同时运行、它们等了多久、KV 缓存有没有空间，以及这占多少 GPU 内存。每个按模型的指标都带 `model_name`；一个模型副本的池报告一个序列，其各副本的数字相加。对解码窗口，池把已报告的各副本的 token 数、忙碌秒数与按原因计的间隔数相加。它报告它们当中最大的间隔、并像 `/slots` 那样给每个槽的最后间隔编号。

## 各指标

请求与槽：

| 指标 | 类型 | 是什么 |
| --- | --- | --- |
| `basalt_requests_running` | gauge | 现在正在运行的请求（含被抢占的）。 |
| `basalt_requests_waiting` | gauge | 在等槽或等其模型轮到的请求。与 JSON 里的 `live.slots.queue_depth` 一样，这也包括在等提示词句柄、或等另一个请求完成共享前缀读取的请求。 |
| `basalt_request_slots` | gauge | 模型能同时运行的请求数（它的批量槽，无批量时为 1）。 |
| `basalt_request_queue_time_seconds` | histogram | 从请求到达到其提示词读取开始的时间。桶从 10 ms 到 10 分钟。被退回等 KV 空间的请求继续等待直到被读取；从未开始的请求（等待时被取消）没有样本。与 vLLM 的 `request_queue_time_seconds` 同义。 |
| `basalt_queue_refused_total{reason}` | counter | 队列限额应答的请求：`full`（429、`--max-queue`）或 `timeout`（503、`--queue-timeout`）。 |

KV 缓存：

| 指标 | 类型 | 是什么 |
| --- | --- | --- |
| `basalt_kv_refused_total{reason}` | counter | 因 KV 池没有空间而以错误应答的请求。`admit`：没有任何运行中的请求能让出空间时该提示词兜不住（400，措辞为提示词超出上下文；流式请求已发出其 200，故在流里得到一个错误事件）。`grow`：一个运行中的请求无法增长，而每个运行中的请求都在等空间（错误；对话被保住，再问一次即继续它）。 |
| `basalt_kv_cache_used_tokens` | gauge | 运行中的请求在 GPU 上持有的上下文 token：各自到目前为止的提示词与回答。被抢占请求的单元在 RAM 里、空闲槽的缓存对话让出位置，故两者都不计。 |
| `basalt_kv_cache_capacity_tokens` | gauge | 在拒绝一个之前所有请求合计能持有的 token 数，对带弹性 KV 的模型（Qwen4-35B-A3B、Flash-Next、ERNIE）。它随专家缓存增长或让出空间而移动。其他模型不报告。 |
| `basalt_gpu_memory_part_bytes{part="kv"}` | gauge | 每卡现在持有的 KV 字节，如引擎所报告。弹性 KV 随其对话增长，故此值升降。 |
| `basalt_requests_preempted` | gauge | 现在被抢占的运行中请求：其 KV 单元在 RAM 里等待直到池有空间。带 KV 池的批量引擎。 |
| `basalt_preemptions_total` | counter | 自引擎启动以来运行中请求被抢占的次数。 |
| `basalt_preemption_seconds_total` | counter | 自引擎启动以来请求花在抢占上的时间，跨请求求和。其速率即被抢占请求的平均数。 |

`basalt_requests_finished_total{finished_reason}` 里的 `length` 绝不是 KV 拒绝：那是请求的 `max_tokens` 或其上下文用完。KV 拒绝以 `error` 结束一个请求并计入 `basalt_kv_refused_total`。

GPU 内存：每卡的 `basalt_gpu_memory_used_bytes{gpu,name}` 与 `basalt_gpu_memory_total_bytes{gpu,name}`，在该卡上至少一个模型已加载且醒着时每秒采样一次。当卡上最后一个模型卸载或入睡时，采样器丢弃它的读数与历史。即使没有模型加载，CPU、RAM 与磁盘采样仍在继续。

专家 RAM：

| 指标 | 类型 | 是什么 |
| --- | --- | --- |
| `basalt_resident_budget_requested_bytes` | gauge | 启动时请求的专家 RAM 预算，以字节计。仅在显式设置过 `--resident-budget-gib` 时报告。 |
| `basalt_ram_experts_bytes` | gauge | 观测到的专家 RAM，以字节计、向下取整到整 MiB。存在可分页内存时计入它。引擎给出值时报告，含零。 |

在副本池里，两个 gauge 都对各副本报告的值求和。可分页字节可跨副本重叠。

## 高水位

这些 gauge 持有自服务器启动以来每个数字的最大值。它们不依赖任何 Prometheus 历史即可读取，所以一天流量之后的单个 `curl` 就能回答"最忙到了什么程度"。它们绝不下行；重启服务器即从头开始。重启、卸载或休眠的引擎保住它们。

| 指标 | 最大值取自 |
| --- | --- |
| `basalt_requests_running_peak` | `basalt_requests_running` |
| `basalt_requests_waiting_peak` | `basalt_requests_waiting` |
| `basalt_kv_cache_used_tokens_peak` | `basalt_kv_cache_used_tokens` |
| `basalt_gpu_memory_used_bytes_peak{gpu,name}` | `basalt_gpu_memory_used_bytes` |

水位每秒与每次抓取采样一次，所以短于一秒的突发可能落在两个样本之间。

## 上下文对并发定容

更长的 `--max-context` 让一个请求持有更多、给别人的空间更少。Prometheus 抓取服务器时（每 15 秒就够），这些查询回答该设置是否配得上流量。`[1d]` 是一天；改成你想要的时间跨度。

一天里的并发峰值，以及它离槽数有多近：

```promql
max_over_time(basalt_requests_running[1d])
max_over_time(basalt_requests_running[1d]) / basalt_request_slots
```

最近一天的队列等待，p95 与 p99：

```promql
histogram_quantile(0.95, sum by (le, model_name) (increase(basalt_request_queue_time_seconds_bucket[1d])))
histogram_quantile(0.99, sum by (le, model_name) (increase(basalt_request_queue_time_seconds_bucket[1d])))
```

每秒的 KV 拒绝，及其在一天内所有请求中的占比：

```promql
sum by (model_name, reason) (rate(basalt_kv_refused_total[5m]))
sum(increase(basalt_kv_refused_total[1d])) / sum(increase(basalt_requests_finished_total[1d]))
```

一天里每卡的 GPU 内存：均值、p95、p99 与最大：

```promql
avg_over_time(basalt_gpu_memory_used_bytes[1d])
quantile_over_time(0.95, basalt_gpu_memory_used_bytes[1d])
quantile_over_time(0.99, basalt_gpu_memory_used_bytes[1d])
max_over_time(basalt_gpu_memory_used_bytes[1d])
```

KV 填充，一天里的 p99（运行中的请求占 KV 上限的份额），以及每卡的 KV 字节：

```promql
quantile_over_time(0.99, (basalt_kv_cache_used_tokens / basalt_kv_cache_capacity_tokens)[1d:30s])
quantile_over_time(0.99, basalt_gpu_memory_part_bytes{part="kv"}[1d])
```

平均被抢占的请求数，与每分钟的抢占次数：

```promql
rate(basalt_preemption_seconds_total[5m])
rate(basalt_preemptions_total[5m]) * 60
```

怎么读它们：

- 并发峰值到槽数、队列 p95 增长、没有 KV 拒绝：槽数是上限。KV 填充留有余地时，更多槽（`--max-running`）同时服务更多。
- KV 拒绝、抢占、或峰值时 KV 填充接近 1：KV 缓存是上限。更短的上下文、更少的槽、或更多给 KV 的显存（卡上更少的专家）能移动它。
- 都不是：服务器有余量；更长的上下文或更多的槽都配得上同样的流量。