# 发布清单

> 译自 [docs/release-manifest.md](../docs/release-manifest.md)｜基线 commit `1a6de9db`｜2026-12-14 译｜[索引与约定](INDEX.md)

每个发布版本都带有 `release.json`——构建内容的清单，以及 `release.json.minisig`——它的 [minisign](https://jedisct1.github.io/minisign/) 签名。下载 Basalt 的脚本或程序可以先验签名，再按清单核对每个归档的 SHA-256，这样在发布页面或传输途中被掉包的文件会被拒绝。

## 格式

```json
{
  "schema": 1,
  "version": "0.7.4",
  "tag": "v0.7.4",
  "commit": "<40 hex digits>",
  "min_driver": 580,
  "assets": [
    {"name": "basalt-v0.7.4-linux-x64.tar.gz", "platform": "linux-x64", "size": 123456789,
     "sha256": "<64 hex digits>", "cuda_version": "13.0.2"}
  ]
}
```

- `schema` 是这个格式的版次；读取器拒绝自己不认识的编号。
- `version`、`tag` 与 `commit` 点名发布版本；`commit` 是该 tag 指向的提交。
- `min_driver` 是归档能运行的最低 NVIDIA 驱动发布（主版本号，如 580.xx）；它就是 `data/min-driver.txt` 里的数字。
- `assets` 为发布附带的每个归档各一条，清单与签名除外。`size` 以字节计。`cuda_version` 是该归档构建时所用的 CUDA 工具包，由其构建作业按构建矩阵写入。

`tools/release_manifest.py` 从归档文件夹写出该文件；`.github/workflows/release.yml` 运行它并对结果签名。

## 签名

签名在发布工作流中用 secret `BASALT_SIGN_KEY` 制作，其内容是一个 minisign 秘密密钥文件（用 `minisign -G` 生成，不带密码）。没有这个 secret，`v*` tag 会让工作流的清单步骤失败，因此任何发布都不会无签名地发布；其他 ref 跳过签名、也不附清单。

用公钥验证：

```
minisign -Vm release.json -P RWRhA2IaIZdjqpYwsI09d0kn79OedZqql6BE0BIpxuM49IRvLdET+a65
```

公钥钉在这里以及各个验证程序里：

    RWRhA2IaIZdjqpYwsI09d0kn79OedZqql6BE0BIpxuM49IRvLdET+a65

密钥由钉住它的那些程序的新发布版本替换；旧发布版本仍可用其签名时的密钥验证。