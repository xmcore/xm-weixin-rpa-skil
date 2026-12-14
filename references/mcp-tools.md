# xm-bot4 MCP 2.0 工具字典与企业智能体网桥契约

- **协议版本**：MCP `2025-03-26`（Streamable HTTP）向下兼容 `2024-11-05`（HTTP SSE）
- **Streamable HTTP 端点**：`http://127.0.0.1:42041/api/mcp`
- **传统 SSE 端点**：`http://127.0.0.1:42041/api/mcp/sse`
- **鉴权 Header**：`Authorization: Bearer sk-xm-xxxxxxxx`

---

## 一、24 项标准 MCP 工具速查表

| 序号 | 分类 | 工具名称 | 核心入参 (`arguments`) | 用途说明 |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 实例画像 | `wechat_list_instances` | `{}` | 扫描所有已打开微信实例，返回 `account_id`、版本号及虚拟麦就绪状态 |
| 2 | 实例画像 | `wechat_get_profile` | `{ account_id? }` | 获取当前或指定微信账号昵称、句柄与连接状态 |
| 3 | 实例画像 | `wechat_get_customer_portrait` | `{ peer?, account_id? }` | 查询指定客户画像资料或全局好友标签分布排行 |
| 4 | 通讯录 | `wechat_list_contacts` | `{ query?, tag?, limit?, account_id? }` | 毫秒级检索好友列表，支持关键词与标签同时组合过滤 |
| 5 | 通讯录 | `wechat_list_groups` | `{ query?, limit?, account_id? }` | 毫秒级检索微信群列表 |
| 6 | 通讯录 | `wechat_get_group_members` | `{ group, limit? }` | 查询指定微信群成员清单与群规模 |
| 7 | 通讯录 | `wechat_set_friend_remark_tags` | `{ keywords: string[], tags: string[], account_id? }` | 自动打开通讯录管理窗口检索目标好友并批量追加标签 |
| 8 | 多模态发信 | `wechat_send_text` | `{ target, content, account_id? }` | 向好友或群聊发送文本消息（自动核对会话顶栏） |
| 9 | 多模态发信 | `wechat_send_media_files` | `{ target, file_paths: string[], caption?, account_id? }` | 发送一个或多个本地图片、视频、PDF、Office 文档 |
| 10 | 多模态发信 | `wechat_send_voice_bubble` | `{ target, text?, voice_id?, audio_path?, account_id? }` | 经 WASAPI 虚拟声卡零外放录制发送原生真实微信语音气泡 |
| 11 | 多模态发信 | `wechat_send_favorite` | `{ target, keyword, category?, account_id? }` | 发送微信收藏夹中的位置定位卡、小程序卡或链接卡 |
| 12 | 多模态发信 | `wechat_list_voices` | `{}` | 查询本机离线神经音色列表与虚拟声卡静音通道体检报告 |
| 13 | 历史会话 | `wechat_list_recent_sessions` | `{ query?, only_groups?, limit? }` | 聚合本地最近活跃会话列表、消息计数与最后活跃时间戳 |
| 14 | 历史会话 | `wechat_get_session_messages` | `{ session, since_ts?, keyword?, limit? }` | 按时间正序拉取指定私聊/群聊的本地历史聊天记录 |
| 15 | 异步群发 | `wechat_dispatch_create` | `{ text_template, targets?, tag?, file_path?, min_gap_secs?, max_gap_secs?, batch_size? }` | 创建持久化限速批量触达任务，支持 `{name}` 占位符，立即返回 `job_id` |
| 16 | 异步群发 | `wechat_dispatch_status` | `{ job_id? }` | 查询单个或全部异步批量任务的 `sent / pending / failed` 进度 |
| 17 | 异步群发 | `wechat_dispatch_pause` | `{ job_id }` | 暂停指定批量投递任务 |
| 18 | 异步群发 | `wechat_dispatch_resume` | `{ job_id }` | 断点恢复已暂停任务（已发对象绝不重发） |
| 19 | 异步群发 | `wechat_dispatch_cancel` | `{ job_id }` | 彻底终止任务并清空未发送队列 |
| 20 | 朋友圈获客 | `wechat_moment_publish` | `{ content?, media_paths?, first_comment?, account_id? }` | 自动发布纯文本或图文朋友圈动态，支持追加首条评论 |
| 21 | 朋友圈获客 | `wechat_moment_scan` | `{ account_id? }` | 扫描朋友圈当前可见好友动态与指纹 `fingerprint` |
| 22 | 朋友圈获客 | `wechat_moment_interact` | `{ target_author, like?, comment?, account_id? }` | 对指定好友或动态指纹执行点赞与文字评论 |
| 23 | 朋友圈获客 | `wechat_friend_add_enqueue` | `{ accounts: string[], greeting?, tag?, account_id? }` | 批量导入待添加微信号/手机号名单进入持久化队列 |
| 24 | 朋友圈获客 | `wechat_friend_add_status` | `{ job_id? }` | 查询自动加粉批次记录与状态 |

---

## 二、企业自定义智能体异步网桥规范（免公网穿透）

当企业在客户端配置回调地址后，`xm-bot4` 主动向企业服务发起 HTTPS 请求：

1. **请求头防伪与幂等**：
   - `Authorization: Bearer <openapi_key>`
   - `X-XMBot-Idempotency-Key: idem_<32位确定性哈希>`（企业侧据此去重）
   - `X-XMBot-Signature: sha256=<HMAC-SHA256(openapi_key, raw_body)>`
2. **三种响应契约**：
   - **仅消费 (`consume_only`)**：返回 `HTTP 200` 即可，客户端不触发微信回复；
   - **同步回复 (`sync_reply`)**：返回 `HTTP 200` 及多模态段落：
     ```json
     {
       "action": "reply",
       "segments": [
         { "type": "text", "content": "您好，资料已为您准备好：" },
         { "type": "voice_bubble", "content": "请查收下方的方案文件，有问题随时语音沟通。", "voice_id": "zf_xiaoxiao" }
       ]
     }
     ```
   - **异步长推理轮询 (`async_reply`)**：企业服务立即返回 `HTTP 202 Accepted` + `{ "jobId": "job_123" }`，`xm-bot4` 自动按指数退避轮询 `GET <base_url>/v1/jobs/job_123`，待返回 `"status": "completed"` 后自动投递至微信。
3. **微信真实送达回执 (`Delivery Ack`)**：
   勾选回执开关后，微信 UIA 实际完成发送或失败时，客户端主动回调 `POST <base_url>/v1/deliveries/{deliveryId}/ack` 上报 `{ "status": "sent" | "failed" }`。
