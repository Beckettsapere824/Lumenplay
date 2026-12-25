[English](README.md) · [中文](README.zh-CN.md)

# LumenPlay

**一个 TikTok 式的平台：任何人都能在浏览器里创作、发布、游玩教育
游戏，不需要懂游戏工程。** 创作者用可复用的积木拼游戏，或者走进
一栋 3D 房子、给里面的物件定规则。玩家在无尽信息流里发现游戏。
每次游玩都会悄悄产生学习信号，把最好的游戏排到前面。

在线 demo：[egsp-web.vercel.app](https://egsp-web.vercel.app)

2026 年 5–8 月建成，是我第一个上线的产品（内部代号 EGSP，
Educational Game Streaming Platform），评测后下线，现作为 legacy
版本开源。代码从它生长的私有 monorepo 中提取，内部战略文档和
历史留在原地。

## 它怎么工作

创作者和引擎之间唯一的契约是 **GDF**（Game Definition File）——
一份描述游戏的、经校验的 JSON 文档。游戏是数据，不是代码：
游戏定义不可能黑屏，因为内置引擎负责渲染它，schema 会在运行前
拒绝一切不合规的内容。

```text
Studio ──► GDF (JSON) ──► 引擎（浏览器）──► 学习信号
（拼积木 / 走房子）  契约      （渲染与运行）   （解耦的教育）
```

- **两个 studio，一条流水线。** `raw-studio` 拼积木——对话、任务、
  属性、物品、技能、谜题、科技树、经济系统、战术——带真实游戏的
  实时预览。`mvp-studio-1` 是一栋风格化的 3D 房子：走进去，
  点一个物件，给它定规则。两者走同一条审核 → 浏览 → 游玩流水线。
- **教育与游戏解耦。** 创作者标记哪些游戏内事件算隐式评估；
  游玩时这些事件在内部事件总线上触发，发出学习信号。可选的
  Mastery Gate 和间隔重复可以叠加在上面。什么都不必长得像测验。
- **引擎分两层。** Engine Capability Layer 提供原子机制，
  Feature Module Layer 叠在上面，游戏类型共享 machinery 而不是
  各写一份。可探索的 3D 城市场景在 web 上从约 15 fps 优化到
  约 55–60 fps。
- **Agent 可写入。** SDK 和 MCP 界面（`packages/lumenplay-mcp`）
  让外部 agent 以 GDF 创作游戏，另有基础的内置 agent 模式。
- **推荐与运营。** 一个评分 worker 聚合完成率、帮助度、评估
  通过率、新近度和点赞，生成决定信息流排序的质量分。Dev Center
  提供审核队列和 GDF 测试器。

## 做它学到的东西

我在系统里写了 50 多个教育游戏，并改造了一个 coding-in-games
benchmark，测试游戏数据到底能不能复用、哪些质量指标到底测得出来。
结论很具体：数据这条路技术上可行，但商业上不是闭环——它需要
先有病毒式增长，优势才能复利，而积木式创作的单游戏成本还是太高。
所以我主动把它搁置了，也拒绝了自己不信的转向（to-B 建模、
运动硬件）。活下来的 scaling 洞察是：把数据源的负担从专家和
核心团队转移给用户和 LLM，而不是一个人合成完整的知识图谱。
我现在在 Noesyx Lab 做的工作就建在这个洞察上。

## 仓库结构

```text
apps/       web（Next.js）+ api（Fastify、PostgreSQL）
packages/   engine、features、gdf-schema、mvp-engine-1、
            narrative-engine、runtime、script-runtime、
            lumenplay-mcp、llm-client、boost-base、skills-hub
bench/      评测 harness（lp-bench、lp-cost、gcb）
scripts/    游戏构建脚本与检查
infra/      docker compose + 数据库迁移
docs/       部署与 API 说明
```

## 怎么跑

需要 Node ≥ 20 和 pnpm。

```bash
pnpm install
pnpm infra:up        # docker compose 起 Postgres
cp .env.example .env # 填你自己的值
pnpm migrate
pnpm dev:api         # API
pnpm --filter @egsp/web dev   # web
```

## 状态

Legacy 发布，不再积极开发。发布它是为了留下一件完整产品的证据
——引擎、studio、信息流、评分、审核——以及导致我搁置它的那次
评测。欢迎 issue 和 fork；提取时切掉内部工具的地方会有毛边。

## License

MIT
