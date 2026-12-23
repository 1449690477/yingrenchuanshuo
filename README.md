# Sakura Legend (`yingrenchuanshuo`) — Coupled-Invariant Full-Stack Benchmark & Live PWA

> **English Reviewer Entrypoint** | [Benchmark & Portfolio Overview](BENCHMARK_OVERVIEW.md) · [Case Study 1: Coupled Constraint Conflict (`docs/85`)](docs/en/infeasibility-case-study.md) · [Case Study 2: CI Verification Shortcuts & Mutation Guards (`docs/31`)](docs/en/verification-gaming-incidents.md) · [Live Demo](https://1449690477.github.io/yingrenchuanshuo/)

**Sakura Legend** is an MIT-licensed, locally deterministic full-stack TypeScript / Vue 3 / Supabase engineering codebase and playable PWA (**692 commits**, **~145k LOC** app code, **~25k LOC** deterministic combat/economy simulation and asset-audit scripts, **232 test specs / 2,473 passing assertions**, **30 sequential client save-schema migrations `v0 -> v30`**, **12 Supabase Edge Functions**, **21 SQL migrations**, and a **Git worktree HTTP 409 lock bus**).

Reproduce the full coupled-oracle verification suite locally in seconds (Node.js >= 24.15.0):

```bash
npm ci
npm run verify
```

Companion open-source interactive systems & automated verification repos: [`moon-bullet`](https://github.com/1449690477/moon-bullet) (WebGL + Puppeteer headless visual/mobile-perf acceptance suites), [`susu-sgs`](https://github.com/1449690477/susu-sgs), [`susu-gomoku`](https://github.com/1449690477/susu-gomoku). See [`BENCHMARK_OVERVIEW.md`](BENCHMARK_OVERVIEW.md) for the full English technical index.

---

# 樱刃传说 · Sakura Legend

> 二次元竖版放置类传奇手游 · 浏览器可玩 · 可安装到手机桌面

挂机自动打怪，回来收装备。**装备靠打，不靠抽。**

---

## 项目状态

🎮 **M3 · 养成深度第一层（4 / 13）／M5 提前完成 2 / 9** —— 四职业创角与挂机闭环已可玩；
装备掉落、分解、强化、一键最优、奇遇、精品商店、可见换装和共享进度角色切换均已接通。
「镜界装备回廊」现已提供 8 个部位门户、32 关、80 件蓝紫橙红装备与四套 2 / 4 / 6 / 8 件共鸣。
当前基线为 34 个测试文件、493 个测试全绿；168 个装备副本运行资产通过精确清单审计。

进度详见 [`docs/31-PROGRESS.md`](docs/31-PROGRESS.md)
在线试玩：<https://1449690477.github.io/yingrenchuanshuo/>

---

## 本地运行

需要 Node.js 20 或更高版本。

```bash
git clone https://github.com/1449690477/yingrenchuanshuo.git
cd yingrenchuanshuo
npm ci
npm run dev
```

Vite 会在终端显示本地访问地址。验收界面请用浏览器移动设备模式按 **390 × 844** 竖屏查看。

常用命令：`npm run verify`（全量测试）· `npm run build`（构建）· `npm run dev`（开发）。

---

## 如果你是 AI 开发者

**请先完整阅读 [`AGENTS.md`](AGENTS.md)**，那是本项目的协作协议。

简要流程：
```
读 AGENTS.md → 读 docs/31-PROGRESS.md → 只读 docs/33-指挥台.md
→ 在 docs/30-ROADMAP.md 找下一个未打勾任务
→ 读对应设计文档 → 开发 → npm run verify 全绿 → 打勾 → 更新 PROGRESS
```

## 如果你是项目所有者

按这个顺序看文档：

1. [`docs/00-项目宪章.md`](docs/00-项目宪章.md) —— 我们在做一个什么游戏
2. [`docs/11-地图与关卡.md`](docs/11-地图与关卡.md) —— 9 大区域长什么样
3. [`docs/12-装备体系.md`](docs/12-装备体系.md) —— 装备怎么设计
4. [`docs/30-ROADMAP.md`](docs/30-ROADMAP.md) —— 一年要做什么，打勾在这里

## 文档索引

| 文件 | 内容 |
|---|---|
| [AGENTS.md](AGENTS.md) | AI 协作协议、六条铁律 |
| [00-项目宪章](docs/00-项目宪章.md) | 定位、核心循环、设计铁律、不做什么 |
| [01-技术架构](docs/01-技术架构.md) | 技术栈、目录、分层、部署 |
| [02-数据表规范](docs/02-数据表规范.md) | 所有配置表字段定义 |
| [10-数值与战斗](docs/10-数值与战斗.md) | 全部公式、曲线、平衡调参手册 |
| [11-地图与关卡](docs/11-地图与关卡.md) | 9 区域 / 45 章节 / 约 300 关 |
| [12-装备体系](docs/12-装备体系.md) | 8 部位 / 7 品质 / 词条 / 强化 / 套装 |
| [13-技能体系](docs/13-技能体系.md) | 四职业 56 技能规划（喵喵 14 个已录入） |
| [14-系统清单](docs/14-系统清单.md) | 全部玩法系统与优先级 |
| [30-ROADMAP](docs/30-ROADMAP.md) | 12 个月 145 个可勾选任务 |
| [31-PROGRESS](docs/31-PROGRESS.md) | 当前进度快照 |
| [32-决策记录](docs/32-决策记录.md) | 重大决策及原因 |
| [33-指挥台](docs/33-指挥台.md) | 监督者只读指令 |
| [33-美术资产生产与清单](docs/33-美术资产生产与清单.md) | 位图生产、抠图、压缩与验收规范 |
| [35-喵喵角色制作与管线](docs/35-喵喵角色制作与管线.md) | 第四职业的数据、动作、资产与重建边界 |
| [36-镜界装备回廊](docs/36-装备副本设计与资产管线.md) | 8 门户、32 关、80 件装备、套装、存档与 168 个美术资产 |

## 技术栈

TypeScript · Vue 3 · Vite · Pinia · IndexedDB · PWA · Supabase（后期）· GitHub Pages
