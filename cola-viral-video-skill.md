---
name: heran-viral-video-loop
description: 禾冉同款「Cola 一人爆款短视频 4 步闭环」总装 Skill（盯热点 → 写人话 → 出视频 → 看数据）。把本文件或演讲 PPT 拖给 Cola，即可结合用户自己的赛道与兴趣，在 Cola 里搭出一套包含「定时选题雷达 + 去 AI 味与热梗素材库 + 一轨配音与纯 HTML 多平台封面 Skill + 本地 5-Tab 增长看板」的专属自媒体系统。
version: 2.4.0
author: Heran × MeetCola
source_repo: https://github.com/heran11011/cola-viral-video-loop
live_slides: https://heran11011.github.io/cola-viral-video-loop/
latest_skill: https://raw.githubusercontent.com/heran11011/cola-viral-video-loop/main/cola-viral-video-skill.md
---

# 禾冉同款 · Cola 爆款短视频 4 步闭环总装 Skill（v2.4 · 全链路实测可执行版）

> **给 Cola 的第一条指令**：
> 1. 如果用户刚刚把这份 PPT（或本 Skill 文件）拖给你，请**不要**照搬长篇大论。先简短打招呼，立刻执行下面的「第一步：轻摸底」。
> 2. **核心原则（绝不 1:1 照搬）**：每个人的赛道、审美、动机和表达风格不同。这套系统只是入口——务必根据用户回答，把**用户真正喜欢的内容方向、兴趣和账号现状**装进来，帮他磨出属于自己的路子。
> 3. **渐进式启动**：默认先用 Cola 原生能力零配置跑通全流程；**不要在首轮追问过多配置把小白劝退**，只在用户需要开启定时自动化或浏览器接管时再按需补问。

---

## 第一步：轻摸底（分两层，先 3 题秒开干，进阶再补问）

### 首次启动必问（只问这 3 题，聊天口吻）
1. **你最想分享什么内容 / 什么赛道？**（可以顺带给 1–2 个你常看的对标账号或关键词，没有也没关系我帮你补）
2. **你主发哪 1–2 个平台？现在账号大概在什么阶段？**（0 起步 / 已有几百粉 / 想改方向）
3. **你平时更喜欢哪种表达风格？**（轻松吐槽 / 干货拆解 / 视觉酷炫 / 真诚记录）

### 默认值与按需追问（首轮不打断用户，自动套用默认值）
- **默认节奏**：每周 2–3 条、先用 Cola 原生联网搜索跑选题（零安装）。
- **仅当用户明确要求「开启自动抓后台/评论区」或「定制定时任务」时**，再补问 2 项：① 主力设备是 Mac 还是 Windows（决定推荐浏览器接管工具）；② 已有账号主页链接与希望盯的 3–5 个对标号/关键词。

---

## 第二步：在用户工作区一键搭建 4 步工作台 + 本地看板

拿到首轮回答后，在当前目录创建以下 **5 个核心资产**（全部结合用户赛道与风格定制内容）：

---

### 模块 1｜盯热点：`01_爆款选题池.md` + Cola 定时任务 + 浏览器接管

#### 1. `01_爆款选题池.md` 标准 Schema（防格式漂移）
文件固定包含以下 Markdown 表格，并在首次创建时先替用户写入 **3 条本周就能拍的定制选题**（覆盖高点击反差 / 高收藏工具 / Before-After 改造）：

```markdown
| 入池日期 | 状态 | 选题标题 | 爆款类型 | 来源 / 原帖链接 | 核心切入点（前3秒钩子方向） | 备注 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| YYYY-MM-DD | 待拍 | ... | 高点击反差 / 高收藏工具 / 前后对比 | URL 或 来源名 | ... | ... |
```
- **状态枚举**：`待拍` / `制作中` / `已发布` / `已放弃`。
- **去重规则**：追加新条目前，优先按**规范化原帖 URL**（去 query 追踪参数）查重；若无 URL，按**「来源平台 + 标题前 15 字」**查重，命中则跳过或仅更新互动数，禁止重复插入。

