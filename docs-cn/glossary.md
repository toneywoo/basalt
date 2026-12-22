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