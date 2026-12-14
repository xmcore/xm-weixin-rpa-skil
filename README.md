# xm-weixin-rpa-skil — 面向 AI 智能体的微信 RPA & WCDB 技能

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

> **官方产品主页**：[https://xmcore.top/xm-bot4/](https://xmcore.top/xm-bot4/)  
> **应用商店下载**：[星码应用商店 · xm-bot4](https://xmcore.top/xm-store/app/xm-bot4)（Windows / macOS 全平台桌面客户端）  
> **星码行空官网**：[https://xmcore.top](https://xmcore.top)

让 **Claude Code、Cursor、Antigravity、OpenClaw、QClaw** 等 AI 智能体通过标准 **MCP 2.0 (Streamable HTTP / SSE)** 直接驱动本机真实微信桌面客户端，真正打破大模型推理与微信日常私域运营、办公协同之间的鸿沟。

---

## 一、实机界面与核心能力预览

### 1. MCP 2.0 智能体开放中枢 · 四大宿主一键注入 & 虚拟声卡静音体检
![MCP 2.0 智能体开放中枢](images/mcp-hub-overview.png)

### 2. 24 项高阶微信 MCP 2.0 工具矩阵（WCDB 毫秒直读 + 原生语音气泡 + 发送收藏）
![24 项微信 MCP 2.0 工具矩阵](images/mcp-24-tools-matrix.png)

### 3. 企业自定义智能体异步网桥 (HTTP 202 + Delivery Ack) 与持久化任务看板
![企业智能体异步网桥与任务看板](images/enterprise-agent-bridge.png)

---

## 二、与传统微信 RPA 方案的代差对比

| 能力维度 | 传统纯 UI 翻滚型 RPA Skill | `xm-bot4` MCP 2.0 驱动中枢 |
| :--- | :--- | :--- |
| **底层架构** | 仅 Windows 单一 UI 脚本，易受无障碍折叠影响 | **100% Rust 原生架构**（UIA/AX + PP-OCRv5 视觉双轨熔断兜底） |
| **通讯录与历史读取** | 需物理翻滚界面同步（耗时 2 分钟以上） | **WCDB 毫秒级直读**全量好友、标签、群聊与本地历史会话 |
| **原生真实语音气泡** | 播放音频易从电脑扬声器外放吵人 | **WASAPI 定向虚拟声卡灌流（物理扬声器 0 外放噪音）+ 离线神经 TTS 合成** |
| **富媒体卡片发送** | 仅支持纯文字与普通文件 | **支持发送微信收藏（门店定位卡、小程序卡、链接卡）与九宫格图文发圈** |
| **批量群发防封队列** | 简单定时器循环 | **持久化 SQLite 投递引擎**：拟人随机间隔、批次休息、工作时段闸门、断点续发与连续失败熔断 |
| **企业自建 Agent 对接** | 仅基础同步请求 | 支持 **`sync_reply` / `HTTP 202 + jobId` 免内网穿透异步轮询 / `Delivery Ack` 微信真实送达回执** |

---

## 三、三步极速安装与启用

1. **下载安装桌面客户端**  
   前往 [星码应用商店（xm-bot4 详情页）](https://xmcore.top/xm-store/app/xm-bot4) 或 [产品官网](https://xmcore.top/xm-bot4/) 下载安装客户端，启动后登录微信。
2. **一键注入 MCP 2.0 配置**  
   打开客户端「系统设置 -> 开放接口与 MCP」，开启服务后直接点击对应宿主（**Cursor / Antigravity / Claude Code CLI / OpenClaw / Claude Desktop**）的**「一键注入」**按钮。
3. **重载宿主开箱对话**  
   重启或重载你的 AI 智能体宿主，即可直接用自然语言指挥 Agent：
   - *“帮我查一下标签是 VIP客户 的好友有哪些，发一条活动通知，每条间隔 8 到 20 秒。”*
   - *“总结一下「项目沟通群」今天下午的聊天重点。”*
   - *“给客户张先生发一条真实微信语音气泡：方案已经整理好了，请注意查收。”*
   - *“把收藏夹里的门店位置卡发给刚才加的新好友。”*

---

## 四、仓库目录与技能文档

```text
xm-weixin-rpa-skil/
├── README.md                  # 仓库说明、官网与商店下载引导（本文件）
├── SKILL.md                   # AI 智能体标准 Skill 入口（含自动健康探测与引导安装话术）
├── LICENSE                    # MIT 开源许可
├── images/                    # 脱敏实机演示截图
└── references/
    └── mcp-tools.md           # 24 项 MCP 2.0 工具字典与企业级 HTTP 202 异步网桥契约
```

- 智能体技能入口：[SKILL.md](SKILL.md)
- 24 项 MCP 2.0 工具与企业智能体 API 规范：[references/mcp-tools.md](references/mcp-tools.md)
