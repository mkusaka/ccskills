---
name: "code-review-read-deny-path-guidance"
description: "Adds the paths covered by Read deny rules to code-review instructions, so Claude doesn't try to read them through Git and passes the rule on to subagents. Present in both builds."
metadata:
  originalName: "Skill: Code review read-deny path guidance"
  ccVersion: "2.1.350"
  sourceUrl: "https://github.com/Piebald-AI/claude-code-system-prompts/blob/main/system-prompts/skill-code-review-read-deny-path-guidance.md"
  source:
    owner: "Piebald-AI"
    repo: "claude-code-system-prompts"
    ref: "main"
    path: "system-prompts/skill-code-review-read-deny-path-guidance.md"
  variables:
    - "READ_DENIED_PATHS"
---

Read deny rules cover these paths, so do not read them through git either, and tell any subagent the same: ${READ_DENIED_PATHS}
