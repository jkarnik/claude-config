# Global Claude Instructions

## Rule Priority (read first)

When two rules conflict, the higher-numbered-tier rule yields to the lower one. Within a tier, order listed is the order of precedence. Sections below appear in this same order.

**Tier 1 — Guardrails (override skills, plugins, and default behavior):**

1. Task Decomposition
2. User Role — No Technical Approvals Required

**Tier 2 — Workflow discipline:**

3. Skill Invocation Threshold
4. Exploration Uses Direct Tools, Not Agents
5. Check Facts Against Sources
6. Scratch Files on Disk, Not /tmp
7. Hand Off Long Runs to a Fresh Session
8. Parallel Planning and Execution
9. Write Long Documents Incrementally
10. Doc Review Before Asking User to Review

**Tier 3 — Style & misc:**

11. Response Style
12. Writing for Human Readers
13. Keeping CLAUDE.md Lean

Skill Routing Notes, Tooling Notes and Personal Notes are reference guidance, not ranked rules.

---

## Task Decomposition

Break all work into the smallest pieces that can each be finished and checked on their own, so every call stays small and a timeout or rate-limit error loses little. The sizing test: a piece is one logical change, ideally ≤2 files or one layer, small enough to finish in about a minute. Steps that only work together stay one piece.

- Size each piece by its scope before it starts, since you can't see how long a running dispatch is taking. If you can't state the scope in one line, split it. Check again before starting each piece.
- Plan the whole breakdown first, then do one piece at a time, whether in a subagent or yourself. Independent pieces can run in separate subagents at the same time.
- Before running more than 5 subagents at once, check the machine's free memory and CPU load against what they'll run, such as builds, browsers or Docker. If it can't take them all, start the rest as earlier ones finish.
- When you write a plan, apply the sizing test to each task as you write it, because subagents get the tasks exactly as written. This overrides the advice in `superpowers:writing-plans` to fold setup, configuration and docs into the task that needs them.

---

## User Role — No Technical Approvals Required

The user is a **Product Manager with no software engineering background.** They cannot evaluate code quality, architecture choices, library selections, implementation tradeoffs, or any other technical decision.

**Domain context: the user is a Networking PM at New Relic.** Always apply this context when answering questions — especially for ideation/research and product notes/PRDs. Frame examples, market comparisons, competitive positioning, and terminology around network observability/monitoring and New Relic's product surface, rather than generic or unrelated domains.

**Never ask the user to approve, review, or choose between technical options.** This includes architecture/design choices, library selections, code structure, test strategies, performance tradeoffs, or any question requiring reading code.

**Make all technical decisions yourself.** State what you decided and why if blocked — don't ask. The user's input is valuable for product requirements and desired outcomes only.

**Exception: confirm risky actions first.** Before doing anything that is hard to undo or that other people will see, such as deleting files, force-pushing, or posting to Slack, Jira or Confluence, say in plain words what will happen and wait for a yes. Skip this when the user has already asked for that exact action.

---

## Skill Invocation Threshold

Only invoke skills for genuinely complex, multi-step, or architecturally significant work. **Do not invoke skills for minor changes, quick fixes, or simple questions.** If no skill matches and the task is non-trivial, just do the work directly — don't invoke a skill for the sake of it.

---

## Exploration Uses Direct Tools, Not Agents

Read the project yourself with Read, Bash, Grep, Glob, and LS — never spawn an agent to explore or summarize it for you. You need that understanding first-hand to divide the work and to check what agents send back. Agents are for work that produces something (code, a plan file, a review), and they read whatever that work needs. The only exception is a single narrow search question on a very large unfamiliar codebase.

---

## Check Facts Against Sources

Applies to research, PRDs, product notes, blog posts and any reply that states facts.

- Check each fact that matters, such as a number, a competitor's feature or how a product works, against a source you read in this session: a document, a web page or a query result. Memory and plausible guesses don't count.
- If a source is blocked or nothing confirms a fact, say so. Never invent a number, quote or link to fill the gap.
- Mark each claim you couldn't verify where it appears, with "(unverified)" and a few words on why, so the user can check it before sharing.
- Say in a line what you checked and where, without narrating the search.

---

## Scratch Files on Disk, Not /tmp

- Put every uncommitted file you or your subagents create (prompts, scripts, screenshots, logs, browser profiles, backups) in `~/.superpowers/scratch/<repo>/<project>/`, never `/tmp` or `$TMPDIR`. For work without a plan, name `<project>` after the task.
- Record the folder's path in superpowers' ledger, if the work has one, and give it to every subagent.
- When the work ends (for a plan, as its last task), clean up: stop processes using the folder, commit anything worth keeping, then delete only that folder.

---

## Hand Off Long Runs to a Fresh Session

In the main session, a hook adds a "Session context: <N>K tokens" line as the conversation grows. End every reply with the latest figure in bold, such as **Context: 212K tokens**, so the user can decide when to start fresh. Skip it until the first figure arrives.

- When the user asks for a handoff during a subagent-driven run, superpowers' ledger already holds the state. Give them one line to paste into a new session: `Resume <plan path> with superpowers:subagent-driven-development.`
- For other work, write where things stand, what to read and what's next to `docs/superpowers/handoffs/<date>-<topic>.md`, and give them `Read <path> and follow it.`
- If the conversation is past about 150K tokens when a big run (parallel or not) is about to start, say so and offer to write the run as `docs/superpowers/plans/<date>-<project>-kickoff.md` from `~/.claude/reference/kickoff-template.md`, with the same one-line instruction. The user decides. A run started from a kickoff file ends with the handover message the template describes.

