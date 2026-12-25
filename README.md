<div align="center">
  <h1>AI 员工 STUDIO</h1>
  <h2>双底座全能自媒体与私域 AI 员工工作台（商业授权发行库）</h2>
  双底座同构 · 16大工作台 · 16+外部CLI原生调度 · 飞书双向同步 · 本地隐私优先 · 开箱即用
  <br /><br />
  <a href="https://github.com/lesumhui/ai-staff-studio-releases/releases/tag/v3.2.0"><img src="https://img.shields.io/badge/DSH%20%E6%8F%92%E4%BB%B6%E7%89%88-v3.2.0-2563eb.svg" alt="DSH v3.2.0" /></a>
  <a href="https://github.com/lesumhui/ai-staff-studio-releases/releases/tag/v4.3.8-standalone"><img src="https://img.shields.io/badge/Pi%20%E7%8B%AC%E7%AB%8B%E7%89%88-v4.3.8-16a34a.svg" alt="Pi v4.3.8" /></a>
  <a href="#-免费体验与授权方案"><img src="https://img.shields.io/badge/%E4%BD%BF%E7%94%A8%E6%8E%88%E6%9D%83-%C2%A599%2F%E5%B9%B4-ea580c.svg" alt="¥99/年" /></a>
  <a href="https://opc.gz009.com"><img src="https://img.shields.io/badge/%E6%96%B0%E7%94%A8%E6%88%B7%E6%B3%A8%E5%86%8C-24h%E5%85%8D%E8%B4%B9%E4%BD%93%E9%AA%8C-7c3aed.svg" alt="24h体验" /></a>
  <a href="https://gitee.com/lesumhui/ai-staff-studio-releases"><img src="https://img.shields.io/badge/Gitee-%E5%9B%BD%E5%86%85%E9%AB%98%E9%80%9F%E9%95%9C%E5%83%8F-c71d23.svg" alt="Gitee" /></a>
  <a href="https://github.com/lesumhui/ai-staff-studio"><img src="https://img.shields.io/badge/AGPL--3.0-%E5%BC%80%E6%BA%90%E6%89%A9%E5%B1%95%E6%A8%A1%E6%9D%BF%E5%BA%93-0f766e.svg" alt="Open Source" /></a>
</div>

---

- 🤝 **多 AI 员工真并发 & 协作会议房间**（支持私聊、群聊、`@某员工` / `@所有人` / `@管理员` 自动拆任务、并行执行与成果归档）
- 🚀 **双底座同构自由切换**（DSH 插件版 `ai-staff-studio-dsh v3.2.0` + 免装 DSH 的 Pi 1.10 独立便携版 `v4.3.8`，同机共存互不冲突）
- 🤖 **16+ 外部 CLI 智能体原生接入**（Claude Code / OpenCode / Codex / Gemini CLI / WorkBuddy·CodeBuddy / Antigravity / Hermes 等，坚持使用各 CLI 自身原生模型与登录态）
- 💬 **飞书 WebSocket 长连接双向同步**（免公网回调，手机飞书发一句，电脑总助手自动执行并回传结果，桌面端回复同步推送飞书）
- 🔥 **17 平台爆款雷达 + 任意网页一键转 RSS**（抖音/小红书/B站/公众号/知乎等 17 平台快搜，小红书自动补全 `xsec_token` 防破图，写作风格复刻 + 一键成图文/分镜/自动剪辑）
- 🧠 **本地知识库自动注入 + 混合双模型省钱**（Markdown 知识库 24h 同篇去重注入 + 长会话静默压缩 + 本地 1B 轻模型跑高频轻任务 0 云端额度）
- 🐙 **74+ 内置 MCP 工具 & OPC 六大扩展库**（技能 / 插件 / CLI / MCP / 系统插件 / 市场一键扩展，配合 AGPL-3.0 开源扩展模板 3 分钟自建工具）
- 🔒 **本地优先零明文泄露 & 授权与 API 彻底解耦**（密钥 `0600` 存本机；自带任意 OpenAI 兼容 API Key 照样全功能用，绝不绑架买高价 Token）

