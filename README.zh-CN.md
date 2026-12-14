<div align="center">

<a href="README.md">English</a> · <strong>简体中文</strong> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.vi.md">Tiếng Việt</a> · <a href="README.th.md">ไทย</a>

<p><a href="https://mangaflow.cn"><img src="assets/brand.svg" width="226" alt="MangaFlow"></a></p>

<h1>任何 Agent，一句指令，一整部剧。</h1>

<strong>Any Agent. One Prompt. An Entire Series.</strong>

<a href="https://mangaflow.cn/cli/install"><img alt="MangaFlow CLI" src="https://img.shields.io/badge/MangaFlow-CLI-1685e6"></a> <a href="https://agentskills.io/specification"><img alt="Agent Skills" src="https://img.shields.io/badge/Agent-Skills-087e82"></a> <a href="https://github.com/mangaflow-duanju/mangaflow-cli-skills/commits/main/"><img alt="GitHub · main" src="https://img.shields.io/github/last-commit/mangaflow-duanju/mangaflow-cli-skills"></a>

<a href="#start">快速开始</a> · <a href="#architecture">生产架构</a> · <a href="#studio">三种创作方式</a> · <a href="#agents">国内外 Agent 接入</a> · <a href="#examples">创作示例</a> · <a href="#faq">常见问题</a> · <a href="#community">参与改进</a>

</div>

MangaFlow 是面向创作者和制作团队的 AI 漫剧与短剧制作平台。把分集剧本交给本地 Agent，它可以通过这个 Skill 调用工作流、在无限画布上试镜，再把成片和可继续修改的剪辑工程交给你。用哪版镜头、花多少积分，由你决定。

<p align="center">
  <a href="https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/series-demo.mp4"><img src="https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/series-preview.gif" alt="从剧本进入画布，查看分镜、配音与镜头生成" width="640"></a><br>
  <a href="https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/series-demo.mp4"><strong>↓ 下载《一键一部短剧》重制版</strong></a> · 29 秒 · 中文 · MP4
</p>

<a name="start"></a>

## 快速开始

### 1. 安装 CLI 和 Skill

