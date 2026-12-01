# Suno.cn Skill 调用契约

仅在需要选择接口、组装参数、处理上传或恢复错误时读取本文件。所有网络请求必须通过 `scripts/suno-client.mjs` 发起，默认服务地址为 `https://mcp.suno.cn`。

## 命令格式

```bash
node scripts/suno-client.mjs <command> [...args]
```

| command | 用途 | 主要输出 |
| --- | --- | --- |
| `auth status` | 查询本地授权状态 | `status`、`authorized_at`、`expires_at` |
| `auth start` | 创建网页授权请求 | `status`、`action.url` |
| `auth complete [seconds]` | 等待网页授权完成，默认 180 秒，最大 600 秒 | `status` |
| `auth logout` | 撤销远端授权并清理本地凭证 | `status: logged_out` |
| `account` | 查询昵称、积分和会员状态 | `nickname`、`points`、`vip_status` |
| `request GET <path>` | 调用只读接口 | 接口 JSON |
| `request POST <path> '<json>'` | 调用创建或处理接口 | 接口 JSON |
| `upload-reference <file> <operation> [title] [mode]` | 上传本地参考 MP3 | `serial_nos`、`status` |
| `upload-tool <file>` | 上传本地音频或 MIDI | `path`、`audio_url`、`file_name` |
| `purchase status/retry/clear` | 恢复积分不足时保存的操作 | `status`、`account`、`pending` |
| `version` | 查询当前服务端 Skill 版本 | `latest_version`、`download_url` |

helper 只允许 `GET`、`POST` 和 `/mcp/api/` 路径。命令输出始终为 JSON；失败时读取 `status`、`error`、`message`、`action` 和 `details`，不要解析凭证或请求头。

## 通用任务状态

创建接口通常返回 `serial_nos`，这只表示已提交。查询结果中的状态为：

| 状态 | 含义 | 下一步 |
| --- | --- | --- |
| `queued` 或 `0` | 排队中 | 稍后继续查询 |
| `processing` 或 `1` | 处理中 | 稍后继续查询 |
| `success` 或 `2` | 成功 | 交付 `play_url` 或 `result` |
| `failed` 或 `3` | 失败 | 展示 `fail_msg_show`，停止轮询 |
| `submitted` | 已提交，尚未取得最终状态 | 使用返回的任务编号查询 |

支持 `wait` 的接口把秒数放在 URL 查询参数中，例如 `?wait=45`。默认 `0` 表示立即返回，服务端最大按 60 秒处理；不要把 `wait` 放进 JSON 请求体。

## 音乐与歌词

### 生成歌曲

`POST /mcp/api/generate`

| 字段 | 类型 | 必填 | 默认/约束 |
| --- | --- | --- | --- |
| `prompt` | string | 是，`add_stem` 除外 | 创作描述或自定义歌词 |
| `mv` | string | 否 | 默认 `chirp-hawk`；可用 `chirp-hawk`/`v6`、`chirp-hawk-wild`/`v6-wild`、`chirp-goose`/`v6-mini` |
| `title` | string | 否 | 歌曲名称 |
| `tags` | string | 否 | 音乐风格 |
| `custom_mode` | boolean | 否 | 默认 `false`；自定义歌词或指定时长时设为 `true` |
| `instrumental` | boolean | 否 | 默认 `false`；纯音乐设为 `true` |
| `duration` | integer | 否 | 10-360 秒；仅 V6 自定义非纯音乐模式可用 |
| `reference_operation` | string | 参考创作时是 | `extend`、`add_vocals`、`add_instrumental`、`cover`、`add_stem` |
| `continue_serial_no` | string | 参考创作时是 | 必须来自参考音频准备成功后的任务编号 |
| `continue_at` | integer | `extend` 时按需 | 从第几秒续写，最小为 0 |
| `stem_control_tags` | string | `add_stem` 时是 | 要添加的音轨类型或描述 |
| `vocal_gender` | string | 否 | 人声音色偏好；无明确要求时不传 |

成功返回 `{"serial_nos":["..."],"message":"..."}`。随后查询 `/mcp/api/task/{serial_no}`。

### 续写已有歌曲

`POST /mcp/api/extend`

| 字段 | 类型 | 必填 | 默认/约束 |
| --- | --- | --- | --- |
| `serial_no` | string | 是 | 已有歌曲任务编号 |
| `continue_at` | integer | 否 | 默认 `0`，不能小于 0 |
| `mv` | string | 否 | 默认 V6，枚举同生成歌曲 |

成功返回新的 `serial_nos`，需要继续查询新任务。

### 生成与查询歌词

- `POST /mcp/api/gen-lyrics`：`inspiration`、`title` 至少提供一个；`style` 可选。成功返回 `{"lyrics":"..."}`。
- `GET /mcp/api/lyrics/{serial_no}`：`serial_no` 必填。成功返回任务编号和 `lyrics`。

### 查询任务与作品