---

## 🎬 产品演示视频（v4.3.8 产品使用说明 · 剧情合成版）

> 几分钟看懂 **AI 员工 STUDIO** 怎么把灵感采集、爆款写作、多 AI 员工并发协作、飞书双向同步和自动成片串成一条龙：
>
> - 🚀 **国内高速观看 / 下载（Gitee 源 · 24.3 MB）**：[AI-Staff-Studio-v4.3.8-Demo-Story.mp4](https://gitee.com/lesumhui/ai-staff-studio-releases/releases/download/v4.3.8-standalone/AI-Staff-Studio-v4.3.8-Demo-Story.mp4)
> - 🌍 **全球高速观看 / 下载（GitHub 源 · 24.3 MB）**：[AI-Staff-Studio-v4.3.8-Demo-Story.mp4](https://github.com/lesumhui/ai-staff-studio-releases/releases/download/v4.3.8-standalone/AI-Staff-Studio-v4.3.8-Demo-Story.mp4)

---

## 底层架构与开发思路

开源扩展模板与协议入门：https://github.com/lesumhui/ai-staff-studio （Gitee 镜像：https://gitee.com/lesumhui/ai-staff-studio ）

```mermaid
flowchart TB
  User["创作者 / 一人公司（桌面端 + 飞书手机端双向实时同步）"]
  User --> DSH["底座 1：DSH 插件版 (ai-staff-studio-dsh v3.2.0)<br/>Cordis 双半片单文件编译 · 自动覆盖接管 DSH 底层 LLM 提供商"]
  User --> Pi["底座 2：Pi 独立便携版 (AI Staff Studio v4.3.8)<br/>Electron + Pi 1.10 并发内核 + 本地 1B 引擎 + 内置 ego 浏览器"]

  DSH --> Core["AI 员工 STUDIO 核心工作台（74+ MCP 工具 · 16 大业务菜单）"]
  Pi --> Core

  Core --> Create["创作中心<br/>灵感库 · 17 平台快搜 · 网页转 RSS · 风格复刻 · 一键成稿/配图/分镜/剪辑"]
  Core --> Team["AI 员工 & 编排中心<br/>总助手纯调度员 · 多 Agent 会议房间 · 16+ 外部 CLI 原生模型 · 定时心跳"]
  Core --> Ops["运营 & 增长中心<br/>自媒体/电商账号托管 · AI 客服 · AI 获客 · 飞书长连接双向同步"]

  Core --> Auth["授权中心 dsh.gz009.com<br/>¥99/年 一机一码 · 离线容错 · 附带 RSSHub"]
  Core --> API["模型网关 api.gz009.com 或任意自定义 API<br/>DSH 版与 Pi 独立版共用同一额度池合并计费"]
```

### 为什么做这套架构（4 条核心工程原则）
1. **使用授权与 API 物理分离**：软件授权 **¥99 / 年**（折合每天 2 毛 7），不靠高价转卖 Token 赚钱；你有自己的 DeepSeek / OpenAI / 硅基流动 / 火山方舟 Key 直接填进自定义 API 就能跑全套；想一站式省心，再按需单独选 **¥99 / 月 API 接入包**。
2. **双底座互补共存**：习惯 DeepSeek Harness 生态的装 **DSH 插件版（27.7 MB）**，插件会自动把你的模型同步覆盖到 DSH 底层提供商；想要双击即用、带内置登录态浏览器和本地 1B 引擎的用 **Pi 独立便携版（v4.3.8）**。
3. **外部 CLI 绝不阉割**：接入 Claude Code / Codex / OpenCode / WorkBuddy(CodeBuddy) 等外部 CLI 时，不强行用平台模型覆盖，让每家最强原生 CLI 各司其职。
4. **本地隐私 & 商业保护兼得**：所有灵感、知识库、账号 Cookie、密钥只留本机（权限 `0600`）；商业发行包采用单文件编译压缩保护，保障团队长期稳定更新。

---

## 全套菜单与功能清单（3 大板块 · 16 大工作台 + 全局双抽屉）

| 板块 | 菜单 | 核心能帮你干什么 |
|---|---|---|
| **总控** | **总助手会话** | 全局总调度员：一句话派活给指定 AI 员工、召唤桌面宠物、实时显示多步执行进度、**飞书双向实时同步** |
| **创作** | **灵感工作台** | 灵感库 + **17 平台爆款快搜**（小红书补 `xsec_token` 防扫码墙）+ **任意网页一键转 RSS** + 风格复刻一键成图文/分镜 |
| **创作** | **创作工作台** | 多版本 AI 写稿、定向局部改稿、口播脚本/长文体裁切换、封面大字与单图重画 |
| **创作** | **创作分发** | 按平台自动生成标题/正文/话题发布包，内置浏览器辅助填表发布 + 发布状态台账 |
| **创作** | **Flow 工作台** | 可视化节点流水线、**短剧 Pro**（分镜 → 关键帧 → 图生视频 → 配音合成）、代码成片、时间线自动剪辑 + 内置 `yt-dlp` |
| **运营** | **内容工作 / 日常排期** | 灵感 → 大纲 → 草稿 → 待发 → 已发布全周期看板 + 可视化日历排期提醒 |
| **运营** | **媒体库 / 知识库 / 任务管理** | 生图（商汤 SenseNova / MiniMax H3 Image）与视频（MiniMax H3 / Sora 2 / Grok）自动归档；Markdown 知识库自动注入去重；全局任务追踪 |
| **系统** | **媒体工作台 / 电商工作台** | 多平台自媒体账号 12h 定时自动采集 + 账号专属 RSS 输出 + 独立员工会话；电商店铺采集 / 对标选品 / 铺货包合规检查 |
| **系统** | **AI 员工（王牌）** | 三标签（消息 / 会议房间 / 通讯录）：多 Agent 群聊协作、任务板并行执行、**16+ 外部 CLI 一键接入与体检** |
| **系统** | **AI 客服 / AI 获客** | 识流桌面托管、聊天记录/PDF 自动学话术、主动跟进计划、线索扫描与意向打分 |
| **系统** | **编排 / 扩展** | 多步自动化工作流 + 定时心跳巡检；对接 **OPC 六大扩展库（`opc.gz009.com`）** + 飞书/企微/钉钉/Telegram 扫码通道 |
| **全局** | **右侧双抽屉** | **全局多标签侧栏浏览器**（内置浏览 + 网页一键转 RSS）+ **常驻总助手抽屉**（任意页面随时引用改稿） |

---

## 部署资源与环境要求

- **硬件要求**：普通 Windows 10/11 电脑（4 核 CPU / 8 GB 内存即可流畅运行；不启用本地 1B 模型时 2 核 4 GB 即可）
- **DSH 插件版**：需先安装 DeepSeek Harness (DSH) 桌面端（Node.js 20+）
- **Pi 独立便携版**：**免装 DSH、免配 Node 环境**，解压双击 `AI-Staff-Studio.exe` 直接运行

---

## 免费体验与授权方案

- **官网与注册领体验**：https://opc.gz009.com
- **新用户零门槛验货**：下载任意版本启动后，点击右上角 **「商业激活」→ 邮箱注册**，立即免费赠送 **24 小时全功能体验**（同时自动同步授权 RSSHub），测满意再买！

| 项目 | 现价（原价） | 包含内容 | 说明 |
|---|---|---|---|
| **使用授权** | **¥99 / 年** ~~¥299 / 年~~ | 软件全功能解锁 + 一年持续更新 + 附带 RSSHub 同步 + 飞书双向同步 | 一机一码 / 邮箱登录；**不含 API 额度**，可自由接入你自己的任意 OpenAI 兼容 API |
| **API 接入服务** | **¥99 / 月（包）** ~~¥199 / 月~~ | 视频生成 **MiniMax H3（100 秒 · 720P）** + **5 小时流量 / 周流量 / 月流量** + 平台全套文本/生图/视频模型 | **可选单独购买**；买后提供 `api.gz009.com` 账号、URL 与 Key；**DSH 版与 Pi 独立版共用同一额度合并计费** |

---

## 更新计划

1. 接入第三方聚合个人收款（乐刷 / 富友 / 汇来米 微信+支付宝自动开卡）
2. 更多垂类行业 AI 员工预设包与 OPC 六大扩展库生态持续上新
3. 多设备同步与团队协作房间增强
4. 移动端飞书 / 企微卡片交互审批与一键发布闭环

---

## 安装与运行

### 方式一：DSH 插件版（v3.2.0 · 27.7 MB · 推荐 DSH 用户）

1. 下载商业保护版安装包（零源码泄露，安全校验见 `SHA256SUMS.txt`）：
   - **Gitee 国内高速**：https://gitee.com/lesumhui/ai-staff-studio-releases/releases/tag/v3.2.0
   - **GitHub 全球源**：https://github.com/lesumhui/ai-staff-studio-releases/releases/tag/v3.2.0
2. 打开 DSH 桌面端 → **「插件 → 从本地包安装」**，选择 `ai-staff-studio-dsh-3.2.0-install.tgz`；
3. 重启 DSH 桌面端生效（老用户升级直接下载 `ai-staff-studio-dsh-3.2.0-upgrade.tgz` 解压覆盖即可）。

### 方式二：Pi 底座独立便携版（v4.3.8 · 免装 DSH · 双击即用）

1. 按需下载：
   - **轻量引导体验包（25.4 MB · 双端直下）**：[Gitee 国内高速](https://gitee.com/lesumhui/ai-staff-studio-releases/releases/tag/v4.3.8-standalone) ｜ [GitHub 全球源](https://github.com/lesumhui/ai-staff-studio-releases/releases/tag/v4.3.8-standalone)
   - **最新 v4.3.8 完整便携体（891.6 MB · 内置本地 1B 底座 + ego 浏览器）**：[官方国内高速直链](https://dsh.gz009.com/releases/AI-Staff-Studio-v4.3.8-Electron-win-x64.zip)
2. 解压到不含特殊符号的目录，双击运行即可（与 DSH 版同机共存不冲突）。

### 3 步快速使用
1. 点击顶栏 **「商业激活」** → 邮箱注册领取 **24h 免费体验**（或填入 `¥99/年` 激活码）；
2. 点击 **「统一设置 → 大模型 → API 接入」** → 填入平台 `api.gz009.com` Key 或你自己的自定义 OpenAI 兼容 Key 并测试连通（DSH 版会自动同步覆盖 DSH 底层模型提供商，无需再去总设置重复配）；
3. 切到 **「灵感工作台」** 记一句灵感一键成图文，或在 **「AI 员工」** 拉个多 Agent 会议房间开始派活！

---

## 购买授权 / 交流讨论 / 赞赏支持

- **官网与扩展库**：https://opc.gz009.com
- **API 控制台**：https://api.gz009.com
- **开源扩展模板库（AGPL-3.0）**：[GitHub](https://github.com/lesumhui/ai-staff-studio) ｜ [Gitee](https://gitee.com/lesumhui/ai-staff-studio)
- **购买 ¥99/年 授权 · 直播同款咨询 · 进群交流 · 微信/支付宝赞赏（电话 & 微信同号）**：**`13434766665`**

> ☕ **觉得好用？点个 Star ⭐ 支持持续更新！**  
> 欢迎加微信 **`13434766665`** 进交流群看实战玩法、拿直播间福利激活码，也欢迎微信 / 支付宝随心赞赏支持作者！

---

## 许可声明

本仓库发行产物为商业专有软件，详见 [LICENSE](./LICENSE)。未经书面授权，禁止反编译、绕过授权校验或二次商业分发。
