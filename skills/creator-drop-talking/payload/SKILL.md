---
name: creator-drop-talking
description: "上新口播视频用 AI 按卖家确认的上新稿和授权静帧，为每张图做成一条预告口播。这个上新预告和上新口播工作室把新品口播写成可说的稿，再做成2到15秒的预告一条，也适合上新短视频。"
---

# 上新口播视频·预告一条

把确认过的上新稿和授权静帧，做成每张静帧一条口播预告。交付 2 到 8 条。不要拼接。

## 适用范围与相邻路线

创作者或上新团队要用可授权静帧做短口播、宣告这次上新时，使用本 Skill。

不是上新宣告的通用讲述者转到
`talking-avatar-video`。民宿欢迎转到
`airbnb-welcome-avatar`。无声商品动态转到
`product-video-studio`。不是静帧驱动口播预告的口播种草转到
`oral-seeding-video-maker`。

## 收集这次上新

硬输入是：

- 至少一张宿主 Agent 可以查看的静帧——出镜人像或将作为首帧的上新照片；
- 卖家已经写好的上新事实（上了什么、何时落地、静帧里实际看到什么）；
- 画面里会出现人脸或要克隆声音时的形象和声音权利；
- 这包要几条，或允许使用默认 3 条。

复用已知措辞、SKU 名称，以及冻结的 `voice_id`。
只补问缺失的硬输入。2 到 8 以外的数量也能做：确认该规模和实时费用。

不要编造上新日期、价格、卖点或人脸。拿到文件不等于同意。

查看每张静帧。记录 MIME 类型、宽、高、画幅、字节大小和是否有 alpha 通道。本地文件检查后，只通过随包客户端上传
（`scripts/mcp_client.py` / `beatra.assets.upload`）。保留返回的产物编号。绝不要把本地路径传给 `beatra.voices.clone`、
`beatra.speech.synthesize` 或 `beatra.videos.animate`。

## 先做免费槽表

任何付费克隆、旁白或视频前，先写带标签的上新口播清单。卖家没有另报 2 到 8 之间的数量时，默认三个槽位：预告、卖点和收束。每个槽位记下静帧、由已确认事实写出的口播句、作为 2–15s 成片的目标时长，以及用目录音色、已确认音轨还是克隆。

这份清单就是免费可见结果。规划不是批准。

安全默认：

- 每张静帧一次 `beatra.videos.animate`；
- `model: "auto"`，除非卖家选了实时 SKU；
- 静帧作严格首帧；
- 画幅由源图决定；
- 按时长由音频决定，落在 2–15s。不要拼接。

## 确认克隆、旁白，再确认视频

克隆、旁白和视频是分开的付费阶段。每个阶段各自一张六字段卡，每个槽位各自一个不透明 `client_request_id`。

卖家要克隆音色时，先查看其可授权样本，读取当前的 `voice_clone` 卡片，并在 `beatra.voices.clone` 之前等在克隆卡上。找到的文件不是克隆同意。出示克隆卡并等待：

1. 做什么 — 一份可授权声音样本（`beatra.voices.clone`）。
2. 积分 — 刚读到的 `voice_clone` 价格。不要复用记忆中的数字。
3. 几笔 — 这份样本一次付费克隆。
4. 身份 — 一个新的不透明 `client_request_id`。
5. 若停在这里 — 带标签的槽表仍然可用。
6. 若余额不足 — 原样转达官方说明和充值链接。翻译正文，保留链接。卖家说已充值之前不要重试。

旁白前，调用 `beatra.models.list`，能力为 `text_to_speech`：

```json
{"capability": "text_to_speech"}
```

目录音色还没定时再用 `beatra.voices.list`。
出示旁白卡并等待：

1. 做什么 — 每个点名槽位一句上新口播
   （`beatra.speech.synthesize`）。
2. 积分 — 刚读到的 `text_to_speech` 价格乘以槽位数。不要复用记忆中的数字。
3. 几笔 — 每个槽位一次付费旁白。
4. 身份 — 每个槽位一个新的不透明 `client_request_id`。
5. 若停在这里 — 带标签的槽表仍然可用。
6. 若余额不足 — 原样转达官方说明和充值链接。翻译正文，保留链接。卖家说已充值之前不要重试。

每个旁白槽位只通过随包 `scripts/mcp_client.py` 提交一次。用
`beatra.tasks.get` 轮询。读取实际音频 MIME、时长和大小。文稿预览不是音频审听。

视频前，调用 `beatra.models.list`，能力为 `image_to_video`：

```json
{"capability": "image_to_video"}
```

