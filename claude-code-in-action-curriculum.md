# Claude Code in Action: Workshop Curriculum Index

Live, instructor-led, hands-on workshop. Every module operates on the same running demo repo (Spring Boot backend + React frontend), in sequence. Each module's hands-on output is the next module's starting point.

**Phases:** Beginner Basics (M1-2) → Everyday Craft (M3-8) → Orchestration at Scale (M9-11) → End-to-End & Production (M12-15) → Capstone (M16).

| # | Title | Level (Phase) | Opinionated Stance | Concrete Artifact on Demo Repo |
|---|---|---|---|---|
| 1 | Hello, Agent (Install & First Run) | Beginner Basics | CLI is the default on-ramp for everyone, even though the IDE is the more familiar setup for most attendees: it's the same tool underneath the IDE extension, but starting in the terminal matches what Module 15's CI step actually runs (bare CLI, no IDE) and transfers to any editor or remote box. This workshop teaches the CLI first; the IDE extension is optional to layer on afterward. | Claude Code installed & authenticated; first read-only exploratory session on the demo repo. |
| 2 | Config That Follows (CLAUDE.md/AGENTS.md, Rules & Settings Hierarchy) | Beginner Basics | Ship a project `AGENTS.md` plus `.claude/rules/` from day one. Claude Code ≥2.1.277 reads `AGENTS.md` natively, so cross-agent portability (Cursor, Copilot) is the default, not a conversion step; the old `CLAUDE.md`-opens-with-`@AGENTS.md` import is kept only as the documented fallback for Bedrock/Vertex/Foundry/telemetry-disabled setups that can't read it directly. | `AGENTS.md` + `.claude/rules/{testing,security}.md` generated via `/init`'s multi-phase flow (renamed straight to `AGENTS.md`, no stub `CLAUDE.md`); verified via the session startup message plus `/context`. |
| 3 | The Power-User Toolkit (Plan Mode, Checkpoints & Output Styles) | Everyday Craft | Plan mode and checkpoints are always-on defaults: proposing a plan and rewinding a bad turn are both cheaper than debugging an unplanned edit. | First real commit via explore→plan→code→commit, using a `/rewind` checkpoint and an `/output-style` switch. |
| 4 | Teach It Your Conventions (Skills & the 5-Dimension Lens) | Everyday Craft | Every skill/agent is described along five dimensions (Goal, Loop, Context, Usage, Model), inside the file that runs — closing gaps that even the widely-used `feature-dev` plugin leaves open (no stated Loop or Context, Usage left to a README). | New `.claude/skills/<repo-convention>/SKILL.md`, documented against all 5 dimensions. |
| 5 | Enforce, Don't Just Ask (Tiered Hooks) | Everyday Craft | Anything that must never happen is a blocking hook; anything worth flagging but not halting for is a teach/warn hook; anything mechanical and safe is a silent autofix. One tier isn't enough to cover all three risk shapes. | Block / warn-and-teach / auto-fix hook tiers added to `.claude/settings.json`. |
| 6 | Build the Starter Pack (Skills & MCP Recommendations) | Everyday Craft | Install a specific, opinionated set day one (`feature-dev`, `superpowers`, `diagram-design`, `impeccable`, `context7`, and the Atlassian Rovo MCP for Jira/Confluence, OAuth, GA), not ad hoc discovery; each fills a named slot in the skill-vs-hook-vs-MCP rule. | Plugin/MCP config updated to install this exact pack; `context7` and `feature-dev` each used once for real. |
| 7 | Spec First (Brainstorm to `intent.md`) | Everyday Craft | `superpowers:brainstorming`'s architectural path, not a bespoke interview, is the mandatory mechanism for a written spec before a plan exists for feature-sized work; its output is redirected to `intent.md` and required to name explicit acceptance criteria and non-goals. | `docs/specs/<feature>/intent.md`, produced by `brainstorming` (spec) + `writing-plans` (plan, Module 12), for the feature built end-to-end in Module 12. |
| 8 | Prove It, Then Clean It (TDD & Deslop) | Everyday Craft | Tests are written before implementation, and a deslop pass is mandatory before anything is "done." | TDD'd warm-up feature + deslop pass, before/after diff. |
| 9 | Delegate It (Subagents) | Orchestration at Scale | Read-heavy exploration is delegated by default, and the subagent's own definition fills in all 5 dimensions from Module 4 explicitly. | New subagent in `.claude/agents/`, fully documented, delegated a real subtask. |
| 10 | Orchestrate the Team (Multi-Agent Workflows) | Orchestration at Scale | A multi-agent workflow is reached for only once a task has genuinely independent, parallelizable slices. | A Workflow script running 2-3 parallel review agents, one consolidated report. |
| 11 | Which Model, When (Model Economics) | Orchestration at Scale | Sonnet 5 defaults for implementation, Opus 5/Fable 5.1 for architecture/hard debugging, Haiku 4.5 for high-volume low-stakes work: an explicit rule, not the new server-side auto-mode classifier, whenever you need reproducible cost/behavior. | `docs/model-routing.md` + `model:` frontmatter set on M9/M10's subagents. |
| 12 | Ticket to PR (The Full Story) | End-to-End & Production | The ticket-to-PR chain (ticket pulled live via M6's Rovo MCP) runs in one sitting with an explicit approval gate before implementation, per the SDLC-playbook pattern. | Opened PR implementing M7's `intent.md`: ticket→explore→plan→gate→TDD→review→deslop→verify→PR. |
| 13 | Context That Survives (CLAUDE.md Versioning & Auto Memory) | End-to-End & Production | Team knowledge → CLAUDE.md/rules (committed, versioned); personal knowledge → auto memory (machine-local): complementary, not interchangeable. | `CLAUDE.md` updated via a normal reviewed PR; auto memory audited via `/memory`. |
| 14 | Prove the Skill Works (A Portable Verification Skill) | End-to-End & Production | Every skill/hook ships with a real `skill-creator` eval case before "done," and since `skill-creator` has zero built-in portability, the verification skill gets a sync-generator (modeled on `diagram-design`) emitting a Cursor-compatible counterpart. | Project verification skill via `skill-creator`'s eval loop, plus a generator emitting/verifying an `AGENTS.md`/`.cursor/rules` counterpart. |
| 15 | Ship It From CI (Claude in the Pipeline) | End-to-End & Production | Claude Code runs in CI (PR review/triage) once hooks/skills/evals work locally: same checks, not a CI-only ruleset. | GitHub Actions workflow running Claude Code PR review, wired to M5/M14. |
| 16 | Capstone (Ship a Real Plugin) | Capstone | The capstone plugin targets the team's own real domain pain, graded against a concrete bar: the tiered-hooks pattern from Module 5 plus `diagram-design`'s single-source-of-truth generator pattern. | A plugin: ≥2 skills, tiered hooks, one generator producing ≥2 derived outputs, an eval suite, a portability artifact. |

---

# Module Deep-Dives

Each module below expands into four parts: the opinionated recommendation and why, the live-demo beats the facilitator drives on screen, the hands-on exercise attendees run themselves, and a checkable definition of done. File, class, and endpoint names inside individual demos (e.g. `PostController`, `TaskForm.tsx`) are illustrative placeholders standing in for the real running demo repo, since this expansion was written without access to that repo's actual code. Swap in the real names before presenting. Module 7's chosen example (threaded comments on posts) is carried through to Module 12 for continuity; other modules' small illustrative examples don't need to match it.

## Module 1: Hello, Agent (Install & First Run)

### Why this default
**Default: teach from the terminal first; the IDE/desktop extensions are optional to layer on afterward.**
- The VS Code extension, JetBrains plugin, and desktop app aren't a separate, cut-down product; they're a GUI layer over the same CLI binary, reading the same `~/.claude/settings.json` / `.claude/settings.json` files. They already support multiple sessions, and their integrated terminals run the exact same `claude -p`, `--output-format`, and `claude mcp`/`config`/`plugin` commands as the standalone terminal.
- The terminal isn't the only surface that can do these things but it's still the better on-ramp for this workshop, for one concrete reason: Module 15 runs Claude Code in CI, where there's no IDE at all, just the bare CLI in headless mode. Starting in the terminal means zero translation later.
- Terminal habits also carry over anywhere: any editor, any remote box, GUI or not. IDE-specific habits don't.

### Live demo (facilitator drives)
1. Open a terminal in the demo repo's parent directory. If anyone's never used a terminal, name it explicitly and reassure: this is the on-ramp.
2. Install: `curl -fsSL https://claude.ai/install.sh | bash` (macOS/Linux/WSL native installer, the docs' "Recommended" method; auto-updates in the background). Show the Windows PowerShell one-liner (`irm https://claude.ai/install.ps1 | iex`) as a side note only if relevant to the room.
3. Verify: `claude --version`. Point out the version number + `(Claude Code)` suffix.
4. `cd` into the demo repo root.
5. Run `claude`. It prompts to log in in the browser (Claude Pro/Max/Team/Enterprise, or Console). Complete auth.
6. Point out the startup header: version, current model, working directory.
7. Type `/help`. Show the command list exists and is discoverable.
8. Ask, in plain English: `what does this project do?` Let Claude read the Spring Boot backend + React frontend and summarize.
9. Follow with `explain the folder structure` and `what technologies does this project use?` Confirm it names Spring Boot and React correctly without being told.
10. Call out that no files changed: this was pure exploration. Mention `Shift+Tab` cycles permission modes, but don't approve any edit in this module.
11. Exit with `/exit`.

### Hands-on exercise (attendees, on the demo repo)
1. Install Claude Code with the same install command for their OS; run `claude --version` to confirm.
2. `cd` into their own clone of the demo repo.
3. Run `claude`, complete browser login.
4. Ask three read-only questions modeled on the demo: what the project does, what tech stack it uses, where the main entry point is (backend and frontend).
5. Press `Shift+Tab` once to see the permission-mode indicator change, then switch back. No edits approved.
6. `/exit`.

### Definition of done
- `claude --version` prints a version number followed by `(Claude Code)`.
- A `claude` session started successfully inside the demo repo directory and completed browser login (no repeated login prompt on a second run).
- Attendee has Claude's own text output correctly identifying Spring Boot (backend) and React (frontend) in response to a plain-English question.
- No file in the repo was modified; session was read-only throughout.

## Module 2: Config That Follows (CLAUDE.md/AGENTS.md, Rules & Settings Hierarchy)

### Why this default
**Default: write `AGENTS.md` directly on day one — no `CLAUDE.md` — plus scoped `.claude/rules/*.md` files for topic-specific detail.**
- Claude Code ≥2.1.277 reads `AGENTS.md` natively — no `CLAUDE.md` needed.
- The default mode (`claude-md-or-agents-md`, via `/config`) loads `AGENTS.md` automatically when no `CLAUDE.md` exists in that directory or an ancestor. If a `CLAUDE.md` is present, it wins instead.
- Cross-agent portability (Cursor, Copilot) comes for free this way, not as a later conversion step.
- `.claude/rules/{testing,security}.md` still holds the topic-specific detail that would otherwise bloat `AGENTS.md` (kept under ~200 lines). Scope a rule file with `paths:` frontmatter so it only loads when matching files are touched.
- Want a Claude-only note on top of the shared file? Switch `/config` → **Project instructions** to `claude-md-and-agents-md` (reads both, `CLAUDE.md` first) and add a thin `CLAUDE.md` for just that note. That's the supported way to get "both," not a hand-rolled `@AGENTS.md` import.
- Exception: Bedrock, Vertex, Foundry, LLM-gateway, and telemetry-disabled setups can't read `AGENTS.md` directly at all. Those keep a `CLAUDE.md` that opens with `@AGENTS.md` as the documented fallback — not something everyone needs.

### Live demo (facilitator drives)
1. From a fresh terminal in the demo repo, set the flag that enables the new interactive flow: `export CLAUDE_CODE_NEW_INIT=1`, then run `claude`.
2. Run `/init`. Walk through its four phases as they appear: (a) it asks which artifacts to set up, select **CLAUDE.md files** only, skip skills/hooks for this module; (b) it dispatches a subagent to explore the repo; (c) it asks follow-up questions it couldn't derive on its own (e.g. the backend test command, the frontend package manager): answer them; (d) it shows a reviewable proposal before writing anything: approve it. (`/init` still emits `CLAUDE.md` as its filename; that's fine, the next step renames it.)
3. Open the generated `CLAUDE.md` and walk through its sections (build/test commands, conventions it discovered).
4. Go straight to the native pattern: `mv CLAUDE.md AGENTS.md`. That's the whole move now: no stub `CLAUDE.md` import needed. Call out, without demoing, that Bedrock/Vertex/Foundry/telemetry-disabled teams are the one group who still need a `CLAUDE.md` opening with `@AGENTS.md` instead, since native reading isn't available to them.
5. Ask Claude directly in-session: "Create `.claude/rules/testing.md` with our testing conventions and `.claude/rules/security.md` with our security requirements." Show it writing both files under `.claude/rules/`.
6. Restart `claude` in the repo (no `CLAUDE.md` present) and point out the session startup message confirming `AGENTS.md` was loaded, then run `/context` and point out both rule files under **Memory files**, calling out that a natively-read `AGENTS.md` doesn't itself get listed there the way an imported file would, so the startup message is the real signal, not `/context`.

### Hands-on exercise (attendees, on the demo repo)
1. `export CLAUDE_CODE_NEW_INIT=1` and start a fresh `claude` session in their clone.
2. Run `/init`, choose CLAUDE.md files only, answer the follow-up questions for real, review and approve the proposal.
3. `mv CLAUDE.md AGENTS.md`, no stub `CLAUDE.md` required. (Optional stretch: if you want a Claude-only note too, add a thin `CLAUDE.md` with just that note and switch `/config` → **Project instructions** to `claude-md-and-agents-md` so both load.)
4. Ask Claude to generate `.claude/rules/testing.md` and `.claude/rules/security.md` from the repo's actual test setup and any auth/secrets-handling code.
5. Restart the session; confirm the startup message reports `AGENTS.md` loaded (not `/context`, which won't list a natively-read `AGENTS.md`); then run `/context` and confirm `rules/testing.md` and `rules/security.md` appear under **Memory files**.

### Definition of done
- `AGENTS.md` exists at the repo root with the portable project overview + build/test commands; no `CLAUDE.md` exists unless the attendee deliberately took the `claude-md-and-agents-md` stretch option.
- `.claude/rules/testing.md` and `.claude/rules/security.md` both exist with real repo-specific content (not placeholders).
- A fresh session's startup message confirms `AGENTS.md` was loaded; `/context` output lists both rule files under **Memory files**.

## Module 3: The Power-User Toolkit (Plan Mode, Checkpoints & Output Styles)

### Why this default
**Default: plan mode and checkpoints are always-on; skip planning only for genuine one-liners.**
- Anthropic's own "Explore, plan, code, commit" workflow (`code.claude.com/docs/en/best-practices`) exists because letting Claude jump straight to code risks solving the wrong problem.
- Plan mode (`Shift+Tab` until the status bar reads `⏸ plan mode on`, or `--permission-mode plan`) forces a read-only research pass before anything touches disk.
- Checkpoints make "propose, then commit to disk" cheap: every turn auto-snapshots edited files, and `/rewind` (or double-`Esc`) restores code, conversation, or both — even after resuming a session days later.
- That's the real case for "always-on": a bad plan costs one re-prompt; a bad edit costs one rewind. Both are cheaper than debugging an unplanned change three files deep.
- The docs are honest that planning has overhead ("if you could describe the diff in one sentence, skip the plan"). So: plan by default, skip it consciously only for one-liners — checkpoints make opting in free to reverse.
- Calibrate that line with concrete cases, since "small" is subjective but "one sentence" is checkable: fixing a typo, bumping a version pin, or renaming one local variable is a one-liner — skip the plan. Adding validation to an endpoint, or touching both backend and frontend for a single bug, is not — plan it.
- `/output-style` (Default, Proactive, Concise, Explanatory, Learning) is the fourth leg: it changes Claude's default voice per turn, so a beginner can default to `explanatory` while learning the codebase and switch to `concise` once they're driving.

### Live demo (facilitator drives)
*(File/class names are illustrative placeholders for "a small full-stack bug in a task-tracker-style Spring Boot + React app." Swap in the real files from the actual demo repo.)*
1. `claude` in the repo root; press `Shift+Tab` until the status bar shows `⏸ plan mode on`.
2. Prompt: "POST /api/tasks accepts a blank title and the UI silently renders an empty row. Find the root cause across backend and frontend and propose a plan." Claude reads the controller, request DTO, and the form component, no edits yet.
3. Claude presents a plan. Press `Ctrl+G` to open it in `$EDITOR`, add one line ("also add a backend test"), save, close.
4. At the approval prompt, pick "Yes, manually approve edits" (not auto-accept). Show all three options on screen.
5. Claude edits the DTO and controller test but forgets the frontend error message. Call it out, double-tap `Esc`, pick the checkpoint right after plan approval, choose "Restore code," re-prompt naming both layers explicitly.
6. Claude re-implements both sides; run the backend and frontend test commands to verify.
7. Run `/output-style explanatory` and ask Claude to explain why validating at the controller boundary is the idiomatic fix. Claude adds an "Insight" tying it to Module 2's rules.
8. Ask Claude to "commit with a descriptive message," the workshop's first real code commit.

### Hands-on exercise (attendees, on the demo repo)
1. Pick one small pre-seeded bug/issue from the list on screen (different from the facilitator's).
2. Enter plan mode (`Shift+Tab`), ask Claude to investigate and propose a plan. Don't let it edit yet.
3. Open the plan with `Ctrl+G`, edit one sentence, save.
4. Approve with manual edit review (not auto-accept).
5. Once Claude has made at least one edit, double-`Esc` into the rewind menu and either restore code to compare a second approach, or restore conversation to retry with more detail. Note what each restore option actually reverted.
6. Switch `/output-style` at least once mid-session (e.g. to `concise` once past exploration); note what changed in Claude's next response.
7. Verify with the repo's real test command, then commit with a descriptive message.

### Definition of done
- Status bar showed `⏸ plan mode on` before any file was edited.
- A plan was opened via `Ctrl+G`, edited, and explicitly approved (not silently auto-accepted).
- `/rewind` (or double-`Esc`) used at least once; attendee can state what it restored: code, conversation, or both.
- `/output-style` switched at least once mid-session to a named built-in style, with a stated reason.
- Backend and frontend tests pass locally after the final implementation.
- Exactly one new commit exists beyond Module 2's config commit, descriptive message, containing only the planned change (`git log -1 --stat` matches the plan's scope).

## Module 4: Teach It Your Conventions (Skills & the 5-Dimension Lens)

### Why this default
**Default: every skill/agent write-up documents all five dimensions — Goal, Loop, Context, Usage, Model — inside the file that actually runs, not just a README.**
- A `SKILL.md` is Markdown with YAML frontmatter (`name`, `description`, plus optional `disable-model-invocation`, `user-invocable`, `allowed-tools`, `context`, `agent`, `model`, `arguments`, `paths`), saved at `.claude/skills/<name>/SKILL.md`. Claude auto-invokes it when `description` matches the situation, or a human runs `/<name>`.
- **Verified against the installed `feature-dev` plugin**: it states **Goal** explicitly (every phase opens with `**Goal**: ...`) and **Model** explicitly (`model: sonnet` in every agent's frontmatter).
- It states **Usage** only loosely, and only in `README.md` — not inside the agent files that actually run.
- It never states **Loop** (how many passes, when to stop) or **Context** (what the agent needs before starting) anywhere, even implicitly.
- So the real gap is narrower than "Usage/Context are implicit": Usage is semi-explicit but scattered outside the running unit, while Loop and Context are total gaps — and they're the two questions whose absence most directly makes a skill loop forever or start under-informed.
- Naming all five, together, in the file that runs, closes exactly that gap.

### Live demo (facilitator drives)
*(Convention and file names are illustrative; substitute the real backend files from the demo repo.)*
1. Show the existing, unwritten convention: controller methods only ever take/return `*Request`/`*Response` records; the JPA entity never appears in a controller signature; a dedicated Mapper converts once.
2. Ask Claude, with no skill yet, to "add an endpoint to update a task's due date." Point out if it returns the entity directly or invents a new naming pattern: that's the gap.
3. `/rewind` → "Restore code" to reset the tree.
4. Hand-write `.claude/skills/api-dto-boundary/SKILL.md`:
```
---
name: api-dto-boundary
description: Use when adding or changing a Spring controller endpoint — enforces Request/Response record DTOs at the HTTP boundary
allowed-tools: Read, Grep, Edit
---
## Goal
No `@Entity` class ever appears in a controller method signature; every endpoint takes/returns a `*Request`/`*Response` record mapped by a dedicated Mapper.

## Loop
For each new/changed endpoint: locate or create the matching Mapper → confirm the record carries its own validation annotations → re-run the controller's test → stop once no entity type appears in the signature and the test is green.

## Context
Needs only the target controller, its DTO package, and its Mapper — not the service layer or persistence config.

## Usage
Auto-invokes on controller edits via `description`; force it manually with `/api-dto-boundary`.

## Model
sonnet — mechanical boundary check, not an architecture decision.
```
5. Restart the session (a repo's first skill directory requires it) and confirm discovery via `/context`.
6. Re-ask the same prompt. Claude now follows the convention; show the diff.

### Hands-on exercise (attendees, on the demo repo)
1. Pick a different, already-visible repo convention (not DTOs), e.g. React component folder structure, or commit message format.
2. Create `.claude/skills/<your-convention>/SKILL.md` with `name` + `description` frontmatter.
3. Write the body under five headers (Goal, Loop, Context, Usage, Model), one to three sentences each, specific to this one convention, no placeholders.
4. Restart/open a new session if this is the repo's first skill directory; confirm it loads via `/context` or the `/` menu.
5. Make one real, small change the convention governs and confirm in the diff that the skill's rule was followed.

### Definition of done
- `.claude/skills/<name>/SKILL.md` exists with valid `name` and `description` frontmatter.
- Body has five explicitly labeled sections (Goal, Loop, Context, Usage, Model), each concrete to this one convention.
- `/context` (or the `/` menu) confirms the skill is loaded in a running session.
- A real edit's diff shows the convention was followed because of the skill.
- The skill doesn't restate anything already covered by Module 2's CLAUDE.md/rules files.

## Module 5: Enforce, Don't Just Ask (Tiered Hooks)

### Why this default
**Default: hooks are tiered by risk shape — block only near-zero-false-positive correctness/security issues, warn-and-teach anything no linter can express, silent-autofix only through an already-configured formatter.**
- Three tiers exist because they cover three different risk shapes — one policy can't hold all three at once.
- **Block** (`PreToolUse`, matcher `Edit|Write`, deny via `hookSpecificOutput.permissionDecision:"deny"` on exit 0, not `exit 2`, so the deny carries a human-readable `permissionDecisionReason`) should stop the edit only for correctness/security issues narrow enough to have a near-zero false-positive rate — real secrets in a logging call (`password`, `apiKey`, `accessToken`). Never anything that could plausibly be a false alarm (a generated-ID field like `accountId` should never trip it), or attendees will start reflexively bypassing the hook.
- **Warn-and-teach** (`PostToolUse`, emitting `hookSpecificOutput.additionalContext`, never blocking) is scoped to checks no static-analysis tool can express — a missing sibling test, a house convention. Anything a linter/formatter already owns (catch-all-exception, layer direction, formatting) stays with that tool instead of being duplicated here.
- **Silent-autofix** (a second `PostToolUse` hook in the same matcher group) should only invoke a formatter the repo has already configured (check for its config file first), so it never introduces a new tool the team didn't choose.
- An "always block" policy on style would paralyze the session; an "always warn" policy on secrets would let them land. Three tiers, three jobs.

### Live demo (facilitator drives)
1. Lay out the three tiers on screen before touching any file: block (PreToolUse, near-zero-false-positive correctness/security issues only), warn-and-teach (PostToolUse, `additionalContext`, anything no linter can express), silent-autofix (PostToolUse, only when a formatter is already configured).
2. Switch to the demo repo. `cat .claude/settings.json`. Show it has no `hooks` key yet.
3. Author `block-secrets.sh` live: read stdin JSON with `jq`, deny only when a secret-shaped field name (`password`, `apiKey`, `accessToken`, etc.) appears inside a logging call, not on any occurrence of the substring, so a harmless field like `accountId` never trips it. Emit the deny JSON with a `permissionDecisionReason` on match, else `exit 0`.
4. Author `warn-missing-tests.sh` live: `PostToolUse`, matcher `Edit|Write`. If the touched file is a new `*Controller.java`/`*Service.java` or a new React component under `src/components/`, check for a sibling `*Test.java`/`*.test.tsx`; if absent, emit `additionalContext` naming the missing-test convention (cite Module 4's conventions skill by name).
5. Author `autofix-format.sh` live: `PostToolUse`, second hook in the same matcher. Run `./mvnw -q spotless:apply` only if `spotless-maven-plugin` is in `pom.xml`, and `npx prettier --write` on the touched file only if `.prettierrc*` exists in the frontend.
6. Wire all three into `.claude/settings.json` under `PreToolUse`/`PostToolUse`, matcher `Edit|Write`, using `${CLAUDE_PROJECT_DIR}/.claude/hooks/<script>.sh`.
7. Trigger each tier live: edit a backend file to add `log.info("password=" + pw)` → blocked with a reason; add a new `@RestController` method with no sibling test → warning printed, edit proceeds; save a badly-indented `.java` file with Spotless configured → reformatted silently, `git diff` shows the fix.
8. Write a small `scripts/test-hooks.sh` for these three scripts: pipe fixture JSON via stdin (`echo '{"tool_input":{...}}' | bash .claude/hooks/block-secrets.sh`), assert with `jq` on the JSON fields, never on `$?`, since a hook that silently exits nonzero on the happy path is a real, easy-to-ship bug. Run it, get it green.

### Hands-on exercise (attendees, on the demo repo)
1. `mkdir .claude/hooks`.
2. Pick a second real risk in the demo repo, one per tier, different from the facilitator's: a block-worthy secret/correctness issue, a warn-worthy convention no linter enforces, and a formatter already configured somewhere in the repo.
3. Write `block-*.sh`, `warn-*.sh`, and `autofix-*.sh` scripts under `.claude/hooks/`, following the same three boundaries as the live demo: block only near-zero-false-positive issues, warn only what no linter can express, autofix only via a formatter that's already configured.
4. Wire all three into `.claude/settings.json` under `PreToolUse`/`PostToolUse` with matcher `Edit|Write`.
5. Trigger each tier live: confirm block denies with a reason, warn prints `additionalContext` without blocking the edit, and autofix only fires when a formatter is already configured.
6. Write a small `scripts/test-hooks.sh` for these three scripts: pipe fixture JSON via stdin, assert with `jq` on the JSON fields, never on `$?`.
7. Run it, get it green.

### Definition of done
- `.claude/settings.json` has a `PreToolUse` block hook and two `PostToolUse` hooks (warn, then autofix), all matcher `Edit|Write`.
- Block hook denies via `hookSpecificOutput.permissionDecision:"deny"` + a reason string; demoed live against a secret-in-a-log-call write attempt, and confirmed to *allow* a non-secret field like `accountId`.
- Warn hook emits `additionalContext` without blocking, demoed on a missing-test case; the edit still lands.
- Autofix hook silently reformats only when a formatter is already configured; demoed with a `git diff` showing the fix.
- A `test-hooks.sh`-style harness exists, asserts on stdout JSON (not exit codes), and passes.

## Module 6: Build the Starter Pack (Skills & MCP Recommendations)

### Why this default
**Default: install one specific, opinionated pack of skills and MCP servers (`feature-dev`, `superpowers`, `diagram-design`, `impeccable`, `context7`, Atlassian Rovo MCP) on day one, not ad hoc discovery.**
- Each install fills one named slot in the skill-vs-hook-vs-MCP rule: a hook is for what must run deterministically outside model judgment (Module 5); an MCP server is for live external state the model can't otherwise see; everything else (judgment, house convention, review taste) is a skill.
- `feature-dev` (`feature-dev@claude-plugins-official`) — architecture/planning skill set (`code-architect`, `code-explorer`, `code-reviewer`) for "how should this feature be built."
- `superpowers` (`superpowers@claude-plugins-official`) — process discipline (brainstorming, TDD, systematic-debugging), the meta-layer that decides *how* work gets sequenced.
- `diagram-design` (its own marketplace) — turns an architecture conversation into a real diagram instead of nothing.
- `impeccable` — frontend/UX critique skill for the React half.
- `context7` (`context7@claude-plugins-official`, a bundled MCP server) — live library docs, the direct antidote to a model's stale trained knowledge.
- Atlassian Rovo MCP — pulls Jira/Confluence into the loop over OAuth instead of copy-pasted ticket text. Atlassian's own page frames it as fully launched (OAuth-secured, no beta language) though it never uses the word "GA," and its documented client list names Cursor, VS Code, ChatGPT, and Claude's web app rather than Claude Code specifically — Claude Code reaches it through the same generic remote-MCP OAuth mechanism (`claude mcp add` + `claude mcp login`).
- Discovering these one by one on demand just means every session before "day N" was missing something a five-minute install would have fixed.

### Live demo (facilitator drives)
1. `/plugin marketplace list`. Show `claude-plugins-official` is already registered (auto-registered on first interactive launch).
2. `/plugin install feature-dev@claude-plugins-official`
3. `/plugin install superpowers@claude-plugins-official`
4. `/plugin install context7@claude-plugins-official`
5. `/plugin marketplace add <diagram-design source>` (if not already known) then `/plugin install diagram-design@diagram-design`
6. impeccable: note it up front. There's no confirmed public marketplace listing for it (see sourcing notes at the end of this document). Add it as a project-local skill: copy its `SKILL.md` into `demo-repo/.claude/skills/impeccable/`. Say this out loud: "four plugins from a marketplace, one skill dropped in directly. That's the honest version of day-1 install."
7. `claude mcp add --transport http atlassian https://mcp.atlassian.com/v1/mcp/authv2 --scope project`
8. `claude mcp login atlassian`. Complete OAuth in the browser.
9. `claude mcp list`. Show `atlassian` connected.
10. Use context7 for real: resolve the Spring Boot library id, query it for the current virtual-threads config property, drop the sourced answer into a code comment or `docs/decisions.md` in the demo repo.
11. Use feature-dev for real: run its planning skill against one concrete, small feature slice on the demo repo's backend; save the blueprint it returns.

### Hands-on exercise (attendees, on the demo repo)
1. Repeat steps 2-9 above on their own checkout; confirm with `/plugin` (installed list) and `claude mcp list`.
2. Pick a file they're about to touch; ask context7 one real, current doc question relevant to it (e.g. a Spring Boot 4 or React API they're unsure about); paste the sourced answer into a comment or a short note.
3. Pick one small real feature idea for the demo repo; run feature-dev's planning skill on it; save its blueprint output into the repo (e.g. `docs/features/<name>.md`).

### Definition of done
- `feature-dev`, `superpowers`, `context7` show installed from `claude-plugins-official`.
- `diagram-design` shows installed from its own marketplace.
- `impeccable` is present as a skill (project-local, since no marketplace source was confirmed).
- `atlassian` appears in `claude mcp list` as a connected, OAuth-authenticated HTTP MCP server.
- One real context7 query ran, with its sourced answer captured in the repo.
- One real feature-dev planning run ran, with its blueprint saved into the repo.

## Module 7: Spec First (Brainstorm to intent.md)

### Why this default
**Default: a written spec — produced via `superpowers:brainstorming`'s architectural path, redirected into `docs/specs/<feature>/intent.md` — is mandatory before a plan exists for feature-sized work.**
- Anthropic's own product blog, "The AI-Native SDLC playbook" (`claude.com/blog/the-ai-native-sdlc-playbook`, Aug 21 2026, verified live via HTTP 200), lays out a Plan/Design/Build/Test/Deploy/Maintain flow and coins `intent.md` for the Plan stage: "Claude synthesizes pain points... and captures them within intent.md." Call it "Anthropic's own playbook," not a course — Academy's real catalog (AI Fluency, AI Capabilities and Limitations, Building Effective Human-Agent Teams) has no SDLC course.
- **Correction, re-verified**: the playbook's own `intent.md` is a lean proto-spec — just Problem, Proposed outcome, affected users/systems, constraints, open questions. The richer detail this module puts inside `intent.md` (data model, API surface, acceptance criteria) belongs, per the playbook itself, to a separate `spec.md` written one stage later, in Design. This module deliberately collapses both into one artifact and keeps the `intent.md` name — say that explicitly, don't imply the playbook's own file is already this detailed.
- A second, independent source agrees on the practice without the filename: `code.claude.com/docs/en/best-practices` tells engineers, for larger features, to "have Claude interview you first... write a complete spec to SPEC.md... start a fresh session to execute it." Two docs, two names, one practice: interview before plan.
- The actual mechanism is already installed: `superpowers:brainstorming`'s *architectural* path (one of three — spike/bounded/architectural, chosen by classifying the request) interviews for purpose/constraints/success criteria, proposes 2-3 approaches, presents a sectioned design with per-section approval, writes it to a committed file, runs its own self-review, and hard-gates any implementation step (including invoking `writing-plans`) behind explicit approval. Feature-sized work with a new data model/API/UI (this module's threaded-comments example) always classifies as architectural. A second, bespoke interview on top would just duplicate that same gate — so this module teaches `brainstorming` directly.
- Two small overrides keep the artifact this module depends on: (1) tell it explicitly to write to `docs/specs/<feature>/intent.md` instead of its own default location; (2) require the design doc to name **Acceptance criteria** and **Non-goals/Out-of-scope** explicitly, since brainstorming's stock template doesn't name either.
- Independent of naming or mechanism: a written spec forces scope, acceptance criteria, and non-goals to be decided while they're cheap to change — before a plan commits to files and sequencing. Skipping it means finding scope gaps mid-build, the expensive place to find them.

### Live demo (facilitator drives)
1. In the running demo repo, open a `claude` session (or the one open from Module 6, where `superpowers` was installed).
2. Type: *"I want to add threaded comments to posts."* and let `superpowers:brainstorming` take over. It classifies the request out loud (new data model, new API surface, new UI → architectural) and starts asking clarifying questions itself, one at a time.
3. Answer the questions live as they come: max nesting depth = 1 (top-level comment + replies, no deeper), authenticated users only, no moderation queue for v1, paginate 20 comments per page.
4. Let it propose 2-3 approaches with trade-offs, then present the design in sections. Approve each section as it comes.
5. Before it writes the doc, add the one explicit instruction this module still supplies on top of stock `brainstorming`: *"Write the spec to `docs/specs/threaded-comments/intent.md`, and make sure it explicitly names acceptance criteria and a non-goals/out-of-scope list."*
6. Open `docs/specs/threaded-comments/intent.md` and walk through its sections on screen: Problem, Goals, Non-goals, Data model changes (new `Comment` entity, FK to `Post` and parent comment), API surface (`POST/GET /api/posts/{id}/comments`), UI surface (comment list + composer components), Acceptance criteria, Out of scope.
7. Point out `brainstorming`'s own spec self-review already ran (placeholder scan, internal consistency, scope check, ambiguity check) and that it's now asking you to review the written spec before it offers to invoke `writing-plans`. Decline that offer here; this module stops at the spec, Module 12 is where the plan gets written.
8. Call out explicitly: no plan document, no code, no files touched beyond the spec. The gate held. "Notice brainstorming refuses to invoke writing-plans without your say. That's a hard gate in the skill itself, not a facilitator rule."
9. `git add docs/specs/threaded-comments/intent.md && git commit -m "docs: add intent.md for threaded comments"`.

### Hands-on exercise (attendees, on the demo repo)
1. Attendees prompt `superpowers:brainstorming` directly (not a bespoke interview) against their own local copy of the demo repo, targeting the same threaded-comments feature.
2. They answer its clarifying questions themselves. At least one answer must diverge from the facilitator's (e.g., allow anonymous comments) to prove they're driving, not copying.
3. They give it the same explicit output instruction: write to `docs/specs/threaded-comments/intent.md`, name acceptance criteria and non-goals explicitly.
4. Attendees open the file, confirm brainstorming's own spec self-review ran, and manually check it against the Definition of done below before committing.
5. `git add` + commit with a conventional message.

### Definition of done
- `docs/specs/threaded-comments/intent.md` exists, is committed, and is not empty.
- It was produced by `superpowers:brainstorming`'s architectural path, not a bespoke interview. Attendee can state which of the three paths (spike/bounded/architectural) it classified the request as, and why.
- It contains explicit acceptance criteria and an explicit non-goals/out-of-scope list.
- No plan document and no implementation code exist yet for this feature. `brainstorming` did not invoke `writing-plans` without explicit approval.
- Attendee can name one clarifying question whose answer changed the spec's scope.

## Module 8: Prove It, Then Clean It (TDD & Deslop)

### Why this default
**Default: write the failing test before the implementation, and run a deletion-only deslop pass before anything counts as "done."**
- Test-first is backed by two real, currently-installed mechanisms, not just convention:
  - `superpowers:test-driven-development` enforces an "Iron Law — NO PRODUCTION CODE WITHOUT A FAILING TEST FIRST" with a Red→Green→Refactor loop.
  - `code.claude.com/docs/en/best-practices`: "Give Claude a way to verify its work... Claude stops when the work looks done. Without a check it can run, 'looks done' is the only signal available."
  - The same SDLC playbook covers the bug-fix case directly: "write the failing test first... commit that test. Only then ask Claude to make it pass without editing the test... A test that existed before the fix, and that the agent couldn't rewrite, is proof the bug is gone."
- Deslop is different: it's **not** a documented Anthropic or Claude Code term — it's this workshop's own convention for a project-local skill (`.claude/skills/deslop`) that does one thing: a deletion-only pass removing redundant guards, comments that restate the line below them, and tests that can't fail, without changing behavior.
- Why it matters regardless of naming: passing your own tests doesn't prove you wrote *only* what was needed. TDD proves the test came first and could fail; deslop proves nothing extra survived. Skip either, and slop compounds silently across the other 14 modules built on this repo.

### Live demo (facilitator drives)
Warm-up feature (distinct from Module 7's comments spec): server-side title validation on post creation.
1. Prompt: *"Implement validation on POST /api/posts: reject blank titles and titles over 120 characters with a 400 and field-level error. Use TDD."*
2. Show Claude write the failing test first, e.g. `backend/src/test/.../PostControllerTest.java`, methods `rejectsBlankTitle()` / `rejectsTitleOverCharacterLimit()`.
3. Run `./mvnw test -Dtest=PostControllerTest` on screen. Confirm RED for the right reason (assertion failure, not a compile error).
4. Let Claude write the minimal implementation (e.g. `@NotBlank @Size(max = 120)` on the request DTO, `@Valid` on the controller method).
5. Rerun: GREEN, full suite still passes.
6. Run `git diff` and read it looking for slop before cleaning: point out anything like a redundant manual blank-check duplicating `@NotBlank`, or a comment like `// validate the title` sitting above self-explanatory code.
7. Invoke the deslop skill on the diff.
8. Show the resulting diff and its one-line report (`net: -N lines`, one line per cut); rerun the suite to confirm still green.

### Hands-on exercise (attendees, on the demo repo)
1. Attendees pick a second small, isolated warm-up (e.g. max-length validation on comment body, or a reaction-count field). Must be small enough to TDD in one sitting and unrelated to the Module 7 comments epic.
2. They write the failing test themselves, run it, confirm RED for the expected reason, write minimal code, confirm GREEN.
3. They run the deslop skill against their own diff, capture the before/after (`git diff` saved or screenshotted, plus the reported net-line-count).
4. Rerun the full suite to confirm the cleanup didn't change behavior.

### Definition of done
- A test exists in git history (or session log) that was written and run before the code that makes it pass.
- Full test suite green, including after the deslop pass.
- Deslop run on the diff with at least one real cut recorded (or an explicit "nothing to cut" if genuinely clean).
- A saved before/after diff showing the cut, plus the reported net line delta.

## Module 9: Delegate It (Subagents)

### Why this default
**Default: read-heavy exploration is delegated to a subagent, whose `.claude/agents/*.md` file explicitly fills in all 5 of Module 4's dimensions.**
- Read-heavy exploration (tracing a feature across layers, surveying conventions, hunting for a definition) burns huge context in the main session for a distilled answer.
- A subagent runs in its own context window, does the digging, and hands back a compressed result — the main session stays clean for actual implementation.
- A subagent's `.claude/agents/*.md` file is a YAML-frontmatter Markdown file: `name` and `description` are required; everything else (`tools`, `model`, `permissionMode`, `maxTurns`, `skills`, `memory`, etc.) is optional.
- Module 4's 5-dimension lens (Goal, Loop, Context, Usage, Model) stops being abstract here and becomes checkable fields: `description` carries Goal and Usage, the system-prompt body carries the Loop, `tools`/`skills`/`mcpServers` carry Context, and `model` pins the Model.
- Writing the file forces every dimension to be answered explicitly instead of left implicit in a one-off prompt.

### Live demo (facilitator drives)
1. `ls .claude/agents/`. Show it's empty in the demo repo.
2. Run `find backend/src/main/java -iname "*Task*"` and `grep -rl "api/tasks" frontend/src` to manually trace the `tasks` feature end to end: controller → service → repository → API client → component. Point out this is the token-hungry busywork that pollutes context.
3. Write `.claude/agents/data-flow-tracer.md`:
```markdown
---
name: data-flow-tracer
description: Traces a feature's data flow from Spring Boot backend (controller → service → repository → entity) to React frontend (API client → hook/state → component). Use proactively before modifying any existing feature.
tools: Read, Grep, Glob
model: sonnet
permissionMode: plan
maxTurns: 15
---
You are a code cartographer. Given a feature name, find every layer it touches:
1. Backend: controller endpoint, service method, repository query, entity/DTO shape.
2. Frontend: API client function, the hook/state that calls it, the component that renders it.
Report as an ordered list: file path, symbol name, one-line role. Do not modify any files. Flag any layer you couldn't find instead of guessing.
```
4. In the main session: "Use the data-flow-tracer agent to map the `tasks` feature end to end." Show Claude auto-delegating (or force it with `@agent-data-flow-tracer`), and the compressed map that comes back.
5. Point out the main session's transcript has no backend file dumps in it. The digging happened in the subagent's own context.

### Hands-on exercise (attendees, on the demo repo)
1. Create `.claude/agents/data-flow-tracer.md` yourselves, filling in all 5 dimensions per the template above.
2. Pick a second real feature in the demo repo and delegate: "Use data-flow-tracer to map <feature>."
3. Confirm in the transcript that the subagent only used `Read`/`Grep`/`Glob` and never edited a file.
4. Use its report to answer one real question about the codebase you didn't know before running it.

### Definition of done
- `.claude/agents/data-flow-tracer.md` exists with valid frontmatter (`name`, `description` required; `tools`, `model`, `permissionMode`, `maxTurns` set).
- All 5 dimensions are identifiable in the file: Goal/Usage in `description`, Loop in the body, Context in `tools`, Model in `model`.
- The subagent was actually delegated against a real feature in the demo repo and returned a usable report.
- The subagent touched zero files (enforced by its read-only tool set, not just instruction).

## Module 10: Orchestrate the Team (Multi-Agent Workflows)

### Why this default
**Default: reach for a multi-agent Workflow only once a task splits into genuinely independent, parallelizable slices — not by default.**
- Most tasks are sequential (plan, implement, verify); forcing parallelism onto them adds coordination overhead for no payoff.
- A Workflow earns its cost only when a task splits into genuinely independent slices (no slice needs another's output) and each slice is substantial enough to deserve its own agent context.
- Reviewing one diff through unrelated lenses (security, performance, style) is the textbook case: each lens reads the same diff, none needs the others' opinion mid-review, and they only meet at the final report.
- That maps onto the Workflow tool's real primitives: `agent()` spawns one subagent (with a `schema`, forces a structured return); `parallel()` runs a list concurrently and is a genuine barrier — exactly right here, since consolidation needs all three review passes together.
- Workflow scripts always run in the background and return a task ID immediately, so the facilitator kicks it off and keeps talking.

### Live demo (facilitator drives)
1. Show the Module 8 warm-up feature's diff: `git diff main...HEAD -- backend/ frontend/`.
2. Explain the script must open with `export const meta = {name, description, phases}` as a pure literal: no variables, no calls.
3. Write and run this script (name: `review-warmup-feature`):
```js
export const meta = {
  name: 'review-warmup-feature',
  description: 'Security, performance, and style review of the warm-up feature diff, one consolidated report',
  phases: [{ title: 'Review' }, { title: 'Consolidate' }],
}
const LENSES = [
  { key: 'security', prompt: 'Review the warm-up feature diff for security issues (validation, injection, auth, secrets). Cite file:line.' },
  { key: 'performance', prompt: 'Review the same diff for performance issues (N+1 queries, re-renders, blocking calls). Cite file:line.' },
  { key: 'style', prompt: "Review the same diff for convention issues against this repo's existing patterns. Cite file:line." },
]
const SCHEMA = { type: 'object', properties: { findings: { type: 'array', items: { type: 'object', properties: { file: {type:'string'}, summary: {type:'string'} }, required: ['file','summary'] } } }, required: ['findings'] }
phase('Review')
const reviews = await parallel(LENSES.map(l => () =>
  agent(l.prompt, { label: `review:${l.key}`, schema: SCHEMA }).then(r => ({ lens: l.key, ...r }))))
phase('Consolidate')
const report = await agent(`Merge these three review passes into one report grouped by severity, dedup overlaps: ${JSON.stringify(reviews.filter(Boolean))}`, { label: 'consolidate' })
return { report }
```
4. Note the tool call returns a task ID immediately; watch `/workflows` for live progress across the three parallel agents, then the single consolidation agent.
5. Read the consolidated report together when the completion notification lands.

### Hands-on exercise (attendees, on the demo repo)
1. Copy or write your own 2-3 lenses targeting the Module 7/8 feature diff on your own checkout.
2. Invoke it via the Workflow tool with your own `meta.name`.
3. Watch `/workflows` until it completes; open the resulting report.
4. Verify all three lenses' findings appear in the single consolidated output, not three separate reports.

### Definition of done
- A Workflow script exists (saved via its returned `scriptPath`) with a literal `meta` block naming 2-3 parallel review agents and a `phases` array matching the `phase()` calls used.
- The script ran (task ID returned, completion notification received).
- Exactly one consolidated report was produced, containing findings from every lens.
- No lens's `agent()` call depended on another lens's output; the parallelism was real, not cosmetic.

## Module 11: Which Model, When (Model Economics)

### Why this default
**Default: route models by an explicit rule — Sonnet 5 for implementation, Opus 5/Fable 5.1 for architecture or hard debugging, Haiku 4.5 for high-volume low-stakes work — never a drifting alias.**
- Cost and behavior stop being reproducible the moment model choice is implicit.
- Current per-token pricing makes the tradeoff concrete: Haiku 4.5 is $1/$5 per MTok (input/output), Sonnet 5 is $2/$10, Opus 5 is $5/$25, Fable 5.1 is $10/$50 — each tier roughly doubles the one below. Routing a high-volume, low-stakes task (log triage, bulk file scans) onto Opus or Fable instead of Haiku isn't marginal waste, it's 5-10x.
- The rule maps task shape to tier: Sonnet 5 for implementation by default; Opus 5/Fable 5.1 only for architecture decisions or genuinely hard debugging where being wrong is expensive; Haiku 4.5 for everything high-volume and low-stakes.
- **Correction**: Claude Code's docs explicitly deny any server-side auto-classifier that picks *which model* answers a request. The "auto mode" that does exist governs tool-*permission* approval, not model selection.
- So the real choice isn't explicit-rule-vs-auto-classifier — it's explicit `model:` pinning vs. drifting aliases (`best`, `default`, inherited session model) that can silently change behavior and cost as Anthropic updates what they resolve to. Pinning exact IDs is what buys reproducibility.
- Model IDs and pricing move fast and sources can disagree; this doc pins `claude-haiku-4-5-20251001` — confirm the exact current ID via `/model` or Anthropic's pricing page right before presenting, since some sources show the undated alias `claude-haiku-4-5` for the same tier.

### Live demo (facilitator drives)
1. Create `docs/model-routing.md`:
```markdown
# Model routing

| Task shape | Model | ID |
|---|---|---|
| Implementation (default) | Sonnet 5 | `claude-sonnet-5` |
| Architecture / hard debugging | Opus 5 | `claude-opus-5` |
| Architecture / hard debugging (long-horizon) | Fable 5.1 | `claude-fable-5-1` |
| High-volume, low-stakes (log/file scans, bulk lint) | Haiku 4.5 | `claude-haiku-4-5-20251001` |

Rule: pin `model:` explicitly per subagent/workflow-agent by task shape above. Don't rely on alias defaults (`best`, `default`, inherited session model) for anything you need reproducible.
```
2. Open `.claude/agents/data-flow-tracer.md` from Module 9. Confirm/tighten its `model:` to match "implementation-adjacent read work" in the table.
3. Open the Module 10 workflow script; add `opts.model` to the three lens agents (high-volume, mechanical review → `model: 'haiku'`) and leave the consolidation agent on session default (judgment work, closer to Sonnet-tier).
4. Re-run the workflow; compare the two runs' cost/latency in `/workflows`.

### Hands-on exercise (attendees, on the demo repo)
1. Write your own `docs/model-routing.md` using the table above.
2. Add explicit `model:` frontmatter to your Module 9 subagent matching its task shape.
3. Add `opts.model` to each `agent()` call in your Module 10 workflow script per the same table.
4. Re-run the workflow with routing applied; confirm it still produces one consolidated report.

### Definition of done
- `docs/model-routing.md` exists with the four task-shape → model-ID mappings above.
- `.claude/agents/data-flow-tracer.md` has an explicit `model:` value, not left to inherit.
- Every `agent()` call in the Module 10 workflow script has an explicit `opts.model` matching the routing table.
- Attendee can state, unprompted, why each of their four model choices in the demo repo is pinned where it is.

## Module 12: Ticket to PR (The Full Story)

### Why this default
**Default: run the full ticket-to-PR chain in one sitting, with a single explicit approval gate after the plan and before any code.**
- Splitting ticket-to-PR across multiple sittings loses live context: the plan drifts from what got approved, and nobody re-reads it before merge.
- Gating once, after plan and before code, rather than at every diff, is the cheapest place to buy safety — you approve intent once, not each edit.
- The ticket is pulled live via M6's Rovo MCP, not pasted by hand, so the demo repo's state and the tracker's state can't silently diverge.
- This runs the spec-first pattern M7 established (`intent.md`) forward into execution, per the SDLC-playbook vocabulary already adopted.

### Live demo (facilitator drives)
1. In Claude Code, ask it to pull the ticket via Rovo MCP: "fetch ticket POSTS-142 and summarize the acceptance criteria," the ticket mirrors Module 7's threaded-comments spec exactly.
2. Explore (read-only): Claude reads `PostController`, `PostService`, the `Post` entity, and the React `PostDetail`/`PostList` components, the nearest existing code the new `Comment` feature will attach to (comments don't exist yet; Module 7 only wrote the spec).
3. Plan: Claude proposes a plan against `docs/specs/threaded-comments/intent.md` (M7's artifact): a new `Comment` entity/repository, `POST/GET /api/posts/{id}/comments`, and comment list + composer components, matching the spec's nesting-depth, pagination, and auth constraints exactly.
4. **Gate**: facilitator reads the plan aloud, approves explicitly in plan mode. No code exists yet.
5. TDD (M8 habit): failing `CommentControllerTest` for create/list, failing RTL test for the comment composer; implement to green, enforcing max nesting depth 1 and 20-per-page pagination as specified.
6. Review: run the review skill/pass established earlier.
7. Deslop: strip generated cruft from the diff.
8. Verify: run the app, post a top-level comment and a reply, confirm a second-level reply is rejected/flattened per the spec, and confirm pagination kicks in past 20 comments.
9. PR: `gh pr create` with the ticket key in the title.

### Hands-on exercise (attendees, on the demo repo)
Attendees pull their own ticket via Rovo MCP for a related but distinct slice (e.g., comment edit/delete, or a comment-count badge on `PostList`), confirm it against Module 7's `intent.md` scope (or write a short addendum if genuinely out of scope), get an explicit gate approval from a partner or instructor before touching code, TDD it, run review + deslop, verify it manually, and open a PR referencing the ticket.

### Definition of done
- Ticket content came from Rovo MCP, not pasted manually.
- Plan cites `intent.md` and was explicitly approved before any edit.
- Tests exist and were written before the implementation they cover.
- Review and deslop passes both ran and left a diff.
- Feature manually verified running (comment posted, reply nesting and pagination checked), not just test-green.
- Implementation matches the constraints in `docs/specs/threaded-comments/intent.md`, not a superset or a different feature.
- PR opened, linked to the ticket key.

## Module 13: Context That Survives (CLAUDE.md Versioning & Auto Memory)

### Why this default
**Default: team knowledge lives in the reviewed, versioned `CLAUDE.md`/rules; personal working context lives in machine-local auto memory — complementary, not interchangeable.**
- Verified against code.claude.com/docs: CLAUDE.md and auto memory are genuinely two different systems, not two names for one thing.
- CLAUDE.md is written by you, versioned in git, shared with the team.
- Auto memory is written by *Claude*, stored per-project at `~/.claude/projects/<project>/memory/` (a `MEMORY.md` index plus one topic file per memory, tagged `user`/`feedback`/`project`/`reference`), machine-local, shared across your worktrees of one repo, never across machines.
- Treat them as interchangeable, and you either commit personal noise to CLAUDE.md or lose team knowledge when someone's laptop is wiped.

### Live demo (facilitator drives)
1. Mid-task, correct Claude on something project-specific ("we use pnpm, not npm, here"). Watch for "Saved N memories."
2. Run `/memory`. Show the file list (CLAUDE.md, CLAUDE.local.md, memory folder), open the new topic file, point out its `type: feedback` and `modified` frontmatter.
3. Open `MEMORY.md`, show it's just an index (loaded, capped at 200 lines/25KB).
4. Contrast: take a learning from M12's review pass (e.g. a convention the reviewer flagged) and add it to CLAUDE.md, but via a normal branch + PR, not a direct edit to main.
5. Run `/context`, confirm both CLAUDE.md and the memory it loaded show under **Memory files**.

### Hands-on exercise (attendees, on the demo repo)
Give Claude one real correction of your own; confirm via `/memory` that it wrote a topic file and you can read it. Then pick one team-worthy fact from your M12 PR and land it in CLAUDE.md through a reviewed PR.

### Definition of done
- At least one auto-memory file exists and was opened/read via `/memory`.
- CLAUDE.md change went through a branch + PR, not a direct commit.
- Attendee can state which of the two owns a given fact and why.

## Module 14: Prove the Skill Works (A Portable Verification Skill)

### Why this default
**Default: every skill ships with a real `skill-creator` eval case before it's "done," plus a generator (and verify script) that emits a portable, Cursor-compatible counterpart.**
- Read directly from the installed plugin: skill-creator's real loop is `evals/evals.json` (prompts + assertions) → spawning a with-skill subagent and a baseline subagent in the same turn → grading each into `grading.json` → `aggregate_benchmark` producing `benchmark.json`/`benchmark.md` (pass rate, time, tokens, mean±stddev) → `generate_review.py` for a side-by-side viewer.
- That's a real, repeatable gate: "done" means this ran, not "it seemed fine." But it only proves the skill inside Claude Code.
- `diagram-design/scripts/verify-docs-sync.py` is the model for what's missing: it enforces that every derived surface stays lexically in sync with one source of truth (SKILL.md's frontmatter + selection table) — command/prompt routing files, four plugin-manifest description copies, README's file tree, a Factory install-command pairing — catching drift like a stale hardcoded count automatically.
- Module 14's generator applies the same "one source, verified derived copies" idea forward: emit an `AGENTS.md` section and a `.cursor/rules/<skill>.mdc` file from the skill, then verify they haven't drifted — the same discipline diagram-design applies to its own four manifest copies, applied to Cursor's real rule format.

### Live demo (facilitator drives)
1. Take the M4 skill; draft 2-3 prompts + assertions into `evals/evals.json`.
2. Spawn with-skill and baseline subagents together; save outputs per skill-creator's workspace layout.
3. Grade both against assertions into `grading.json`.
4. Run `aggregate_benchmark` → show `benchmark.md`.
5. Launch `generate_review.py` and walk the diff.
6. Show `verify-docs-sync.py` failing on a deliberately staled count in diagram-design, then passing clean: the pattern to copy.
7. Write the new generator: read SKILL.md, emit `AGENTS.md` section + `.cursor/rules/<skill>.mdc`; write its paired verify script; break it on purpose, watch it fail, fix it.

### Hands-on exercise (attendees, on the demo repo)
Take your own M4 skill: write `evals/evals.json`, run with-skill vs baseline, grade, aggregate a benchmark. Then build the portability generator + verify script for your skill and confirm it fails on injected drift and passes clean.

### Definition of done
- `evals/evals.json` has real, checkable assertions (not empty).
- `benchmark.json`/`benchmark.md` exists comparing with-skill vs baseline.
- Generator emits both an `AGENTS.md` section and a `.cursor/rules/*.mdc` file from the skill.
- Verify script fails on injected drift, passes on a clean generation.

## Module 15: Ship It From CI (Claude in the Pipeline)

### Why this default
**Default: run Claude Code in CI using the exact same skills/hooks/evals already validated locally — never a CI-only ruleset.**
- A separate CI-only ruleset just means two sources of truth to keep in sync, defeating M14's whole point.
- Verified via the real repo (README + `docs/solutions.md`, pulled with `gh api`): the action is `anthropics/claude-code-action@v1` (MIT-licensed, official, GA at v1.0), and it runs on your own runner.
- The documented PR-review pattern uses `permissions: contents:read / pull-requests:write / id-token:write`, `actions/checkout@v6`, and the action's real inputs `anthropic_api_key`, `prompt`, `claude_args` (e.g. `--allowedTools "mcp__github_inline_comment__create_inline_comment,Bash(gh pr comment:*)"`), plus optional `track_progress: true`.

### Live demo (facilitator drives)
1. From Claude Code terminal (repo admin), run `/install-github-app` once to wire the GitHub App + `ANTHROPIC_API_KEY` secret.
2. Add `.github/workflows/claude-review.yml`: trigger `pull_request: [opened, synchronize]`; the permissions above; checkout; then `anthropics/claude-code-action@v1` with a `prompt` echoing `REPO`/`PR NUMBER` and the review focus, noting the branch is pre-checked-out.
3. Open a small PR, show the Action run in the Actions tab and its posted review comment.
4. Point out: the same block/warn/autofix hooks from M5 fire during the Action's own Claude Code run, and the prompt can require M14's DoD (evals present, verify script clean) before approving.

### Hands-on exercise (attendees, on the demo repo)
Add the workflow to a branch, push a small PR, watch the Action comment on it. Then extend the `prompt` to flag any changed skill missing `evals/evals.json`, wiring CI directly to M14's bar.

### Definition of done
- `.github/workflows/*.yml` present, using `anthropics/claude-code-action@v1` with real inputs (not invented ones).
- A real PR shows an automated Claude review comment.
- The CI prompt enforces the same checks as M5/M14 locally, not a separate list.

## Module 16: Capstone (Ship a Real Plugin)

### Why this default
**Default: the capstone plugin combines Module 5's tiered-hooks pattern with Module 14's single-source-of-truth generator pattern, against a real pain point from the attendee's own team.**
- The bar combines two concrete patterns already built hands-on earlier: the tiered-hooks setup from Module 5 (block / warn-and-teach / silent-autofix, all regression-tested by a `test-hooks.sh`-style harness) plus `diagram-design`'s `verify-docs-sync.py` single-source-of-truth generator.
- No single pattern alone clears both halves, so the capstone must combine both against a real pain point from the attendee's own team, not a toy.

### Live demo (facilitator drives)
Facilitator picks a real pain point from their own team and sketches the skeleton live: `plugin.json`; two skill folders; `hooks/hooks.json` with the same three tiers built in Module 5 (block / warn-and-teach / silent-autofix), each with a `test-hooks.sh`-style regression test; one generator script producing ≥2 derived outputs from a single source (mirroring `verify-docs-sync.py`'s approach) with its own verify script; an `evals/` directory built the M14 way; and a portability artifact (`AGENTS.md`/`.cursor/rules`) generated and verified per M14.

### Hands-on exercise (attendees, on the demo repo or their own)
Attendees build and ship their own plugin against a real pain point from their team's domain, meeting the rubric below.

### Definition of done (capstone rubric)
- ≥2 skills, each documented across Goal/Loop/Context/Usage/Model (M4).
- Tiered hooks (at least one block, one warn-and-teach, one silent-autofix), each covered by a `test-hooks.sh`-style regression test (M5/M16 bar).
- One generator producing ≥2 derived outputs from a single source, with a verify script that fails on injected drift (M14/diagram-design pattern).
- An eval suite: `evals/evals.json` with real assertions, run with-skill vs baseline, benchmark produced (M14).
- A portability artifact (`AGENTS.md`/`.cursor/rules`) generated and verified (M14).
- Plugin installs and runs end-to-end on a real repo.

---

## Sourcing notes (verify before the live session)

This expansion was researched against live docs, changelog entries, and this machine's actually-installed plugins rather than trained-in memory, but Claude Code and its ecosystem move fast. Re-check the following shortly before presenting:

- **`/init`'s multi-phase interactive flow is opt-in**, gated behind `export CLAUDE_CODE_NEW_INIT=1`, not the current default. Whether `.claude/rules/` is itself an offered artifact type in that flow wasn't confirmed; Module 2 routes around this by asking Claude directly for the rule files, which is docs-supported regardless.
- **AGENTS.md native reading requires Claude Code ≥2.1.277.** Module 2 now teaches this as the default day-one pattern (`AGENTS.md` alone, no `CLAUDE.md` stub) rather than as a caveat. It isn't available on all provider setups (Bedrock, Vertex, Foundry, LLM gateways, or telemetry-disabled sessions), where `CLAUDE.md` opening with `@AGENTS.md` remains the documented fallback. Confirm the workshop machines aren't on one of those, and if any are, teach the fallback pattern to that subset instead.
- **Module 4's `feature-dev` comparison is a live claim about that plugin's current files — re-verify before presenting.** Direct file reads of the installed plugin confirm it states Goal and Model explicitly, states Usage only in its README (not the files that run), and never states Loop or Context anywhere.
- **Version gates worth a `claude --version` check on the day**: `/output-style <style>` needs ≥2.1.269, the Concise built-in style needs ≥2.1.237, the VS Code style picker needs ≥2.1.257/2.1.261. Checkpointing/`/rewind` shows no beta label in the docs, but its original release date wasn't independently confirmed.
- **Module 11's "auto-mode classifier" framing is corrected from the index's premise.** Claude Code's docs explicitly deny a model-*selection* auto-classifier; the real "auto mode" governs tool-*permission* approval. The module's justification now contrasts explicit `model:` pinning against drifting aliases, not against a model-picking classifier.
- **Model IDs and pricing are current as of this session, not evergreen.** This document pins `claude-haiku-4-5-20251001`; two independently fetched sources (claude.com/pricing and a cached model-reference skill) show the undated alias `claude-haiku-4-5` for the same tier. Confirm the exact string that resolves correctly via `/model` immediately before the workshop.
- **Atlassian's Rovo MCP page never uses the literal word "GA,"** though it's framed as fully launched with no beta/preview language. Its documented client list is Cursor, VS Code, ChatGPT, and Claude's web app; Claude Code (CLI) isn't named explicitly, but reaches the same OAuth-secured endpoint via the standard `claude mcp add --transport http` + `claude mcp login` mechanism.
- **`impeccable` (Module 6) has no confirmed plugin-marketplace source** on this machine. It's a personal, project-local skill (symlinked from `~/.agents/skills/impeccable`), not something installable via `/plugin install`. Module 6 treats it as a project-local drop-in for this reason.
- **"The AI-Native SDLC Playbook" (Module 7) is real and live.** Confirmed via a direct fetch of `claude.com/blog/the-ai-native-sdlc-playbook` (HTTP 200, published Aug 21 2026), and it does use "intent.md" and the Plan/Design/Build/Test/Deploy/Maintain vocabulary verbatim. It is Anthropic's own blog/playbook article, though, not an enrolled Academy course. Say "Anthropic's own playbook." **Correction, re-verified this revision:** the playbook's own `intent.md` is a lean proto-spec (Problem/Proposed outcome/affected users/constraints/open questions); the detailed sections this module puts inside `intent.md` (data model, API surface, acceptance criteria) belong, per the playbook, to a separate `spec.md` produced one stage later in Design. Module 7 deliberately collapses both into the one `intent.md` artifact and, as of this revision, produces it via `superpowers:brainstorming`'s architectural path (installed in Module 6) rather than a bespoke `AskUserQuestion` interview. This redirects brainstorming's default spec-location output to keep the `intent.md` name, and explicitly requires acceptance-criteria and non-goals sections that brainstorming's stock template doesn't itself mandate. Verified by reading the installed plugin directly: `~/.claude/plugins/cache/claude-plugins-official/superpowers/6.3.0/skills/brainstorming/SKILL.md` and `skills/writing-plans/SKILL.md`.
- **"Deslop" (Module 8) is this workshop's own convention**, not a documented Anthropic or Claude Code term.
- **Demo-repo specifics throughout are illustrative placeholders.** No agent contributing to this expansion had access to the actual demo repo; file paths, class names, and endpoints (e.g. `PostController`, `TaskForm.tsx`, `docs/specs/threaded-comments/intent.md`) should be swapped for the real repo's actual names before presenting. Module 7's threaded-comments example is deliberately carried through to Module 12 for artifact continuity; other modules' smaller illustrative examples don't need to match it.
