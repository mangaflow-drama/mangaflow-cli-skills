# Inside MangaFlow · 实际产品界面

[README](../README.md) · [简体中文](../README.zh-CN.md) · [Full MP4 · 原片](https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/series-demo.mp4)

[![MangaFlow 一键一部短剧 · 重制版封面](https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/series-cover.jpg)](https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/series-demo.mp4)

Screens from different projects illustrate the individual tools. The film above shows one continuous demo. Prices and model names in screenshots reflect the capture date. Check the current quote in your workspace.

以下截图来自不同项目。首页和参数面板中的历史价格仅为拍摄当时的界面信息。工作流五图来自[官网产品页](https://mangaflow.cn/ai-comic-drama/)，末图来自[成片中心公开示例](https://app.mangaflow.cn/film-center?jobId=workflow-1)，其余为团队提供的产品截图。

## 01 · Home · 首页创作入口

![Home · 首页创作入口](https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/home.png)

## 02 · Workflow · 输入分集剧本

![Workflow · 输入分集剧本](https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/script.webp)

## 03 · Cast, locations and props · 人物、场景和道具

![Cast, locations and props · 人物、场景和道具](https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/assets.webp)

## 04 · Storyboard · 分镜、对白和视频提示词

![Storyboard · 分镜、对白和视频提示词](https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/storyboards.webp)

## 05 · Video references · 参考素材和生成设置

![Video references · 参考素材和生成设置](https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/video-settings.webp)

## 06 · Takes · 镜头顺序与视频预览

![Takes · 镜头顺序与视频预览](https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/preview.webp)

## 07 · Canvas · 无限画布和右侧 Agent 面板

![Canvas · 无限画布和右侧 Agent 面板](https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/canvas.png)

## 08 · Batch settings · 画布一键生成与多集选择

![Batch settings · 画布一键生成与多集选择](https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/canvas-batch.png)

## 09 · Character design · 角色参考与生图

![Character design · 角色参考与生图](https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/character.png)

## 10 · Camera angles · 多角度构图

![Camera angles · 多角度构图](https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/angles.png)

## 11 · Blocking · 导演台人物调度

![Blocking · 导演台人物调度](https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/blocking.png)

## 12 · Edit from source · 剧本和视频输入

![Edit from source · 剧本和视频输入](https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/script-edit.png)

## 13 · Automatic editing · 字幕、配乐与音效

![Automatic editing · 字幕、配乐与音效](https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/auto-edit.png)

## 14 · Film Center · 分集与字幕列表

![Film Center · 分集与字幕列表](https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/film-center.png)

## 15 · Timeline · 逐轨检查声音、字幕与画面

![Timeline · 逐轨检查声音、字幕与画面](https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/timeline.png)

## 16 · Review · 审片意见和右上角导出入口

![Review · 审片意见和右上角导出入口](https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/public-review.png)

## Repair and export · 局部修复和工程交付

A reread creates a candidate. Audition it before applying it to the saved edit. Download each available artifact from the completed job. Replace JOB with the returned job ID. The two commands below download existing artifacts only.

按[对白重读](../skills/mangaflow-cli/commands/film-dialogue.md)定位并试听候选。确认采用后再更新工程。用[任务回执](../skills/mangaflow-cli/commands/film-center.md)里的真实任务 ID 替换 JOB，确认对应产物已就绪。

```sh
mangaflow film tasks download JOB --kind mp4 --output final.mp4
mangaflow film tasks download JOB --kind draft --output jianying.zip
```
