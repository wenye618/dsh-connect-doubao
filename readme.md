# dsh-connect-doubao

把豆包网页登录态接入 DeepSeek Harness：**内置网页扫码获取 Cookie**、**账号昵称与积分额度显示**、**主聊天模型选择器里的豆包模型**、**豆包对话 API 调用**、**豆包工作每日签到（在线打卡）**、自动打卡与 Agent 工具。

> 当前版本：`1.2.0` · 许可证：MIT · 更新记录见 [CHANGELOG.md](CHANGELOG.md)

## 功能特性

- **内置网页扫码登录**：在设置页点击「扫码获取 Cookie」，插件启动本机 Chrome/Edge 无头实例，跳转豆包官方登录页，提取二维码显示在设置页。用豆包/飞书 App 扫码确认后，自动保存 `doubao.com` Cookie。
- **账号与积分额度**：显示当前账号昵称、会员类型、积分额度总数，以及套餐/赠送额度构成。
- **主聊天模型选择**：插件向 DSH 的 `llm` 服务注册 `doubao` 适配器，主聊天输入框右下角的模型选择器里会出现「豆包」分组与「豆包」模型，选中后即可在主聊天中直接和豆包对话。
- **豆包对话 API**：设置页可直接向豆包提问，Agent 可调用 `doubao_chat` 工具；使用当前登录 Cookie，每次调用创建独立临时对话，会消耗豆包额度。
- **立即打卡**：调用豆包工作活动接口领取每日奖励，领取后回读活动详情，确认 `checked_in_today=true`。
- **SDK 签名兜底**：纯 HTTP 领取返回 `710010702` 时，自动打开官方活动页，由页面 SDK 完成签名并点击“立即签到”，随后回查确认。
- **自动打卡**：可设置北京时间每天几点几分自动执行；当天已签到会跳过，失败后至少间隔 30 分钟再试。
- **Cookie 来源**：扫码 Cookie、设置页手动 Cookie、环境变量 `DOUBAOWORK_COOKIE`。
- **Agent 工具**：`doubao_work_checkin`（签到）与 `doubao_chat`（豆包对话）。
- **本地状态与锁**：待确认台账与串行锁，避免同一天重复提交领取。

## 环境要求

- DeepSeek Harness，需要 `webServer`、`tools` 服务；主聊天模型选择需要 `llm` 服务（DSH 默认自带）。
- Node.js `>=22.19.0`（需要全局 `WebSocket`）。
- 扫码和 SDK 兜底需要本机安装 Google Chrome 或 Microsoft Edge。

## 安装

```text
plugin_manager install_bundle target=D:\gao_w\Desktop\DSH\dsh-connect-doubao
```

安装后刷新 DSH 页面：

- 打开 **设置 → 豆包工作**，进行扫码登录、查看账号额度、打卡。
- 打开任意会话，点击主聊天输入框右下角的模型选择器，列表末尾会出现「豆包」分组和「豆包」模型。

卸载：

```text
plugin_manager remove_bundle target=dsh-connect-doubao
```

## 使用

### 1. 扫码登录

1. 打开 **设置 → 豆包工作**。
2. 点击 **扫码获取 Cookie**，用豆包 / 飞书 App 扫码并在手机上确认。
3. 扫码成功后，页面显示 **当前账号** 与 **积分额度**。

也可手动粘贴 Cookie（至少包含 `sessionid` 或 `sessionid_ss`），或设置环境变量 `DOUBAOWORK_COOKIE`。

### 2. 每日打卡

1. 点击 **查询状态** 确认今日签到状态。
2. 若显示今日未打卡，点击 **立即打卡**。
3. 可选：勾选 **每天在指定时间自动领取**，选择时间后点击 **保存设置**。

### 3. 在主聊天里使用豆包模型

1. 刷新 DSH 页面，打开任意会话。
2. 点击主聊天输入框右下角的模型选择器。
3. 在列表中选择「豆包」分组的「豆包」模型。
4. 之后该会话的每一条消息都会通过插件保存的豆包登录 Cookie 发送给豆包网页版，回答直接流式显示在主聊天里。

模型选择对下一次请求生效，运行中的步骤保留其启动时的模型。会话会记住你的选择，切换到其它会话再回来仍然有效。

### 4. 设置页直接测试对话

设置页底部的「豆包对话 API」区域可以直接输入问题、点击「发送给豆包」查看回答，用于在不切换主聊天模型的情况下验证登录态是否可用。

## 主聊天模型说明

实现方式：

