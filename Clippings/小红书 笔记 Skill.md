---
title: "‎Google Gemini"
source: "https://gemini.google.com/app/ccc3bb50af53558f"
author:
published:
created: 2026-12-07
description: "认识 Gemini：Google 旗下的 AI 助理。在写作、规划和开展头脑风暴等方面获得帮助。体验生成式 AI 的强大功能。"
tags:
  - "clippings"
---
### obsidian-xhs-formatter

Format Obsidian notes and raw thought drafts into clean Xiaohongshu-style Markdown layouts using formatting and restrained Emoji without modifying a single word of the original text. Use when the user asks to format Obsidian notes, turn quick notes into Xiaohongshu style, add Emoji formatting to notes, or beautify raw Markdown drafts while keeping original wording intact.

Instructions

obsidian-xhs-formatter

将 Obsidian 中的随手记、思考草稿排版为视觉清晰、节奏感强的小红书风格 Markdown 笔记，严格保持原文一字不改，仅在关键节点克制地加入 Emoji 与排版标记。

When to Use

- 用户要求将 Obsidian 笔记或随手记改成小红书风格、加表情图标或美化排版。
- 用户粘贴一段原始笔记并希望只调整格式与视觉重点，不改写原句。

Steps

1. **严格遵守原文零改动铁律**  
	严禁增删、替换、润色或纠正用户的任何原始文字、标点符号和原有空格，哪怕存在口语化表达或笔误也原样保留。  
	不额外编造备选标题、开篇钩子或文末话题标签。  
	完整保留原有的 YAML Frontmatter、双链（`[[...]]`）、嵌入文件（`![[...]]`）、代码块与公式，不在双链内部插入 Emoji。
2. **梳理视觉节奏与 Markdown 排版**  
	仅使用换行分段、加粗（`**...**`）、引用块（`>`）、无序列表（`-`）和分割线（`---`）来增强阅读呼吸感。  
	将长段落按语义停顿拆分为 2-3 行以内的短段落，段落间保留空行。  
	用加粗突出核心关键词，用引用块（`>`）承托点睛金句。
3. **克制使用 Emoji（仅限关键节点）**  
	严禁在每句话或每个段落开头堆砌表情。  
	Emoji 仅允许出现在以下 3 类关键节点：  
	标题行（`#` / `##`）前。  
	核心金句或引用块（`>`）前。  
	重大转折或总结句前。  
	全文 Emoji 总数控制在 3-5 个以内，保持版面干净克制。
4. **输出成稿**  
	直接输出排版后的 Markdown 代码块，方便一键复制回 Obsidian。

Gotchas

- **切忌擅自润色**：即使用户原文有错别字、多余空格或口语断句，也不要修正，确保 100% 保留原始文字。
- **切忌表情泛滥**：不要在每个列表项或每句开头都加 Emoji，只在标题和核心金句等关键节点点缀。