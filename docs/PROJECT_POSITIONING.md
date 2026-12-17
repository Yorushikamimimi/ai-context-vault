# Project Positioning

## One sentence

AI Context Vault is a local-first Markdown template for giving AI assistants minimum sufficient personal-workflow context while keeping current facts, history, and publication risk deliberately separated.

## Core value

The template makes six decisions visible instead of leaving them in an agent's memory:

- what an agent reads first and when it stops;
- which document owns a current fact;
- when project status should stay with the project;
- when a small task-memory note or dated weekly history is justified;
- how several AI tools share one vault and one rule file without drifting copies;
- how a private working vault differs from a sanitized public template.

## Two layers

- **Core**: the entry protocol, shared collaboration rules, minimal routing, one owner per fact, source-first handoff, and the privacy boundary. This is all a new user needs.
- **Advanced (optional)**: `vault/50-Workflow/advanced/` covers multi-tool sharing, weekly summaries, and execution records for heavier use. It can be deleted without breaking the core.

## What it is not

- Not another note-taking application: it can sit inside Obsidian or any Markdown folder.
- Not an autonomous agent runtime or a claim of operational verification.
- Not a safe way to publish a filled personal vault.
- Not a replacement for a password manager, encrypted backup, or access-control system.

## Best use cases

- Long-running local AI sessions that need a repeatable recovery path
- Project documentation with one current status owner
- Several AI tools working on the same vault, where source documents are stronger than any one tool's chat history
- Personal workflow templates that must remain private by default

## Maintenance status — 2026-12-17

Sixth batch sync of three generic rules, rewritten without private paths, names, or tool-specific settings. `advanced/session-commands.md`: close-out now explicitly writes the resume point, refreshes progress, and commits and pushes, with the owner's word counting as authorization for that one commit and push; handoff is defined as close-out plus a continuation prompt; resume works from any conversation or tool, not only between two tools. `COLLABORATION.md` Verification gains closing isolated browser workspaces right after use and listing them before close-out. `advanced/idea-backlog.md` weekly review gains an optional refresh of two private owner documents (collaboration habits and aesthetic preferences), shipping the method only. Validation covers a text scan, relative links, and Git diff; actual adoption by any tool is unverified.

## Maintenance status — 2026-12-03

Fifth batch sync of six generic rules, rewritten without private paths, names, or tool-specific settings. `COLLABORATION.md` gains conversation naming for handed-off prompts, evidence-first editing and short plans for ambiguous tasks, external results over self-reflection with real test assertions, clean-context independent review, a headless-browser boundary, and direct-or-mirror large downloads. The delegation card gets a naming header plus extra research requirements and reviewer rules; the idea backlog's weekly review can offer a human-and-AI collaboration retrospective.

## Maintenance status — 2026-11-26

Fourth batch sync of twelve generic rules from the maintainer's private vault, rewritten without private paths, names, or tool-specific settings. New `advanced/session-commands.md` covers the six-field resume point and the brief, compress, handoff, close-out, resume, and health-check commands. `COLLABORATION.md` gains plain-word risk explanations, plain task and progress reports, waiting quietly on dispatched work, a new Planning section (big-project kickoff, checking upstream data before new features, automation that does not wait), and under Evidence: bold progress on settled work, objections on every recommendation, looking for existing solutions first, ask-or-delegate, the coordinator's default role, and agent-runnable verification; "Keeping records short" gains a length limit for current-progress documents. `close-out-and-commits.md` gains "authorization is not relayed"; `delegation-task-card.md` gains research-task source rules; `quick-capture-agent.md` now describes image content, not only its text. Validation covers a text scan, relative links, and Git diff; actual adoption by any tool is unverified.

## Maintenance status — 2026-11-10

Third batch sync of generic workflow rules and prompts from the maintainer's private vault, rewritten without private paths, names, or tool-specific settings. Added `prompts/delegation-task-card.md` (two-sided delegation card for mechanical, static analysis, or research tasks) and `prompts/quick-capture-agent.md` (verbatim staging agent prompt for mobile or web capture). `COLLABORATION.md` gains user-facing naming over priority codes in Communication, reusing existing surfaces before adding entry points, and desktop-first design for local-only pages in Projects and repositories. `advanced/multi-tool-sharing.md` gains guidance on primary and secondary controllers, and temporary construction boards for converging cross-project initiatives. Validation covers a text scan, relative links, and Git diff; actual adoption across all external tools remains unverified.

## Maintenance status — 2026-11-05

Second batch sync of generic rules from the maintainer's private vault, rewritten without private paths, names, or tool-specific settings. `COLLABORATION.md` gains acceptance-first, converging reviews, and visible filtering under Evidence; a new Verification section on running pop-up tests only at the end; a current-look default for interfaces (details in `AI_USAGE.md`); and two "Keeping records short" rules for entry documents and keeping the rules file lean. `advanced/close-out-and-commits.md` gains a control-layer consistency check that works without any script; `advanced/` gains `daily-report.md` and `private-journal-access.md` (method only, no content). Validation covers a text scan, relative links and Git diff; actual adoption by any tool is unverified.

## Maintenance status — 2026-10-27

The GitHub About description now mentions that multiple tools such as Claude Code and Codex share the same context. This is a repository metadata change only; no template files changed. The maintainer keeps a private list of rules that may be synced into this template later; each batch sync gets its own public-release check.

The README now opens with "Try it in 5 minutes": newcomers run the existing fictional `examples/first-recovery/` sample in Codex or Claude Code (a thin `CLAUDE.md` was added next to `AGENTS.md`) and check what the assistant read and whether it kept current decisions, history and unknowns apart. One fresh-session walkthrough followed the expected minimal path on both the current-state question and the history follow-up. This is a single model-run check, not a guarantee for every tool.

First batch sync of generic rules from the maintainer's private vault, rewritten without private paths or tool names: `COLLABORATION.md` gains "Keeping records short" and an explicit sub-agent parameter rule; the project index gains a nickname table; `advanced/` gains `close-out-and-commits.md` and `idea-backlog.md`. A rule that depends on a private checker script was not synced. Validation covers a text scan, relative links and Git diff; actual adoption by any tool is unverified.

## Maintenance status — 2026-10-26

The template now separates shared collaboration rules into `vault/50-Workflow/COLLABORATION.md`, turns `AGENTS.md` and `CLAUDE.md` into identical thin pointers, adds context-reuse rules to `AI_CONTEXT.md`, and introduces the optional `advanced/` layer (multi-tool sharing, weekly summaries, execution records). The README highlights multi-tool sharing, and a Chinese README (`README.zh-CN.md`) mirrors the English one.

This is a manually curated template update, not a mirror of a filled private vault. It adds no real profile, career or health records, operational logs, attachments, credentials, local paths, tool configurations, model names, or private Git history. The 2026-10-24 additions (portable cross-tool acceptance prompts, shared file/section writer ownership, explicit Inbox access, and collaboration guidance) are retained.

Validation covers the changed text files, relative links, placeholder boundaries, a text scan for local paths and personal identifiers, and Git diff. Actual target-tool recovery, instruction loading, tool integration, and user acceptance remain unverified. No dependencies, application runtime, or release package are involved. Push and publication require separate authority.
