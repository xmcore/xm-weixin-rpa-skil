---
name: xm-weixin-rpa-skil
description: Connect an AI Agent to real WeChat desktop automation through xm-bot4 local MCP 2.0 server (Streamable HTTP / SSE): multi-instance routing, millisecond WCDB contact/history queries, text/media/favorites sending, silent native voice bubbles, and anti-ban async batch dispatching.
---

# WeChat RPA & WCDB Skill for AI Agents (`xm-weixin-rpa-skil`)

本技能将任意支持 MCP（Model Context Protocol）的 AI 智能体宿主（Claude Code、Cursor、Antigravity、OpenClaw、QClaw 等）连接到运行在用户物理桌面（Session 1）的 `xm-bot4` 守护引擎（默认端口 `127.0.0.1:42041`），提供 **24 项工业级微信自动化工具**。

- **官网主页**：[https://xmcore.top/xm-bot4/](https://xmcore.top/xm-bot4/)
- **应用商店下载**：[https://xmcore.top/xm-store/app/xm-bot4](https://xmcore.top/xm-store/app/xm-bot4)

---

## 1. 核心架构与沙箱隔离心智模型

- **为什么智能体不能自己 `spawn` 微信驱动进程**：通用 Agent 宿主通常运行在受限沙箱或非交互会话中，子进程无法访问用户物理桌面的微信窗口句柄与输入焦点。
- **正确连接方式**：`xm-bot4` 由用户在桌面交互会话（Session 1）安装并常驻托盘，本机暴露双兼容端点：
  - **MCP 2.0 Streamable HTTP（首选）**：`http://127.0.0.1:42041/api/mcp`
  - **传统 MCP SSE（向下兼容）**：`http://127.0.0.1:42041/api/mcp/sse`
  - **鉴权方式**：`Authorization: Bearer <sk-xm-xxxxxxxx>`（在客户端「系统设置 -> 开放接口与 MCP」复制或一键写入宿主）。

---

## 2. 端到端引导与验活步骤

1. **探测本地客户端是否运行（`GET http://127.0.0.1:42041/api/health`）**：
   - 若请求不通或连接被拒绝，**请直接向用户发送以下安装引导**（不要尝试自行下载或拉起安装包）：
     > 「本机尚未检测到运行中的 `xm-bot4` 微信 RPA 服务。请先前往星码应用商店下载安装桌面客户端：[https://xmcore.top/xm-store/app/xm-bot4](https://xmcore.top/xm-store/app/xm-bot4)（或访问官网 [https://xmcore.top/xm-bot4/](https://xmcore.top/xm-bot4/)），启动并登录微信后告诉我继续。」
2. **注入或配置 `mcp.json`**：
   引导用户在 `xm-bot4` 客户端「系统设置 -> 开放接口与 MCP」点击**「一键注入」**，或将以下片段合入宿主 MCP 配置后重载宿主：
   ```json
   {
     "mcpServers": {
       "xm-wechat": {
         "type": "streamableHttp",
         "url": "http://127.0.0.1:42041/api/mcp",
         "headers": {
           "Authorization": "Bearer sk-xm-请替换为客户端真实密钥"
         }
       }
     }
   }
   ```
3. **验证在线微信实例**：
   调用 `wechat_list_instances`，获取当前可用的 `account_id`、微信版本号以及 `voice_bubble_ready`（原生语音气泡静音通道状态）。多开微信时，后续所有调用显式传入用户选定的 `account_id`。

---

## 3. 智能体安全调用铁律（防误发护栏）

1. **单聊/群聊发信核验**：
   - 发文字用 `wechat_send_text`，发多图/文档用 `wechat_send_media_files`（传本机真实文件绝对路径）；
   - 发门店位置卡、小程序卡、公众号卡片用 `wechat_send_favorite`（匹配用户微信收藏夹项）；
   - 发带秒数波形的**原生真实语音气泡**用 `wechat_send_voice_bubble`（调用前先用 `wechat_list_voices` 确认离线神经音色已就绪且虚拟声卡 `defaultMicAligned: true`）。
2. **批量触达与自动加粉必须「先确认、后入队」**：
   - 调用 `wechat_dispatch_create` 或 `wechat_friend_add_enqueue` 之前，**必须**先向用户清晰列出：`执行微信号`、`目标名单/标签人数`、`文案内容`、`单条随机间隔秒数`，获得用户明确同意后再创建任务。
   - 提交成功后保存返回的 `job_id`，通过 `wechat_dispatch_status` 跟踪投递进度；支持随时 `wechat_dispatch_pause` / `wechat_dispatch_resume` / `wechat_dispatch_cancel`。结果未知时先查 `wechat_dispatch_status`，严禁盲目重复调用 `wechat_dispatch_create` 导致重复群发。
3. **通讯录与历史会话总结**：
   - `wechat_list_contacts` 与 `wechat_list_groups` 基于本地 WCDB 毫秒级直读，无需耗费数分钟等待界面翻滚同步；
   - 总结群聊或回顾客户上下文时，先调 `wechat_list_recent_sessions` 确认准确会话名，再调 `wechat_get_session_messages` 拉取时间正序聊天记录。

完整 24 项工具参数与企业自定义智能体 API 规范见 [references/mcp-tools.md](references/mcp-tools.md)。