- 适配器在 `ctx.inject(['llm'], …)` 中通过 `ctx.llm.registerAdapter(['doubao'], adapter)` 注册，提供方 ID 为 `doubao`（显示名「豆包」），模型 ID 为 `doubao`（显示名「豆包」）。
- 模型选择器（以及 `/model` 命令）的目录由 DSH 从 `llm.listProviders()` + `llm.listModels()` 构建，插件注册适配器后自动出现在列表里，不需要修改前端。
- 豆包网页版 `/chat/completion` 每次只接受一条消息并新建临时对话，因此适配器把 DSH 的完整消息历史（system / user / assistant / tool）展平为一段对话记录后一次性提交；DSH 每轮重发完整历史，多轮上下文因此保持完整。
- 适配器按 DSH 流式协议输出 `block-start` → `text-delta` → `block-end` → `finish`，回答逐字流式显示在主聊天中。
- 每次请求都会新建豆包临时对话，不会修改豆包客户端里已有的会话；会消耗当前账号的豆包额度。

限制：

- **只做文本对话**：`tools` 不会发送给豆包，DSH 的工具执行链路不会被触发，豆包只输出文本回复。
- 上下文窗口按 65536 标记；历史过长时自动丢弃较早的对话并标注「较早的对话已省略」。
- 单个工具结果超过 6000 字会截断。
- 图片不会上传给豆包，只以 `[图片]` 占位；文件由 DSH 转成只读路径句柄文本进入上下文，内容本身不会发送给豆包。
- 未登录或 Cookie 失效时，主聊天会显示对应的错误提示，重新扫码登录即可恢复。

## 扫码与打卡兜底说明

- 插件通过本机 Chrome/Edge 无头模式打开 `https://www.doubao.com/chat/`，再进入官方活动页提取二维码或点击签到按钮。
- 二维码和 `biz_params` 由豆包官方页面生成；插件不伪造风控参数。
- 扫码确认后读取 Cookie 并保存；SDK 兜底点击成功后回查活动详情确认。
- 二维码有效期约 5 分钟；过期后重新点击「扫码获取 Cookie」。
- 未找到 Chrome/Edge 时，可设置 `DOUBAO_QR_BROWSER` 指向浏览器可执行文件。

## 账号与积分额度

状态接口和设置页展示：账号昵称、会员类型、积分额度总数、额度构成（套餐/赠送及已用额度）。账号信息在内存中缓存 60 秒，扫码或更换 Cookie 后立即失效。

## 豆包对话 API

设置页「豆包对话 API」区域与主聊天模型共用同一个对话客户端，底层使用当前登录 Cookie 调用：

```text
POST https://www.doubao.com/chat/completion
```

每次调用会创建一个新的临时对话，不会修改豆包客户端里已有的会话。调用会消耗当前账号的豆包额度。Agent 可直接调用 `doubao_chat` 工具，参数为 `prompt`（必填）和可选的 `system`。

## Agent 工具

```text
doubao_work_checkin mode=status   # 只读查询
doubao_work_checkin mode=claim    # 查询并在可领取时打卡
doubao_chat prompt="..."          # 调用豆包对话 API
doubao_chat prompt="..." system="..."  # 带系统指令
```

签到返回字段包括：`ok`、`status`、`message`、`checked_in_today`、`points`、`streak`、`date`、`pending`。对话返回字段包括：`ok`、`text`、`conversationId`、`model`。

## 接口与成功判据

```text
POST /alice/user/launch
POST /alice/ug/campaign/v3/detail/
POST /alice/ug/campaign/landing/checkin  {"scene":"pc_incentive_task_mvp_v3"}
```

领取成功要求同时满足：

1. landing 回执 `data.checked_in === true`；
2. 回读活动详情 `daily_checkin.checked_in_today === true`。

`710010702` 表示需要活动页 SDK 签名，插件会自动切换到浏览器兜底流程。

## 插件接口

路径前缀：`/plugins/dsh-connect-doubao`。

| 方法 | 路径 | 用途 |
| --- | --- | --- |
| GET | `/status` | 登录态、账号、积分额度、签到状态、自动打卡设置；`capabilities` 中含 `checkin` / `autoCheckin` / `tool` / `chat` / `llm` |
| GET | `/models` | 列出 LLM 服务中已注册的提供方与模型（确认「豆包」已进入模型选择器） |
| POST | `/query` | 只读查询今日签到状态 |
| POST | `/checkin` | 打卡并回读确认 |
| POST | `/chat` | 调用豆包对话 API，body 为 `{prompt, system?}` |
| POST | `/settings` | 保存自动打卡、时间、账号备注、手动 Cookie |
| POST | `/qr/start` | 启动内置浏览器并返回二维码 |
| GET | `/qr/status?sessionId=...` | 查询扫码状态 |
| POST | `/qr/cancel` | 取消扫码并关闭浏览器 |

