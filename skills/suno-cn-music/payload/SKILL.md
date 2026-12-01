---
name: suno-cn-music
display_name: Suno.cn AI 音乐助手
display_name_en: Suno.cn AI Music Assistant
description: 当用户要用 Suno.cn 创作歌曲或歌词、处理参考音频、分离或编辑音轨、转换 MIDI/WAV/乐谱，或查询音乐任务与积分时使用。触发词：AI 作曲、写歌、翻唱、续写、BGM、人声分离、音频处理。
description_zh: 用 Suno.cn 创作歌曲与歌词、翻唱或续写参考音频，并完成音轨分离、音频处理、格式转换和任务查询。
description_en: Create songs and lyrics with Suno.cn, transform reference audio, separate or edit tracks, convert audio formats, and query tasks or credits.
allowed-tools: Bash
version: 2.3.3
author: Suno.cn
slug: suno-cn-music
displayName: Suno.cn AI 音乐助手
summary: 用自然语言完成 AI 音乐创作、参考音频改编、音频处理和作品查询。
homepage: https://www.suno.cn
tags: [AI音乐, AI作曲, AI写歌, 歌词生成, AI翻唱, 歌曲续写, BGM, 人声分离, 音频处理, MIDI]
---

# Suno.cn AI 音乐助手

通过随 Skill 提供的命令行 helper 调用 Suno.cn，完成音乐创作、参考音频改编、音频处理和任务查询。首次使用通过网页授权，不需要用户复制 API Key；部分创建和处理操作会消耗账户积分。

## 何时使用

适用于以下请求：

- 根据主题、风格或歌词生成歌曲、纯音乐、短视频配乐和 BGM。
- 生成歌词，或查询已生成歌曲的歌词。
- 对参考音频执行翻唱、续写、添加人声、添加伴奏或添加音轨。
- 分离人声或音轨，裁剪、合并、降噪或提升音质。
- 在音频、MIDI、WAV 和乐谱 PDF 之间转换。
- 查询账户积分、最近作品和任务状态。

不要用于音乐知识问答、在线播放第三方歌曲、版权归属判断，或 Skill 未声明的音视频操作。不要承诺生成效果或作品商用权利。

## 核心规则

1. 所有网络请求只能通过 `node scripts/suno-client.mjs ...` 发起。不要使用 curl、浏览器脚本、自行拼接 HTTP 请求或 MCP JSON-RPC。
2. 不读取、打印、复述或记录 Skill Key、网站 Token、`SUNO_CN_API_KEY` 或 `~/.suno-cn/credentials.json` 的内容。
3. 不猜测接口、参数、模型名或任务结果。调用前按需读取 @references/api.md，并以 helper 返回的 JSON 为准。
4. 创建或处理任务前，先复述歌曲名称、风格、歌词、参考音频、处理区间等关键参数。若本轮请求没有明确执行意图或关键参数仍有歧义，先询问用户。
5. 收费请求不得静默重试。遇到积分不足或结果未知时，严格执行本文的恢复流程。

## 标准流程

1. **识别任务**：确定属于创作、参考音频、音频工具、格式转换还是查询。
2. **补齐输入**：只询问该操作真正必需的信息。用户未指定可选参数时使用接口默认值，不自行扩写需求。
3. **检查授权**：首次业务请求前执行 `auth status`；未授权时进入网页授权流程。
4. **读取契约**：从 @references/api.md 确认端点、必填参数、枚举、文件限制、默认值和返回格式。
5. **确认提交**：对会消耗积分的创建或处理任务，确保用户已明确要求执行并核对关键参数；无法取得准确积分数时，只说明会消耗积分，不编造价格。
6. **调用 helper**：在 Skill 根目录执行对应命令，只根据 JSON 的 `status`、`error`、`message`、`action` 和业务结果决定下一步。
7. **跟踪任务**：提交成功不等于处理完成。使用返回的任务编号轮询，直到成功、失败或需要用户稍后继续。
8. **交付结果**：直接提供音频、MIDI、WAV 或 PDF 链接；失败时说明服务端返回的业务原因。

