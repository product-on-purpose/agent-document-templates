---
id: R-01
title: Renderer package version 0.1
type: spec
status: draft
created: 2026-12-01
updated: 2026-12-01
linked-effort: "Step 2 of the 80/20 plan in the maintainer's private strategy brief of 2026-10-17 (promote the pandoc spike into the repository), with the direction decisions of 2026-11-23 to 2026-12-01"
linked-plan: null
linked-release: null
ac-count: 12
source-count: 7
requires-human-review: true
---

# Spec: Renderer package version 0.1

## Task Summary

**Status:** draft
**Last updated:** 2026-12-01 08:42 (UTC) by plab-spec
**Linked plan:** not yet planned
**Open questions:** 2 (see Open Questions section)
**Revisions:** 0 (see Revisions section)

### Acceptance Criteria Fulfillment

- [ ] **AC-1** - One command renders a report to self-contained HTML and a PDF from tracked files only
- [ ] **AC-2** - Without Chromium, rendering still writes HTML and the checks report the PDF steps as skipped
- [ ] **AC-3** - One source renders in two different kits without being edited
- [ ] **AC-4** - The validator accepts exactly the spike's vocabulary and reports everything else as an error
- [ ] **AC-5** - A featured card spans two grid columns
- [ ] **AC-6** - A table caption carries no number
- [ ] **AC-7** - The PDF contains no contents list
- [ ] **AC-8** - The user guide marks `rail` and `memo` as supported, and `brief` and `wide` as experimental
- [ ] **AC-9** - Every contrast pair lives in one data file, and the default kit still passes 140 of 140
- [ ] **AC-10** - One command runs every check, each self-tested first, with exit codes 0, 1 and 2
- [ ] **AC-11** - The invented samples reproduce the spike's 2026-12-01 baseline
- [ ] **AC-12** - Every tracked sample is invented, and nothing from the confidential work folders is copied

### Currently In Progress

None.

---

## Purpose

This effort moves the pandoc spike's renderer, validator, checks, layouts and invented samples into the repository as version 0.1 of the toolkit. The spike proved the architecture on invented reports: pandoc parses, Python renders, and Chromium prints the PDF [S4, S5]. The strategy brief makes this promotion the next step, because the samples now hold up and the work team needs something packaged to use [S1]. It also unblocks the gallery and the template library, which both come after promotion [S2].

## Scope

### In Scope

- The renderer, the validator, the vocabulary, the four layout stylesheets and the shared stylesheet, moved into tracked files [S1, S4].
- The toolchain probe and the four output checks, each with its self-test, and one command that runs them all [S4, S5].
- Choosing which kit a document renders in, because the gallery and library show one document in several kits [S2, S3].
- The contrast pairs moved from Python code into a data file [S1].
- The spike's four invented samples: the quarterly review, the incident note, the generic report and the invalid sample [S4].
- The five version 0.1 defaults decided in D5 (spike defaults) on 2026-11-23 [S2].
- Fixing the spike's known defect: its check self-tests crash on a machine without Playwright, instead of degrading as the spike's own design asks [S4, S5].
- A user guide for running the renderer and the checks [model-inference].
- The draft theme in `themes/`, `components/`, `examples/` and `scripts/`, which becomes tracked with the renderer. This reverses the earlier choice to keep the theme draft uncommitted, because the samples now hold up [S1].

### Non-Goals

- **The agent skill and the first-try test.** These belong to R-02 (agent skill and first-try test), which depends on this effort.
- **The gallery, the kit generator, the hand-made kits, the explorer page and the fixed gallery pages.** These come after promotion, as decided in D7 (gallery) and D8 (template and color scheme library) [S2].
- **The DESIGN.md export of each kit.** The kit file format decision record schedules it after the tokens port, as separate work [S3].
- **The customizer.** It is step 3 of the strategy brief's plan [S1].
- **New blocks, such as the panel, and new output formats, such as slides, email or Word.** The strategy brief defers both until a real document needs them [S1].
- **Replacing the shared print block's `!important` rules with CSS cascade layers.** The spike notes leave this as an open question, and version 0.1 keeps the working mechanism [S5].
- **Testing in Firefox and Safari.** It is listed as parked in the maintainer's session log of 2026-11-30 [model-inference].
- **Changing any vocabulary behavior beyond the D5 defaults.** Behavior the spike notes recorded as proposals is carried over as it stands [S5].

