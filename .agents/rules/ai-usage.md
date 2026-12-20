---
trigger: always_on
description: Require agents to log their actions and changes in ai-usage.md
---

# AI Usage Logging

This repository contains an `ai-usage.md` file at the project root that tracks files created, modified, or deleted with AI assistance.

Every agent working in this repository **must** update `ai-usage.md` under `## Summary of Changes` to record what it did.

## What to Log

- Summarize each action clearly (what was done and why, when relevant).
- List files created, modified, or deleted.
- Append new entries without deleting or overwriting previous history.
- Keep entries concise and factual. Never include secrets, private keys, tokens, or passwords.
