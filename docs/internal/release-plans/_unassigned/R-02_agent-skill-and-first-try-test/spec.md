---
id: R-02
title: Agent skill and first-try test
type: spec
status: draft
created: 2026-12-01
updated: 2026-12-01
linked-effort: "Step 2 of the 80/20 plan in the maintainer's private strategy brief of 2026-10-17 (wrap the renderer as an agent skill and test it on a fresh agent)"
linked-plan: null
linked-release: null
ac-count: 7
source-count: 4
requires-human-review: true
spec-dependencies: [R-01]
---

# Spec: Agent skill and first-try test

## Task Summary

**Status:** draft
**Last updated:** 2026-12-01 08:42 (UTC) by plab-spec
**Linked plan:** not yet planned
**Open questions:** 3 (see Open Questions section)
**Revisions:** 0 (see Revisions section)

### Acceptance Criteria Fulfillment

- [ ] **AC-1** - The skill tells the agent to write markdown in the vocabulary and run the renderer, never HTML or CSS
- [ ] **AC-2** - The skill's documentation lists exactly what the validator accepts
- [ ] **AC-3** - A rejected report shows the agent every validator error with its nearest heading
- [ ] **AC-4** - The skill runs the toolchain probe first and stops with install hints when pandoc is missing
- [ ] **AC-5** - The maintainer can invoke the skill in Claude Code and get an HTML report
- [ ] **AC-6** - A written first-try test prompt gives a fresh agent only the skill's documentation
- [ ] **AC-7** - One recorded run of the first-try test gives the date, the model and the error count

### Currently In Progress

None.

---

## Purpose

This effort wraps the version 0.1 renderer from R-01 (renderer package version 0.1) as an agent skill, so the maintainer's work team can ask an agent for a report and get a rendered one [S1]. It then tests whether a fresh agent, given only the skill's documentation, writes source the validator accepts. That test is the first evidence for the strategy brief's assumption that agents can write valid source [S1].

## Scope

### In Scope

- An agent skill that instructs the agent to write the report's markdown and run R-01's renderer [S1, S2].
- Documentation of the vocabulary written for an agent reader [S1].
- Returning validator errors to the agent so that it can fix its source [S2].
- Running the toolchain probe before the first render [S2].
- A first-try test: a prompt for a fresh agent, a scoring method, and at least one recorded run [S1].

### Non-Goals

- **The renderer itself.** R-01 builds it; this effort only calls it.
- **Agent surfaces beyond Claude Code.** Codex, a Claude.ai upload and Cowork wait on R-02's D1 (agent surfaces) [S3].
- **A pass bar for the first-try test.** It waits on R-02's D2 (first-try pass bar), because no source sets one [model-inference].
- **Real reports from the work team.** They are confidential, so every test and example uses invented content [S2].
- **The gallery and the template library.** These are separate efforts after promotion [S4].

## Users / Actors

| Actor | Role | Interaction |
|-------|------|-------------|
| Report-writing agent | Writes the report's markdown and runs the renderer | Follows the skill's instructions and documentation |
| Maintainer | Installs the skill, asks for reports, and runs the first-try test | Invokes the skill in Claude Code |
| Work team member | Asks an agent for a report | Invokes the skill once it is installed on their machine |

## Requirements

1. The skill makes the agent responsible for content only, and code responsible for everything the reader sees [S2].
2. The skill's documentation is complete enough that a fresh agent with nothing else can write valid source, because that is what the first-try test measures [S1].
3. When the validator rejects a report, the agent receives every error, each naming its nearest heading, because the validator collects all problems before rendering [S2].
4. The skill checks the toolchain before rendering, because the renderer depends on pandoc and, for the PDF, on Chromium [S2].
5. The first-try test gives a fresh agent only the documentation, asks it for a new invented report, and counts the validation errors [S1].
6. The test's result is recorded, because only real use can test whether agents write valid source [S1].

## Acceptance Criteria

AC-1: The skill's instructions tell the agent to write the report as markdown in the toolkit's vocabulary and to run R-01's renderer, and they tell it never to write HTML or CSS for the report itself. [S2]

AC-2: Every block, attribute, front-matter key and layout that R-01's validator accepts appears in the skill's documentation, and nothing the validator rejects is documented as allowed. [S1, S2]

AC-3: When the validator rejects the agent's source, the skill shows the agent every error message, each with its nearest heading. [S2]
  Given: the invalid sample from R-01, which produces 13 errors
  When: the agent renders it through the skill
  Then: all 13 messages reach the agent, and no HTML is written

AC-4: Before the first render in a session, the skill runs R-01's toolchain probe, and when pandoc is missing it stops and shows the probe's install hints. [S2]

AC-5: On a machine where R-01's probe passes, the maintainer can invoke the skill in Claude Code, ask for a report, and receive a rendered HTML report. [S1, model-inference]

AC-6: The repository contains a written first-try test prompt that gives a fresh agent only the skill's documentation and asks it for a new report with invented content. [S1]

AC-7: At least one run of the first-try test is recorded, giving the date, the model, and the number of validator errors in the agent's first render. [S1]

## Behavior / Examples

### Example 1: An agent fixes its own source (grounds AC-3)

An agent writes a report with a callout whose `status` is `critical`, which the vocabulary does not allow. The validator rejects the source with a message that names the bad value and the nearest heading. The skill shows that message to the agent, which changes the value to `bad` and renders again. The second render succeeds.

### Example 2: Running the first-try test (grounds AC-6 and AC-7)

