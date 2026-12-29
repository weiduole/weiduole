<div align="center">

# 微多乐 WDL

**私域直播 · 私域带货 · 在线看课 · 私域 IM · 私域群聊 · 会员管理**

面向培训教育与品牌私域的高并发 SaaS 平台，帮助机构搭建自己的直播、课堂和会员阵地。

![Website](https://img.shields.io/badge/Website-vdol.cn-orange)
![Focus](https://img.shields.io/badge/Focus-Private%20Domain%20Live-blue)
![Tech](https://img.shields.io/badge/Tech-Go%20%7C%20WebSocket%20%7C%20Redis%20%7C%20Kafka-green)

[官网](https://vdol.cn) · [在线体验](https://vdol.cn) · [商务合作](mailto:info@vdol.cn) · 电话：187-2930-2276

</div>

---

## 适合谁

- **培训机构 / 职业学校**：直播课、录播课、签到答题、招生转化与学员管理
- **连锁门店 / 品牌方**：总部培训、门店直播、会员群运营、导购分销与到店核销
- **知识付费 / 企业培训**：课程分发、学习进度追踪、会员权益、社群运营
- **系统集成商 / 开发者**：直接复用直播聊天、私域群聊、视频转码与任务调度等基础服务

## 核心场景

| 场景 | 微多乐能做什么 |
|---|---|
| 私域直播 | 直播课堂、公屏聊天、点赞热度、房间指令、货架带货、场控禁言 |
| 在线看课 | 课程分发、观看进度、签到、答题、自动注册、学习数据追踪 |
| 私域群聊 | 门店会员群、员工群发、已读未读、禁言、消息留存 |
| 会员运营 | 会员档案、标签、积分、权益券、渠道归属与门店数据隔离 |
| 营销转化 | 红包裂变、优惠券、扫码领券、渠道发码、经营数据大盘 |
| 企业培训 | 按组织层级下发直播与课程，学习、互动、激励与归因一体化 |

## 我们在做什么

微多乐（WDL）是一套面向培训教育与品牌私域的 SaaS 平台，围绕内容分发、直播互动、会员运营与营销转化提供一体化能力：

- **私域直播 / 直播带货**：直播课堂、直播间聊天、点赞热度、房间指令、货架带货
- **在线看课**：点播/直播课程分发、观看进度追踪、签到、答题、自动注册
- **私域 IM / 私域群聊**：高并发直播间 IM、服务端到客户端指令下发、门店会员群与私域社群运营
- **会员与营销**：会员管理、标签、积分、红包裂变、优惠券、渠道发码、经营数据大盘
- **技术与基础设施**：多租户 SaaS、视频转码、分布式定时任务、缓存与消息队列、开放 API

## 技术亮点

- 直播聊天与业务指令复用同一条 WebSocket 长连接
- 多节点通过 Redis Pub/Sub 扇出，房间级消息低延迟
- 目标支撑几十万同时在线，按水平扩展设计
- 多租户数据隔离、三级缓存、异步任务与消息队列已成为基础设施标配

## 技术栈

`Go` · `WebSocket` · `Redis` · `Kafka` · `MySQL` · `GORM` · `asynq` · `ffmpeg` · `Vue 3` · `Flutter`

## 开源计划

我们正在陆续开源私域直播与在线教育领域的基础服务能力（直播聊天 / 指令通道、私域群聊、视频转码 Worker、分布式任务调度等），欢迎关注。

## 常见问题

**微多乐适合哪些客户？**
培训教育机构、连锁门店与品牌方、知识付费与企业培训团队，以及需要复用直播 / IM / 群聊能力的系统集成商与开发者。

**开源版和商业版有什么区别？**
开源版提供可复用的通用基础服务；多租户管理、运营后台、营销与支付结算等商业能力在微多乐 SaaS 平台中提供。

**支持开放 API 吗？**
支持，开放 API 与定制能力按版本提供，具体可通过官网或商务邮箱咨询。

**如何体验或合作？**
访问官网 https://vdol.cn 了解产品并体验，或通过以下方式联系我们：

- 商务邮箱：info@vdol.cn
- 咨询电话：187-2930-2276（工作日 9:00–18:00）
- 微信咨询：扫码添加合作顾问，备注“合作咨询”

## 联系我们

- 官网 / 在线体验：https://vdol.cn
- 商务合作：info@vdol.cn
- 咨询电话：187-2930-2276（工作日 9:00–18:00）
- 微信咨询：扫码添加合作顾问，备注“合作咨询”
- 关注开源动态：Star / Watch 本账号与仓库

<p align="center">
  <img src="https://raw.githubusercontent.com/weiduole/weiduole/main/wechat-qr.webp" alt="微多乐合作顾问微信二维码" width="220" />
</p>

## About WDL

WDL (Micro-Duole) is a multi-tenant SaaS platform for **private-domain live streaming, social commerce, online learning, IM, group chat and member management**, built for training institutions and brands.

We are open-sourcing the reusable infrastructure behind the platform — real-time IM, private-domain group chat, video transcoding and distributed task scheduling. Follow us for upcoming releases.

<sub>私域直播 · 私域带货 · 在线看课 · 私域IM · 私域群聊 · 会员管理 · 教培SaaS · 知识付费 · 直播课堂 · SCRM</sub>
