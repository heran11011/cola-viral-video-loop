# Cola 爆款短视频 4 步闭环工作台（PPT 即 Skill）

> **在线演讲 PPT（持久更新）**：https://heran11011.github.io/cola-viral-video-loop/  
> **脱敏 5-Tab 本地看板模板预览**：https://heran11011.github.io/cola-viral-video-loop/demo_dashboard.html  
> **标准 Skill 入口**：[`SKILL.md`](./SKILL.md)（与 [`cola-viral-video-skill.md`](./cola-viral-video-skill.md) 同步，v2.4.0 · MIT License）

这套开源包沉淀了用 **MeetCola** 跑通「**盯热点 → 写人话 → 出视频 → 看数据**」一人自媒体闭环的完整方法论与可执行 Skill，包含：

1. **盯热点**：Cola 定时任务模板 + 7 列爆款选题池 Schema + 开源浏览器接管方案（`ego-browser` / `bb-browser`）与零配置联网兜底。
2. **写人话**：[`colaskill.com`](https://colaskill.com) 去 AI 味生态（`说人话` / `Stop Slop` / `requirement-polish`）+ 爆款评论区神评与幽默热梗库沉淀法。
3. **出视频**：ListenHub × SeedAudio 1.5 一轨音画剧本与 API 接入指引 + 零依赖纯 HTML/CSS 多平台封面双方向与 180px 缩略图骨架。
4. **看数据**：16 列复盘台账 Schema + `DASHBOARD_DATA` 单源驱动的 5-Tab 本地离线增长看板模板（`demo_dashboard.html`）。

---

## 30 秒上手（拖进 Cola 直接用）

1. 在 **Cola Skill 中心** 搜索安装，或使用命令 `npx skills add heran11011/cola-viral-video-loop`，也可直接下载本仓库的 `SKILL.md` / `index.html` 拖进 Cola。
2. 发送启动口令：
   > 请读取这份文件里内置的「Cola 爆款短视频 4 步闭环」Skill，先问我 3 个问题，帮我把工作台和本地数据看板搭起来，再带我跑出第一条脚本和 HTML 封面。
3. 别 1:1 照抄任何人的路径——把你真正喜欢的题材、审美和账号数据装进来，让 Cola 陪你慢慢磨出自己的节奏。

---

## 版本记录

- **v2.4.0 (2026-12-17)**：基于两次 Cola 真机实测打磨完成——补全 7 列选题池与 16 列复盘表 Schema、验证全部 `colaskill.com` 有效链接、补全 SeedAudio 1.5 完整 API 流程与 `3.3–3.7 字/秒` 实测语速、升级纯 CSS 无脚本封面双方向骨架及 `DASHBOARD_DATA` 单源看板模板。
