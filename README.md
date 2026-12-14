# 瑶瑶 AI 项目蓝图总览（yaoyao-project-blueprints）

零依赖单文件静态站点，统一收录 **15 个真实落地的 AI 工程项目交互式蓝图**（共计 308+ 节点与 Skill），覆盖视频剪辑与动画产线、AI 制片与内容蒸馏、增长分发与方法论产品化、全栈应用与本地底座四大方向。

- 总览入口：[index.html](./index.html)
- 视觉体系：沿用 Anthropic 暖米白编辑部视觉语言（`#faf9f5` / `#ffffff` / `#d97757` / `#6a9bcc` / `#788c5d`），总览页与所有子蓝图页无缝衔接，且子蓝图顶部均配备返回总览按钮。

---

## 收录项目清单（共 15 项）

### 一、视频剪辑与动画产线（4 项）

| 项目名称 | 相对路径 | 规模 | 简介 |
| --- | --- | --- | --- |
| 帆姐独立剪辑工作室 | [projects/fanjie/index.html](./projects/fanjie/index.html) | 44 节点 · 4 视图 | 口播视频全流程剪辑与动效生产线的项目结构与 44 个 Skill 交互蓝图（已有收录）。 |
| IP 剪辑工作室 — 瑶瑶 | [projects/yaoyao-editing/index.html](./projects/yaoyao-editing/index.html) | 25 节点 · 4 视图 | 主 Agent 轻量总控 + 4 棒上下文隔离接力，覆盖原子转写、粗剪复检、5 套包装与硬门禁产线。 |
| Bot 卡通风录屏教程剪辑系统 | [projects/tutorial-bot-video/index.html](./projects/tutorial-bot-video/index.html) | 18 节点 · 3 视图 | 面向软件教程录屏的独立产线，基于纯代码 SVG 圆团动画与 OpenCV 逐帧小窗还原实现零外部素材统一视觉。 |
| 水彩 2D 卡通工作室 | [projects/watercolor-2d-studio/index.html](./projects/watercolor-2d-studio/index.html) | 21 节点 · 4 视图 | 基于 `p5.js + p5.brush` 与 12fps 线条沸腾感打造手绘水彩动画，含 5 列抽帧硬门禁与三套变体演化路线。 |

### 二、AI 制片与内容蒸馏（3 项）

| 项目名称 | 相对路径 | 规模 | 简介 |
| --- | --- | --- | --- |
| AIGC 短片制片套件 | [projects/aigc-film-studio/index.html](./projects/aigc-film-studio/index.html) | 22 节点 · 4 视图 | 全谷歌生态（Veo 3.1 / Omni 1.2 Flash / Lyria 3）多子 Agent 并行 Fan-Out 制片与 Linter 静态质检蓝图。 |
| Finance News Studio | [projects/finance-news-studio/index.html](./projects/finance-news-studio/index.html) | 23 节点 · 3 视图 | 从声明式 `episode.json` 经 `-16 LUFS` 锁定时间轴，全自动渲染五幕 1080p60 财经短片与 5×5 全景验收图。 |
| 长内容蒸馏工作区 | [projects/long-content-distill/index.html](./projects/long-content-distill/index.html) | 21 节点 · 3 视图 | 支持对话流与零依赖本地 Web 工作台双模式，将长录音与飞书文档一鱼多吃为公众号精排、图文卡片与抖音口播。 |

### 三、增长分发与方法论产品化（5 项）

| 项目名称 | 相对路径 | 规模 | 简介 |
| --- | --- | --- | --- |
| 瑶瑶抖音运营与动效工厂 | [projects/douyin-ops-remotion/index.html](./projects/douyin-ops-remotion/index.html) | 20 节点 · 4 视图 | 打通 `douyin-open-cli` 近 3 月数据分析、Top10 爆款拆解与 6 套 16:9 Remotion 动效模板的闭环工厂。 |
| 短视频多平台同步助手 | [projects/social-auto-publish/index.html](./projects/social-auto-publish/index.html) | 15 节点 · 3 视图 | Chrome MV3 扩展，通过 512KB 分块传输与 5 大平台独立适配器一键填充后台并安全停在人工确认发布。 |
| 课件变小程序 · 现场工坊 | [projects/method-to-tool/index.html](./projects/method-to-tool/index.html) | 20 节点 · 4 视图 | 以 `TOOL_SPEC.yaml` 串联 5 阶段方法论蒸馏、4 步断网可用现场工坊与 9:16 零依赖 H5 真实产物。 |
| 抖音雅思私信挖客 | [projects/ielts-blueprint/index.html](./projects/ielts-blueprint/index.html) | 7 节点 · 8 章节 | 从抖音雅思引流评论区筛出真实学生潜客，经 R1→R3 三重过滤后写入飞书表供人工私信（已有收录）。 |
| 项目创建 Bot · 工作法蓝图 | [projects/project-creator-bot/index.html](./projects/project-creator-bot/index.html) | 10 节点 · 8 章节 | 将重复工作沉淀为「能带走的 AI 项目文件夹」（README/AGENTS/Skills/验证记录）的元工作法蓝图（已有收录）。 |

### 四、全栈应用与本地底座（3 项）

| 项目名称 | 相对路径 | 规模 | 简介 |
| --- | --- | --- | --- |
| 暗池交易 Agent 撮合系统 | [projects/dark-pool-agent/index.html](./projects/dark-pool-agent/index.html) | 25 节点 · 4 视图 | FastAPI + pgvector + Redis Streams 驱动的 L0→L3 漏斗撮合引擎，实现绝密底牌物理隔离与 Escrow 托管博弈。 |
| 剪辑工作台桌面应用（剪辑台） | [projects/jianji-desk/index.html](./projects/jianji-desk/index.html) | 20 节点 · 3 视图 | Tauri 2 + React 19 + 零依赖本地 Node 服务，零搬动直读外置盘多工作室并支持后台 Agent 任务与三平台复盘。 |
| 本地 IP 素材库与案例记忆 MCP | [projects/ip-memory-mcp/index.html](./projects/ip-memory-mcp/index.html) | 17 节点 · 3 视图 | 纯本地 SQLite FTS5 + Python FastMCP，基于 CJK 分词与 SHA-256 增量同步飞书学员案例与桌面个人范本。 |

---

## 本地预览

直接用浏览器打开 `index.html`，或在仓库根目录运行任意静态服务器：

```bash
python3 -m http.server 8080
```
