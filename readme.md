# dsh-connect-doubao

把本机豆包登录态接入 DeepSeek Harness，提供**内置网页扫码获取 Cookie**、**账号昵称与积分额度显示**、**豆包工作每日签到（在线打卡）**、自动打卡和 Agent 工具。

> 当前版本：`1.0.5` · 许可证：MIT

## 功能特性

- **内置网页扫码登录**：在设置页点击「扫码获取 Cookie」，插件启动本机 Chrome/Edge 无头实例，跳转豆包官方登录页，提取二维码显示在设置页。用豆包/飞书 App 扫码确认后，自动保存 `doubao.com` Cookie。
- **账号与积分额度**：显示当前账号昵称、会员类型、积分额度总数，以及套餐/赠送额度构成。
- **立即打卡**：调用豆包工作活动接口领取每日奖励，领取后回读活动详情，确认 `checked_in_today=true`。
- **SDK 签名兜底**：纯 HTTP 领取返回 `710010702` 时，自动打开官方活动页，由页面 SDK 完成签名并点击“立即签到”，随后回查确认。
- **自动打卡**：可设置北京时间每天几点几分自动执行；当天已签到会跳过，失败后至少间隔 30 分钟再试。
- **Cookie 来源**：扫码 Cookie、设置页手动 Cookie、环境变量 `DOUBAOWORK_COOKIE`。
- **Agent 工具**：`doubao_work_checkin`，参数 `mode=status|claim`。
- **本地状态与锁**：待确认台账与串行锁，避免同一天重复提交领取。

## 环境要求

- DeepSeek Harness，需要 `webServer` / `tools` 服务。
- Node.js `>=22.19.0`（需要全局 `WebSocket` 与 `node:sqlite`）。
- 扫码和 SDK 兜底需要本机安装 Google Chrome 或 Microsoft Edge。

## 安装

```text
plugin_manager install_bundle target=D:\gao_w\Desktop\DSH\dsh-connect-doubao
```

安装后刷新 DSH 页面，打开 **设置 → 豆包工作**。

卸载：

```text
plugin_manager remove_bundle target=dsh-connect-doubao
```

## 使用

1. 打开 **设置 → 豆包工作**。
2. 点击 **扫码获取 Cookie**，用豆包 / 飞书 App 扫码并在手机上确认。
3. 扫码成功后，页面显示 **当前账号** 与 **积分额度**。
4. 点击 **查询状态** 确认今日签到状态。
5. 若显示今日未打卡，点击 **立即打卡**。
6. 可选：勾选 **每天在指定时间自动领取**，选择时间后点击 **保存设置**。

也可手动粘贴 Cookie（至少包含 `sessionid` 或 `sessionid_ss`），或设置环境变量 `DOUBAOWORK_COOKIE`。

## 扫码与打卡兜底说明

- 插件通过本机 Chrome/Edge 无头模式打开 `https://www.doubao.com/chat/`，再进入官方活动页提取二维码或点击签到按钮。
- 二维码和 `biz_params` 由豆包官方页面生成；插件不伪造风控参数。
- 扫码确认后读取 Cookie 并保存；SDK 兜底点击成功后回查活动详情确认。
- 二维码有效期约 5 分钟；过期后重新点击「扫码获取 Cookie」。
- 未找到 Chrome/Edge 时，可设置 `DOUBAO_QR_BROWSER` 指向浏览器可执行文件。

## 账号与积分额度

状态接口和设置页展示：账号昵称、会员类型、积分额度总数、额度构成（套餐/赠送及已用额度）。账号信息在内存中缓存 60 秒，扫码或更换 Cookie 后立即失效。

## Agent 工具

```text
doubao_work_checkin mode=status   # 只读查询
doubao_work_checkin mode=claim    # 查询并在可领取时打卡
```

返回字段包括：`ok`、`status`、`message`、`checked_in_today`、`points`、`streak`、`date`、`pending`。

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
| GET | `/status` | 登录态、账号、积分额度、签到状态、自动打卡设置 |
| POST | `/query` | 只读查询今日签到状态 |
| POST | `/checkin` | 打卡并回读确认 |
| POST | `/settings` | 保存自动打卡、时间、账号备注、手动 Cookie |
| POST | `/qr/start` | 启动内置浏览器并返回二维码 |
| GET | `/qr/status?sessionId=...` | 查询扫码状态 |
| POST | `/qr/cancel` | 取消扫码并关闭浏览器 |

路由只接受本机回环地址和本机 `Host`。

## 目录结构

```text
dsh-connect-doubao/
├─ index.js                  # Host 插件：路由、自动打卡、Agent 工具
├─ client.js                 # 设置页「豆包工作」界面
├─ lib/
│  ├─ browser.js             # 无头浏览器启动、CDP 客户端与清理
│  ├─ doubao-work-client.js  # 豆包工作 API、账号与额度读取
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

## 开发与测试

```powershell
npm run check
npm pack
```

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
