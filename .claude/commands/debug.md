---
description: Systematically diagnose a bug before writing any fix — find root cause first, then fix
allowed-tools: Bash(git *), Read, Grep, Glob
---

Stop. Before writing a single line of fix code, we're going to understand the bug completely. A fix written without a diagnosis is a guess. Walk through this with me.

# 1. Get the bug description from me

Ask me:
1. "What's the bug? Describe what you expected vs. what actually happened."
2. "Do you have a stack trace, error message, or log output? Paste it."
3. "Can you reproduce it reliably, or is it intermittent?"

Wait for my answers before doing anything else.

# 2. Form a hypothesis

Based on what I told you, state your hypothesis in plain English:

```
Hypothesis: <one sentence — what you think is going wrong and why>
Confidence: <low / medium / high>
```

If you have multiple hypotheses, list them ranked by likelihood. Be honest about uncertainty.

# 3. Find the relevant code

Now go find it. Run silently:
- Search for the function, class, or module most likely involved
- Read the relevant files — don't read the entire codebase, focus on the blast radius of the described bug
- Check `git log --oneline -20 -- <relevant files>` — has this area changed recently?
- Check `git diff HEAD~5 -- <relevant files>` — anything suspicious in the last few commits?

Report back:
- Which files/functions you think are involved
- Whether any recent commits touched this area (if so, show me the commit messages)
- Whether your hypothesis held up after reading the code, or changed

# 4. Narrow it down

Based on what you found, answer:

1. **Where exactly does it break?** Name the file, function, and approximate line. If you're not sure, say so.
2. **Why does it break?** Explain the mechanism — what assumption is wrong, what state is unexpected, what edge case isn't handled.
3. **Is this a regression?** (Did recent commits introduce it, or was it always broken?)
4. **What's the blast radius?** Does this bug affect one code path or many?

If you still don't know where it breaks, tell me what additional information would help — a specific log line, a test case, a value to inspect — and ask me to get it.

# 5. Confirm with me before fixing

Before writing any fix, present your diagnosis:

```
## Root cause

**File:** <path:line>
**Function:** <name>
**What's wrong:** <one paragraph — mechanism, not just symptoms>
**Why it wasn't caught before:** <regression, untested path, edge case, etc.>
**Confidence in diagnosis:** <low / medium / high>
```

Then ask: "Does this match what you're seeing? Want me to proceed with the fix?"

Wait for my confirmation. If I say the diagnosis is wrong, go back to step 2.

# 6. Propose the fix

Once the diagnosis is confirmed, describe the fix before writing it:

```
## Proposed fix

**Approach:** <what you'll change and why this fixes the root cause>
**Risk:** <what could go wrong with this fix — side effects, edge cases>
**Alternative considered:** <one sentence on what else you considered and why you rejected it>
```

Ask: "Should I go ahead?"

Only write code after I approve.

# 7. After the fix

Once the fix is written:
1. Show me a diff of exactly what changed
2. Tell me how to verify it — what to run, what to look for
3. Ask: "Is there a test I should write for this case?"

Don't mark this done until I've confirmed the fix works.

# Rules

- **Never write fix code before completing the diagnosis.** If you're tempted to just try something, resist it.
- **Name the root cause specifically.** "Something is wrong in the auth module" is not a diagnosis. "The session token is being validated before the request headers are parsed, so it's always empty on the first request" is.
- **Don't fix symptoms.** If the symptom is a null pointer exception and the root cause is a missing null check upstream, fix the upstream, not the crash site.
- **If you're not sure, say so.** A low-confidence diagnosis stated honestly is better than a high-confidence guess.
- **One bug at a time.** If you find other issues while investigating, note them but don't fix them in this session.