## 常用任务路由

| 用户目标 | helper 调用 | 提交前必须具备 |
| --- | --- | --- |
| 查询账户 | `account` | 已完成授权 |
| 生成歌词 | `request POST /mcp/api/gen-lyrics ...` | `inspiration` 或 `title` 至少一项 |
| 生成歌曲或纯音乐 | `request POST /mcp/api/generate ...` | 创作描述或歌词；纯音乐意图需明确 |
| 查询歌曲任务 | `request GET /mcp/api/task/{serial_no}?wait=45` | 任务编号 |
| 上传参考音频 | `upload-reference <file> <operation> [title] [mode]` | 本地 MP3 和五种操作之一 |
| 上传音频工具素材 | `upload-tool <file>` | 支持的本地音频或 MIDI 文件 |
| 音频处理与转换 | `request POST /mcp/api/tool/{action}?wait=45 ...` | 与操作匹配的输入文件或任务编号 |

## 授权流程

```bash
node scripts/suno-client.mjs auth status
node scripts/suno-client.mjs auth start
node scripts/suno-client.mjs auth complete
node scripts/suno-client.mjs auth logout
```

- `auth status` 不是 `authorized` 时，执行 `auth start`，把返回的 `action.url` 作为可点击链接交给用户。
- `action.url` 中的 `code` 是一次性授权请求定位码，不是 Skill Key、网站 Token 或密码。必须把原始 `action.url` 同时作为可点击 Markdown 链接和可复制代码块交给用户；不得加密、哈希、脱敏、截断、二次编码、重组、替换或删除，不生成短链或自行拼接链接。
- 用户确认网页授权完成后执行 `auth complete`；只有返回 `authorized` 才继续原请求。
- `denied` 或 `expired` 需要重新执行 `auth start`。`auth complete [seconds]` 默认等待 180 秒，最长 600 秒。
- 新授权自批准起固定有效三天，使用不会续期。用户要求撤销时执行 `auth logout`，不要手工删除凭证。
- `authorization_paused`、`internal_credential_invalid`、`upstream_authorization_failed`、`authorization_record_invalid`、`permission_service_unavailable` 属于服务异常：保留凭证并稍后重试，不要求用户反复授权。
- `permission_context_invalid` 才需要用户重新确认授权范围；`account_unavailable` 应按账号不可用处理。

## 积分不足与安全恢复

业务返回 `insufficient_credits` 时，向用户说明积分不足并原样提供 `action.url`。链接中的 `source=skill` 不得删除或替换。helper 会保存不含凭证的待恢复操作。

用户表示购买完成后执行：

```bash
node scripts/suno-client.mjs purchase status
```

该命令只刷新余额和待恢复摘要，不会提交任务。把结果告知用户并再次取得明确确认后，才执行返回提示中的 `purchase retry <operation_id>`；最多提交一次。返回 `result_unknown` 或 `operation_state_unknown` 时，先查询任务列表确认是否已提交，禁止直接重试。用户放弃恢复时执行 `purchase clear`。

## 调用示例

```bash
node scripts/suno-client.mjs account
node scripts/suno-client.mjs request POST /mcp/api/gen-lyrics '{"inspiration":"秋夜重逢","style":"温暖民谣"}'
node scripts/suno-client.mjs request POST /mcp/api/generate '{"prompt":"温暖的民谣，木吉他和女声","mv":"chirp-hawk"}'
node scripts/suno-client.mjs request GET '/mcp/api/task/任务编号?wait=45'
node scripts/suno-client.mjs upload-reference ./demo.mp3 cover "歌曲名称"
node scripts/suno-client.mjs upload-tool ./demo.wav
node scripts/suno-client.mjs request POST '/mcp/api/tool/denoise?wait=45' '{"path":"上传返回的path","output_format":"mp3"}'
```

所有命令输出 JSON。完整的字段、限制、返回结构和错误恢复见 @references/api.md。

## 版本

当前 Skill 版本：`2.3.3`。

```bash
node scripts/suno-client.mjs version
```
