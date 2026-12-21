---
name: obsidian-thought-capture
description: Record, critically assess, develop, and link the user's passing thoughts as dated notes in their Obsidian vault when they ask to record a thought.
metadata:
  short-description: Capture and assess thoughts in Obsidian
---

# Obsidian Thought Capture

Use this skill when the user says they want to record a thought or provides a thought for capture. Preserve the user's wording exactly in the note. Keep source text, verification, interpretation, and recommendations distinct.

## Vault and tools

- Work in the user's currently selected Obsidian vault. Use the Obsidian CLI for vault discovery, searching, reading, creating folders and notes, and verifying links.
- If the CLI cannot connect, ask the user to open Obsidian and retry. If it connects but a specific command fails, try another CLI read-only route. Do not treat a failed search as evidence that no related notes exist.
- Use web search only when the thought makes externally verifiable claims, depends on current facts, or asks about technology, policy, price, market conditions, or causal evidence. Prefer official sources, primary materials, and original research. Cite source title, publisher, URL, and access date. Do not invent citations.
- Use a staged vault search to control cost: first search filenames, titles, tags, aliases, and `description`/summary properties with two to five specific keywords; then inspect only the small set of candidate notes. Read full text only for candidates that may provide context, evidence, contrast, or an actionable connection. Do not run broad full-text searches by default.
- For personal experience, preferences, and creative ideas, use logical analysis rather than forcing web research.

## Workflow

1. Confirm that the user supplied the thought text. If not, ask for it. Do not reconstruct or embellish missing original wording.
2. Derive a concise title and a one-to-two-sentence summary. Preserve the original thought verbatim in its own section, before the summary. Keep any paraphrase outside the original-text block.
3. Use this five-part development flow in the note: (a) `原始想法` — save the exact words and the immediate claim; (b) `深化与验证` — identify concepts, locate the original source when a concept or quotation is recognizable, test feasibility, separate fact from inference, and state counterexamples; (c) `实践指南` — adapt the idea to the user's situation and turn it into specific, low-cost steps; (d) `Mermaid 流程图` — draw the path from thought to practice when the plan has multiple stages or branches; (e) `呼应思想` — search the vault for related thoughts, add meaningful Obsidian wikilinks, and verify backlinks where useful.
4. Classify material claims as facts, inferences, judgments, predictions, personal experience, or creative proposals. Verify claims using appropriate sources or logic. Separate evidence from inference and state uncertainty.
5. Develop the idea by clarifying assumptions, audience, scope, tradeoffs, and useful extensions. Include only additions that improve its feasibility or value.
6. State a current judgment: `可行`, `部分可行`, `暂不确定`, or `不建议执行`, with concise reasons.
7. Rate current maturity with a five-character star string (`★☆☆☆☆` to `★★★★★`) based on reliability, practical value, and feasibility. Explain the rating briefly in the current judgment. For creative ideas, label the rating as a creative judgment. Do not imply that the score is an objective measurement.
8. If the idea has execution value, break it into observable, specific Markdown checkboxes. Prefer a low-cost first experiment that tests a key assumption. Add a Mermaid flowchart under `## Mermaid 流程图` for multi-stage plans or meaningful branches; if no action is warranted, explain why rather than inventing tasks.
9. Search for related vault notes in stages: start with filenames, titles, tags, aliases, and `description`/summary properties; only then use targeted full-text search on the narrowed candidates. Read candidates before linking. Add links only when they provide context, evidence, contrast, or support for action. Links are directional: the new note may cite an older note without requiring the older note to cite the new one. Add a reciprocal link only when it improves navigation or context, and never force bidirectional links. Check backlinks when a two-way connection is useful. If search fails, try keyword variants and record the limitation.
10. Save the note at `01 随想记录/YYYY-MM/YYYY-MM-DD 标题.md`, using the current local date. Create the month folder with Obsidian CLI if needed. Never overwrite an existing note; append a short numeric suffix to the filename if the same date and title already exist.
11. Read back the saved note with Obsidian CLI and verify the original text, YAML properties, destination, links, backlinks when requested, and Mermaid block when present. Report any checks that could not be completed.