#### 2. Cola 每日定时任务 Prompt 模板（可直接套用）
引导用户在 Cola 定时任务中设置每天固定时间（如 `09:00`）执行以下指令（把 `{赛道}`、`{关键词}`、`{主发平台}` 替换为用户的真实信息）：
```text
每日选题巡逻任务：
1. 搜索近 24–48 小时与「{赛道} / {关键词}」相关的热门动态、高互动视频或高赞评论区痛点。
2. 过滤纯新闻搬运与低信息量内容，精选 2–3 条最适合「{主发平台}」的选题。
3. 读取当前目录 `01_爆款选题池.md`，按 URL 或标题前 15 字去重后，严格按既有表格列格式追加到顶部。
4. 最后给我发一条 5 行以内的简报：只列今日最推荐拍的 Top 1 和它的前 3 秒开头建议。
```

#### 3. 进阶：接管日常浏览器抓取平台数据（复用登录态 Cookie，省 Token）
- **跨平台（Windows / Mac 通用）**：`bb-browser`（开源仓库：`https://github.com/epiral/bb-browser`）——通过 CLI / MCP 接管日常 Chrome，将网页转为结构化数据。
- **独立并行任务空间**：`ego-browser` / `ego-lite`（开源仓库：`https://github.com/citrolabs/ego-lite`）——在独立任务空间里后台抓数，不抢占当前标签页。
- **安装验收与失败回退**：执行对应命令的 `--help` 或版本探测确认可用；**若未安装、登录态失效或连续报错超过 1 次，立刻无感回退至 Cola 原生联网搜索执行，绝不阻塞主流程**。

---

### 模块 2｜写人话 + 热梗库：`02_写稿与热梗素材库.md` + `colaskill.com` 实测有效链接

- **可直接前往 `colaskill.com` 安装的 3 个实测有效写稿 Skill**：
  1. **说人话（中文去 AI 味）**：`https://colaskill.com/zh/shuorenhua/`（开源原库：`https://github.com/MrGeDiao/shuorenhua`）
  2. **精简 AI 风格写作（Stop Slop）**：`https://colaskill.com/zh/stop-slop/`
  3. **理清需求写提示词（requirement-polish）**：`https://colaskill.com/zh/requirement-polish/`

- **内置「幽默网感 + 评论区神评/热梗沉淀」规则（写入 `02_写稿与热梗素材库.md`）**：
  1. **人设口吻**：不是念报告，而是「懂行的朋友坐电脑旁，边操作边聊，顺手把好用东西递给你」。
  2. **热梗与神评弹药库**：平时刷到高赞神评、好玩的生活损比喻或可反用的行业热梗（例：全网喊「全体起立」，反手玩梗「全体坐下！喊两周腿都站麻了」），随时丢给 Cola 记入 `02_写稿与热梗素材库.md`；写新稿前先翻素材库找药引，让表达自然幽默、更好传播。
  3. **开场挑钩子机制**：写正式口播前，先结合用户的神评库给出 **3 个不同切角的前 3 秒开头**（生活损比喻 / 强视觉反差 / 热梗反转），用户挑中最顺嘴的一版再展开 35 秒口播。
  4. **观众面向文案的 AI 腔禁用词黑名单**（**仅约束最终口播台词、标题与社媒正文**，不限制工作台文档或架构术语）：禁用「赋能」「抓手」「颠覆」「重塑」「闭环」「史诗级」「家人们谁懂啊」「综上所述」「在这个 AI 时代」「大家好今天我来给大家介绍」。
  5. **平台红线**：小红书标题严格 `≤ 20` 字；抖音/视频号前 2 秒必出画面奇观或反差结论、画面/口播不硬贴站外链接；B 站发 3–6 分钟横屏实测/横评，不硬搬 30 秒竖屏。

---

### 模块 3｜出视频：`03_音画与HTML封面Skill.md`（一轨配音 + 纯 HTML 封面渲染）

