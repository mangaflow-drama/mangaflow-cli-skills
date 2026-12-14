# Release notes · 发布说明

[README](../README.md) · [中文首页](../README.zh-CN.md) · [兼容矩阵](agents.md) · [验收记录](verification.md)

## Suggested GitHub metadata

**Description**

MangaFlow Agent Skills for AI filmmaking. Turn scripts into short drama series with shared characters, storyboards, batch video generation and automatic editing.

**Website**  [mangaflow.cn](https://mangaflow.cn)

**Topics**

```text
agent-skills, ai-filmmaking, ai-video-generation, ai-image-generation, ai-short-drama, script-to-video, storyboard-generation, character-consistency, video-editing, workflow-automation, batch-video-production, multi-agent, motion-comics, cli, mangaflow
```

## What changed

- English landing page and five complete translations. The logo and production diagram live in Git. The 29-second demo, GIF and product screenshots use versioned external URLs.
- The 37 files under `skills/` match the upstream Skill 1.29. The [batch workflow guide](workflow-batch.md) is a standalone reference for users with compatible CLI and workspace support.
- The public GitHub tree contains the Skill. The official installer ships the CLI and its own paired Skill. Cloud generation is a separate commercial service.

## 发布前核对

1. 从 [GitHub 基线](https://github.com/mangaflow-duanju/mangaflow-cli-skills/commit/70e9352edc6c6dbd39fb5345be0f7a3edcecca26) 对比最新主分支，保留上游的 `skills/` 目录。本次只更新首页、文档和两张 SVG。
2. 将 19 个媒体文件作为同一仓库 `media-v1` Release 的独立附件，沿用文件名。公开后检查下载内容、图片及 GIF 的页面预览。主分支不提交这些附件。
3. 在 PR 预览中复核浅色和深色主题、手机换行、徽章、六语导航及视频文件链接。请由维护者确认素材公开权、许可证和仓库设置。没有加入算力金额、固定模型价格、千集实测或排名承诺。
4. 在干净环境选择一个安装渠道，执行[只读检查](agents.md)。若需上线前真实试产，另行确认预算、工作区、模型和授权范围。先验证一个代表镜头，再决定批量规模。

## 设计与事实来源

| 参考 | 本次采用的做法 |
| --- | --- |
| [HyperFrames](https://github.com/heygen-com/hyperframes) · [Video Shotcraft](https://github.com/vincentwei1021/video-shotcraft) | 首屏先看实际产物，故事示例从同一场戏展开 |
| [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) · [Remotion Skills](https://github.com/remotion-dev/skills) | 安装与操作参考分层，按工作阶段跳转，减少入口重复 |
| [MangaFlow 官方产品页](https://mangaflow.cn/ai-comic-drama/) · [官方安装页](https://mangaflow.cn/cli/install) | 真实产品界面、安装渠道、生产与交付路径 |
| [MiniMax H3](https://design.minimaxi.com/h3) | 模型仅作选型示例，实际可用性以 MangaFlow 项目为准 |

本页为建议文案。未修改 GitHub About、Topics、正式分支或 Release。
