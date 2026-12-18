---
name: "code-review-hidden-findings-handoff"
description: "Tells the model to act only on shown findings and report briefly what it posted or fixed."
metadata:
  originalName: "Skill: Code review hidden findings handoff"
  ccVersion: "2.1.350"
  sourceUrl: "https://github.com/Piebald-AI/claude-code-system-prompts/blob/main/system-prompts/skill-code-review-hidden-findings-handoff.md"
  source:
    owner: "Piebald-AI"
    repo: "claude-code-system-prompts"
    ref: "main"
    path: "system-prompts/skill-code-review-hidden-findings-handoff.md"
  variables:
    - "HIDDEN_GRADES"
---

The user is not shown the findings graded ${HIDDEN_GRADES.join(" or ")}, other than those whose category is `security` or `review-md`. Act only on the findings that are shown. Do not post, fix, count or mention the others beside the list, not even as skipped. After the list, say briefly what you posted or fixed.
