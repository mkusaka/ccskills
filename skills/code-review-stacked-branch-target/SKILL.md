---
name: "code-review-stacked-branch-target"
description: "Explains which part of a stack the current review covers and how to ask for the branches underneath as well."
metadata:
  originalName: "Skill: Code review stacked branch target"
  ccVersion: "2.1.350"
  sourceUrl: "https://github.com/Piebald-AI/claude-code-system-prompts/blob/main/system-prompts/skill-code-review-stacked-branch-target.md"
  source:
    owner: "Piebald-AI"
    repo: "claude-code-system-prompts"
    ref: "main"
    path: "system-prompts/skill-code-review-stacked-branch-target.md"
  variables:
    - "HEAD_REF"
    - "REVIEW_BASE_REF"
    - "IS_GRAPHITE_REPO"
    - "STACK_REVIEW_START_REF"
---

This review covers only what `${HEAD_REF}` adds on top of `${REVIEW_BASE_REF}`, ${IS_GRAPHITE_REPO?"the nearest branch beneath it":"the branch it is stacked on"}. `/code-review ${STACK_REVIEW_START_REF}...HEAD plus uncommitted changes` reviews it together with the branches beneath.