准备 Node.js 20.18.1 以上版本和 npm。使用 Codex 时，在空目录下载并检查官方安装脚本，再运行下方命令。安装器会全局安装 CLI，并替换目标目录中的同名 Skill。使用其他 Agent 或本仓库版本，请先看接入指南。 [官方安装页](https://mangaflow.cn/cli/install) · [兼容性与实测矩阵](docs/agents.md)

**macOS / Linux / PowerShell 7+** · Windows PowerShell 5.1 → `curl.exe`

```sh
curl -fsSL https://tos.taojinseek.com/mangaflow-cli/releases/install.cjs -o install.cjs
```

```sh
node install.cjs --channel production
mangaflow --version
mangaflow auth status
```

重启 Agent。若未登录，执行 `mangaflow login web`，在浏览器完成授权。回到同一工作区执行 `mangaflow capabilities` 核对能力。不要把令牌发到对话里。

### 2. 把剧本文件夹或可在本地解压的 ZIP 交给 Agent，复制这段话

```text
使用 MangaFlow Skill，采用工作流模式，把这批分集剧本制作成完整漫剧。
保持人物、服装和画风一致，按当前报价选择适合剧情、性价比高的模型。
完成角色设计、场景资产、分镜、视频生成、配音、配乐、音效和自动剪辑。
先列出制作范围、预估总积分和暂时无法报价的项目，所有付费操作等我确认。
按集交付 MP4，支持时一并导出剪映工程。
```

> “一键生成漫剧”可以从一句话开始，制作过程可能分多次计费。MangaFlow 云端提供商业服务。即使启动确认积分为零，也要核对后续按实际派发计费的部分。

<a name="architecture"></a>

## 让 Agent 调用整套影视生产流程

自己接模型，要花时间找渠道、调提示词、处理失败。批量制作长剧时，评估成本还得算上反复抽卡和返工。MangaFlow 把模型选择、共享资产和任务回执放在项目里，方便按一条可用镜头的实际成本选方案。

![单会话累积历史与云端保存任务、资产的区别](assets/architecture.svg)

如果所有分集、分镜和修改记录都留在同一段对话里，越往后越容易漏掉早期设定。MangaFlow 采用 **Workflow as a Tool**。外部 Agent 提交确认过的范围，平台内部由多个 Agent 和任务调度系统分阶段处理。外部只需记录任务 ID、检查异常、读回结果。

能调用工具的轻量模型也可以按这条路径工作。100 集、500 集到 1,000 集是架构面向的生产规模，尚无这些规模的公开压测结论。

<a name="studio"></a>

## 三种创作方式

### 工作流 · 从分集剧本到批量生成镜头

从原稿提取人物、场景和道具，复用角色造型并匹配音色。先看构图和分镜节奏。已开放批次功能的工作区可以把已有多集推进到分镜视频，再单独发起自动剪辑。

![工作流分镜、提示词和参考资产](https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/storyboards.webp)

[Workflow ↗](docs/workflow-batch.md) · [全部真实截图](docs/gallery.md)

### 无限画布 · 像导演一样试镜

先用生图比较服装和布光，再把定稿参考图连接到视频节点。调整机位、人物调度和运镜，对比不同版本。右侧是 Agent 面板，左侧保留节点关系和结果，随时可以接手细调。

![无限画布的图片节点和右侧 Agent 面板](https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/canvas.png)

[Canvas ↗](skills/mangaflow-cli/commands/canvas-pipeline.md) · [全部真实截图](docs/gallery.md)

### 智能剪辑 · 从粗剪到交付

选好镜头后，按服务能力开启 AI 自动剪辑、字幕、配乐和音效。在成片中心调整时间轴、换音色、重读错字或替换单镜，再做 AI 审片，导出 MP4 或可用的剪映工程。视频画面里已压制的字幕可另用画布去字幕工具处理。

![成片中心预览和多轨剪辑时间轴](https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/timeline.png)

[Editing ↗](skills/mangaflow-cli/commands/film-center.md) · [全部真实截图](docs/gallery.md)

### 模型选择与导演策略

以工作区可选的 MiniMax H3 为例，先固定人物参考，用一场对话看表情和停顿，再用一场动作戏看运镜和人物一致性。只改效果不理想的一镜。实际可选模型、生成参数和积分以项目模型目录及本次报价为准。

<a name="agents"></a>

## 国内外 Agent 接入

腾讯 WorkBuddy 有独立连接器。智谱 ZCode 可从「设置 → 技能」导入，千问办公和 Kimi Work 也提供技能入口。豆包工作、百度搭子要先确认本机命令权限。Kimi Code、Qwen Code、CodeBuddy、TRAE、Codex 和 Claude Code 的目录及实测范围见接入表。宿主还需能读剧本、执行 CLI 并联网。

[兼容性与实测矩阵](docs/agents.md) · [官方安装页](https://mangaflow.cn/cli/install) · [命令指南](skills/mangaflow-cli/SKILL.md)

<a name="examples"></a>

## 用一场雨夜站台戏试试

> 人物设计｜在画布上设计一位穿黄色雨衣的女信使，给出两版站台灯下的肖像方案，报价后等我确认。

> 生视频｜沿用选中造型。她打开湿透的信封，镜头缓慢推近，在她抬眼时停住。先报一镜的价格。

> 自动剪辑｜把选中的三镜连起来，让汽笛声跨过切点，加上字幕，先给我看报价。

> 局部修复｜第二集最后一句的「重庆」读错了，只重读这两个字。画面不动，先给我试听，确认后再替换。

<a name="faq"></a>

## 常见问题

**只做一集怎么选？**

新做单集默认走画布。指定工作流、已有画布或续改成片时，按你的目标继续。

**中途断线会重复扣费吗？**

等待超时后，远端可能仍在执行。先用原任务 ID 查结果和账单，确认未提交成功再决定是否重试。

**哪些内容公开？**

本仓库公开 Skill 操作说明和示例。CLI 由官网单独分发，云端生成需登录并可能消耗积分。仓库未附独立开源许可证。

<a name="community"></a>

## 参与改进

反馈时请附 Agent 名称、操作系统、CLI 版本、预期结果和脱敏后的错误信息。欢迎提交可复现的文档改进示例。请勿公开令牌、私人剧本和审片链接。

[提交反馈](https://github.com/mangaflow-duanju/mangaflow-cli-skills/issues) · [发布说明](docs/release.md) · [MangaFlow](https://mangaflow.cn)
