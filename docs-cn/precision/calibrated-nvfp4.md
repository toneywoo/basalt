# 校准 NVFP4 包

> 译自 [docs/precision/calibrated-nvfp4.md](../../docs/precision/calibrated-nvfp4.md)｜基线 commit `8d0e110fe`（2026-12-17 随上游 main 重译）｜2026-12-12 译｜[索引与约定](../INDEX.md)

BF16 或 FP8 检查点的被路由专家由转换器舍入为 NVFP4。默认每 16 值取平方误差最小的 UE4M3
规模，从 amax / 6 的一半到四倍中选出。这不需要数据且是确定性的。
校准包对着那些专家所见的输入统计舍入同样的专家。格式、字节布局
与解码速度不变。只有码与规模变。

## 什么变了

- **加权规模。** 每列的误差按那列输入的均方成比例计数。它们是
  路由到那个专家的 token，外加该层均值的 16 个 token 的量，这样很少被路由的专家倚靠它的层。
- **误差反馈（GPTQ）。** 各列按序舍入。每列的误差经输入二阶矩 H 的
  逆 Cholesky 因子移动尚未舍入的列（按其平均对角线乘 0.01 阻尼，以 128 列为块）。
  一组的 UE4M3 规模在到达那组时选出，从先前各列的误差移动它们之后的值
  （加权搜索，以 H 的对角线为权重）。
  - gate 与 up：H 是层的被路由输入相关，按每个专家自己的均方缩放。
  - down：H 是每个专家自己的、在其被路由 token 上的 h hᵀ 之和，其中 h = silu(x W_gate) * (x W_up)。层的均值
    作为先验加入。

`checkpoint.nvfp4_quantize` 是共享规则（`checkpoint_qwen35.fp4q_rows` 与 `fp4q_gptq`）。两条 GPU 路径覆盖两种情形：

- **校准过的或 `--expert-device cuda`（`nvfp4_gptq_cuda`）：** 传入 `--expert-device cuda` 时，Qwen4 MoE 的
  `CheckpointExperts` 在 torch 里运行 `fp4q_rows` 与 `fp4q_gptq`。
- **未校准的 BF16 行（`fp4q_cuda`）：** `checkpoint_qwen35.fp4q_bf16`（Gemma 4、Qwen 3.5/3.6、Hy4-flash 与
  Inkling 2 的转换器在用）在其共享库构建在 `fp4q_cuda.py` 旁时调用 `tools/convert/fp4q_cuda.cu`，不经 torch
  产出与 `fp4q_rows` 逐位相同的输出；库缺失或没有 GPU 应答时静默回退到 CPU 上的 `fp4q_rows`。从 `tools/convert/` 构建：

  ```sh
  nvcc -O3 -fmad=false -arch=sm_120 -I../../include -Xcompiler -fPIC --shared -o libfp4q_cuda.so fp4q_cuda.cu   # Linux
  nvcc -O3 -fmad=false -arch=sm_120 -I../../include --shared -o fp4q_cuda.dll fp4q_cuda.cu                      # Windows
  ```

## 构建一个

1. 用 `tools/convert/qwen4_expert_stats.py` 收集统计。
   - 它在 vLLM 里于校准对话上运行模型并挂钩每个被路由的 MoE 块。路由是路由器的
     top-k。
   - 对话来自三个集合：[smoltalk](https://huggingface.co/datasets/HuggingFaceTB/smoltalk)（聊天）、
     [aya_dataset](https://huggingface.co/datasets/CohereForAI/aya_dataset)（它的非英语行）与
     [self-oss-instruct-sc2](https://huggingface.co/datasets/bigcode/self-oss-instruct-sc2-exec-filter-50k)（代码）。它们都不是
     质量套件的来源。
   - 它按层写：输入的平方（`x2`、`h2`）、被路由的 token（`n`）、层的相关（`cx`、
     `ch`）与每个专家自己的 down 二阶矩（`hh`）。

   ```
   python3 tools/convert/qwen4_expert_stats.py --model CHECKPOINT_DIR --data DATA_DIR --out stats.npz
   ```

2. 带统计转换：

   ```
   python3 tools/convert/convert.py --checkpoint CHECKPOINT_DIR --out MODEL.basalt --expert-stats stats.npz --expert-device cuda
   ```

   - 统计文件决定规则。只有 `x2`、`h2` 与 `n` 的文件给出加权规模。还持有
     `cx` 与 `ch` 的给出误差反馈，`hh` 给 down 矩阵它们自己的 H。
   - `--expert-device cuda` 在 GPU 上一次舍入一层，`--expert-batch` 一次舍入多个专家（默认 32，
     对 Qwen4-35B-A3B 放得进一块 32 GB 卡）。它需要带 CUDA 的 torch。
   - 不带 `--expert-device cuda` 时同样的规则在 CPU worker 上运行。那条路径带误差反馈时
     慢得多，因为列循环为每个矩阵在 Python 里运行。
   - 两条路径应用同样的规则，但浮点求和以不同的次序运行。最后的位于是可以移动两个规模的误差之间的
     近平局，以及经 H 的逆的误差反馈。所以有几个字节不同：在一个 Qwen4-35B-A3B
     层上，99.993% 的字节相等。

包把构建它所用的规则记在 `meta.checkpoint.experts.repack`。

## Qwen4-35B-A3B

[质量套件](quality-suite.md)子集（聊天、多语言与 20 条代码对话，139,711 行）。各包只在
它们的专家舍入与 n-gram 表格式上不同。参考是 vLLM 的 BF16 模型。`unsloth UD-Q4_K_XL` 是
在同样行上打分的 GGUF。它的专家平均每权重约 5.3 位（按层从 Q4_K 到 Q6_K），对 NVFP4 的 4.5。

| 专家 | n-gram 表 | KLD 均值 | Top-1 | chat KLD | multi KLD | code KLD |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Model Optimizer 的规则（规模 amax / 6） | Q8_0 | 0.1191 | 90.87% | 0.1230 | 0.1488 | 0.0197 |
| 最小平方规模 | Q8_0 | 0.1037 | 91.43% | 0.1074 | 0.1288 | 0.0178 |
| 加权规模 | Q8_0 | 0.1016 | 91.56% | 0.1055 | 0.1255 | 0.0171 |
| 加权规模 | IQ4_NL | 0.1029 | 91.56% | 0.1064 | 0.1281 | 0.0176 |
| 误差反馈（gate/up 层 H、down 自有 H） | IQ4_NL | 0.0966 | 91.86% | 0.0980 | 0.1256 | 0.0157 |
| unsloth UD-Q4_K_XL | IQ4_NL | 0.0675 | 93.30% | 0.0683 | 0.0881 | 0.0108 |

对着第一行配对，误差反馈把 KLD 降低 0.0225 ± 0.0013、把 top-1 提高 0.99 ± 0.08 点。