## Users / Actors

| Actor | Role | Interaction |
|-------|------|-------------|
| Maintainer | Runs the renderer and the checks, and builds kits | Runs the render and check commands from a clone of the repository |
| Report-writing agent | Writes the markdown source in the vocabulary | Its source is validated and rendered; R-02 covers how it calls the renderer |
| Reader | Reads the finished report | Opens the HTML in a browser in light or dark, or reads the PDF |

## Requirements

### Rendering

1. The renderer turns one markdown report into one self-contained HTML file, which inlines the kit's `tokens.css`, the figure stylesheet, the shared stylesheet and the chosen layout's stylesheet [S4].
2. Pandoc parses the source into its JSON syntax tree, and Python does all the rendering; pandoc's own HTML writer is never used [S4].
3. The renderer accepts pandoc 3.1 or later, checks that the syntax tree's API version starts with 1.23, and fails with a clear message otherwise [S4].
4. Heading and figure ids are made in Python, so they are identical across pandoc versions [S4].
5. The renderer prints the HTML to a Letter-size PDF through Chromium, and it skips the PDF with a warning when no browser launches [S4].
6. A document can render in any kit that passes the kit checks, so one source can be shown in several kits [S2, S3].

### Vocabulary and defaults

7. The vocabulary is the spike's: required `title` front matter, optional `subtitle`, `date`, `author` and `layout`, numbered level 2 and 3 headings, `.unlisted` headings, callouts, inline status markers, figures, card grids, cards and the takeaways block, plus standard markdown [S4, S5].
8. The validator collects every problem before rendering and names the nearest heading in each message, because pandoc's syntax tree carries no line numbers [S4].
9. A featured card spans two columns, tables are unnumbered, the PDF has no contents list, images and footnotes are rejected, and raw HTML is banned [S2].
10. Raw HTML includes bare `<div>` and `<span>` tags, which pandoc otherwise turns into unmarked containers that would slip past the validator [S5].
11. `rail` and `memo` are supported layouts, and `brief` and `wide` are experimental [S2].

### Checks

12. Every check proves itself on a known-bad and a known-good input before it runs, and a check that cannot prove itself reports "broken" [S4].
13. The checks are the toolchain probe, leftover markup, raw colors, the validator negative test and PDF ink density [S4].
14. The contrast floor's required pairs live in one data file, which the contrast checker reads, so that the planned customizer can read the same file [S1].

## Acceptance Criteria

AC-1: From a fresh clone, one documented command renders a sample report to a self-contained HTML file and a PDF, reading no file outside the tracked repository and the installed toolchain. [S1, S4]
  Given: a clone with pandoc 3.1 or later, Playwright and its bundled Chromium installed
  When: the maintainer runs the documented render command on the invented quarterly review
  Then: an HTML file and a PDF are written, and the HTML loads no external stylesheet, script or image

AC-2: On a machine where Chromium cannot launch, rendering writes the HTML, prints a warning that the PDF was skipped, and the check command reports the PDF checks as skipped rather than ending in a traceback. [S4, S5]
  Given: a clone where Playwright is not installed
  When: the maintainer runs the render command and then the check command
  Then: the HTML exists, both commands print a skip warning for the PDF steps, and neither prints a Python traceback

AC-3: The same source file renders in two different kit folders without being edited, and each HTML file inlines its own kit's `tokens.css`. [S2, S3]

AC-4: The validator accepts every block, attribute and front-matter key listed in requirement 7, and it reports each of the following as an error: an unknown class or attribute, an unknown attribute value, raw HTML including a bare `<div>` or `<span>`, a level 1 heading in the body, an unknown front-matter key, an image, a footnote, and a figure whose file is missing. [S2, S4, S5]

AC-5: In the invented generic report's rendered HTML, the featured card spans two grid columns. [S2]

AC-6: In the invented generic report's rendered HTML, the table caption carries no number. [S2]

AC-7: The invented generic report's PDF contains no contents list. [S2]

