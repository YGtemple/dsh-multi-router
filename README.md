# DSH Multi Router · 迁移说明

我保留这个分支，用于追踪提交给上游的 PR #2。我的后续开发、文档和安装入口已经迁到 [dsh-multi-router-intl](https://github.com/YGtemple/dsh-multi-router-intl)。

## 从这里开始

| 文件或目录 | 内容 |
| --- | --- |
| [docs/reference-comparison.md](docs/reference-comparison.md) | 改动与参考对照 |
| [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) | 第三方归属 |

## 使用方法

使用维护中的版本：

```sh
dsh plugin --profile desktop add github:YGtemple/dsh-multi-router-intl
```

## 当前状态

此仓库保留贡献历史，不再作为我的主要发布入口。上游 PR：[AndroidSix/dsh-multi-router#2](https://github.com/AndroidSix/dsh-multi-router/pull/2)。

## 参考与许可

基础路由来自 [AndroidSix/dsh-multi-router](https://github.com/AndroidSix/dsh-multi-router)。我把沿用的部分和自己的修改列在[实现对照表](docs/reference-comparison.md)里，另附[上游版本](upstream-lock.json)和[第三方声明](THIRD_PARTY_NOTICES.md)。

许可文件：[LICENSE](LICENSE)。