The maintainer opens a fresh agent session with no project context. The maintainer pastes the first-try prompt, which includes the skill's documentation and asks for an invented report, such as a vendor comparison for a fictional company. The agent writes the source, and the validator runs once on it. The recorded result reads, for example: "2026-12-10, Claude Opus 5.5, 3 validator errors on first render". The example numbers are illustrative.

## Non-Functional Requirements

| Category | Requirement | Source |
|----------|-------------|--------|
| Confidentiality | Test prompts, examples and recorded runs use invented content only | [S2] |
| Install | The skill states its prerequisites (pandoc 3.1 or later, and Playwright with Chromium for the PDF) before the first render | [S2] |

## Revisions

Append-only. Never silently rewrite a committed AC. To change an AC, mark the original as superseded and add the new one.

| Date | Author | Type | Description |
|------|--------|------|-------------|

## Sources & Evidence

These sources are private to the maintainer, so each entry summarizes the substance this spec relies on.

- **[S1]** The maintainer's strategy brief "Project direction and charter", 2026-10-17, Section 5 - private - class A. Step 2 says to wrap the renderer as an agent skill the work team can call, then give a fresh agent only the documentation, have it write a new invented report, and count the validation errors. The brief names "agents write valid source" as an assumption that only real use can test.
- **[S2]** The pandoc spike's specification, 2026-10-07 - private - class A. The model writes content only and code draws everything else; the validator collects every problem with its nearest heading; the toolchain probe reports pandoc, Playwright and Chromium with install hints; all sample content is invented.
- **[S3]** The maintainer's session log of 2026-11-30 - private - class A. The Cowork check, which would confirm whether the renderer runs in a Cowork sandbox, has been waiting on the maintainer since 2026-10-06.
- **[S4]** The maintainer's direction decisions D7 (gallery) and D8 (template and color scheme library), 2026-11-30 and 2026-12-01 - private - class A. Both place the gallery and the library after the spike is promoted.

### Unverified Claims

- "On a machine where R-01's probe passes, the maintainer can invoke the skill in Claude Code" - appears in AC-5. Claude Code is the maintainer's own working surface; no source names the surfaces the work team uses.
- "A pass bar for the first-try test. It waits on R-02's D2 (first-try pass bar), because no source sets one" - appears in Non-Goals.

### Gaps

- No source says which agent tools the maintainer's work team uses.
- No source says how the work team installs Python tools on their machines.

## Open Questions / Decisions

| ID | Title | Resolution | Status | Updated |
|----|-------|------------|--------|---------|
| D1 | Agent surfaces | (none) | Open | (none) |
| D2 | First-try pass bar | (none) | Open | (none) |
| D3 | Skill name | Option A: `adtpl`, the command's name | Decided | 2026-12-04 |

### D1: Agent surfaces (Open)

**Summary.** Decide which agent tools, beyond Claude Code, the skill must work in for version 0.1.

**Context.** The strategy brief asks for a skill the work team can call, but no source says which tools the team uses. Whether the renderer runs in a Cowork sandbox is still unknown, because the Cowork check has waited since 2026-10-06 [S3]. Codex and a Claude.ai upload are other candidates.

**Desired outcome.** The skill works in whatever tool the work team will actually use first.

**Options / approaches.**

* **Option A:** Claude Code only for version 0.1, with other tools added when someone needs them.
* **Option B:** Claude Code and Codex, which can both run local commands.
* **Option C:** Claude Code, Codex and Cowork, once the Cowork check passes.

**Recommendation.** Option A, then widen it after asking the work team which tool they use. Running the Cowork check first would show whether Option C is even possible.

---

> **Maintainer decision:** _(pending)_
>
> * **Status:** Open
> * **Choice:** (none)
> * **Reasoning:** (none)
> * **Decided by / date:** (none)

### D2: First-try pass bar (Open)

**Summary.** Decide what error count counts as a pass for the first-try test.

**Context.** The strategy brief asks to count the errors but sets no bar. A bar set before any run is a guess.

**Desired outcome.** A bar that tells the maintainer whether the documentation, not the agent, needs work.

**Options / approaches.**

* **Option A:** record the first run without a bar, and set the bar from what it shows.
* **Option B:** set zero errors as the bar now.
* **Option C:** set a small allowance now, such as three or fewer errors, each fixed after one round of validator feedback.

**Recommendation.** Option A. One recorded run turns the bar from a guess into a choice made on evidence.

---

> **Maintainer decision:** _(pending)_
>
> * **Status:** Open
> * **Choice:** (none)
> * **Reasoning:** (none)
> * **Decided by / date:** (none)

### D3: Skill name (Decided)

**Summary.** Choose the skill's name, now that the repository name is settled as `agent-document-templates` (decided 2026-12-01).

**Context.** This is the same problem as R-01's D1 (package and command name). A skill name is what agents and people type, so renaming it later breaks habits and instructions.

**Desired outcome.** One name decision that covers the repository, the package and the skill.

**Options / approaches.**

* **Option A:** decide together with R-01's D1 (package and command name).
* **Option B:** pick a skill name now that does not depend on the repository name.

**Recommendation.** Option A. One decision keeps the three names consistent.

---

> **Maintainer decision:** Decided 2026-12-04 by maintainer
>
> * **Status:** Decided
> * **Choice:** Option A. The skill takes the command name chosen in R-01's D1 (package and command name), which is `adtpl`.
> * **Reasoning:** The maintainer chose the recommendation. One decision keeps the package, the command and the skill names consistent.
> * **Follow-up:** Name the skill after R-01's short command when R-02's skill is built.
> * **Decided by / date:** maintainer / 2026-12-04