AC-8: The user guide lists `rail` and `memo` as supported layouts, and `brief` and `wide` as experimental. [S2]

AC-9: Every pair the contrast checker tests comes from one data file, and the checker's result on the default kit is 140 of 140 passing, as before the move. [S1, S6]

AC-10: One documented command runs every check after its self-test, and it exits 0 when all pass, 1 when a check fails, and 2 when a self-test is broken. [S4, S5]

AC-11: On the invented samples, the check command reproduces the spike's baseline of 2026-12-01: every check passes, the quarterly review PDF has 6 pages, the generic report PDF has 4 pages in each of the four layouts, and the invalid sample is rejected with 13 errors. [S7]

AC-12: Every sample file in the tracked repository is either one of the spike's four invented samples or a new invented sample, and no file from the maintainer's confidential work folders is copied into a tracked path. [S4]

## Behavior / Examples

### Example 1: Rendering one report in two kits (grounds AC-3)

The maintainer renders the invented generic report twice: once with the default kit, and once with a second kit folder made by copying the default and changing its colors. The source file is the same both times. The two HTML files differ only in the inlined `tokens.css`, so the second report shows the second kit's colors. This is the operation the gallery and the library repeat for every kit [S2].

### Example 2: A machine without Chromium (grounds AC-2)

A team member installs pandoc but not Playwright. Rendering still produces the HTML report, which is the format most readers open. The render command says the PDF was skipped and how to install Chromium. The check command runs the HTML checks, reports the PDF checks as skipped, and does not crash. The spike instead crashes at its self-test stage in this case, which its notes record as a known limitation [S5].

### Example 3: Checking the parity baseline (grounds AC-11)

The spike's `run_all.py` was re-run on 2026-12-01, after the kit file format port changed one comment line in `tokens.css`. Every check passed, with the same page counts and error count as the spike's October notes [S5, S7]. If version 0.1 changes print styling on purpose, the page counts may change; that change needs a revision entry in this spec, not a silent update to AC-11.

## Non-Functional Requirements

| Category | Requirement | Source |
|----------|-------------|--------|
| Accessibility | Every kit used by the renderer meets the contrast floor: 4.5:1 for text pairs and 3:1 for meaningful graphics, in light and dark | [S6] |
| Determinism | The same source, kit and layout render the same HTML on any pandoc from 3.1 onward, because ids are made in Python | [S4] |
| Theming | Rendered HTML and the stylesheets contain no raw color values outside the inlined `tokens.css` | [S4] |
| Confidentiality | Samples, examples and fixtures use invented companies, systems and numbers only | [S4] |
| Process | The first commit of the promoted code waits for the maintainer's yes | [S1] |

## Revisions

Append-only. Never silently rewrite a committed AC. To change an AC, mark the original as superseded and add the new one.

| Date | Author | Type | Description |
|------|--------|------|-------------|

## Sources & Evidence

These sources are private to the maintainer, except S3 and S6, so each entry summarizes the substance this spec relies on.

- **[S1]** The maintainer's strategy brief "Project direction and charter", 2026-10-17, Section 5 - private - class A. Step 2 says to move the renderer, validator, checks, layouts and invented samples into a package, move the contrast pairs into a data file, and wrap the renderer as an agent skill; it also says the maintainer is asked before the first commit. The section defers new blocks and new output formats until a real document needs them.
- **[S2]** The maintainer's direction decisions, 2026-11-23 to 2026-12-01, recorded in the brief's Section 7 and a private walk record - private - class A. D5 (spike defaults) accepts the spike's five defaults, with `rail` and `memo` supported and `brief` and `wide` experimental. D7 (gallery) puts the gallery after promotion, showing invented samples in several kits. D8 (template and color scheme library) adds a kit generator, hand-made kits, shape-based samples, an explorer page and fixed pages, after promotion.
- **[S3]** Kit file format decision record - `docs/internal/decisions/0001-kit-file-format.md` - class A. Kits use the W3C design-tokens format with light and dark sets, and a DESIGN.md export follows the port.
- **[S4]** The pandoc spike's specification and its layouts addendum, 2026-10-07 and 2026-10-08 - private - class A. They define the architecture, the vocabulary, the validator, the five checks with self-tests, the four layouts and the invented samples, and they require all sample content to be invented.
- **[S5]** The pandoc spike's notes, 2026-10-07 to 2026-10-09 - private - class A. They record every check result, the bare `<div>` and `<span>` bypass and its fix, the proposals the spike made, the open question about the print block's `!important` rules, and the known defect that the check self-tests crash without Playwright.
- **[S6]** Theme guide - `themes/README.md` - class A. It defines the contrast floor and the kit files.
- **[S7]** Re-run of the spike's `run_all.py` on 2026-12-01 by the agent writing this spec - private output - class A. Exit 0; quarterly review 6 pages; generic report 4 pages in each layout; invalid sample rejected with 13 errors.

