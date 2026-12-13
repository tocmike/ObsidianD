# wyckoff-trading

Agent skill generated from *《新威科夫操盘法：揭秘对冲基金不愿公开的交易策略》* by 孟洪涛 (Edward Meng), following the [book-to-skill](https://github.com/virgiliojr94/book-to-skill) architecture (Agent Skills Open Standard).

## 文件清单

- `SKILL.md` — 核心威科夫框架、心智模型、章节索引与主题索引（按需加载入口）
- `chapters/ch01-smart-money-tools.md` — 第一章：聪明钱解读市场的工具是什么？
- `chapters/ch02-bottom-accumulation.md` — 第二章：底部研究（吸筹全流程）
- `chapters/ch03-top-distribution.md` — 第三章：顶部研究（派发全流程）
- `chapters/ch04-holding-trend-pulse.md` — 第四章：持仓：洞察趋势的脉搏
- `chapters/ch05-integrated-analysis.md` — 第五章：综合分析：进场、持仓、离场
- `chapters/ch06-case-outcomes-and-discipline.md` — 第六章：综合分析结果（含职业交易纪律）
- `glossary.md` — 核心术语与缩写表（按字母排序，附章节引用）
- `patterns.md` — 9 大威科夫核心交易模式与盘口技巧
- `cheatsheet.md` — 实战决策规则、盘面决策树与量化阈值速查

## 安装与使用

将整个 `wyckoff-trading/` 目录解压或复制到任意兼容 Agent Skills 标准的宿主目录即可：

- 跨 Agent 标准目录（Copilot CLI / Amp / Codex / OpenCode / OpenClaw）：`~/.agents/skills/wyckoff-trading/`
- Claude Code：`~/.claude/skills/wyckoff-trading/`（或建立指向 `~/.agents/skills/wyckoff-trading` 的软链接）
- Hermes Agent：`${HERMES_HOME:-$HOME/.hermes}/skills/<category>/wyckoff-trading/`

使用方式示例：
- 直接调用 `wyckoff-trading` → 加载核心威科夫框架与决策清单
- 询问 `wyckoff-trading 吸筹` / `冰线` / `移动止损` → 按主题索引按需加载对应章节
- 询问 `wyckoff-trading ch03` → 深入读取第三章顶部派发分析

> **说明**：本 skill 为结构化提炼的个人学习笔记与框架总结，不含原书大段原文复制，仅供个人学习与研究使用，请勿公开再分发。
