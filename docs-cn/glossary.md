# 术语对照表

全书统一用词。未收录的词优先保留英文原文，并在首次出现时括注。

| 英文 | 中文 | 备注 |
| --- | --- | --- |
| prefill | 预填充 | 与 decode 相对 |
| decode | 解码 | 逐 token 生成阶段 |
| prompt read | 提示读取 | 读入 prompt 的阶段 |
| TTFT (time to first token) | 首字延迟 | |
| speculative decoding | 投机解码 | |
| draft / drafter | 草稿 / 起草器 | MTP、DMTP、DFlash2 保留原文 |
| slot | 槽 | 并发请求的承载单位 |
| batch window | 批量窗口 | |
| KV pool / elastic KV | KV 池 / 弹性 KV | |
| expert cache | 专家缓存 | |
| resident-experts | 专家驻留 | flag 名保留 |
| n-gram table (PLE) | n-gram 表 | PLE 保留原文 |
| parked conversation | 驻留对话 | 被 conversation cache 停放 |
| conversation cache | 对话缓存 | |
| tensor core | 张量核 | |
| routed experts | 路由专家 | |
| dense projections | 稠密投影 | |
| MoE | MoE | 保留缩写，首现可注"专家混合" |
| fit check | 适配检查 | 启动期显存/上下文校验 |
| context overflow | 上下文溢出 | |
| model pack / pack | 模型包 / 包 | `.basalt` 保留原文 |
| OpenAI-compatible | OpenAI 兼容 | |
| web console | 网页控制台 | |
| streaming | 流式 | |
| greedy | 贪心 | 采样策略 |
| logprobs | 对数概率 | |
| grammar (GBNF) | 语法（GBNF） | 格式名保留 |
| upstream | 上游 | 指 jesdga95/basalt |
| peer card | 同伴卡 | 多卡场景 |
| layer split | 层拆分 | 多卡场景 |
| preemption | 抢占 | 槽位资源回收 |
| arena | arena | 保留（专家 arena、共享 arena 文件） |
| lend region | 出借区 | 提示词路径向专家副本借用的区域 |
| complement | 补集 | RAM 侧的专家补集（与主卡显存相对） |
| staging ring | 暂存环 | KV 磁盘流式与冷读取的小缓冲 |
| paired standard error | 配对标准误 | 精度测量的误差条 |
| fold (in) | 折进 | 短文本部分并入批量窗口读取 |
| adapter | 适配器 | v0.11.0 起统一设置，替代 5 个 control-vector*/cvec-* 旧设置；LoRA、控制向量保留 |
| frozen tier (`--diag-tier-frozen`) | 冻结层级 | placement.md 专页主题 |
| reproducible mode (`--reproducible`) | 可复现模式 | 与冻结层级分工见 placement.md |
| codeword window | 码字窗口 | STQ 网格编码；W16/W18 保留原文 |
| terse block | 简短块 | Qwen Sharp 的 `terse` |
| late-edit checkpoint | 迟到编辑检查点 | flag 名 `late-edit-checkpoint` 保留 |
| socket activation (`listen-fd`) | 套接字激活 | systemd 场景 |
| integrated GPU | 集成 GPU | 沿用 arm64.md 译法 |
| striping / banded | 条带化 / 带状 | peer 放置策略 |
| uniform-rate / mixed-rate | 统一速率 / 混合速率 | peer/split 的速率模式 |
| nucleus sampling | 核采样 | 首现括注原文 |
| persistent kernel | 持久 kernel | peer 统一速率路径 |
| stop (`--prompt-cache-every`) | 停留点 | 消息内检查点位置 |
| admission ticket | 准入票据 | 共享提示词准入 |
| held-prompt permit | 已持有提示词的许可 | 共享提示词准入 |
| prompt handle | 提示词句柄 | `basalt_requests_waiting` 口径 |
| commit charge | 承诺内存 | RAM 与承诺分开判断 |
| checkpoint pool | 检查点池 | `--checkpoint-pool-mib` |
| 8-bit pack | 8 位包 | Muse Glimmer MXFP8 |
| tensor mode (`--gpu-mode tensor`) | 张量模式 | Mistral 5 Nano 多卡 |
| config editor | 配置编辑器 | 网页控制台；cogwheel 译齿轮 |
| tip | 打赏 | 与 sponsor/赞助相区别 |
| worktree | 工作树 | git worktree |
| granule (VMM granule) | granule | 保留，首现括注"分配粒度" |
| read-ahead | 预读 | 低于阈值的层读取提前开始；deepseek41 长提示词 |
| rewind | 回绕 | 对话回到更早位置；KV 副本自被改写位置起丢弃 |
| packed rows | 打包行 | 张量模式跨卡部分量：12 位码、每 32 值一个 BF16 规模 |
| promotion | 晋升 | 专家副本在层级与卡之间移动 |
| fetch scratch | 取回暂存 | 文件读取的不可逐出暂存（non-evicting） |
| dense trunk | 稠密主干 | 非专家的稠密权重（Q8_0 / BF16） |
| host KV (`--kv-resident host`) | 主机 KV | Mistral 5 Nano；索引键留显存、SDSA KV 行在钉住主机 RAM |
| host VMM / carve-out / copy-on-write / leader / follower / stride / sub-24 | 保留原文 | 首现可括注 |
| copy slot | 副本槽 | 专家副本的槽位；统一/加权副本槽 |
| raw return | 原始返回 | 基线路由的专家前缀；peer 侧归约保持它不变 |
| arm | 臂 | 配对实验的一臂（臂 A / 臂 B） |
| loan | 借用 | 提示词路径把专家借给副本槽；对照 lend region（出借区） |