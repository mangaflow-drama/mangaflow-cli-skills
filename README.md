<div align="center">

<strong>English</strong> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.vi.md">Tiếng Việt</a> · <a href="README.th.md">ไทย</a>

<p><a href="https://mangaflow.cn"><img src="assets/brand.svg" width="226" alt="MangaFlow"></a></p>

<h1>Any Agent. One Prompt. An Entire Series.</h1>

<strong>Turn your AI agent into a film studio.</strong>

<a href="https://mangaflow.cn/cli/install"><img alt="MangaFlow CLI" src="https://img.shields.io/badge/MangaFlow-CLI-1685e6"></a> <a href="https://agentskills.io/specification"><img alt="Agent Skills" src="https://img.shields.io/badge/Agent-Skills-087e82"></a> <a href="https://github.com/mangaflow-duanju/mangaflow-cli-skills/commits/main/"><img alt="GitHub · main" src="https://img.shields.io/github/last-commit/mangaflow-duanju/mangaflow-cli-skills"></a>

<a href="#start">Quick start</a> · <a href="#architecture">How it works</a> · <a href="#studio">Studio tour</a> · <a href="#agents">Agent setup</a> · <a href="#examples">Examples</a> · <a href="#faq">FAQ</a> · <a href="#community">Contribute</a>

</div>

MangaFlow is an AI filmmaking platform for short drama series and motion comics. Its Agent Skills bring script-to-video production into your local assistant. Go from storyboard generation to a test shot on the infinite canvas, then review an editable cut. You decide which takes to keep and what to spend.

<p align="center">
  <a href="https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/series-demo.mp4"><img src="https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/series-preview.gif" alt="MangaFlow demo showing the script, storyboard, voice and video nodes" width="640"></a><br>
  <a href="https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/series-demo.mp4"><strong>↓ Download the demo</strong></a> · 29 seconds · Mandarin · MP4
</p>

<a name="start"></a>

## Quick start

### 1. Install the CLI and Skill

Use the official installer with Node.js 20.18.1+ and npm. For Codex, run the following in an empty directory after reviewing the script. It installs the CLI globally and replaces the bundled Skill in the target directory. For other agents or this repository’s edition, see the setup guide first. [Installation](https://mangaflow.cn/cli/install) · [Compatibility matrix](docs/agents.md)

**macOS / Linux / PowerShell 7+** · Windows PowerShell 5.1 → `curl.exe`

```sh
curl -fsSL https://tos.taojinseek.com/mangaflow-cli/releases/install.cjs -o install.cjs
```

```sh
node install.cjs --channel production
mangaflow --version
mangaflow auth status
```

Restart the agent. If signed out, run `mangaflow login web` and approve in your browser. Check `mangaflow capabilities` in the same workspace. Never paste a token into chat.

### 2. Give your agent a folder of scripts or a ZIP it can unpack locally

```text
Use the MangaFlow Skill in Workflow mode. Turn these scripts into a short drama series.
Keep the cast, wardrobe and visual style consistent. Compare suitable models by current cost.
Plan the characters, locations, storyboards, video, voices, score, effects and automatic edit.
Show the scope, estimated total and any unpriced work. Wait for my approval before paid work.
Return an MP4 per episode and a Jianying draft where available.
```

> One brief can start several separately priced stages. The CLI connects to a commercial cloud service. Check the actual quote before approving a batch, even when the amount due at launch is zero.

<a name="architecture"></a>

## How multi-agent orchestration works across episodes

Connecting separate generation APIs leaves you to tune prompts, compare providers and recover failed shots. Those decisions get expensive across a series. MangaFlow keeps model options, reusable assets and job receipts in one project. Compare the cost of a usable take, including retries.

![Single-session history compared with MangaFlow jobs and shared assets](assets/architecture.svg)

With a single chat, each episode adds more scripts, shots and notes to the conversation. With **Workflow as a Tool**, the agent passes an approved scope to MangaFlow. Internal agents and scheduled jobs handle production stages. The caller keeps IDs, reviews exceptions and returns to saved results.

A smaller tool-capable model can follow the same steps as a flagship model. Designing for 100, 500 or 1,000 episodes is an architectural goal. No throughput or reliability benchmark at those scales is claimed.

<a name="studio"></a>

## Studio tour

### Workflow · From script to video

Parse scripts into characters, locations and props. Approve references, match voices and check framing before batch video production. On enabled deployments, an existing episode batch can run through storyboard video. Automatic editing is a separate step.

![Storyboard prompts and reference assets](https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/storyboards.webp)

[Workflow ↗](docs/workflow-batch.md) · [Full gallery](docs/gallery.md)

### Canvas · Direct a scene

Explore costume and lighting with AI image generation. Connect a reference to a video node, compare takes and adjust the camera or actor positions. Watch the node graph beside the Agent panel. Check the saved result before moving on.

![Connected image nodes with the Agent panel on the right](https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/canvas.png)

[Canvas ↗](skills/mangaflow-cli/commands/canvas-pipeline.md) · [Full gallery](docs/gallery.md)

### Editing · Finish the episode

Cut selected shots with subtitles, music and sound effects when enabled. Review the timeline, change a voice or reread one mispronounced word. Replace a single shot, run AI review and download the MP4 or available Jianying draft. Burned-in subtitle removal is a separate Canvas tool.

![Film Center preview and multitrack timeline](https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/timeline.png)

[Editing ↗](skills/mangaflow-cli/commands/film-center.md) · [Full gallery](docs/gallery.md)

### AI director decisions and model selection

For AI video generation, try a quiet exchange and an action shot before committing to a model such as MiniMax H3, if available. Keep references fixed. Compare character consistency, camera movement, timing and cost. Rework the weaker shot. The current project catalog and quote determine availability and pricing.

<a name="agents"></a>

## Agent setup

Use an agent that can run local commands, read project files and reach MangaFlow. Codex and Claude Code use different directories. WorkBuddy has a dedicated connector. Check the matrix for other hosts and verification levels.

[Compatibility matrix](docs/agents.md) · [Installation](https://mangaflow.cn/cli/install) · [Command guide](skills/mangaflow-cli/SKILL.md)

<a name="examples"></a>

## Try a scene at a rainy station

> Canvas · Design a courier in a yellow raincoat. Quote two portraits under a platform light and wait for approval.

> Video · Use the selected portrait. Push in as she opens a wet envelope. Hold on her reaction. Quote one shot first.

> Editing · Cut the three selected shots, let the train whistle bridge the cut and add subtitles. Show the quote.

> Repair · In episode 2, reread only the place name in the last line. Keep the picture and let me audition it before applying.

<a name="faq"></a>

## FAQ

**Can I start with one episode?**

Yes. New single episodes default to Canvas. An explicit mode or an existing project takes precedence.

**What if the agent disconnects?**

Look up the original run or job ID. Check saved output and billing before retrying. A wait timeout does not cancel the job.

**What is public?**

This repository contains instructions and examples. The CLI is distributed separately. Cloud generation needs an account and may consume points. No standalone open-source license is included here.

<a name="community"></a>

## Contribute

Report a problem with the agent, OS, CLI version, expected result and redacted output. For a documentation change, include a reproducible example. Keep credentials, private scripts and share links out of issues.

[Report an issue](https://github.com/mangaflow-duanju/mangaflow-cli-skills/issues) · [Release notes](docs/release.md) · [MangaFlow](https://mangaflow.cn)
