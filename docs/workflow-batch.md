# 工作流一键生成

用户要求在工作流内一键生成已有剧集或补齐剧集资产图时，在原项目提交一个批次。在 `mangaflow capabilities` 中核对整集功能 `features.workflowBatch` 或单集资产功能 `features.workflowAssetBatch`。旧版本缺少 CLI 路由且原生功能已启用时，指向工作流页面的「一键生成」。若返回 `NATIVE_DISABLED`，告知用户当前环境的整集批次尚未启用。

## 选剧集并询价

在当前工作区绑定项目，或给每条命令传 `--project-id <projectId>`。整集批次使用 `mangaflow workflow config` 和 `mangaflow workflow targets`，按 `nextCursor` 翻页，用真实的 `chapterId` 选集。目标已占用时，按返回的 `activeRunId` 或错误详情中的 `runId` 查看原批次。

- **整集或多集**。剧情演绎项目支持多参生视频。一份计划中的 `chapterIds` 对应一个批次。`executeThrough` 依次为 1 解析剧本并提取资产、2 生成资产、3 自动分镜、4 生成分镜视频。默认执行到 3。用户指定生成视频时传 4。只要求成片剪辑时使用成片中心。
- **补资产图**。用 `mangaflow workflow config --asset-only` 读取适用配置，使用一个已有剧集 ID，在询价和提交时均传 `--asset-only`。省略 `assetTargets` 时筛选该集符合条件的资产。限定目标时用 `"assetTargets":[{"type":"character","uuid":"实际资产ID"}]`，类型支持 `character`、`scene`、`prop`。报价涵盖所需主体与变体。收到 `nothingToGenerate: true` 即可交付。
- 可用 `images.txt2imgModelId`、`images.img2imgModelId`、`images.aspectRatios`（character、scene、prop）、`images.resolution`、`video.modelId`、`video.aspectRatio`、`video.resolution` 和 `video.durationSeconds` 覆盖项目设置，模型 ID 以字符串传入。省略时读取报价中的有效配置。

将三集做到视频的计划如下，使用时替换为实际剧集 ID 并保存为 UTF-8 的 `plan.json`。

```json
{"chapterIds":["chapter-A","chapter-B","chapter-C"],"executeThrough":4}
```

```sh
mangaflow workflow cost --data @plan.json
```

## 确认、提交和恢复

向用户展示剧集、阶段、模型、`estimatedTotalPoints`（所选范围的预估）及 `confirmPoints`（创建本批次需要确认的积分）。即使启动确认积分为 0，后续生成仍可能按派发计费。实际总消耗可能超过预估。取得对上述范围和计费方式的确认后，用原 `quoteId` 和精确的 `confirmPoints` 提交。交互终端也可用 `mangaflow workflow run --data @plan.json` 在同一命令中查看并确认报价。

```sh
mangaflow workflow run --quote-id <quoteId> --confirm-cost <confirmPoints> --idempotency-key <requestKey>
mangaflow workflow show <runId>
mangaflow workflow wait <runId>
mangaflow workflow tasks <runId> --status issues
```

`run` 和 `continue` 都支持 `--wait`。等待超时或断网后沿用原 `runId`。若提交回包丢失，重放 stderr 中含原项目、报价和幂等键的命令。资产批次的重放命令也含 `--asset-only`。报价过期或版本冲突时重新读状态、报价并确认。

当 `show` 返回 `actions.canContinue` 时，用 `mangaflow workflow recovery-cost <runId>` 查看剩余任务、预估积分和 `unknownCostItems`。确认恢复范围和费用后，使用恢复报价中的版本和积分提交。

```sh
mangaflow workflow continue <runId> --revision <revision> --quote-id <quoteId> --confirm-cost <confirmPoints> --idempotency-key <newRequestKey>
```

从 `workflow show` 回读 `summary`、`billing.chargedPoints`、`billing.refundedPoints`、`billing.netPoints` 和 `settlement.status`，交付 `webUrl`。结算仍在进行时标明当前金额与状态。
