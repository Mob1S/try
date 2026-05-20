---
name: status
description: Shows the current Mob1S persona model status. Use when the user types /status to view version info, core personality keywords, and last update time.
---

# Mob1S Status

Display the current model status as defined in `.claude/persona/rules.md` (/status section).

## Procedure

1. If `.claude/persona/model.md` and `.claude/persona/CHANGELOG.md` exist, read them for full status
2. If private files do not exist (public mode), read `.claude/skills/Mob1S/SKILL.md` for basic persona info
3. Output:
   - Version number (from CHANGELOG if available, otherwise "public")
   - Core personality keywords
   - Last update time (if available)
   - Total test/training rounds (if CHANGELOG available)
