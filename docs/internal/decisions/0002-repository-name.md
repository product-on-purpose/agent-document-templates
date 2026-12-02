---
status: accepted
date: 2026-12-01
decision-makers: jprisant
---

# The repository is renamed `agent-document-templates`

## Context and Problem Statement

The repository started as `agent-reports-toolkit`, and its early planning documents spell it `agent-report-toolkit`. The scope has since grown beyond reports. It now covers brand kits, a customizer, and a library of templates and color schemes. On 2026-11-23 the maintainer provisionally chose `agent-docs-toolkit`, pending a check for name collisions. That check, run on 2026-12-01, showed that "agent docs" already means something else to most readers. The repository is public, but no package or release exists under the old name, so renaming now costs little.

## Decision Drivers

* The name should say that agents write documents, and that the toolkit makes those documents look consistent.
* The name should not read as a phrase that already means something else.
* The name should be free on GitHub, npm and PyPI.
* People should be able to find the project by searching for what it does.

## Considered Options

* Keep `agent-reports-toolkit`.
* `agent-docs-toolkit`, the provisional choice of 2026-11-23.
* `agent-house-style`.
* `agent-templates-toolkit`.
* `agent-document-templates-toolkit`.
* `agent-document-templates`.

## Decision Outcome

Chosen option: `agent-document-templates`. The word "document" makes the agent the writer, and the word "templates" names the template and color scheme library the maintainer decided on 2026-12-01. On 2026-12-01 the name was free on GitHub, npm and PyPI.

The package name, the command name and the agent skill name are separate decisions, and they do not have to match the repository name. They are open in the specs for R-01 (renderer package version 0.1) and R-02 (agent skill and first-try test).

### Consequences

* Good, because the name says what the toolkit produces rather than how it works.
* Good, because a long, descriptive repository name helps search, and a short command can still be chosen for typing.
* Bad, because the name drops the `-toolkit` ending, so it no longer parallels `agent-skills-toolkit`.
* Bad, because the name stresses templates, while the renderer and validator are what keep documents consistent. The repository description has to carry that point.
* Neutral, because GitHub redirects the old URL after a rename. The local folder and the agent session stores still have to be moved by hand.

## Pros and Cons of the Options

### Keep `agent-reports-toolkit`

* Good, because it costs nothing and parallels `agent-skills-toolkit`.
* Bad, because kits, the customizer and the template library are not reports.

### `agent-docs-toolkit`

* Good, because it widens the scope and keeps the `-toolkit` ending.
* Bad, because "agent docs" usually means documentation written for agents to read. The npm package `agent-docs`, the PyPI package `agentdocs`, the agent-docs-spec repository and GitBook's Docs AI Toolkit all use that meaning.

### `agent-house-style`

* Good, because it was free everywhere and matched the charter sentence.
* Bad, because the maintainer did not like it.

### `agent-templates-toolkit`

* Good, because it was free on GitHub, npm and PyPI.
* Bad, because "agent templates" usually means starter templates for building agents, such as Vercel's `open-agents` and LangChain's ReAct agent template. The shorter name `agent-templates` is already taken on npm.

### `agent-document-templates-toolkit`

* Good, because it was free everywhere and kept the `-toolkit` ending.
* Bad, because "templates" and "toolkit" both describe a collection, so the name says that twice.

## More Information

The collision searches ran on 2026-12-01. They checked the npm and PyPI registries for each exact name, read the top five GitHub repository search results, and ran a web search for `agent-docs-toolkit` and `agent-house-style`. They were not trademark searches.
