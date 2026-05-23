---
description: Wrap up the day — walk through what's done and unfinished, then write handoff.md, update architecture doc, and log progress
allowed-tools: Bash(git *), Bash(gh *), Read, Write, Bash(mkdir *)
---

The point: leave a complete note for tomorrow-morning-me (read by `/daily-sync`) so I never lose context between sessions. The handoff should capture both the code state (committed, pushed, in progress) AND the stuff in my head (blockers, things that didn't work, what I want to tackle next).

Walk through this interactively with me. Don't write the file until we've gone through everything together.

# 1. Look at the state of my code

Run these silently to gather context:
- `git status` — what's uncommitted/staged
- `git diff` — what's in the working tree
- `git diff --staged` — what's staged but not committed
- `git stash list` — anything stashed
- `git log origin/HEAD..HEAD --oneline` — commits I made locally that aren't pushed yet
- `git log --oneline --since=midnight` — commits I made today
- `git branch --show-current` — current branch
- `gh pr list --state open --author @me` — my open PRs

Don't dump all this output to me — synthesize it.

# 2. Walk through each category with me, one at a time

For each of the categories below, summarize what you found, then ask me if I have anything to add or correct. Wait for my answer before moving to the next one. Keep it conversational — I'm tired.

**a. What I shipped today**
Summarize today's commits and any merged/closed PRs. Then ask: "Anything else you finished today that I should note?"

**b. What's in progress (committed but unpushed, or uncommitted)**
Tell me what's sitting on my laptop that isn't on the remote yet — unpushed commits, uncommitted changes, staged work, stashes. For each, say which file/feature it relates to. Then ask: "What state is each of these in? Anything I should know about why it's not pushed?"

**c. Open PRs**
Summarize each open PR I authored and its state (CI failing, comments to address, waiting on review). Then ask: "Anything to add about these — review feedback to address tomorrow, things you're waiting on?"

**d. What's broken or didn't work**
Ask directly: "Anything you tried today that didn't work, or anything currently broken in your branch I should flag for tomorrow?"

**e. Blockers**
Ask: "Anything blocking you that you need to deal with tomorrow? Could be technical, could be waiting on someone."

**f. Next steps**
Ask: "What's the first thing you want to pick up tomorrow? And after that?"

**g. Anything else**
Ask: "Anything else you'd be annoyed about forgetting — a weird gotcha, a TODO, a decision you made, a hack?"

# 3. Gather my answers

Walk through the categories in step 2 first. Compile my answers. Don't write anything yet.

# 4. Tomorrow's standup — draft, review, and lock

Based on what we shipped today, what's in progress, and the next steps, draft standup bullets for tomorrow morning. Show them to me and ask me to confirm or edit before writing anything.

**Rules for writing good standup bullets:**
- **Yesterday:** What was accomplished — code merged, tickets closed, key technical decisions made. Be specific: use PR numbers, ticket IDs, or feature names. No vague phrases like "worked on stuff."
- **Today:** What I'm working on tomorrow. Keep it focused — 1–2 key tasks max. Goal-oriented language.
- **Blockers:** Anything slowing progress — waiting on code review, external dependencies, unclear requirements. Be specific about what and who. If none, say "none."
- Mention any collaboration with teammates if relevant (pairing, waiting on someone's review, etc.)
- If it was a light day, be honest — "continuing on X" or "focused on Y (docs/cleanup)" is fine.

Present them like this:

```
### Tomorrow's standup

**Yesterday (tomorrow's "yesterday"):**
- <what was accomplished — PR #, ticket, or specific feature; key technical decisions>

**Today (tomorrow's "today"):**
- <1–2 focused tasks for tomorrow, goal-oriented and specific>

**Blockers:**
- <specific blocker — what it is and who/what it depends on, or "none">
```

Then ask: "Does this look right? Edit anything you want, or say 'good' to lock it in."

Wait for my response. If I make edits, update the bullets and show me the revised version, then ask again. Keep iterating until I confirm.

Once I confirm, these are locked. Write them **word-for-word, exactly as confirmed** into `handoff.md` under a `## Standup for tomorrow` section. Do not paraphrase or reformat them when writing to the file.

# 5. Update docs/architecture.md

After gathering my answers, automatically update `docs/architecture.md` based on today's commits and diffs. This is a running doc — not a daily snapshot. Update it in place, don't append.

**What to update:**
- **Key decisions:** If today's commits reflect a meaningful design choice (new abstraction, changed data model, switched library, new pattern), add a bullet under "Key Decisions" with the date and rationale.
- **Stack/components:** If a new library, service, or component was added or removed, update the relevant section.
- **Architecture:** If the high-level structure changed (new module, new API boundary, restructured folders), update the description.

**What NOT to update:**
- Minor bug fixes or small tweaks — don't clutter the doc.
- Don't rewrite sections that didn't change — only touch what's actually different.

**Doc structure (create if it doesn't exist):**
```
# Architecture

## Stack
- <language, runtime, key frameworks>

## Components
- <major modules or services and what they do>

## Key Decisions
- <YYYY-MM-DD> — <decision and why>

## High-level flow
<brief description of how the main pieces fit together>
```

If `docs/architecture.md` doesn't exist, create it now based on what you know from today's code. Keep it concise — this is a reference doc, not a tutorial.

Tell me what you updated (or created) before moving on.

# 6. Append to docs/progress.md

Append today's entry to `docs/progress.md`. This is a running wins log — never overwrite, always append. It's not used as context; it exists so that at the end of the internship there's a clear record of what was built and accomplished.

Create the file with a header if it doesn't exist yet:
```
# Progress Log
```

Then append an entry focused entirely on **what was accomplished today** — not plans or blockers. Highlight deliverables, meaningful completions, and anything that stands out (shipped a feature, made a key technical decision, unblocked something hard, closed a PR, etc.). Skip minor tasks and routine work.

```
## <YYYY-MM-DD>

- <win or deliverable — specific and concrete, e.g. "Shipped auth flow (PR #12)" or "Designed and implemented X">
- <next highlight>
- ...
```

Rules:
- Bullets only — no "in progress" or "blockers" section here, that's what handoff.md is for
- Be specific: use PR numbers, feature names, or ticket IDs where relevant
- If today was light or purely exploratory, one honest bullet is fine — don't pad
- Bold anything particularly significant: `**Shipped X — first end-to-end working version**`

# 7. Write handoff.md

Once we've gone through everything AND I've confirmed the standup bullets, overwrite `handoff.md` in the repo root with this structure:

```
# Handoff — <YYYY-MM-DD>

**Branch:** <current branch>

## Shipped today
- <commits/PRs that are done and pushed>

## In progress
- <unpushed commits, uncommitted work, staged changes, stashes — be specific about what file/feature and what state>

## Open PRs
- #<num> <title> — <state + anything I need to address tomorrow>

## What's broken / didn't work
- <from my answers>

## Blockers
- <from my answers, or "none">

## Next steps for tomorrow
1. <first thing>
2. <second thing>
3. ...

## Notes for future-me
- <gotchas, decisions, things I almost forgot>

## Standup for tomorrow

**Yesterday (tomorrow's "yesterday"):**
- <exact confirmed bullet(s)>

**Today (tomorrow's "today"):**
- <exact confirmed bullet(s)>

**Blockers:**
- <exact confirmed bullet(s), or "none">
```

Use "—" for any section with nothing to put in it. Don't pad. The standup section must be copied verbatim from what I confirmed — no changes.

# 8. Confirm

After writing:

```
Handoff written to handoff.md. Standup is locked for tomorrow.

Tomorrow's sync picks up:
- Branch: <branch>
- <one-line summary of top in-progress item>
- <one-line summary of top blocker, if any>

Have a good evening!
```
