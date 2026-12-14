# Verification · 发布包核对

[README](../README.md) · [中文首页](../README.zh-CN.md) · [接入指南](agents.md) · [图集](gallery.md)

## 文件范围

本次以 [GitHub 主分支提交 `70e9352`](https://github.com/mangaflow-duanju/mangaflow-cli-skills/commit/70e9352edc6c6dbd39fb5345be0f7a3edcecca26) 为基线。仓库主页提供六种语言。压缩包中的 `skills/` 沿用 1.29，37 份文件的路径及内容均与基线一致。[批量工作流参考](workflow-batch.md) 位于文档目录，安装 Skill 时无需复制。命令能否使用取决于 CLI 版本及工作区能力。

原版 `examples/full-pipeline.md` 中的角色历史查询示例保持原样。对于要求指定资产类型的 CLI，请使用 `mangaflow asset history <assetId> --type character`。

## 媒体

六语首页、图集与本页共引用 19 个独立的 GitHub Release 附件，包括 16 张截图、封面、GIF 和 [MP4 演示下载](https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/series-demo.mp4)。ZIP 中仅附品牌图与架构图两张 SVG。下载源文件不会打包媒体附件。在线展示需在发布后验证。

## 测试范围

本次核对文件内容、文档相对路径和附件名称。未运行生成、扣费或导出任务。接入表沿用先前候选版的宿主测试记录。该次 Windows 隔离安装使用 npm 11.20.0 时出现错误，改用 npm 10.9.4 后通过，原因尚未确定。
