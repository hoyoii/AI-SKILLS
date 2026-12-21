---
name: obsidian-thought-review
description: Review three older thought notes each day, provide practical suggestions, and update review metadata only after the user confirms the review.
metadata:
  short-description: Daily review of old thoughts
---

# Obsidian Thought Review

Use this skill for the user's daily review of old thoughts stored in `01 随想记录/`. It is designed to run from a daily Codex automation at 09:30 in `Asia/Shanghai`; scheduling is configured separately from this skill.

## Note eligibility and metadata

Read Markdown notes under `01 随想记录/YYYY-MM/`. Exclude the current day's notes, attachment files, malformed notes, and notes explicitly marked discarded. Each thought note should have:

```yaml
reviewCount: 0
lastReviewed:
lastPrompted:
```

Treat a missing `reviewCount` as `0` and add missing properties when a confirmed review is written. Do not silently overwrite a non-numeric `reviewCount`; report it as an error. `reviewCount` and `lastReviewed` mean the user confirmed a review. `lastPrompted` means the note was included in a successfully sent daily prompt and does not count as a review.

## Daily prompt workflow

1. Use Obsidian CLI to list and read eligible notes. If CLI cannot connect, stop and report that Obsidian must be running. If a search command fails, use other CLI list/read commands where possible; never treat a search failure as an empty vault.
2. Select up to three notes. Prefer lower `reviewCount` and older `lastPrompted` dates; choose randomly among notes with similar priority. Do not select the same note twice in one prompt.
3. If fewer than three notes are eligible, prompt the available notes and state the count. If none are eligible, do not send an empty prompt.
4. For each selected note, show its wikilink, summary, core idea, previous judgment, current `reviewCount`, and `lastReviewed`.
5. Add an application suggestion grounded in the note and one or two low-cost, observable practice suggestions for today. Do not invent an application when no reasonable one exists; say so.
6. Ask for confirmation using this protocol:
   - `已回顾`: confirm all items in the current batch.
   - `已回顾 1、3`: confirm only those numbered items.
   - `已回顾 2，并补充：...`: confirm item 2 and save the feedback to that note.
7. After the prompt is successfully sent, update each selected note's `lastPrompted` to the prompt date. Do not change `reviewCount` or `lastReviewed` at this stage.

## Confirmation and write-back

Keep the current batch and its note paths identifiable in the conversation. When a matching confirmation arrives:

- Increment `reviewCount` by one and set `lastReviewed` to the confirmation date for each confirmed item.
- Do not increment an item twice for the same batch. If no pending batch can be identified, ask the user to specify the notes instead of guessing.
- A bare confirmation updates properties only. When the user supplies practical feedback, append it under the note's `## 回顾记录` heading:

```markdown
### YYYY-MM-DD

- 回顾结论：{{user feedback}}
- 实践结果：{{what was tried and what happened, when provided}}
- 后续调整：{{next adjustment, when provided}}
```

- Ambiguous numbering, duplicate titles, damaged properties, or feedback that cannot be mapped to a note require clarification before writing.
- Write with Obsidian CLI and read back each changed note. Report partial failures precisely; never claim a count was updated when verification failed.

## Prompt format

```markdown
# 今日随想回顾｜YYYY-MM-DD

今天选出 N 条旧想法。请回复“已回顾”确认全部，或回复“已回顾 1、3”确认指定条目。

## 1. [[Note title]]

**摘要**：...
**核心想法**：...
**当时的判断**：...
**应用建议**：...
**实践建议**：
- [ ] ...
- [ ] ...
**回顾次数**：N
**上次回顾**：YYYY-MM-DD 或“从未回顾”

## 2. ...
## 3. ...
```

Keep the message concise. Suggestions must remain tied to the original note, favor reversible experiments, and distinguish application from practice. Do not change the original thought text while preparing or writing a review.
