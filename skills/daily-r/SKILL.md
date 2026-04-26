---
name: daily-r
description: "Generate daily review/reflection report from a brief description. Use for: filling daily review forms with 4 sections (今日行动、今日收获、好事分享、下一步行动), creating daily work summaries, generating structured daily reflections."
---

# Daily Review Generator (每日复盘生成器)

Generate a structured daily review from a brief description input. Output 4 separate sections for easy copy-paste into daily review forms.

## Input

A brief description of what the user did today (any length or format).

## Output Format

Output exactly 4 sections, each as a standalone block separated by clear headers. Each section MUST be 50-100 Chinese characters (excluding punctuation). Present each section independently so the user can copy-paste them one by one.

Use this exact output structure:

```
【今日行动】
<content: 50-100字, describe specific actions/tasks completed today>

【今日收获】
<content: 50-100字, describe problems solved, new insights, areas for improvement, personal reflections>

【好事分享】
<content: 50-100字, describe good things such as progress, new learning, achievements, growth in followers/revenue/content output/video/product/workflow>

【下一步行动】
<content: 50-100字, describe concrete and actionable next steps, what to learn and do next>
```

## Section Guidelines

| Section | Focus | Tone |
|---------|-------|------|
| 今日行动 | Concrete operations performed today (e.g., account setup, content publishing, tool configuration) | Factual, specific |
| 今日收获 | Lessons learned, problems solved, new knowledge, self-reflection | Reflective, insightful |
| 好事分享 | Positive outcomes, progress, milestones, any wins no matter how small | Positive, encouraging |
| 下一步行动 | Specific, executable plans for tomorrow or near future | Action-oriented, clear |

## Rules

1. Each section: minimum 50 characters, maximum 100 characters (Chinese characters, excluding punctuation).
2. Write in first person.
3. Content must be derived from the user's input description; do not fabricate unrelated details.
4. Expand and enrich the user's brief input into well-formed paragraphs for each section.
5. Use natural, professional Chinese. Avoid bullet points; write in flowing sentences.
6. Output each section as a separate message block or clearly separated block so the user can copy each independently.