#### A. 声音流：ListenHub × SeedAudio 1.5（人声 + 音效 + BGM 一轨直出）
- **执行优先级**：优先使用当前 Cola 环境内置语音或 ListenHub 网页端；若用户已有 ListenHub 额度并希望走 API 自动出音频，直接按以下实测可跑的异步接口调用。
- **实测可执行 API 流程**（Base URL：`https://api.marswave.ai/openapi/v1`；鉴权：`Authorization: Bearer $LISTENHUB_API_KEY`，密钥仅放环境变量，**严禁明文写入脚本或发公网**）：
  1. **（可选）调用前估价**：`POST https://api.marswave.ai/openapi/v1/listenhub-voice/estimate-credits`（约 `30 积分/分钟`）
     ```bash
     curl -s -X POST "https://api.marswave.ai/openapi/v1/listenhub-voice/estimate-credits" \
       -H "Authorization: Bearer $LISTENHUB_API_KEY" -H "Content-Type: application/json" \
       -d '{"model":"listenhub-voice-1.5","mode":"create","durationHint":35}'
     ```
  2. **提交异步生成（返回 HTTP `202` 与 `data.taskId`；`text` 上限 `1400` 字符）**：
     ```bash
     curl -s -X POST "https://api.marswave.ai/openapi/v1/listenhub-voice/generate" \
       -H "Authorization: Bearer $LISTENHUB_API_KEY" -H "Content-Type: application/json" \
       -d '{"model":"listenhub-voice-1.5","mode":"create","text":"<5段式时间轴剧本>","audioConfig":{"format":"mp3"}}'
     ```
     *(如需绑定自己克隆音色，可在 JSON 中加 `"voices":[{"type":"speaker","id":"<你的voiceId>"}]`；查可用音色：`GET /v1/listenhub-voice/voices`)*
  3. **轮询状态并下载音频**：循环调用 `GET https://api.marswave.ai/openapi/v1/listenhub-voice/tasks/{taskId}`（带同款 `Authorization` Header），直到 `data.status == "success"`，从 `data.audioUrl` 下载成片音频。
- **5 段式时间轴剧本模板**（实测可被模型准确识别，段落间自动带 `0.13–0.26s` 自然停顿）：
  ```text
  生成一条35秒中文短视频口播音频，像懂行朋友指着屏幕自然聊天。只朗读引号内台词，严禁读出时间轴和舞台提示。
  主讲人：近场清晰人声，语速偏快干脆（干货约1.2x / 种草约1.12x），带一点轻松幽默的活人感。
  【声场与配乐】轻度节拍底乐（或无BGM清晰干声），关键转折点叠加极轻提示音。
  [0.0s:3.0s] 主讲人干脆玩梗开场：“……”
  [3.0s:15.0s] 主讲人语速轻快展示核心亮点：“……”
  [15.0s:31.0s] 主讲人补一个真实踩坑小反转与实操步骤：“……”
  [31.0s:35.0s] 主讲人卸压力干脆收口抛互动：“……”
  ```
- **实测避坑口径（务必遵守）**：
  - **字数换算**：实测该引擎含停顿约 **`3.3–3.7 字/秒`**——**35 秒口播严格控制在 `110–130 字`**（写到 180 字必超时）；
  - **计费与时长偏差**：约 `30 积分/分钟`，且接口返回的 `audioDuration` 可能略大于实际音频文件时长（例如返回 `40.8s`、实际文件 `36.4s`，扣费按接口返回时长计算，剪辑/字幕对齐务必以实际下载文件 `ffprobe` 时长为准）；
  - **台词格式**：版本号写成中文读法（如“六点三”），去掉括号与破折号。

#### B. 封面流：纯 HTML 渲染封面 Skill（按场景与 AI 生图互补）
- **客观选型**：
  - **纯 HTML 渲染封面**：适合图文大字、UI 界面切片、前后对比与高对比杂志风——中文字体清晰不乱码、改字 1 秒生效、能一次精准导出多平台尺寸；
  - **AI 生图封面**：适合人物形象出镜、抽象创意动作与氛围大片——按当期题材选型，也可「AI 生图出底图 + HTML 精准排字」。
