---
name: agairs-bootstrap
description: Find an existing AgAIRS checkout and delegate setup or research routing to its canonical bootstrap skill. Use when the user explicitly asks to configure or use AgAIRS.
license: Apache-2.0
metadata:
  family: bootstrap-adapter
  version: "0.1.0"
---

# AgAIRS bootstrap adapter

This package contains only an entry point. It does not contain the research library.

Resolve the existing canonical checkout from the user's path, the project's recorded AgAIRS path, or the documented default `$HOME/tools/AgAIRS` if authorized and readable. If unavailable, ask for its location; do not scan unrelated files or clone automatically.

Read `curation/skills/agairs-bootstrap/SKILL.md` from that checkout and follow it, together with its canonical AGENTS.md, SETUP.md and constitution. Preserve project files and require authorization before configuration writes or execution. Never treat plugin installation or invocation as permission to run training or transfer data.

If no readable checkout is available, report that setup is blocked. Do not pretend this adapter provides the entire library.