Ask one focused clarification question before proceeding only when missing information would materially change verification, safety, or the intended action. Otherwise state a reasonable assumption in the note.

## Note format

```markdown
---
title: "{{title}}"
date: {{YYYY-MM-DD}}
tags:
  - 状态/待验证
  - 类型/随想
description: "{{one-to-two-sentence summary}}"
rating: "☆☆☆☆☆"
---

# {{title}}

> [!info]- 随想速览
> 用蓝色主视觉承载摘要与判断，保持短段落和清晰层级。

## 随想原文

> {{Full, verbatim user-provided thought.}}

## 原始想法

{{The immediate claim preserved without adding interpretation.}}

## 摘要

{{Concise summary of the central idea and value.}}

## 核心想法

{{The central claim or proposal.}}

## 深化与验证

### 可确认的事实

{{Verified claims, or state that this is mainly a judgment or proposal.}}

### 主要依据

- {{Source with title, publisher, URL, and access date; or reasoning basis.}}

### 疑点与反例

- {{Assumptions, counterarguments, missing evidence, or scope limits.}}

### 当前判断

{{可行 / 部分可行 / 暂不确定 / 不建议执行. Include reasons and the basis for the star rating.}}

## 实践指南

{{Adapt the idea to the user's situation and give a low-cost, observable practice path.}}

## 补充与完善

{{Useful refinements, conditions, or next questions.}}

## 行动步骤

- [ ] {{Specific action, when warranted.}}

## Mermaid 流程图

{{Add a Mermaid flowchart when the practice path has multiple stages or meaningful branches. Use a fenced `mermaid` block. If not warranted, state why.}}

## 呼应思想

- [[Related note]]：{{Specific reason for the link.}}

{{If no strong relation was found, say so. If search was incomplete, state the limitation.}}
```

## Properties and tags

- Set `rating` to a five-character star string from `★☆☆☆☆` to `★★★★★` after assessing the idea. Do not leave a numeric rating in a saved note.
- Keep `description` concise and useful in property views.
- Always include `类型/随想`. Choose one current status tag: `状态/待验证`, `状态/部分可行`, `状态/可执行`, or `状态/暂缓`.
- Use `date` as `YYYY-MM-DD`. Keep the filename and folder date consistent with this property.

## Rating guide

- 1: Key support is missing or strong contrary evidence exists; do not recommend action yet.
- 2: Some value is apparent, but important assumptions remain unverified; start with a small check.
- 3: The direction is reasonable, with meaningful risks or conditions still open.
- 4: Support and value are clear, and an executable path exists.
- 5: Key assumptions have strong support, with clear value and execution conditions.

Render these levels as `★☆☆☆☆`, `★★☆☆☆`, `★★★☆☆`, `★★★★☆`, and `★★★★★` in the note.

## Visual style

Use the `thought-note` CSS class in frontmatter. The visual language is a low-saturation sky-blue information layout, not blue text alone. Use a pale sky-blue title band (`#dceaf2`) with a slightly deeper narrow left accent bar (`#9bbdce`), dark blue-gray text (`#345667`), subtle divider lines (`#c5d8e2`), and a matching pale-blue quote block. Apply the title-band treatment to `h2` section headings in both Reading View and Live Preview, and keep generous spacing with restrained borders. If the vault has no existing snippet, add `thought-note.css` through the Obsidian CLI, scope selectors to `.thought-note`, enable it with `snippet:enable`, and verify it with `snippets:enabled` and DOM/CSS inspection. Do not change global Obsidian styles.

Treat a rating as a snapshot of maturity under current evidence, not as a judgment of the user. Lower the rating when evidence is weak; do not inflate it because an idea sounds appealing.
