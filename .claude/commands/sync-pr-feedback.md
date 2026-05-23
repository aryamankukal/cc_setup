# Sync PR feedback (interactive, one comment at a time)

PR number: **#$ARGUMENTS**

## 1. Load all manager feedback

Using the **GitHub MCP** (or repo APIs available in this environment), fetch **everything** on PR #$ARGUMENTS in this repository:

1. **Issue / conversation comments** on the PR (top-level thread).
2. **Pull request review comments** (inline comments tied to files and lines).

Merge these into a single ordered list (preserve thread or file order when sensible). Skip purely social comments (thanks, LGTM with no substance); keep every comment that asks for a change, questions code, or states a preference or rule.

## 2. Work through comments **one by one** with the user

For **each** feedback item, in order:

1. **Show** the comment verbatim (or a faithful short quote) and who wrote it if available.
2. **Locate** the corresponding code: open the file(s), show the relevant snippet (with path and line context).
3. **Discuss briefly** if anything is ambiguous; default to the manager’s intent.
4. **Implement the fix** in the codebase (minimal, focused diff—no unrelated refactors).
5. **Explain** in a **short, to-the-point** paragraph: **what** you changed and **why** it addresses that comment.

Do **not** jump to the next comment until this one is addressed and explained. If a comment is already satisfied on the current branch, say so, show the current code, and move on only after the user sees it.

## 3. After all comments are handled

1. **Stop** and **prompt the user** to confirm they understand what changed overall (e.g. ask: “Does this match what you expected? Any comment we should revisit?”). Wait for their confirmation or corrections.
2. If they want changes, handle those before finishing.

## 4. Record learnings

When the user is satisfied:

1. Append to **`.claude/lessons.md`** a dated section (use today’s date) with **bullet points**: one bullet per distinct lesson—patterns, rules, or gotchas derived from **this** PR’s feedback (not repeating the whole transcript).
2. Keep bullets **actionable** (e.g. “Prefer X over Y when Z”) so future work benefits.

## Rules

- Prefer **small, clear commits** if the user wants them; otherwise one batch is fine for local work.
- If GitHub data is unavailable, say what’s missing and ask the user to paste the comments or check MCP/auth.
