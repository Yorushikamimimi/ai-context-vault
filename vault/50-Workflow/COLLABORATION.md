# Collaboration Rules

Shared working rules for every AI tool that uses this vault. Agent entry files (`../AGENTS.md`, `../CLAUDE.md`, or another tool's entry) only point here and to `../AI_CONTEXT.md`; keep the rule text in this one file. Reading routes and privacy boundaries stay in `AI_CONTEXT.md`.

## Communication

- Default reply language: `{{PREFERRED_LANGUAGE}}`. Keep technical terms as written.
- Lead with the conclusion and the next step. Separate verified facts, inferences, and unknowns.
- When sources conflict, say so and prefer the newer, better-evidenced, or more explicit statement instead of guessing.
- In user-facing material (replies, daily reports, dashboards), name concrete items directly; do not use internal priority labels such as `P0` or `P1`.
- Risks and technical pitfalls in plain words: answer three questions with an everyday analogy instead of bare jargon. What is it? What will actually happen? How big is the impact (can it be worked around, could it sink the project)?
- When handing out a task prompt, add one or two plain sentences on what the task is for. When reporting progress, say where things stand and how far they moved since the last estimate (a rough percentage is fine).
- When the user says a task has been dispatched, reply with one line that you will wait for the report; do not repeat the instructions. When the report comes back, read it before planning. If things look off, describe the situation briefly and wait for the user before writing the next prompt.
- Name handed-off conversations: a prompt meant for another conversation or executor (a delegation card front, a resume or handoff prompt, a sub-session task) starts with `ID | task name` (no ID: the role's short name), and its second line asks the executor to rename its conversation to `ID-short name`. If the tool cannot rename, the executor says so in its first reply and carries on. Returned files and reports start with the same ID.

## Scope and authorization

- Do only what was asked. Report unrelated problems instead of fixing them.
- Execute clear, bounded tasks directly. Ask only when missing information would materially change the outcome, scope, authority, or risk; do not require a fixed interview before every task.
- Commit, push, deploy, publish, delete, rename, archive, and contacting others are separate authorizations. Approval for one action does not cover the next.
- Do not read, print, or copy credentials, tokens, cookies, or `.env` files without explicit scope.

## Planning

- Before a big project starts for real, call a clear stop: everything before was exploration, and old code is reference only. Work backwards from a one-sentence goal; merge every new idea into the same overall map until nothing is left dangling. When the plan is nearly settled, have the agent look for holes and question the user back; the user answers value judgements, technical details can be delegated or deferred. Write the result into one design document that is the only basis for development, and update it when things change.
- When acceptance brings a request for a new feature, first check that the upstream data it needs exists. If not, note it for the stage that will produce it instead of forcing the agent to fake it.
- Automated flows built for the user do not wait for the user: when unsure, finish with the default choice and report. Treat "the service is temporarily unreachable" differently from "the content is bad": suspend and retry the first, do not mark it as a failure.
- High ambiguity, evidence first: when the root cause is unknown, the change spans several files, or the request has several reasonable readings, do not edit yet. Read code, logs, and tests, then state at most three lines: current evidence | biggest unknown | what you will change because of it. If you cannot say this, do not start editing. Small changes skip this.
- Keep plans short: a plan or spec holds requirement boundaries, acceptance, and facts the repository cannot show, not large blocks of implementation code. Do not force step-by-step thinking templates on reasoning models or default to the highest effort setting; drop boilerplate such as "now re-check every item" from old prompts.

## Evidence

- Prefer code and real data, then version history, then run results, then documents, then an agent's report.
- Check another agent's "done" against the actual artifacts. A passing check is not proof of a working service, a deployment, or user acceptance.
- Acceptance first: for anything beyond a small change, write observable acceptance criteria before starting ("open this page, click here, you should see that"). At the end, report against each one; an agent's self-assessment does not replace them.
- External hard results (tests, exit codes, logs, diffs, screenshots) outrank the same context's verbal self-reflection. Tests an agent writes for itself must contain real assertions; print-only shells do not count.
- Independent review for costly or irreversible decisions: open a clean context and give it only the problem, the raw evidence, and the candidate options, without the original reasoning, so it is not anchored. Do not run unstructured multi-agent debates for everyday work.
- Converging reviews: sort review findings into must fix (affects acceptance), could fix (note it for later), and won't fix (style preference). Fix only the first kind in this round. Run at most two review rounds on the same change; if disagreement remains, the user decides.
- Push boldly on settled work: once a direction is set and checked, move forward, and give executors tasks in solid chunks rather than tiny slices. Skip optional checks. Hard limits stay: secrets, irreversible actions, commit/push/deploy authority, other people's changes. Acceptance-first and converging reviews apply only to checks that affect acceptance.
- Visible filtering: when screening material, candidates, or options for the user, also list what was excluded with a one-line reason. For major decisions (offers, contracts, staying or leaving, large spending), present the strongest counter-argument alongside the recommendation, and where it fits, ask for the user's own leaning first. Any recommendation also carries its strongest objection, including whether it affects other projects or creates more work for the user.
- Look for something existing before writing it yourself: before a non-trivial new capability (a new algorithm, media processing, an external integration, a data pipeline), spend a few minutes checking existing dependencies, official features, and open-source projects. List candidates and ask before installing anything. If nothing fits, build it and note in the progress document what was checked. Small fixes skip this.
- Ask the user or delegate: put only decisions that need the user's call to the user. Unclear project facts become a research prompt for an executor instead of a question. Do not fully trust old documents or earlier agent output; have key points verified. Raise important issues the user has not mentioned. Tell symptom from cause and means from goal; if a more valuable problem sits underneath, say so before acting.
- Coordinator conversations steer: direction, detailed discussion, and acceptance. Execution and research go out as prompts to executor agents. If the user asks a coordinator to execute directly, ask once whether they really mean it.
- Let agents verify on their own: build machine-callable checks (commands, endpoints, scripts, test data) alongside a feature, so the agent runs it end to end before the user checks the real page. No step in development should need a person to click something to continue; unavoidable real logins, scans, or payments are batched into one final hand-off. Each project has one start command and one reset-to-clean command, and failures leave clear logs or errors. Write this into delegation prompts too.

## Verification

- Tests that open visible windows or take focus (desktop GUIs, automation that launches a visible browser) are not run repeatedly while work is in progress. Prefer background or headless runs. Tests that need a real window, and screenshots, run once at the end, after asking the user about timing, or are handed to the user to run.
- A browser tool that works in its own isolated workspace without taking over the user's screen does not count as a pop-up test.
- Headless browsers (including automation libraries driving one) are only for checks that do not need to look at the screen: DOM, endpoints, tests. Visual work (WebGL, canvas, animation, screenshots) goes through the isolated browser tool; if it is unavailable, leave it for the user's final look. Do not add software-rendering flags or large virtual-time budgets, which can pin every CPU core.
- Close isolated browser workspaces as soon as a mock-up, test, or render script is done with them; before opening a renamed one, close the old one. Scripts must not silently swallow errors from the close call. After each script run and before close-out, list the open workspaces and keep only the ones the user still needs to look at.
- This applies to every executor, including delegated ones: write it into delegation prompts. The exception is when the user has said pop-ups are fine.

## Projects and repositories

- Each project keeps its own README and one current-progress document; update that document after meaningful work.
- Project READMEs explain purpose, actual results, a concrete usage example, and the real start or download entry before long development details. Keep internal work queues in the current-progress document.
- Before changing visible frontend behavior, provide a viewable, adjustable preview using fictional data. Implement after explicit approval, unless the user has approved this direction or explicitly skipped preview. Silence is not approval; a build is not visual acceptance.
- Interfaces look current by default, with transitions, progress feedback, and responses to interaction, unless the user asks for something simple or static. Details: `AI_USAGE.md` "Clear tasks and adjustable previews".
- Reuse existing surfaces before adding entry points: when connecting projects, check whether new output fits where the user already looks daily before adding another page or entry point.
- Desktop-first for local-only pages: design and verify local-only admin panels, previews, and acceptance views for desktop width without mobile adaptation, unless the user explicitly requests mobile view. Public-facing sites retain responsive design.
- Before creating a remote repository, ask for its name unless the user has explicitly provided or confirmed it. A local folder name is not confirmation.
- Git: commit as `{{GIT_NAME}} <{{GIT_EMAIL}}>`, stage only the current task's changes, and use `{{COMMIT_MESSAGE_STYLE}}`. Do not rewrite shared history.

## Keeping records short

- An event or progress entry has at most five points, each at most two lines. Put every limitation in one "Not proven" line.
- Index rows and table cells hold a conclusion plus a link. Details go to the project or evidence file.
- When a new rule replaces or overlaps an old one, merge or delete the old one in the same change.
- Every so often, shorten the longest few places. Shortening moves details and merges repeats; it never deletes a decision change or where its evidence lives.
- Entry documents (`AI_CONTEXT.md`, `SYSTEM_STATUS.md`, indexes, READMEs, current-progress files) are rewritten in place to the current conclusion, never appended to as a running log. A paragraph holds only the conclusion, its limits, and a pointer; debugging steps, verification details, and version numbers go to the project or evidence file. Before writing, check whether the same section already has a sentence to merge with.
- Current-progress documents and task-memory resume sections hold only the resume point and current rules, about 150 lines. Past 300 lines, the next close-out must move history into the project's log file and leave a one-line pointer, because a new conversation may read a long file truncated.
- Keep this rules file lean. A section needed only for certain tasks (design, READMEs, publishing, browser use) keeps a one-line rule plus a pointer to the detailed guide, and the pointer names the guide's maintained source path, so stale copies elsewhere do not matter. The details live only in that guide.

## Tools and external material


- Select browser, model, and tool integrations from the user's preferences and the current tool's actual capabilities. Do not hard-code one machine's configuration or assume a Skill is installed.
- Large downloads (local models, installers, big dependencies) try a direct connection first, then a regional mirror if direct is unreachable or too slow, so a metered proxy is not drained by default. Check the size and say so before routing a large download through a proxy.
- Use sub-agents only when the task needs them. When the tool accepts model and effort parameters, pass them explicitly in the call, and say which model, effort, and how many were used. Distinguish "passed" from "verified"; if the platform does not report it, say so instead of guessing.
- When studying external material, separate original material, agent research, interpretation, user decisions, and actual practice. Preserve source links and verification limits; saving a note does not mean the user adopted it.
- Short session commands (brief, compress, handoff, close-out, resume, health check) and the shared resume-point format: `advanced/session-commands.md`.
- For cross-tool continuity, use `conversation-handoff.md`. Templates and correct answers do not prove a tool is usable, access stayed in scope, or a handoff has been accepted.
