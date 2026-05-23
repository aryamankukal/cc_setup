description: Interview the user in depth about a spec file, then write the refined spec back to it
argument-hint: <path-to-spec-file>

Read the spec file at $1 and interview me in detail using the AskUserQuestion tool about literally anything: technical implementation, UI & UX, concerns, tradeoffs, edge cases, error handling, performance, security, data model, dependencies, testing strategy, rollout, observability, and anything else relevant.
Guidelines for the interview:

Make the questions non-obvious. Skip questions whose answers are already implied by the spec or are trivially defaultable. Hunt for the buried assumptions, the forks in the road, the things that will matter at code-review time.
Surface real tradeoffs in each question's options (e.g. "fail fast vs. retry with backoff", "optimistic vs. pessimistic locking") rather than vague preferences.
Ask one focused question at a time, or a small batch when they're tightly related. Don't dump a wall of questions.
Use my answers to inform the next round — go deeper where I reveal something interesting, move on where I've settled the matter.
Continue interviewing me continually, round after round, until you genuinely cannot think of another non-obvious question worth asking. Do not stop early.

When the interview is complete:

Synthesize all my answers into a detailed, unambiguous spec.
Preserve the original intent of $1 but resolve every decision we made.
Write the refined spec back to $1, overwriting it.
Give me a short summary of the key decisions captured.