### Unverified Claims

- "A user guide for running the renderer and the checks" - appears in Scope. No source asks for a guide by name, but AC-1, AC-8 and AC-10 need a documented command.
- "Testing in Firefox and Safari. It is listed as parked in the maintainer's session log of 2026-11-30" - appears in Non-Goals. The parking is recorded in a session log, not in a decision document.

### Gaps

- The spike has only run under pandoc 3.8.2.1, although its specification names 3.1.3 as another version in use. The determinism requirement rests on the spike's design, not on a run under an older pandoc.
- No source says which Python version the package must support. The spike ran on Python 3.12.

## Open Questions / Decisions

| ID | Title | Resolution | Status | Updated |
|----|-------|------------|--------|---------|
| D1 | Package and command name | Option B: package `agent_document_templates`, command `adtpl` | Decided | 2026-12-04 |
| D2 | How experimental layouts are signalled | (none) | Open | (none) |

### D1: Package and command name (Decided)

**Summary.** Choose the name of the Python package and its commands, now that the repository name is settled.

**Context.** On 2026-12-01 the maintainer settled the repository name as `agent-document-templates`, after a collision search found it free on GitHub, npm and PyPI. The GitHub rename itself still waits on the maintainer's yes. The package name and the command name do not have to match the repository name. A package name is harder to change once anyone else installs it, and people type the command many times a day.

**Desired outcome.** A package name that never needs renaming, and a command short enough to type often.

**Options / approaches.**

* **Option A:** use the full name for both: the package `agent_document_templates` and the command `agent-document-templates`. They match exactly, but the command is long to type.
* **Option B:** use the full name for the package and a short command, chosen after its own collision check. Many projects pair a descriptive name with a short command.
* **Option C:** use a short name for both the package and the command.

**Recommendation.** Option B. The package name stays descriptive for people who install it, and the command stays quick to type.

---

> **Maintainer decision:** Decided 2026-12-04 by maintainer
>
> * **Status:** Decided
> * **Choice:** Option B. The package is `agent_document_templates`, and the command is `adtpl`.
> * **Reasoning:** The maintainer chose the recommendation. The package name stays descriptive for people who install it, and the command stays quick to type. On 2026-12-04, `adtpl` was free on PyPI and npm, and no GitHub repository had that exact name; `adt` was taken on both registries. In the maintainer's words: "adtpl it is".
> * **Follow-up:** Build the package under both names in R-01's package work.
> * **Decided by / date:** maintainer / 2026-12-04

### D2: How experimental layouts are signalled (Open)

**Summary.** Decide whether `brief` and `wide` are marked experimental only in the user guide, or also when someone renders with them.

**Context.** D5 (spike defaults) made `brief` and `wide` experimental but did not say how a user learns that. AC-8 covers the user guide. An agent that reads only the vocabulary, as in R-02's first-try test, may never see the guide.

**Desired outcome.** Anyone who picks an experimental layout knows it may change, without the layout being blocked.

**Options / approaches.**

* **Option A:** the user guide only. It is the least work, but an agent may not see it.
* **Option B:** the user guide, plus a one-line warning each time a document renders with `brief` or `wide`. Both people and agents see it, at the cost of a little output noise.

**Recommendation.** Option B. The warning reaches the agent at the moment it chooses the layout, and the warning is easy to remove once a layout becomes supported.

---

> **Maintainer decision:** _(pending)_
>
> * **Status:** Open
> * **Choice:** (none)
> * **Reasoning:** (none)
> * **Decided by / date:** (none)
