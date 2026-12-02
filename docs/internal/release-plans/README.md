# Release plans

This folder holds the specs and implementation plans for each piece of work, which this project calls an effort. A spec says what an effort must deliver and how anyone can check it is done. An implementation plan says how the work will be done.

- `_unassigned/` holds efforts that are not yet scoped into a release.
- A release folder, named `plan_NN_<slug>/`, will hold the efforts scoped into one release. None exists yet.

Each effort has its own folder, named `<effort ID>_<slug>/`, which holds `spec.md` and later `implementation-plan.md`.

## Effort IDs

An effort ID is a series letter, a hyphen, and a zero-padded number, for example `R-01`. The folder name adds a short slug: `R-01_renderer-package-v0-1`. The series letter says which roadmap the effort came from.

Always pair an ID with a short handle in prose, for example "R-01 (renderer package version 0.1)". A bare ID forces the reader to go hunting for what it means.

### The series legend

| Series | Meaning | Where it shows up |
|---|---|---|
| `R-` | An item from the roadmap in the maintainer's strategy brief of 2026-10-17, Section 5, and the direction decisions made on it from 2026-11-23 to 2026-12-01 | `_unassigned/` |

A new series letter is a real addition to the project's vocabulary, so add it to this table before the first effort that uses it.

## Efforts

| Effort | Handle | Depends on | Spec status |
|---|---|---|---|
| [R-01](_unassigned/R-01_renderer-package-v0-1/spec.md) | Renderer package version 0.1 | none | draft |
| [R-02](_unassigned/R-02_agent-skill-and-first-try-test/spec.md) | Agent skill and first-try test | R-01 | draft |
