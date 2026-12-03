# Delegation Task Card

A two-sided template for delegating research, static code analysis, or batch mechanical tasks that do not require the main controller's aesthetic judgment to another AI (a web model or another local agent).

The front card is sent to the executor; the back card stays with the project or main controller for acceptance.

## Front: send to executor

Provide this block to the delegated AI.

```text
{{ID}} | {{TASK_NAME}}
First rename this conversation to "{{ID}}-{{SHORT_NAME}}". If your tool cannot rename conversations, say "cannot rename" in your first reply and continue.

You are assigned a delegated task. Do only what is specified below. If you encounter issues outside this scope, report them—do not fix them.

[Task]
{{ONE_SENTENCE_GOAL}}

[Context]
{{BACKGROUND_AND_WHY_THIS_MATTERS}}

[Materials]
- Workspace / local entry path: {{LOCAL_PATH_OR_NOT_APPLICABLE}}
- Attached or referenced text: {{ATTACHED_TEXT_OR_NOT_APPLICABLE}}

[Scope]
- Allowed to edit: {{ALLOWED_FILES_OR_NEW_FILE_PATHS}}
- Do not touch: do not inspect or modify credentials, tokens, cookies, or .env files; do not run git commit, git push, or deploy commands; do not edit files outside the allowed scope.

[Requirements]
{{NUMBERED_TECHNICAL_OR_FORMATTING_REQUIREMENTS}}

[Standard constraints]
- Do not start background daemons, scheduled jobs, or cron tasks.
- Do not access logged-in personal websites or authenticated remote services.
- Do not trigger focus-stealing pop-up windows or interactive GUI alerts while work is in progress.
- When unsure about a fact, dependency, or result, write "unknown" instead of guessing.

[Deliverables]
1. Target artifact: {{PRIMARY_OUTPUT_FILE_OR_CONTENT}}
2. Self-check report: a concise summary covering completed checks and any out-of-scope findings discovered during execution.

[Not considered done]
The task is not considered done if:
- Any file outside the allowed scope was modified;
- Tests or verification commands failed or were skipped without explanation;
- Credentials, private paths, or unverified claims are present in deliverables.
Report incomplete status or obstacles rather than claiming completion.
```

## Extra requirements for research tasks

A web model asked to attach the original quote for every item may skip opening pages and invent the quotes. Put these three rules into the front card's [Requirements]:

- **One of three source types per item**: "opened and checked" (the page was actually read), "quoted via" (name the page it came from), or "from memory". Only the first two may carry quoted sentences, copied word for word; "from memory" says "original not retrieved" and still counts as done. Do not make "every item has a quote" a completion condition; that pushes the executor to invent them.
- **Source links**: give original URLs, never search-result or redirect links. If a page will not open, say so; leave it blank rather than writing a quote.
- **Quote self-check table**: at the end, list every quoted sentence as: item | first few words | URL | opened / quoted via.

Keep one card to about five or six items and split larger ones; prefer an executor mode that can really browse. On the back card, acceptance means spot-checking a few lines from the table; "from memory" conclusions are phrased as "generally believed" or left out; only mismatched quotes are sent back, by item.

Also add to research cards:

- **Step outside the project**: a fixed short section, one to three lines each: how is this usually done | is there an existing tool or method | any counter-examples | is the premise itself right | what else would the conclusion affect.
- **List what was not used**: sources searched but not used, and points not found, one line each, so it shows whether the search stopped after one round.
- **Source floor**: each conclusion needs at least two kinds of source (official docs, real cases, community discussion); with only one kind, mark it "single-source".
- **Stop line**: from the second search round on, note each round: confirmed facts | biggest gap | what the next search should add. If the next search would only rephrase and cannot close a gap, stop (if a key conclusion is still single-source, switch source type). Do not pad search counts; say in one line why you stopped.
- **Video or visual material**: return a shot-by-shot table (shot size | composition | camera move | colour | pacing | cut points | why it works), plus which traits of the style stay fixed and which can vary.

Reviewer rules for research reports (whoever accepts the card):

- **Form before content**: if the step-outside section, the not-used list, or the quote self-check table is missing or perfunctory ("none", "searched thoroughly"), return it before reading further.
- **Spot-check by hand**: open at least three quoted URLs (or 20%, whichever is more) and record which ones matched. Single-source conclusions are leads, not decisions.
- **Looking good is not being right**: judge coverage, verifiability, hard errors, new information, and direct usefulness, not length.
- **Cross-model critique** for important research: another model or a fresh session only lists problems and does not rewrite; the reviewer rules each point valid or not, with a reason.
- **Verdict**: pass, return (naming the items and why), or park (one-line reason), with the spot-check scope. Review the same report at most twice; remaining disagreement goes to the owner.

## Back: controller acceptance card

Keep this block with the main controller or project owner to verify deliverables.

```markdown
### Acceptance: {{TASK_OR_SUBPROJECT_NAME}}

- **Assigned executor:** {{EXECUTOR_TOOL_OR_MODEL}}
- **Delivery timestamp:** {{TIMESTAMP_OR_DATE}}

[Acceptance criteria]
- [ ] {{OBSERVABLE_CHECK_1}}
- [ ] {{OBSERVABLE_CHECK_2}}

[Spot check]
- Files or outputs to inspect directly: {{KEY_SOURCE_FILES_OR_GENERATED_OUTPUTS}}
- Scope compliance check: verify no forbidden files were touched, no secrets or private paths leaked.

[After pass]
- Record a single-line delegation status in the project's current progress document (for example: `- [x] Task A delegated to {{EXECUTOR}} passed acceptance on {{DATE}}`).
- No separate central board is needed by default; progress stays with the owning project.
```
