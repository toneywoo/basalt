# Basalt 是什么

> 译自 [docs/about.md](../docs/about.md)｜基线 commit `a90835e`（2026-12-24 随上游 main 重译）｜2026-12-12 译｜[索引与约定](INDEX.md)

Basalt 是一个大语言模型的本地推理引擎。它在 Linux 与 Windows x64 的 NVIDIA
Blackwell GPU（sm_120）上运行混合专家与稠密模型，也在 DGX Spark 与 RTX Spark 的集成 Blackwell
（Arm64、sm_121）上运行。放不进显存的——混合专家模型的专家——住在系统 RAM 里，
更多 GPU 可以作为 peer 或层拆分来帮忙。服务器说 OpenAI 与 Anthropic API、并自带一个 [web 控制台](console.md)：实时数字、一个
请求监视器、一个基准、以及一个与 Salty 的聊天——那个读运行中的服务器与这些文档的助手。

每个模型是一个 `.basalt` 文件；[模型](models/index.md)列出 Basalt 运行的那些与每个支持什么。开始请见
[运行](running.md)与[配置](configuration/index.md)。

## 谁创立并构建 Basalt

Basalt 是 Jesus Gulfo（[@jesdga95](https://github.com/jesdga95)）发起并持续投入的业余项目，
由它与它的[贡献者](https://github.com/jesdga95/basalt/graphs/contributors)及社区共同构建：发送 pull request 的人、
报告 issue 的人、以及从自己的卡分享基准运行的人（[社区跑分](community.md)）。

它始于 2026 年 10 月取自 [Strata](https://github.com/Niko1221/Strata) 的代码，此后几乎完全重写，并采纳其他开放项目的工作；README 的
Credits 与 `THIRD_PARTY_LICENSES` 点名它们。

## 在哪里找到 Basalt

- 代码与发布：[github.com/jesdga95/basalt](https://github.com/jesdga95/basalt)
- 网站：[basaltllm.com](https://basaltllm.com)
- Discord：[discord.gg/HMakYWw9G6](https://discord.gg/HMakYWw9G6)
- 贡献：[CONTRIBUTING.md](https://github.com/jesdga95/basalt/blob/main/CONTRIBUTING.md)
- 打赏：[GitHub Sponsors](https://github.com/sponsors/jesdga95)、[Ko-fi](https://ko-fi.com/jesdga)、[PayPal](https://paypal.me/jesdga)

Basalt 是自由开源软件，采用 MIT 许可证。