路由只接受本机回环地址和本机 `Host`。

`/models` 返回示例（只截取豆包部分）：

```json
{
  "ok": true,
  "available": true,
  "provider": "doubao",
  "providers": [
    {
      "provider": "doubao",
      "name": "豆包",
      "models": [
        { "provider": "doubao", "id": "doubao", "name": "豆包", "description": "豆包网页版对话（使用插件当前登录 Cookie）" }
      ],
      "error": ""
    }
  ]
}
```

## 目录结构

```text
dsh-connect-doubao/
├─ index.js                  # Host 插件：路由、自动打卡、Agent 工具、LLM 适配器注册
├─ client.js                 # 设置页「豆包工作」界面
├─ lib/
│  ├─ browser.js             # 无头浏览器启动、CDP 客户端与清理
│  ├─ doubao-work-client.js  # 豆包工作 API、账号与额度读取
│  ├─ doubao-chat.js         # 豆包对话 API、流式接口与 SSE 解析
│  ├─ doubao-llm-adapter.js  # 豆包 LLM 适配器（主聊天模型选择器）
│  ├─ qr-login.js            # 扫码登录
│  ├─ browser-checkin.js     # SDK 签名兜底打卡
│  └─ state.js               # 状态文件与 Cookie 规范化
├─ locale/                   # 插件元数据
├─ test/                     # Node 离线测试
├─ docs/                     # 隐私与发布说明
├─ CHANGELOG.md
├─ LICENSE
├─ SECURITY.md
├─ cordis.patch.yml
└─ package.json
```

## 状态文件

默认位于 `%USERPROFILE%\.dsh\dsh-connect-doubao.json`（或 `$DSH_HOME/dsh-connect-doubao.json`），可通过 `DOUBAOWORK_STATE_FILE` 覆盖。旧版 `doubao-work-plugin.json` 会自动兼容读取。

保存：Cookie、自动打卡设置、账号备注、最近打卡结果、待确认台账。Cookie 只保存在本机当前用户目录。

## 环境变量

| 变量 | 说明 |
| --- | --- |
| `DOUBAOWORK_COOKIE` | 直接指定 Cookie |
| `DOUBAOWORK_USER_AGENT` | 覆盖请求 UA |
| `DOUBAO_QR_BROWSER` | 指定扫码/打卡使用的 Chrome/Edge 路径 |
| `DOUBAOWORK_CLIENT_VERSION` | 覆盖 `pc_version`，默认 `2.33.5` |
| `DOUBAOWORK_STATE_FILE` | 覆盖状态文件路径 |

## 常见问题

**模型选择器里看不到「豆包」**

刷新 DSH 页面后重试；确认插件已启用，且 `GET /plugins/dsh-connect-doubao/status` 返回 `capabilities.llm=true`；再请求 `GET /plugins/dsh-connect-doubao/models`，确认 `providers` 中存在 `provider: "doubao"` 与模型 `doubao`。

**选择豆包后发送消息报“豆包未登录”或接口错误**

登录 Cookie 缺失或已失效。打开 **设置 → 豆包工作** 重新扫码，或粘贴新的 Cookie。

**豆包能不能调用 DSH 的工具、读写文件、执行命令**

不能。主聊天里的豆包模型只做文本对话，工具调用未接入。

**为什么只有一个「豆包」模型**

豆包网页版对话接口默认使用 `model_item_key=0` 的默认模型，插件只公布这一个模型 ID（`doubao`）。

**会不会多扣额度**

每次发送消息都会新建一次豆包临时对话并消耗账号额度，与在豆包网页版提问一致。

## 开发与测试

```powershell
npm run check
npm pack
```

`npm run check` 会做语法检查并运行 `test/*.test.mjs`（当前 22 项离线测试）。

发布到 GitHub 的步骤见 [docs/PUBLISHING.md](docs/PUBLISHING.md)。

## 隐私与安全

- 插件无遥测，不向插件作者或第三方上传数据。
- Cookie 仅保存在本机状态文件；不会发送到 `doubao.com` 以外的地址。
- 内置浏览器使用临时配置目录，完成后关闭并清理。
- 详见 [docs/PRIVACY.md](docs/PRIVACY.md) 和 [SECURITY.md](SECURITY.md)。

## 免责声明

本项目与豆包、字节跳动、DeepSeek 均无关联。接口可能随客户端版本调整，每日奖励规则以豆包官方活动页为准。

## 许可证

[MIT](LICENSE) © 2026 gao_w
