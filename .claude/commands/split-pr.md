---
description: Split an oversized branch into multiple smaller PRs interactively, without losing work
allowed-tools: Bash(git *), Read
---

Walk me through splitting my current branch into multiple smaller PRs. This is destructive (involves resets and new branches), so go step-by-step, explain what each command does before running it, and wait for my approval at every stage.

# Why this command exists

Big PRs (>500 lines, >10 files, or mixed concerns) are slow to review, hide bugs, and frustrate reviewers. Splitting them into focused PRs is almost always worth the 15 minutes it takes.

The git mechanics are tricky enough that people avoid splitting. This command lowers the activation energy by handling the moves.

# 1. Confirm context and intent

Run silently:
- `git branch --show-current` — what branch we're on
- `git status` — make sure working tree is clean (uncommitted work would be lost)
- `git diff main...HEAD --stat` — what's in the branch
- `git log main..HEAD --oneline` — commits on this branch

If the working tree is dirty (uncommitted changes), STOP. Tell me to commit or stash first. Don't proceed until clean.

Then summarize: "You're on branch `<X>` with `<N>` commits and `<Y>` lines changed across `<Z>` files. Ready to split."

# 2. Plan the split with me

Show me the files changed, grouped by likely concern. Use file paths and recent commit messages to infer logical groupings. Also run `git log --stat main..HEAD` to see which commits touched which files — commit history often reveals groupings that file paths alone don't. For example:

```
Likely groupings I see:
  Group A — auth changes (5 files):
    src/auth/login.ts
    src/auth/session.ts
    tests/auth/login.test.ts
    ...

  Group B — logging refactor (3 files):
    src/lib/logger.ts
    src/utils/format.ts
    ...

  Group C — README + config (2 files):
    README.md
    package.json
```

Then ask:
1. Does this grouping make sense?
2. How many PRs should this become? (usually 2-3)
3. Which group goes first? (the foundational one — others may depend on it)

Wait for my answers before doing anything destructive.

# 3. Save the safety net

Before any reset or branching, create a backup branch pointing at the current state. This way nothing is lost.

Propose:
```
git branch backup/<current-branch-name>-<timestamp>
```

Explain: "This is your escape hatch. If anything goes wrong, you can `git reset --hard backup/<name>` to get back exactly here. The backup is purely local — won't get pushed."

Wait for approval, then run it.

# 4. Create PR #1

For the first group:

1. **Create a new branch off main** for PR #1:
   ```
   git checkout main
   git pull origin main
   git checkout -b <pr1-branch-name>
   ```
   Ask me what to name it. Suggest something based on the group's content.

2. **Cherry-pick or selectively apply changes** for this group only. Two strategies — pick whichever fits:

   **Strategy A: Cherry-pick whole commits** (clean if commits already align with the split)
   - Use `git cherry-pick <sha>` for each commit that belongs in this PR
   - List the candidate commits and let me confirm

   **Strategy B: Apply file-by-file from the original branch** (when commits are mixed)
   - Run `git checkout <original-branch> -- <file1> <file2> ...` to grab just those files
   - Then `git add` and commit them with a fresh, clean message
   - **Warning:** this grabs each file's final state. If a file was touched by both groups (e.g. a shared utility updated alongside auth logic), you'll pull the other group's changes in by accident. Flag this when it applies: "This file spans concerns — use `git add -p` after checkout to stage only the relevant hunks."

   Recommend the strategy based on the commit history. If commits are already grouped cleanly by concern, use A. If commits mix concerns (e.g. one commit touches both auth and logging), use B.

3. **Verify** — run `git diff main...HEAD --stat` and show me what's in this PR now. Confirm it matches Group A's intent.

4. **Run tests and linter/typecheck locally** — suggest I run both before pushing. Tests catch logic breakage; linter/typecheck catches split-introduced issues (missing imports, type errors) faster. Don't run automatically; tell me the commands (e.g. `npm test`, `npm run lint`, `tsc --noEmit`) and let me decide.

5. **Push and prep for PR creation:**
   ```
   git push -u origin <pr1-branch-name>
   ```
   Then suggest running `/pr` to write the description. Don't auto-run it.

# 5. Create PR #2 (and beyond)

Repeat step 4 for each remaining group. Important detail:

- **If PR #2 depends on PR #1's changes**, branch PR #2 off PR #1's branch (not main). Note in the PR description: "Depends on #<PR1-number>, merge that first."
- **If PR #2 is independent**, branch off main like PR #1.

Ask me which case applies for each group before branching.

# 6. Verify nothing was lost

After all the new branches are created:

1. Run `git diff main...backup/<original-branch-name>` — this is the full original change.
2. Combine the diffs of all the new PR branches and confirm together they cover the same files/lines.
3. If something's missing, tell me which files weren't covered. The backup branch still has everything.

Output:
```
## Split complete

**Original branch:** <name> (preserved as backup/<name>-<timestamp>)

**New PRs:**
1. `<pr1-branch>` — <N> files, <X> lines — pushed
2. `<pr2-branch>` — <N> files, <X> lines — pushed
3. ...

**Coverage check:** ✓ All original changes accounted for
                  OR
                  ⚠️ Missing: <files not in any new PR>

**Next:**
- Run `/pr` on each branch to write descriptions
- Open PRs in dependency order (foundational ones first)
- Mention dependencies in PR descriptions ("Depends on #N")
```

# 7. Cleanup (after PRs are merged)

After all the split PRs are merged (could be days later), remind me I can clean up:
- Delete the backup branch: `git branch -D backup/<name>-<timestamp>`
- Delete the original feature branch: `git branch -D <original-branch>`

Don't auto-delete. Just remind me at the end of the run.

# Rules

- **Always create the backup branch first.** Non-negotiable. This is the safety net.
- **Never `git reset --hard` or `git push --force` without explicit approval.** Both can destroy work.
- **Explain before every destructive command.** "This will reset your branch to main, discarding the local commits — but they're saved in `backup/<name>`. Proceed?"
- **Stop if anything looks unexpected.** If `git status` shows files I didn't expect, ask me before continuing.
- **Don't run tests automatically** — tell me the command, let me run it.
- **Don't open the PRs on GitHub for me** — push the branches, suggest I run `/pr` and create the PRs through the GitHub UI or `gh pr create`.

# When NOT to use this command

Tell me to skip splitting and just push as-is if:
- The PR is large but genuinely cohesive (e.g. a single big refactor that doesn't make sense in pieces)
- The team has a "big PRs are fine" culture (some teams do)
- The split would create artificial dependencies that make review harder, not easier

Splitting is usually right, but not always. If I push back saying "this should stay as one PR," respect that.