- `GET /mcp/api/task/{serial_no}?wait=45`：查询歌曲任务；多个编号可用英文逗号连接。成功返回 `tasks`，完成项包含 `play_url`、`duration` 和 `title`。
- `GET /mcp/api/music?page=1&page_size=10`：查询最近作品；`page` 默认 1，`page_size` 默认 10、最大 20。返回 `list` 和 `page`。

## 参考音频

本地参考音频使用：

```bash
node scripts/suno-client.mjs upload-reference <mp3文件> <operation> [title] [mode]
```

只接受有效 MP3，文件最大 50 MiB。`title` 默认取文件名，`mode` 通常不传。不同操作的时长限制为：

| operation | 用途 | 音频时长 |
| --- | --- | --- |
| `extend` | 续写 | 10-120 秒 |
| `add_vocals` | 添加人声 | 20-480 秒 |
| `add_instrumental` | 添加伴奏 | 20-480 秒 |
| `cover` | 翻唱 | 10-480 秒 |
| `add_stem` | 添加音轨 | 10-240 秒 |

上传返回 `serial_nos` 后，调用 `GET /mcp/api/upload/{serial_no}?wait=45`。只有状态成功后，才能把结果中的参考任务编号作为 `continue_serial_no` 提交 `/mcp/api/generate`；准备中或失败时不得继续创作。

## 音频工具

本地文件先上传：

```bash
node scripts/suno-client.mjs upload-tool <音频或MIDI文件>
```

音频工具上传最大 100 MiB，支持 MP3、WAV、M4A、MP4、MID、MIDI。后续优先使用上传返回的 `path`，不要重复上传。

### 独立转换接口

- `GET /mcp/api/midi/{serial_no}?wait=45`：从已生成歌曲提取 MIDI。若尚无任务会自动提交；返回 `serial_no`、`status` 和完成后的 `result`。
- `GET /mcp/api/wav/{serial_no}?wait=45`：把已生成歌曲转换为 WAV；返回结构同上。
- `POST /mcp/api/improve?wait=45`：提升音质。`serial_no`、`path`、`audio_url` 三选一，输出固定为 16-bit/44.1kHz WAV。

### 通用工具接口

`POST /mcp/api/tool/{action}?wait=45`

| action | 输入字段 | 其他字段与默认值 |
| --- | --- | --- |
| `separate` | `serial_no`/`path`/`audio_url` 三选一 | `type` 默认 0，`model` 可选 |
| `crop-audio` | `serial_no`/`path`/`audio_url` 三选一 | `start`、`end` 必填；`output_format` 默认 `mp3` |
| `denoise` | `serial_no`/`path`/`audio_url` 三选一 | `output_format` 默认 `mp3` |
| `merge` | `serial_nos`/`paths`/`audio_urls` 任一种 | 至少两个值，以英文逗号分隔；`output_format` 默认 `mp3` |
| `music-to-midi` | `serial_no`/`path`/`audio_url` 三选一 | 无其他必填字段 |
| `midi-to-sheet` | `path`/`midi_url` 二选一 | 输入必须是 MIDI |

未等待时返回 `{"serial_no":"...","status":"submitted"}`；完成后 `result` 可能是字符串、数组或带多个音轨名称的对象，保留其中所有结果链接。

## 错误与恢复

| 条件 | 处理方式 |
| --- | --- |
| HTTP 401 / `authorization_required` / `login_expired` | 执行 `auth start`，网页批准后执行 `auth complete` |
| HTTP 402 / `insufficient_credits` | 展示 `action.url`；购买后先执行 `purchase status`，经用户确认后才可 `purchase retry` |
| HTTP 403 / `account_unavailable` | 告知账号当前不可用；不要反复授权 |
| HTTP 409 / `permission_context_invalid` | 引导用户重新确认授权范围 |
| HTTP 429 | 按提示稍后重试，不并发调用 |
| HTTP 502/503 或 `permission_service_unavailable` | 保留授权并稍后重试；不要自动重放收费请求 |
| `task_not_found_in_authorized_scope` | 停止查询，说明该任务不在本次授权范围内 |
| `result_unknown` / `operation_state_unknown` | 先查询任务列表确认是否已提交，禁止直接重试 |
| 参数错误 | 根据 `message` 修正字段；不要改用未声明的端点或枚举 |

授权撤销必须使用 `auth logout`。只有远端撤销成功后 helper 才清理本地凭证；网络失败时保留凭证以便安全重试。

## 完整示例

```bash
node scripts/suno-client.mjs request POST /mcp/api/generate '{"prompt":"温暖的民谣，木吉他和女声","mv":"chirp-hawk"}'
node scripts/suno-client.mjs request GET '/mcp/api/task/123456?wait=45'
node scripts/suno-client.mjs request POST '/mcp/api/tool/crop-audio?wait=45' '{"path":"upload/path.mp3","start":10,"end":40,"output_format":"mp3"}'
```
