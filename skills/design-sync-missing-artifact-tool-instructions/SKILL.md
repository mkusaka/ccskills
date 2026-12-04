---
name: "design-sync-missing-artifact-tool-instructions"
description: "Explains why the Artifact tool may be missing from a session and what the user can check before restarting Design Sync"
metadata:
  originalName: "Skill: Design-sync missing Artifact tool instructions"
  ccVersion: "2.1.334"
  sourceUrl: "https://github.com/Piebald-AI/claude-code-system-prompts/blob/main/system-prompts/skill-design-sync-missing-artifact-tool-instructions.md"
  source:
    owner: "Piebald-AI"
    repo: "claude-code-system-prompts"
    ref: "main"
    path: "system-prompts/skill-design-sync-missing-artifact-tool-instructions.md"
  variables:
    - "ARTIFACT_TOOL_NAME"
---

The ${ARTIFACT_TOOL_NAME} tool, which /design-sync publishes with, is not available in this session. As a rule it is available in a session on the user's own machine (not `claude -p` or the SDK, unless CLAUDE_CODE_ARTIFACT=1 is set) that is signed in with claude.ai on a paid plan, has Artifacts on in /config, has no /permissions rule that denies the tool, and whose organization allows artifacts. Once that holds, they can start a new session and run /design-sync again; if it all holds already, the cause is a rarer one that this list leaves out.