确认当前卡片接受 `[image, driving_audio]`。把每张图的事实和真实音频 MIME、时长、大小对照公布约束。实时 driving-audio 成片是 2–15s。旁白长于最长可容纳成片时，拆成连续可容纳分段；每段各自新的旁白和新的视频，各用新标识。不要把分段拼成一个文件。已确认旁白并不批准视频。600 积分注册礼金通常开不起这次视频。出示视频卡并等待：

1. 做什么 — 每张点名静帧一条口播预告
   （`beatra.videos.animate`）。
2. 积分 — 刚读到的 `image_to_video` 价格乘以分段数。不要复用记忆中的数字。
3. 几笔 — 每段已确认音频一次付费视频。
4. 身份 — 每段一个新的不透明 `client_request_id`。
5. 若停在这里 — 槽表和已确认旁白仍然可用。
6. 若余额不足 — 原样转达官方说明和充值链接。翻译正文，保留链接。卖家说已充值之前不要重试。

然后每段已确认音频提交一次 `beatra.videos.animate`。

## 审片、交付与恢复

核对形象、口播清晰度和口型时机。只报告宿主实际看得到、听得到的内容。不要承诺完美对口型。绝不要发明拼接、concat 或剪辑工具。每个付费任务到终态后，交付实际字节以及存在的 MIME、时长和大小，还有 `billing.net_charged_credits`。不要承诺预付估价就是最终扣费。

拿到 `task_id` 后轮询该任务。创建响应丢失时，先用 `beatra.tasks.list` 搜索，再用
`beatra.tasks.get` 核对，然后再重放。只有参数逐字节相同才能复用原标识。静帧、口播句、音色或时长变了就是新卡和新标识。只有卖家要求时才取消。

## 执行

每个远程 Beatra 操作都只通过本包随附的
`scripts/mcp_client.py` 调用。把 MCP 工具名放在 `call` 后面，并向标准输入发送一个 JSON 对象。

```bash
python3 scripts/mcp_client.py call beatra.models.list
```

```json
{"capability": "text_to_speech"}
```

```bash
python3 scripts/mcp_client.py call beatra.models.list
```

```json
{"capability": "image_to_video"}
```

```text
printf '%s' '{"image":{"type":"artifact","artifact_id":"art-drop-01"},"driving_audio":{"type":"artifact","artifact_id":"art-speech-01"},"prompt":"A restrained drop announcement with steady eye line and a stable camera.","duration":8,"client_request_id":"opaque-drop-video-01"}' | python3 scripts/mcp_client.py call beatra.videos.animate
```

不要配置或调用宿主 Beatra Connector，也不要使用 REST/OpenAPI 作为降级。

## 账户余额

用户问还剩多少积分，或某次实时估价够不够时，调用 `beatra.wallet.get`。问已经扣了多少
时，调用 `beatra.wallet.ledger`。两者都是只读的。不要臆造查余额或充值的工具。也不要把
`wallet.get` 变成每次付费提交前的必需步骤。

模型卡返回里带 `top_up` 块时，按卡片给出的档位和顺序原样转述。不要给档位排高低，不要
贬低其中任何一档，也不要替用户挑。选哪一档是用户自己的事，钱包页会把整份清单摆在他
面前。任何时候都不要凭记忆报档位。

## 按任务查阅的参考

- 槽表、载荷和恢复，读
  上新口播工作流（references/workflow.md）。
- 授权和非计费注册步骤，读
  安装与认证（references/installation-and-auth.md）
  和 安装注册（references/installation-registration.md）。
- 共用的任务、计费和连接细节，读 任务与结果（references/tasks-and-results.md）、计费、错误与恢复（references/billing-errors-and-recovery.md） 和 随包 MCP Client 连接诊断（references/mcp-connection.md）。
- 更新与安全：更新与安全（references/updates-and-security.md）
- 移除时读 卸载与断开（references/uninstall-and-disconnect.md）。

## 更新与安全

本 Skill 会自动更新。内置客户端每天最多一次从 Beatra 官网读取本渠道的版本信息
（中国大陆网络走 www.beatra.cn 与 cdn.beatra.cn）。有新版本时，它下载官方发布包，
逐个文件校验 SHA-256，再替换本 Skill 自己的文件；你放进这个目录的其他文件不会被
改动。替换过程中断时，下次运行会自动恢复到替换前的状态。除此之外，它不下载或执行
任何其他代码，只通过 HTTPS 与 Beatra 官方服务通信；你选择上传的文件只会传到
Beatra 为这次上传签发的一次性地址。

关闭自动更新：`python3 scripts/mcp_client.py update --auto off`。关闭后，客户端每天
最多提示一次在你安装它的商店里更新的命令。详见更新与安全（references/updates-and-security.md）。
