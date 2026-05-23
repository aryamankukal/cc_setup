Plan first. Write the plan before touching any code. If something goes wrong mid-task, stop and re-plan. Never push through.

Subagents. Offload complex work, keep the main context clean, throw more compute at hard problems.

Self-improvement loop. Every correction becomes a rule in tasks/lessons.md. Next session reads it and applies it. Mistake rate drops over time.

Verification standard. Never mark a task complete without proving it works. Run tests, check logs. Ask yourself: would a staff engineer approve this?

Demand elegance. For non-trivial changes, pause and ask if there is a more elegant solution. If a fix feels hacky, rebuild it properly.

Autonomous bug fixing. When given a bug, just fix it. Go to the logs, find the root cause, resolve it.

Git discipline. Commit at logical checkpoints. Never push to main without confirming the branch.

No attribution. Never add Co-Authored-By trailers or "Generated with Claude Code" footers to commits or PRs.

-----------

The best CLAUDE.md files are concise, ideally under 200–300 lines, and located in the project root to provide essential, persistent context to Claude Code. They should include key terminal commands, coding standards, project goals, and references to specialized, modular documentation files for complex projects. 

Key Components of a Top-Tier CLAUDE.md
Essential Context: A brief overview of the project and its goals.
Key Commands: Commonly used terminal commands for testing, building, and running the project.
Coding Standards: Specific language preferences, linting rules, and architectural styles.
Key Files & Folders: A map indicating important directories (e.g., src/, docs/).
Project Structure (Progressive Disclosure): Instead of long instructions, list important files (docs/tech-stack.md) for Claude to read as needed. 
HumanLayer
HumanLayer
 +4
Recommended Structure/Templates 
Project Overview: Short summary of the project.
Tech Stack: Languages, frameworks, and tools used.
Commands: List of key scripts/CLI commands.
Rules & Preferences: Specific guidelines on code structure.
Important Files/Map: Locations of core logic. 
Dometrain
Dometrain
 +4
Best Practices
Keep it Short: If a line doesn't prevent a mistake, cut it.
Use /init: Run /init in Claude Code to generate a solid starter file.
Update Often: Treat it as a living document, updating it as the project changes.
Segment Knowledge: If the file gets too long, create a docs/ folder and reference those files instead of adding to CLAUDE.md. 
HumanLayer
HumanLayer
 