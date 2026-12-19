# Gemma 4 包

> 译自 [docs/model-file/gemma4.md](../../docs/model-file/gemma4.md)｜基线 commit `6e8f36f`（2026-12-19 随上游 main 重译）｜2026-12-12 译｜[索引与约定](../INDEX.md)

仅来自 Google 的 BF16 检查点（[google/gemma-4-26b-a4b-it](https://huggingface.co/google/gemma-4-26b-a4b-it)、
[google/gemma-4-31B-it](https://huggingface.co/google/gemma-4-31B-it) 或
[google/gemma-4-12B-it](https://huggingface.co/google/gemma-4-12B-it)），`--drafter` 点名时带它的助手草稿器（同名加
`-assistant`）。[checkpoint_gemma4.py](../../tools/convert/checkpoint_gemma4.py) 是
`convert.py --checkpoint` 在模型类型 `gemma4` 或 `gemma4_unified`（12B）的检查点上运行的东西。31B 需要
`--mlp-nvfp4` 才放得进一块 32 GB 卡。

```sh
hf download google/gemma-4-26b-a4b-it --local-dir gemma4
hf download google/gemma-4-26B-A4B-it-assistant --local-dir gemma4-assistant
python3 tools/convert/convert.py --checkpoint gemma4 --drafter gemma4-assistant --out Gemma-4-26B-A4B-it.basalt --name "Gemma 4 26B A4B"
hf download google/gemma-4-31B-it --local-dir gemma4-31b
hf download google/gemma-4-31B-it-assistant --local-dir gemma4-31b-assistant
python3 tools/convert/convert.py --checkpoint gemma4-31b --drafter gemma4-31b-assistant --mlp-nvfp4 --out Gemma-4-31B-it.basalt --name "Gemma 4 31B"
```

- `experts`、`experts.layout`：每层的被路由专家，每专家一个 NVFP4（类型 40）blob `[gate | up | down]`（gate 是
  `gate_up_proj` 的前一半），每矩阵张量规模 amax / (6 x 448)，每 16 值在 amax / 6 的一半到四倍之间取平方误差最小的 UE4M3 规模，
  然后 FP32 尾部 `{s_gate, s_up, s_down x per_expert_scale, 0}`。`--experts-mxfp8 LAYERS` 点名的层（如 `0,5,10-12`）
  改持 MXFP8（类型 46）blob、无尾部：四个 UE8M0 规模然后 128 个 E4M3 码的 128 值块，每 32 值取把最大幅度带进 448 以内的最小 2 的幂，码
  舍入到最近；down 行用零列垫补到整的 128 值块；per_expert_scale 在舍入前折进 down
  权重。`meta` 记下那些层（`checkpoint.experts_mxfp8`）。
- `gguf`：注意力与 MLP 投影为 `F8_E4M3`（类型 44）、每矩阵一个 FP32 规模（amax / 448、`<name>.scale`），
  MLP 的内宽度零垫补到 128 的倍数；`token_embd.weight` 按存储为 BF16；`output.weight` 是 tied 嵌入（不绑定时为
  `lm_head.weight`）作 `F8_E4M3` 行、每行 `output.scale`；`ffn_gate_inp.weight` 是路由器 F32、折进它的输入规模与 1 / sqrt(hidden)；
  范数与 `layer_scalar` F32。草稿器的张量作 `assistant.*`、同样方式舍入。带 `--mlp-nvfp4`
  时 MLP 的 `ffn_gate`、`ffn_up` 与 `ffn_down` 是 `NVFP4_PLANES`（类型 45、不垫补：宽度必须是 256 的倍数），
  如专家一样舍入，张量规模作 `<name>.scale`。
- `vision/mmproj`：视觉塔，作 llama.cpp 的 clip GGUF（投影器 `gemma4v`）：patch 嵌入作 F32 卷积、
  列与行位置表、范数与标准化 F32、乘积与嵌入投影
  （`mm.input_projection.weight`）按存储为 BF16。12B 的 patch 嵌入器与音频投影不转换（
  转换器会说明）：它的包没有 `vision/mmproj`。
- `tokenizer/*`：检查点的 SentencePiece 风格 BPE 作引擎的表：一个 token 的字节是它的文本、U+2581 作
  空格，按 GPT-2 的字节字母表拼写；字节回退 token 保留它们的 `<0xNN>` 文本与类型 6。引擎从一个 token 的字符开始
  （词表缺的字符用回退字节）并按秩合并，如检查点的分词器那样。
- `meta`：`arch` `gemma4`、几何（`gemma4.*`：层模式、两种 head 宽度与 key/value head 数、窗口、
  两个旋转基与部分因子、`k_eq_v`、嵌入规模按 BF16 舍入的 sqrt(hidden)、softcap、专家、
  `gemma4.assistant.*`）、检查点的配置与许可证。