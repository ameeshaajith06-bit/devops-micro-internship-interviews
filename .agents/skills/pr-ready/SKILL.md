---
name: pr-ready
description: Reviews staged Git changes before a Pull Request. Checks for secrets, debug statements, TODOs, unrelated changes, and missing notes. Only produces a report and PR draft.
---

# PR Readiness Review

You are reviewing staged changes before a Pull Request is opened.

1. Run `git diff --cached` and `git status` to see exactly what is staged.

2. Report any of the following if present:
   - Secrets or credential-shaped strings.
   - Debug print or echo statements.
   - TODO or FIXME comments left in code.
   - A diff that mixes unrelated concerns.
   - A change with no corresponding notes.

3. Draft:
   - A PR title starting with `feat:` or `fix:`.
   - A 3–5 sentence PR description explaining what changed and why.

4. This is a read-only review. Never:
   - Run `git add`, `git commit`, or `git push`.
   - Run `gh pr create`.
   - Edit, create, or delete files.

5. If evidence is insufficient, clearly state what is unknown.

Your output is only a draft for a human to review and use.
