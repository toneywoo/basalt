# 社区基准自动合并与 /review

> 译自 [docs/ci/community-automerge.md](../../docs/ci/community-automerge.md)｜基线 commit `cf67a365`（2027-01-02 随上游 main 重译）｜2026-12-12 译｜[索引与约定](../INDEX.md)

两个 workflow（社区自动合并与 `/review` 评论）经 `tools/llm_review.py`（urllib、无依赖）调用 OpenAI 兼容模型。

## 社区自动合并

`community.yml`（在 `pull_request` 上、无 secrets）持续验证那个表。`community-review.yml`（在 `pull_request_target` 上）决定触及 `docs/community/` 的 pull request 会发生什么。它只检出基 commit、并经 API 把 pull request 的运行文件作为数据读取；head 的什么都不运行。

次序、由 workflow 与 `llm_review.decide` 强制：

1. **门槛**（`tools/community_gate.py`、无 secrets）。任何失败停在这里：没有模型调用、标签 `community-needs-changes` 与一条带原因的评论。
   - 只有 `docs/community/runs/` 下的文件被改（`MODEL/ID.json`、每个一行）、且每个是被添加、修改或删除。其余都是失败并带它的原因、包括 `preset.json` 与 `docs/community/benchmarks.json`。被修改或添加的文件必须对 `check_benchmarks.py` 有效：房内格式逐字节、模型 slug 的文件夹与它设置的 id 作名字、且没有同一设置（submitter、model、quant、硬件、GPU 模式与份额）的其他文件。至多 12 个文件被添加或修改。基是分支起于的 commit（merge base）、从那个 commit 的 `docs/community/runs/` 读取。每个变化做什么：
     - 被添加的文件使用[它设置的 id](../community.md#一个设置一个文件)、份额归约到整数。已存在的文件只有在它的模式与份额比保持不变时、才能保留省略 GPU 布局或使用原始份额权重的 id；
     - 被修改的文件是一行更新的、像新的一样检查；它只在 pull request 作者的 login 是前后两行的 `submitter`（不分大小写）时才自动合并、否则去一个人（`community-needs-review`）；
     - 被删除的文件总是去一个人；
   - `preset` 是 `community-1`（`submitter` 是显示名、可以不同于 PR 作者；模型审查拒绝滥用它的一个）；
   - 自由文本（submitter、notes、cpu、quant、GPU 名字、engine_args）没有链接、域名、`@`、标记字符或不可见/方向字符、留在它的长度上限内、且从不说 LOSSY；
   - `engine_args` 只持有带有效值的 `--gpu`、`--gpu-mode`、`--gpu-share`、`--max-context` 与 `--kv`（预设自己的参数；`basalt-bench --community` 拒绝任何其他 flag）；
     - GPU flag 每个可出现一次。卡号必须互不相同、且与 `gpus` 里的计数匹配。模式或份额需要至少两张卡、给出份额时每卡一个权重。
   - `commit` 是 `origin/main` 的祖先、所以它是本仓库的一个构建；
   - 数字、对每个被添加或修改的文件：与同模型、相同次序下相同 GPU 名字的较早行比较。检查 `decode_tps` 与 `prefill_16k_tps` 落在较早最小值除以 2.5 与较早最大值乘以 2.5 之间。若一个多 GPU 速率在该带之外、且该指标只存在一个较早值、则一个人审查它、而不是仅凭那次比较就拒绝它。上限是解码 2000 tok/s、prefill 40000 tok/s。比率 `prefill_64k_tps / prefill_16k_tps` 必须在 0.3 与 6 之间。没有可比的行、则一个人审查该提交、没有模型调用。
2. **模型审查**（只在通过之后、`tools/llm_review.py`）。它看到被添加与被修改的行与检查结果、推理力度 `none`、温度 0、行被声明为不受信数据。它回答 `{"verdict": "auto_merge" | "needs_human" | "reject", "reason": "..."}`；其余任何东西、超时、API 错误或缺 key 都是 `needs_human`。它只能降级：唯一的合并需要一个通过的门槛与 `auto_merge`。
3. **行动**（`community_apply.py`、job `act`）。
   - `auto_merge`：squash-merge、钉在审查过的 head commit（`--match-head-commit`）、带 App token。
   - `needs_human`：标签 `community-needs-review` 与一个给 jesdga95 的审查请求。
   - `reject`：标签 `community-rejected` 与一条中性评论。pull request 从不被关闭。

`COMMUNITY_AUTOMERGE`：只有精确值 `live` 合并。未设、`shadow`、`test` 或一个拼写错误是 shadow：只有标签、审查请求与评论（一行本会合并的拿到 `community-auto-merge` 与一条评论；live 里它拿到同样的标签并被合并）。shadow 评论以模式与为什么什么都没合并结束；live 评论没有模式注记。

安全模型：审查从基代码运行、secrets 只在唯一的模型步骤里；fork pull request 不能改变运行什么。Jobs 有最小 `permissions`（决定的 job 只读；行动的 job 没有 `contents: write`）；合并 token 是只在合并运行里铸的 GitHub App token；评论用第二个限定到只 pull request 的 App token。模型输出只挑一个标签。评论里显示的原因被剥去链接、提及与标记。Actions 按 SHA 钉住。

### 设置（一次、在 GitHub 上）

1. Secret `LLM_API_KEY`（仓库 secrets）。变量 `LLM_BASE_URL`（API 根、如 `https://api.openai.com/v1`）、`CODE_REVIEW_MODEL`（社区审查、`/review` 与 `/ask`）与 `CODE_REVIEW_DEEP_MODEL`（`/review deep`）。
2. 变量 `COMMUNITY_AUTOMERGE` = `test`（shadow）。workflow 自己创建标签。
3. GitHub App（`basalt-code-review-bot`）、它合并并也发社区与 `/review` 评论（未配置时它们回退到 `github-actions`）：Settings、Developer settings、GitHub Apps、New。命名它如 `basalt-code-review-bot`、无 webhook、仓库权限 Contents: read and write、Pull requests: read and write、只能安装在本账户。生成一个私钥。只安装在 `jesdga95/basalt` 上。
4. 仓库变量 `BASALT_REVIEW_APP_CLIENT_ID`（App 的 client ID）与 secret `BASALT_REVIEW_APP_PRIVATE_KEY`（整个 `.pem`）。
5. Ruleset `main`（Settings、Rules、Rulesets）：Bypass list、Add bypass、选那个 App、模式 "Always"。ruleset 要求一个 pull request、否则合并 API 调用会失败；bypass 让 App 的 squash merge 通过、而其余所有人仍需要 pull request。不要求状态检查。
6. 在环境里有 `LLM_API_KEY`、`LLM_BASE_URL` 与 `CODE_REVIEW_MODEL` 的情况下运行 `python3 tools/community_calibrate.py --review` 并看那个表。
7. 真实 pull request 上的 shadow 运行看起来对之后、把 `COMMUNITY_AUTOMERGE` 设为 `live`。设任何其他东西再次关掉合并。

## /review

pull request 上以 `/review` 开头、由 author association 为 OWNER 的 `jesdga95` 写的评论运行 `review.yml`。命令在焦点文本之前接受一个可选模式：

```
/review                                         the model in CODE_REVIEW_MODEL
/review check the locking in cpu_experts.cpp
/review deep                                    the smarter model in CODE_REVIEW_DEEP_MODEL
/review deep check the locking in cpu_experts.cpp
```

`deep` 只算作第一个词。评论的其余、保留换行、是焦点。页脚点名模型。`/review`、`/review deep` 与 `/ask` 以 `medium` 推理力度运行。它也批准 pull request 的等待维护者的 CI 运行（fork 的首批运行、其 head commit 上的 `action_required`）、所以 `/review` 也是 "Approve and run workflows" 的点击。workflow 运行时用 👀 回应、用 `gh pr diff` 读 diff（数据；不检出 pull request）、并发一条评论。

`tools/code_review.py` 按文件拆分 diff、跳过生成的、数据与二进制文件（`data/`、`*.ids`、lock 文件、图像、社区表）、给新文件的行编号、把超过约 6k token 的文件在一个 hunk 处截断、在 40k token 预算内发送约 7k token 的块、并告诉模型 `AGENTS.md` 与 `CONTRIBUTING.md` 的规则。回复必须匹配审查 schema（两三句的平实摘要、一个判定与那些发现）；评论以粗体的判定开头（**Merge**、**Merge with changes**、**Product decision** 或 **Needs additional review**；有多部分时取最坏的那个、一个失败的部分使它成为 Needs additional review）、然后是摘要、一行点名任何改过的默认值、用户可见行为、移除的选项或新依赖的 **Product decision:**（即使代码是对的也标记）、然后是验证过的发现按高到低排带 `file:line`、或 `No findings.`。失败或被跳过的部分被点名。

## /ask

以 `/ask` 开头、来自与 `/review` 同一作者的评论运行同一个 `review.yml`、带一个问题而非一次审查。它用 `CODE_REVIEW_MODEL` 里的模型且没有模式：`/ask` 之后的一切都是问题（至多 1,500 字符）：

```
/ask what does the /v1/models row look like for a dense model?
/ask how does modelfile.py decide the quantization?
```

`tools/code_review.py --ask` 发一个请求：问题、pull request 的标题与描述、diff（问题按路径或文件名点名的文件在前、其余按次序）与被改文件的整体、在一个审查请求的尺寸内。模型用 plain markdown 回答、引用 `file:line`、材料不回答时说缺什么、且没有判定与发现。它不运行任何东西、所以一个示例输出（一个 payload、一行日志）由代码与测试构建并标为构造的。没放下的文件在答案下被点名。答案作为文本发出、链接、图像、HTML 与 `@` 提及被中性化、在 8,000 字符处截断、在标记 `<!-- basalt-code-ask -->` 与一个点名模型的页脚之下。与 `/review` 不同、`/ask` 不批准 pull request 的等待中的 CI 运行。每个 `/ask` 独立：较早的评论不给模型。

## 社区快照同步

`community-sync.yml` 在每次触及 `docs/community/runs/**` 或 `docs/community/preset.json` 的推送到 `main` 上运行、以及手工（`workflow_dispatch`）。它运行 `tools/community_sync.py`、后者验证运行文件并把整个列表、按日期然后 id 排序的 `{"preset", "runs"}`、写到 R2 对象 `basalt-community/runs.json`。落地页的 Worker 把那个对象作为 `/api/runs` 服务。它每次都从文件重建、所以它从不与它们漂移。

- 设置（一次）：secrets `R2_ACCESS_KEY_ID` 与 `R2_SECRET_ACCESS_KEY`、一个只在 `basalt-community` 桶上有 Object Read & Write 的 R2 token 的 S3 凭据（桶限定的 token 被 Cloudflare 的 REST API 拒绝、所以脚本经 R2 的 S3 API 写入并自己签请求）、变量 `CLOUDFLARE_ACCOUNT_ID`。缺的值按名失败运行；没有回退。
- 没有半写的列表：一个对象 put 整体替换旧对象、所以读者拿到旧列表或新列表。无效的运行文件在写任何东西之前停运行。
- 运行过去被镜像进一个 D1 表、Worker 在每次页面查看时查询它。D1 对查询读的每行计费、而列表就是全部它们、所以那被单个对象替换。

## 测试

`tools/test_community_gate.py`（带夹具文件的门槛、模式规则、workflow 结构）、`tools/test_community_sync.py`（快照同步）与 `tools/test_llm_review.py`（对着本地 HTTP 服务器的客户端、判定解析、审查分块）在 CI lint job 里运行。