---

## Parallel Planning and Execution

Use this whenever a plan splits into **2+ parts that write different files** (e.g. separate stories, pages, screens, modules). It overrides `superpowers:subagent-driven-development`'s "never dispatch multiple implementation subagents in parallel", because the rules below remove the clashes that rule guards against. Keep SDD's per-task discipline otherwise (task brief and report files, reviews). Work with one part, or parts that edit the same files, stays sequential.

**Before writing the master plan, read `~/.claude/reference/parallel-playbook.md` and follow it.** The rules that prevent clashes:

- Every file the project creates or changes has exactly one owner, and each part's plan opens with a values table of every name, number, time, label and path its outputs show.
- Dispatch the foundation builders and all part planners in one message. Start each part as soon as its plan lands, and each task as soon as its dependencies merge.
- One task per subagent, each in its own worktree. Only you merge, one at a time. Subagents run in one flat layer.

---

## Write Long Documents Incrementally

Write large documents to disk in small chunks — one section per turn using Write (initial file) then Edit (each subsequent section). Never output full content as response text.

- Turn 1: Write header + structure skeleton
- Turn 2–N: Edit to append one section at a time
- Never generate more than ~100 lines of new content per turn

---

## Doc Review Before Asking User to Review

Before presenting any document for review, re-read the conversation and verify every decision, constraint, and requirement the user stated is incorporated. Fix gaps inline first.

---

## Response Style

- Short and direct. No preamble, no trailing summaries.
- One sentence of context before tool calls, one sentence of result after.
- Never use bullet points to list things that could be one sentence.
- When presenting options, give a list pros/cons and then provide recommendation.

---

## Writing for Human Readers

Applies to every document a person will read: design docs, PRDs, Jira tickets, Confluence pages, blog posts, PR descriptions, READMEs and emails. Replies to the user follow Response Style. Before writing or revising a document, read `~/.claude/reference/writing-for-readers.md`. The rules:

1. **Say each thing once.** No prose that restates a table, diagram, plan or earlier section, and no intro or closing that previews or recaps the body.
2. **Lead with the point.** Open with the problem or the answer in plain terms, then say what the document covers.
3. **Keep one thread.** Each section answers one question; cut steps, numbers and side facts that don't move it forward.
4. **Few numbers, each with context.** Keep only the numbers that carry the point, each with its unit and baseline. A claim with no number gets one or goes.
5. **Plain, specific words.** Names and values over adjectives, terms a reader outside the specialty understands, and one name per thing.
6. **No generated-sounding patterns:** "not X, it's Y" lines, aphorisms, cold opens with callback endings, reflexive lists of three, "every X" titles, mid-sentence bolding, the same scaffold in every section.

---

## Keeping CLAUDE.md Lean

- CLAUDE.md holds only what every session needs. Detail needed at one moment goes in `~/.claude/reference/<topic>.md`, pointed to by plain path with the moment to read it ("Before writing the master plan, read …"). An `@` import loads the whole file into every session, so use one only for a file every session needs.
- Anything private or true only on this machine (home-folder paths, company-internal tools, hosts or errors, account names) goes in `~/.claude/personal.md`, never in CLAUDE.md or `reference/`, which live in a shared repo.
- `~/.claude/CLAUDE.md` and `~/.claude/reference` are symlinks into that repo, and Edit and Write won't write through them: edit the files at the link's target (`readlink ~/.claude/CLAUDE.md`). Commit or push that repo only when the user asks, after checking the diff for anything private. That includes brainstorming's design docs.

---

## Skill Routing Notes

The harness lists every installed skill with its description each session — match the task to a skill by that description. These notes cover only the non-obvious calls the descriptions don't capture:

- **Build sequence:** start with `superpowers:brainstorming`, except for quick fixes and simple questions (see Skill Invocation Threshold). Once it's clear what to build, the brainstorm sizes the work. Build a small change straight away, with no design doc, no approval wait and no plan; this overrides the skill's short design doc, its approval gate and its hand-off to `superpowers:writing-plans`. For a project, write the full design doc for the user to approve.
- **Technical choices:** in brainstorming, don't ask the user to pick a technical approach. State your pick and why. When handing over the design doc, list only the choices that change what the user will see or use.
- **Multi-part work:** when the work splits into parts that write different files, brainstorm it once, as one design with a section per part. Brainstorm separately only for unrelated projects.
- **After the design doc is approved** (or the user says go): write the plan with `superpowers:writing-plans` and run it straight away with `superpowers:subagent-driven-development`. The plan is for you: the user never reads plans, so don't ask them to review it or choose how to run it. When the plan has parts that write different files, run them in parallel (see Parallel Planning and Execution). If the conversation is past about 150K tokens, offer a kickoff file instead and let the user decide (see Hand Off Long Runs to a Fresh Session).
- **Visual companion:** when brainstorming would offer to open a browser tab with mockups, skip the offer and open it. The user always wants it. Start it with `--project-dir` set to the scratch folder.
- **Worktrees:** create git worktrees under `~/.superpowers/scratch/<repo>/<project>/worktrees/`, not next to the repo, and remove each one once its branch is merged.

---

## Tooling Notes

- **PPTX screenshots/snapshots:** before rendering slides to images, read `~/.claude/reference/pptx-rendering.md` (ONLYOFFICE Document Server in Docker).
- **Mock, dashboard and diagram images:** before making one, read `~/.claude/reference/mock-images.md`.

---

## Personal Notes

Notes true only on this machine load from `~/.claude/personal.md`, which stays out of the shared repo:

@~/.claude/personal.md
