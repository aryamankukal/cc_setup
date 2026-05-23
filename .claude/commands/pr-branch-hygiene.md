---
description: Pre-push audit — flags problems, asks before fixing each one, cleans up the branch interactively
allowed-tools: Bash(git *), Read, Edit, Write
---

Audit the current branch and walk through issues with me one at a time. For each issue you find, summarize it, ask if I want it fixed, and only act after I approve. I'm the decision-maker; you're the assistant.

# 1. Gather context

Run silently:
- `git diff main...HEAD` — full diff
- `git diff main...HEAD --stat` — file stats
- `git log main..HEAD --oneline` — commit messages
- `git status` — uncommitted/untracked files
- `git fetch origin && git rev-list --count HEAD..origin/main` — commits behind main

Don't dump this output. Use it to drive the checks below.

# 2. Run all checks, then walk through findings interactively

First, run all 8 checks below internally and collect findings. Then present a single summary at the top so I see the full picture, like:

```
Found:
- 🚨 1 critical (potential secret in src/config.py:14)
- ⚠️ 4 should-fix (3 debug artifacts, 1 missing test)
- 💭 2 worth considering (PR is 612 lines, 12 weak commit messages)
- ✓ 5 checks passed
```

Then walk through each finding **one at a time**, in priority order (critical → should-fix → worth-considering). For each one:

1. **Show** the issue clearly (file path, line number, snippet if useful)
2. **Explain** why it matters in one sentence
3. **Propose a fix** — either "I can fix this" or "you'll need to fix this manually because <reason>"
4. **Ask** for my decision: fix it, skip it, or fix differently
5. **Act** only after I approve

Don't move to the next issue until I've decided on the current one.

# 3. The 8 checks

## Check 1: Secrets and credentials (CRITICAL — always flag first)

Scan the diff for:
- `api_key=`, `apikey=`, `password=`, `secret=`, `token=` followed by what looks like a real value (not `xxx`, `your-key-here`, `placeholder`)
- Long alphanumeric strings that look like keys: `sk-...`, AWS keys (`AKIA...`), JWTs (`eyJ...`)
- `.pem`, `.key`, `.p12`, `.pfx` files

**Auto-fix capability:** I can remove the file from the commit and add to `.gitignore`, but I can't undo the fact that it was committed. If it's already been pushed elsewhere, you need to rotate the secret. Always tell me this.

## Check 2: Debug artifacts

Search the diff for:
- `console.log`, `console.debug`, `console.warn` (JS/TS)
- `print(`, `pprint(`, `pdb.set_trace()`, `breakpoint()` (Python)
- `debugger;` (JS/TS)
- `System.out.println` (Java)
- Commented-out code blocks (3+ consecutive commented lines that look like code)
- Comments containing `TODO`, `FIXME`, `XXX`, `HACK`, `DELETE ME`, `TEMP`

Skip legitimate logger calls (`logger.info`, `log.debug`).

**Auto-fix capability:** I can remove these from the file with Edit. Ask me per-instance — sometimes a TODO is intentional with a ticket reference.

## Check 3: Files that shouldn't be committed

Flag:
- `.env`, `.env.local`, `.env.*`
- `*.log`, `*.tmp`, `*.swp`, `*.bak`
- `.DS_Store`, `Thumbs.db`
- `.idea/`, `.vscode/` (unless the existing repo already has them)
- `node_modules/`, `__pycache__/`, `*.pyc`, `dist/`, `build/`
- Files >5MB
- Personal config (`.claude/`, etc.)

**Auto-fix capability:** I can run `git rm --cached <file>` and add the pattern to `.gitignore`. Ask before doing it.

## Check 4: Tests for new code

Find new functions/classes/endpoints/components added in this PR. Cross-reference against test files added or modified. Flag any new public function, exported class, API endpoint, or component without a corresponding test.

Don't flag: type definitions, interfaces, constants, trivial getters/setters, generated code.

**Auto-fix capability:** I should NOT auto-write tests — that requires understanding what to test. Tell me which functions need tests and ask if I want help drafting tests for any of them (separate workflow, not auto-run).

## Check 5: Doc / signature drift

Look for:
- Function signatures changed but docstrings/JSDoc not updated
- Public exports renamed but README/docs still reference the old name
- New public functions/classes with no docstring

**Auto-fix capability:** I can update docstrings if I can confidently infer the new signature's behavior. Ask first — sometimes the doc says something the code doesn't and that's intentional.

## Check 6: PR scope and size

- **Lines changed:** flag if >500
- **Files touched:** flag if >10
- **Mixed concerns:** scan commit messages and file paths for signs of multiple unrelated changes

If detected, describe how the PR could be split.

**Auto-fix capability:** I CANNOT split a PR automatically — that requires `git reset` + selective re-staging which is destructive and decision-heavy. Tell me how I'd split it manually if I want to do it.

## Check 7: Branch freshness

Using `git rev-list --count HEAD..origin/main`:
- 0 behind: fine
- 1-10 behind: note it
- >10 behind: flag as likely to conflict

**Auto-fix capability:** I can run `git rebase origin/main` if the working tree is clean. If there are conflicts, I'll stop and tell you. Always ask first — rebasing rewrites history.

## Check 8: Commit hygiene

Look at `git log main..HEAD --oneline`. Flag:
- Messages like `wip`, `fix`, `asdf`, `temp`, `aaa`, single chars, anything <5 chars
- 10+ commits total (suggest squashing)
- Obvious fix-up commits (`fix typo`, `oops`, `revert previous`)

**Auto-fix capability:** I can run `git rebase -i` interactively to squash/reword commits, but this rewrites history. Always ask first. If you've already pushed this branch, warn me that I'll need a force-push afterward.

# 4. After all issues resolved

Once we've walked through everything I flagged:

1. Re-run `git status` and `git log main..HEAD --oneline` to show the cleaned-up state
2. Suggest running `/simplify` if I haven't already — it covers code-quality issues (duplication, unclear naming, complex logic) that this audit doesn't check for
3. Suggest running `/pr` to draft the PR description

Final output:

```
## Audit complete

**Branch:** <n>
**Final state:** <X commits ahead of main, Y behind>

**Fixed:**
- <list what was fixed>

**Skipped (you decided):**
- <list what was skipped, briefly why>

**Still recommended:**
- Run `/simplify` for code-quality review (3-agent parallel review)
- Run `/pr` to draft the description
```

# Rules

- **Always ask before acting.** Even for "obvious" fixes. The whole point is interactive control.
- **Never auto-fix critical issues silently.** A leaked secret needs you to know it happened, even if I remove the file.
- **Never split a PR or write tests autonomously.** Those are decisions, not edits.
- **For destructive operations (rebase, history rewrite, file removal), explain the consequence before asking.** "I'll squash these 12 commits into 1 — this rewrites history and you'll need to force-push if you've already pushed this branch. Proceed?"
- **If I say "skip" on something, don't bring it up again in this run.**
- **Don't run linters or formatters** — those are separate tools that should already be in CI.