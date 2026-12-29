# Changelog

本项目遵循语义化版本号。

## 1.2.0 — 2026-12-29

### 新增

- 新增豆包 LLM 适配器 `lib/doubao-llm-adapter.js`，通过 `ctx.llm.registerAdapter(['doubao'], adapter)` 注册到 DSH 的 `llm` 服务。
- 主聊天输入框右下角的模型选择器新增「豆包」提供方与「豆包」模型（provider `doubao`，model `doubao`），选中后直接在主聊天里与豆包对话。
- 适配器把 DSH 完整消息历史（system / user / assistant / tool）展平为一段对话记录后提交给豆包网页版 `/chat/completion`，并按 DSH 流式协议输出 `block-start` / `text-delta` / `block-end` / `finish`。
- `lib/doubao-chat.js` 拆出流式接口 `streamDoubaoChat()`，`doubaoChat()` 复用同一实现。
- 新增 `GET /plugins/dsh-connect-doubao/models` 路由，可查看当前 LLM 服务已注册的提供方与模型。
- 新增 `test/llm-adapter.test.mjs` 离线测试。

### 说明

- 主聊天里的豆包模型只做文本对话，暂不支持原生工具调用（`tools` 不发送给豆包）。
- 上下文窗口按 65536 标记；历史过长时丢弃较早对话，单个工具结果超过 6000 字截断。

## 1.1.0 — 2026-12-29

### 新增

- 新增豆包对话 API 客户端 `lib/doubao-chat.js`，使用已保存 Cookie 调用 `/chat/completion` 并解析 SSE 文本流。
- 新增 `doubao_chat` Agent 工具，支持 `prompt` 和可选 `system`，每次调用创建独立临时对话。
- 新增 Host 路由 `POST /plugins/dsh-connect-doubao/chat`。
- 设置页新增「豆包对话 API」测试区域，可直接向豆包提问并查看回答。

## 1.0.5 — 2026-12-24

### 修复

- 浏览器兜底签到改为通过 CDP `Input.dispatchMouseEvent` 发送真实鼠标事件（`isTrusted=true`），让页面风控 SDK 正常生成签名参数，替代原来的 JS `button.click()`。
- 点击前等待活动页 `document.readyState === 'complete'`，再等待 5 秒让活动页 SDK 初始化。
- 访问 chat 页后的等待时间从 4 秒增加到 6 秒，确保登录态与风控 Cookie 完成初始化。
- 移除自动打卡在 `pending.sdkRequired` 时直接返回的逻辑；失败后每 30 分钟自动重试一次，直到当天签到成功。

## 1.0.4 — 2026-12-23

### 修复

- 修复活动页 SDK 尚未初始化时点击“立即签到”返回 `710010702` 的问题。
- 点击前等待时间从 2.5 秒增加到 5 秒。
- 收到 `710010702` 后不再立即判定失败，而是等待 3 秒后自动重试点击，最多重试 2 次。
- 仅处理新收到的签到响应，避免重复使用旧的失败响应。

## 1.0.3 — 2026-12-22

### 优化

- 移除冗余的本机豆包客户端 Cookie 读取（DPAPI / SQLite）链路，统一使用扫码 Cookie、手动 Cookie 和 `DOUBAOWORK_COOKIE`。
- 删除 `lib/cookies.js`，Cookie 规范化合并到 `lib/state.js`。
- 精简状态文件、Host 状态接口与客户端 UI 中不再需要的本机 Cookie 字段。
- 继续合并公共浏览器启动与清理逻辑，减少重复代码。

## 1.0.2 — 2026-12-21

### 修复

- 修复浏览器兜底打卡在活动页 React 水合完成前点击“立即签到”导致点击无效的问题。
- 点击前增加 2.5 秒稳定等待，并检查按钮禁用状态；首次点击未生效时自动重试一次。
- 监听官方活动页 `/alice/ug/campaign/landing/checkin` 响应，直接以 `data.checked_in === true` 作为确认依据，同时保留页面“签到成功”文本检测。
- 改进“今日已签到”识别：页面显示“每日签到”但没有签到按钮时，等待 3 秒稳定后判定为已签到。

### 优化

- 抽出公共浏览器模块 `lib/browser.js`，合并扫码登录与打卡兜底的浏览器启动、CDP 连接、进程清理逻辑。
- 合并重复的 `sdk_required` 返回逻辑。
- 客户端 UI 抽取 `Btn`、`Stat` 辅助组件，减少重复 JSX。

## 1.0.1 — 2026-12-18

### 修复

- 解决部分账号每日签到返回 `710010702`（需要活动页 SDK 生成 `biz_params`）导致自动打卡失败的问题。
- 新增官方活动页无头浏览器兜底：纯 HTTP 领取失败后，自动打开豆包活动页，由页面 SDK 完成签名并点击“立即签到”，随后回读活动详情确认。
- 自动打卡、手动打卡和 Agent 工具共用该兜底流程；成功后清除待确认台账。

## 1.0.0 — 2026-12-17

首个公开版本。

### 新增

- 设置页「豆包工作」面板。
- 内置浏览器扫码登录：启动 Chrome/Edge 无头实例，跳转豆包官方登录页，提取二维码到设置页，扫码确认后自动保存 Cookie。
- 读取并显示豆包账号昵称、会员类型、积分额度总数与套餐/赠送额度构成。
- 豆包工作每日签到（在线打卡）：查询状态、领取奖励、回读活动详情确认。
- 自动打卡：可设置北京时间，当天已签到自动跳过，失败后间隔重试。
- Cookie 来源回退：扫码 Cookie / 手动 Cookie / `DOUBAOWORK_COOKIE` / 本机豆包客户端 Cookie（Windows DPAPI 解密并缓存）。
- `doubao_work_checkin` Agent 工具。
- 待确认台账与并发锁，避免同一天重复提交领取。

### 其他

- 包名正式定为 `dsh-connect-doubao`。
- 默认状态文件迁移为 `$DSH_HOME/dsh-connect-doubao.json`，并兼容读取旧的 `doubao-work-plugin.json`。