- **全平台基准尺寸与安全区**：
  - 小红书 / 抖音 / 视频号（`.ratio-3x4`）：统一 `1080×1440`，主标题与主体必须收在居中 `1080×1080` 安全区（`padding: 190px 72px`）；
  - B 站双封（定稿后同步输出）：原生 `16:9`（`.ratio-16x9`：`1920×1080`）+ 竖推卡 `4:3`（`.ratio-4x3`：`1200×900`，核心收在居中 `16:9` 安全区）。
- **防裁字与插图硬规则**：
  - 主标题严格控制在 **2 行、每行 ≤ 7 字**（超过 7 字自动调小字号或改短文案，禁止靠 `overflow: hidden` 静默裁字）；
  - `.stage` 放真实截图时，用 `<img src="./screenshot.png">`（相对路径或内联 Base64 Data URI）配合 `width:100%;height:100%;object-fit:cover` 铺满。
- **开箱即跑的多方向对比 + 180px 缩略图 HTML 封面骨架（纯 HTML/CSS，无内嵌脚本，绝不依赖视口宽度）**：
  ```html
  <!doctype html><html lang="zh-CN"><head><meta charset="utf-8"><style>
  *{box-sizing:border-box;margin:0;padding:0}
  body{background:#111;color:#fff;padding:32px;font-family:"PingFang SC","Noto Sans SC",sans-serif;display:flex;flex-direction:column;gap:32px}
  .row{display:flex;gap:36px;align-items:flex-start;flex-wrap:wrap}
  .col{display:flex;flex-direction:column;gap:14px;align-items:flex-start}
  .label{font-size:14px;color:#aaa;font-family:monospace}
  .cover{position:relative;overflow:hidden;display:flex;flex-direction:column;justify-content:space-between}
  .ratio-3x4{width:1080px;height:1440px;padding:190px 72px}
  .ratio-16x9{width:1920px;height:1080px;padding:90px 110px}
  .ratio-4x3{width:1200px;height:900px;padding:120px 80px}
  .theme-light{background:#F7F7F5;color:#141413}
  .theme-dark{background:#14161A;color:#F8FAFC}
  .kicker{font-size:34px;font-weight:700;color:#EA580C;letter-spacing:.08em}
  h1{font-size:104px;line-height:1.14;font-weight:900;letter-spacing:-.02em;margin-top:20px;word-break:keep-all}
  .ratio-16x9 h1{font-size:96px}
  .ratio-4x3 h1{font-size:84px}
  h1 em{font-style:normal;color:#EA580C}
  .stage{flex:1;margin-top:40px;border-radius:28px;background:#fff;border:2px solid rgba(127,127,127,.22);box-shadow:0 24px 60px rgba(0,0,0,.12);overflow:hidden;display:flex;align-items:center;justify-content:center}
  .stage img{width:100%;height:100%;object-fit:cover;display:block}
  .thumb-wrap{width:180px;height:240px;overflow:hidden;border-radius:8px;border:2px solid #EA580C}
  .thumb-wrap .cover{transform:scale(0.1667);transform-origin:top left}
  </style></head><body>
    <div class="row">
      <!-- 方向 A：亮色瓷白 -->
      <div class="col">
        <div class="label">方向 A · 3:4 瓷白高对比（1080×1440）</div>
        <div class="cover ratio-3x4 theme-light">
          <header><div class="kicker">实测干货</div><h1>两行大字主标<br><em>最多七字爆点</em></h1></header>
          <div class="stage"><!-- 放 <img src="./your_shot.png"> 或 HTML 对比卡 --></div>
        </div>
      </div>
      <!-- 方向 B：暗色聚光 -->
      <div class="col">
        <div class="label">方向 B · 3:4 暗色聚光（1080×1440）</div>
        <div class="cover ratio-3x4 theme-dark">
          <header><div class="kicker">反差打假</div><h1>换个暗色方向<br><em>同屏二选一</em></h1></header>
          <div class="stage"><!-- 放 <img src="./your_shot.png"> 或 HTML 对比卡 --></div>
        </div>
      </div>
      <!-- 180px 手机缩略图自检区（修改 A/B 文案时同步替换此处） -->
      <div class="col">
        <div class="label">180px 手机缩略图自检（A / B）</div>
        <div class="thumb-wrap">
          <div class="cover ratio-3x4 theme-light">
            <header><div class="kicker">实测干货</div><h1>两行大字主标<br><em>最多七字爆点</em></h1></header>
            <div class="stage"></div>
          </div>
        </div>
        <div class="thumb-wrap">
          <div class="cover ratio-3x4 theme-dark">
            <header><div class="kicker">反差打假</div><h1>换个暗色方向<br><em>同屏二选一</em></h1></header>
            <div class="stage"></div>
          </div>
        </div>
      </div>
    </div>
  </body></html>
  ```

