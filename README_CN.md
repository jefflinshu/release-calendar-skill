<div align="right">
  <a href="README.md">English</a> | <a href="README_CN.md">中文</a>
</div>

<br>

<div align="center">
  <h1>📅 Release Calendar Skill</h1>
  <p><strong>一键生成「[团队] 在 X 天内发布了这些」发布日历海报</strong></p>
  <p>Claude Code 技能 · 自动抓取真实 X 推文 · 识别产品发布 · 生成品牌定制日历图</p>
  <p>就像 Anthropic / OpenAI 那张刷屏的 shipping velocity 图</p>

  <br>

  ![Claude Code](https://img.shields.io/badge/Claude%20Code-Skill-orange?style=flat-square&logo=anthropic)
  ![Platform](https://img.shields.io/badge/Platform-macOS%20%7C%20Linux-lightgrey?style=flat-square)
  ![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)
  ![X / Twitter](https://img.shields.io/badge/数据来源-X%20%2F%20Twitter-black?style=flat-square&logo=x)
</div>

<br>

---

## 效果展示

| Cursor | Gemini |
|--------|--------|
| ![Cursor](screenshots/cursor.png) | ![Gemini](screenshots/gemini.png) |

| Codex | Lovable |
|-------|---------|
| ![Codex](screenshots/codex.png) | ![Lovable](screenshots/lovable.png) |

---

## 功能介绍

输入公司名和时间范围，这个 skill 会自动：

1. **抓取真实推文** — 拉取官方账号和创始人的历史推文（每个账号最多 200 条，含回复）
2. **筛选产品发布** — 过滤出模型发布、新功能上线、集成更新、里程碑数据
3. **获取品牌资源** — 从 lobehub/icons 或官网拿 logo，获取团队成员头像
4. **生成 HTML 日历** — 品牌色定制、团队头像行、点击直达原推文
5. **截图输出 PNG** — 2× 视网膜高清，可直接发 X / 微信 / Notion

---

## 环境依赖

| 依赖 | 安装方式 |
|-----|---------|
| [Claude Code](https://claude.ai/code) | 必须 |
| [twitter-cli (x-cli)](https://github.com/nicholasgasior/twitter-cli) | `npm install -g twitter-cli` |
| [agent-browser](https://github.com/anthropics/agent-browser) | Claude Code 内置 |

使用前需在浏览器中**登录 X 账号**（支持 Chrome、Firefox、Safari、Edge、Brave）。

---

## 安装

```bash
claude skills install jefflinshu/release-calendar-skill
```

或手动安装：

```bash
cp SKILL.md ~/.claude/skills/release-calendar/SKILL.md
```

---

## 使用方式

直接告诉 Claude 你想做什么，不需要记命令：

**中文触发词：**
- `帮我做一个 Cursor 的 release calendar`
- `做一张 OpenAI shipped in 60 days 的图`
- `复刻那张 Anthropic releases 图`
- `[公司] 发布日历` / `盘点一下 [公司] 发布了什么`
- `做个发布速度图`

**英文触发词：**
- `release calendar for Vercel`
- `everything Stripe shipped in 60 days`
- `shipping velocity poster for Linear`

Claude 会通过对话引导你完成配置——选择浏览器、时间范围、背景风格，全程交互式。

---

## 内置品牌风格

| 公司 | 品牌色 | 已知账号 |
|------|--------|---------|
| OpenAI | `#10A37F` | @OpenAI, @OpenAIDevs |
| Anthropic | `#D97757` | @AnthropicAI, @ClaudeAI |
| Cursor | 黑底 `#c8ff00` | @cursor_ai, @mntruell |
| Google Gemini | `#1a73e8` | @GoogleDeepMind, @OfficialLoganK |
| Vercel | `#000000` | @vercel |
| GitHub | `#238636` | @github |
| Stripe | `#635BFF` | @stripe |
| Linear | `#5E6AD2` | @linear |
| Figma | `#F24E1E` | @figma |
| Amp / Ampcode | 暖米色系 | @AmpCode, @sqs |
| Augment Code | `#1A9E5C` | @augmentcode |
| 任意公司 | 自动识别 | 搜索 X + 获取 favicon |

---

## 输出文件

技能运行完成后，在当前工作目录生成两个文件：

- `release-calendar.html` — 可交互版本，点击日期格子可跳转到原推文
- `release-calendar.png` — 高清 PNG，可直接发布到 X、Notion、微信等

---

## 工作原理

```
用户输入
    │
    ▼
交互引导（浏览器选择、公司名、时间范围、背景风格）
    │
    ▼
并行拉取推文（twitter-cli，每账号最多 200 条）
    │
    ▼
筛选产品发布（模型发布、功能上线、里程碑）
    │
    ▼
获取品牌 logo + 团队头像
    │
    ▼
生成品牌定制 HTML 日历
    │
    ▼
截图输出 PNG（agent-browser，2× 视网膜分辨率）
```

---

## 许可证

MIT — 自由使用、修改和分享。

---

<div align="center">
  <sub>基于 Claude Code 构建 · 数据来自 X/Twitter · 灵感来源于那张刷屏的 shipping velocity 图</sub>
</div>
