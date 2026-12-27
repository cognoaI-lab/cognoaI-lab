# Cogno AI Lab

**我们做一套会自己呼吸的 AI 底层：不靠不停加步骤，靠节律。**

![lab](https://img.shields.io/badge/Cogno%20AI%20Lab-跟生命同一步调-B91C1C?style=for-the-badge) ![live](https://img.shields.io/badge/breathing--core-711h%20live-B45309?style=for-the-badge) ![deps](https://img.shields.io/badge/zero--deps-Node%2018%2B-78350F?style=for-the-badge) ![open](https://img.shields.io/badge/open%20source-3%20repos-7C2D12?style=for-the-badge)

> [!IMPORTANT]
> **第一次来，30 秒看懂：** 我们把一颗连续跑了 **711.2 小时** 的节律内核开源了：**653.81 小时有效记录 / 17,524 次水位读数 / 22,200 次换档 / 跑满 30 天体力没退**。
> 它**不调大模型、不联网、零依赖**，3 分钟能在自己电脑上跑起来，还能看见它 30 天的真实曲线和体检表。
> 想看**能跑的东西** → [呼吸之芯](https://github.com/cognoaI-lab/breathing-core)　·　想看**它在 4 个作品里怎么用** → [有它 / 没它](https://github.com/cognoaI-lab/breathing-core#它在真实作品里怎么用有它--没它)　·　想看**用在哪儿** → [III STUDIO](https://iii-studio.app.workbuddy.host/?sharecode=RSGKU6U52T)

## 我们在做什么

一句话：**让 AI 系统像生命一样有作息，而不是靠流程硬撑。**

什么时候该醒、什么时候该睡、推它一下怎么回稳——先把**节律**做实，再谈别的。这颗开源内核就是拿来验这件事的，不是概念图，是跑出来的数。

## 已经拿出来的东西

| 仓库 | 一句话 | 你能带走什么 | 入口 |
|---|---|---|---|
| **breathing-core** | 连续呼吸 **711 小时** 的开源节律内核 | 零依赖代码、实时接口、30 天曲线，以及**四个真实作品的有它/没它图文对照** | [打开仓库](https://github.com/cognoaI-lab/breathing-core) |
| **CognoAI-Whitepaper** | 上面这套做法的主张，以及视觉标识 | 一篇说人话的理念倡议、可复现的 Logo 代码 | [读倡议](https://github.com/cognoaI-lab/CognoAI-Whitepaper) |
| **III STUDIO** | 把同一颗心跳接进真实页面的实验场 | 声音现场、小剧场、世界页等可交互作品 | [看现场](https://iii-studio.app.workbuddy.host/?sharecode=RSGKU6U52T) |

## 为什么值得多看一眼

- **不是概念图，是跑出来的数**：**653.81 小时有效记录 / 17,524 次心跳 / 22,200 次状态切换**，30 天呼吸深度一次没缩。全部原始曲线公开，没平滑、没插值。
- **不是摆设，能直接接走**：只要 **Node.js 18+**，不用 `npm install`，不联网。接口一次给齐状态、体感话和可执行配额。
- **不吹「像人」**：单一样本、没有对照组，边界和作废条件都写在前头。

```bash
git clone https://github.com/cognoaI-lab/breathing-core.git
cd breathing-core && node run.js --serve=7788
# 浏览器打开 http://127.0.0.1:7788
```

> [!WARNING]
> **边界说在前面**：所有数字来自同一台机器、单一样本、**没有对照组**，不能外推成通用规格。
> 可复现的是「哪个时段多、哪个时段少」，不是逐点序列。详见 [711 小时体检记录](https://github.com/cognoaI-lab/breathing-core/blob/main/docs/LIVE-RECORD.md)。

## 想聊聊 / 一起做点什么

我们欢迎这几类具体合作，不空谈：

| 你手上的场景 | 可以怎么接 |
|---|---|
| **现场视觉 / 空间装置** | 拿 `/stream` 的实时节律推灯光、投影或 OSC，推一下有反应，一晚上不重样 |
| **Agent 调度 / 行为预算** | 拿 `/budget` 当作息：低水位降并发、关高风险，高位再放开探索 |
| **交互实验 / 联名作品** | 同一颗心跳驱动声音、画面与角色，站点里已经有跑通的例子 |

**怎么找我们**：在任意仓库开一个 [Issue](https://github.com/cognoaI-lab/breathing-core/issues/new) 最直接；也可以先去 [III STUDIO](https://iii-studio.app.workbuddy.host/?sharecode=RSGKU6U52T) 转一圈，看看它实际跑起来是什么手感。

---

**Cogno AI Lab** · [呼吸之芯](https://github.com/cognoaI-lab/breathing-core) · [理念倡议](https://github.com/cognoaI-lab/CognoAI-Whitepaper) · [Logo 与复现代码](https://github.com/cognoaI-lab/CognoAI-Whitepaper/blob/main/LOGO.md) · [III STUDIO](https://iii-studio.app.workbuddy.host/?sharecode=RSGKU6U52T)