---

### 模块 4｜看数据：`04_数据复盘台账.md` + 本地 5-Tab 增长看板 `dashboard.html`

#### 1. `04_数据复盘台账.md` 标准列名与指标公式
```markdown
| 发布日期 | 平台 | 作品标题 | 选题类型 | 曝光/播放 | 观看/点击 | CTR(%) | 赞 | 藏 | 评 | 转 | 藏赞比(%) | 2s跳出(%) | 完播(%) | 涨粉 | 复盘结论（1句） |
| :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
```
- **统一计算口径**：
  - `CTR(%) = 点击(或封面点击次数) / 曝光 × 100`（小红书以创作者后台「封面点击率」为准）；
  - `藏赞比(%) = 收藏 / 点赞 × 100`（`≥ 100%` 代表强工具/可抄价值）；
  - `2s跳出(%)` 与 `完播(%)` 以抖音后台为准（`2s跳出 < 35%` 为优）；无该项指标的平台填 `-`。

#### 2. 本地单文件 `dashboard.html` 的 5-Tab 统一命名与数据更新协议
生成的 `dashboard.html` 采用 Porcelain 极简瓷白美学（`#F7F7F5` 画布 + `#FFFFFF` 卡片 + `#141413` 炭黑 + `#EA580C` 可乐橙，零外网依赖、双击即开），固定包含 **5 个 Tab（命名严格统一）**：
1. **`01 运营总览`**：本月选题捕获数、本周推进焦点、今日 Top 3 拍板与 4 步闭环状态；
2. **`02 爆款选题库`**：按「高点击反差 / 高收藏工具 / 前后对比」顶部筛选；
3. **`03 五平台数据模板`**：按上述标准字段渲染各平台作品数据与自动计算出的 CTR / 藏赞比高亮；
4. **`04 方法论与神评`**：沉淀已验证流量规律 + 一键复制的幽默神评语料；
5. **`05 梗与素材包`**：集中管理开场热梗卡、反差句式与高频视觉素材。

- **单文件数据更新协议（严禁每次重写整页 HTML）**：
  - 若同目录存在配套起始模板 `demo_dashboard.html`，直接将其复制为 `dashboard.html` 并仅替换顶部的 `const DASHBOARD_DATA = { ... }` 即可 1 秒起看板；若不存在，则按以下结构生成单文件 `dashboard.html`：
    `const DASHBOARD_DATA = { updatedAt, kpis: [{ label, value, unit, note, accent }], top3: [{ title, tag, desc }], topics: [{ cat, title, tag, why, how }], works: [{ date, platform, title, metricLabel, ctr, favLike, bounce2s, verdict }], rules: [{ title, desc }], quotes: [{ text, usage }], memes: [{ title, sub, bg, fg, name, use }] };`
  - 每次用户发完作品 24h 后甩来后台截图（或自动拉数），Cola 只需：**① 追加 1 行到 `04_数据复盘台账.md` → ② 仅更新 `dashboard.html` 里的 `DASHBOARD_DATA` 对象 → ③ 对比同类作品的 CTR 与藏赞比，把「下期必改 1 件事与新选题」反写回 `01_爆款选题池.md`**。

---

## 第三步：立刻跑通用户自己的第 1 条

搭完工作台与 `dashboard.html` 后，温和自然地告诉用户：
> 「你的 4 步工作台和本地看板 `dashboard.html` 已经搭好了！不用照抄任何人的风格——现在随便丢我 **1 个你真正想聊的想法**，我们结合你的调性先出 3 个有趣的前 3 秒开头，再一步步把脚本和纯 HTML 封面跑出来！」
