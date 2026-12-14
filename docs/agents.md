# Agent setup · 兼容性与实测矩阵

[English](../README.md) · [中文](../README.zh-CN.md) · [Official installer](https://mangaflow.cn/cli/install) · [Skill](../skills/mangaflow-cli/SKILL.md)

## Choose one installation · 二选一

**Official bundle.** For a new installation, follow the official installer. It installs the CLI globally via npm and replaces the Skill in its destination. The default is `$CODEX_HOME/skills/mangaflow-cli` or `~/.codex/skills/mangaflow-cli`. To change it, pass `--skill-dir` with the complete target path ending in `mangaflow-cli`. Keep only one active copy. On Windows PowerShell 5.1 use `curl.exe` for curl commands.

**Repository edition.** To use the exact Skill in this checkout, install only the CLI, then copy the entire [mangaflow-cli folder](../skills/mangaflow-cli) under the host's skill root. Keep `commands/` and `examples/`. For hosts that accept local ZIPs, package just this skill, following the host's root-folder rules. Never upload the entire GitHub release as a skill. Check a downloaded installer before executing it.

**官网配套版**适合首次安装。安装器会覆盖目标目录中的同名 Skill。**仓库版**沿用 GitHub 主分支的 Skill 1.29。使用仓库版时只装 CLI，再将整个技能目录复制到下表对应位置，避免两份同名 Skill 同时启用。Windows PowerShell 5.1 请把下载命令里的 curl 写成 curl.exe。

```sh
curl -fsSL https://tos.taojinseek.com/mangaflow-cli/releases/install.cjs -o install.cjs
```

```sh
node install.cjs --channel production --cli-only
mangaflow --version
mangaflow auth status
```

If signed out, run `mangaflow login web` and authorize in the browser. Restart the agent and check `mangaflow capabilities`. A network failure alone does not indicate expired credentials. Node.js ≥20.18.1, npm, a writable npm prefix and the CLI on the host's PATH are required. On Windows, the isolated installation succeeded with npm 10.9.4. See [test notes](verification.md) for a local npm 11 failure.

在需要使用 Skill 的项目目录中，也可用 [skills CLI](https://github.com/vercel-labs/skills) 安装本地副本。把下面的路径换成解压后的项目根目录，最后一个参数换成所用平台的标识。已经复制过 Skill 就跳过本步。

```sh
npx skills add /path/to/mangaflow-cli-skills --skill mangaflow-cli --copy -a codex
```

## Host compatibility · 2026-12-14

These results come from the earlier bilingual candidate. Host loading was not retested with the unchanged 1.29 Skill.

下表沿用先前双语候选版的接入记录。本次保留原版 Skill 1.29，未重新测试宿主加载。

- **Loaded** — host returned an enabled project Skill. 宿主已识别，未跑付费生产。
- **Copied** — skills CLI wrote the files and their contents matched. 测试了安装目录，未验证宿主调用。多个平台共用同一目录。
- **Documented** — vendor documents skills or imports. 官方支持相关机制，尚未在该宿主验证 MangaFlow。
- **Connector / Limited** — separate integration or uncertain local command access. 需独立连接器或本地工具权限待核实。

Every row requires the agent process to run the CLI, read the selected files and reach MangaFlow over HTTPS. The last column identifies the specific permission to verify. A remote container needs its own CLI, files and browser authorization. These are prerequisites, not grants. No end-to-end generation certification is implied.

所有平台都要在**实际运行命令的环境**核对命令执行、素材目录读写和 HTTPS 出站三项权限。桌面端已登录不保证容器内已登录。无本地命令权限时，改用允许执行 CLI 的本地宿主。只授权需要的文件夹，切勿把账号令牌粘贴给模型。

### 中国市场

| 平台与官方入口 | Skill 安装与发现 | 证据 | 执行前检查 |
| --- | --- | --- | --- |
| [腾讯 WorkBuddy](https://www.codebuddy.cn/docs/workbuddy/From-Beginner-to-Expert-Guide/Function-Description/Skills-Market) | 专家·技能·连接器。优先使用有权限的 MangaFlow 漫剧创作助手 CLI 连接器 | Connector | 核验了[正式清单](https://tos.taojinseek.com/mangaflow-cli/releases/manifest.json)中的连接器包，元数据要求 ≥4.24.0。未验商店上架。检查独立 profile、设备授权及文件许可 |
| [智谱 ZCode](https://zcode.z.ai/cn/docs/skill) | 设置 → 技能 → 导入，或 `~/.zcode/skills/`，新会话输入 `$` | Documented | 选 ZCode Agent，确认终端能找到 CLI，授权项目文件和网络 |
| [千问办公 QwenWork](https://qwenwork.cn/docs/features/skills) | 国内版个人目录 `~/.qwenworkcn/skills/` | Documented | 在办公任务实际运行环境测试本地命令，检查文件夹和网络权限 |
| [Kimi Work](https://www.kimi.com/features/skills) | 桌面端技能页上传单技能 ZIP，保留引用文件 | Documented | 在 Work 模式授权工作目录，确认命令可用及可联网 |
| [豆包工作](https://open.doubao.com/document/doubao-developer-guide/skill-integration-guide) | 企业自定义技能按开放平台流程发布并启用 | Limited | 管理员授权范围、连接器和本机 Shell 独立核实，未确认能直连本机 CLI |
| [百度搭子 DuMate](https://cloud.baidu.com/discover/dumate-personal-overview-workspace.html) | 技能 → 安装技能 → ZIP | Limited | 先检查所在工作区是否开放 Shell、文件和网络，仅导入说明不足以执行 |
| [Kimi Code CLI](https://www.kimi.com/code/docs/kimi-code-cli/customization/skills.html) | `.agents/skills/` · `kimi-code-cli` | Copied | 在同一终端检查 PATH、项目授权及联网 |
| [Qwen Code](https://qwenlm.github.io/qwen-code-docs/en/users/features/skills/) | `.qwen/skills/` · `qwen-code` | Copied | 核对命令审批、工作区信任和沙箱网络 |
| [腾讯 CodeBuddy](https://www.codebuddy.cn/docs/ide/Features/Skills) | `.codebuddy/skills/` · `codebuddy` | Copied | 确认 IDE 终端、项目文件和网络权限 |
| [TRAE 中国版](https://docs.trae.cn/ide_skills?lang=zh) | `.trae/skills/` · `trae-cn` | Copied | 选择可运行终端的智能体，检查工作区与联网权限 |
| [Qoder](https://docs.qoder.com/qoder/skills) | Extensions → Skills 导入 ZIP，输入 `/` 查看 | Documented | 确认执行授权、工作目录和外部请求 |

### International hosts

| Host & official instructions | Installation root · skills CLI ID | Evidence | Check in the execution environment |
| --- | --- | --- | --- |
| [Codex](https://developers.openai.com/codex/skills) | `.agents/skills/` · `codex` | Loaded | Approve workspace access, commands and network under the active sandbox policy |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/` · `claude-code` | Copied | Check Bash, file and outbound permissions |
| [Cursor](https://cursor.com/docs/context/skills) | `.agents/skills/` · `cursor` | Copied | Check Agent terminal approval and local vs remote workspace |
| [OpenCode](https://opencode.ai/docs/skills/) | `.agents/skills/` · `opencode` | Copied | Allow skill discovery and shell execution, verify project and network scope |
| [OpenClaw](https://docs.openclaw.ai/skills) | Workspace `skills/` | Documented | Check the gateway or container's CLI, mounts and egress |
| [Gemini CLI](https://geminicli.com/docs/cli/using-agent-skills/) | `.agents/skills/` · `gemini-cli` | Copied | Check workspace trust, shell approval and sandbox networking |
| [GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills) | `.agents/skills/` · `github-copilot` or manual `.github/skills/` | Copied | Verify trusted directory, terminal tools and network access |

## Read-only check · 无生成验收

> Use mangaflow-cli. Report only the CLI version, login state and whether the workflow, canvas and film tools are available. Do not upload, generate, edit or share anything.

> 用 MangaFlow 只检查 CLI 版本、登录状态和工作流、画布、成片功能。不要上传、生成、修改或分享。缺少授权时告诉我停在哪一步。

See [account recovery](../skills/mangaflow-cli/commands/account.md) and [budget rules](../skills/mangaflow-cli/commands/generation-spend.md).
