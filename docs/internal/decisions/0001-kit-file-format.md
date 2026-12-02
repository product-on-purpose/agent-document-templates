---
status: accepted
date: 2026-11-30
decision-makers: jprisant
---

# Kit files use the W3C design-tokens syntax, with a DESIGN.md export

## Context and Problem Statement

A kit is the one data file that holds a brand's color roles in light and dark, its type, and its spacing. The renderer, the checks, and the planned customizer all read it, so its format is the interface every other part of the toolkit depends on. The first draft used a home-grown JSON shape. The question was whether to keep that shape or move to a published format before any outside kit exists, and separately how to relate to Google's DESIGN.md format, which coding agents are starting to read.

## Decision Drivers

* Designers should be able to bring tokens from tools they already use, such as Figma variables or Tokens Studio.
* The format should not need a breaking change after the first outside kit exists.
* The toolkit keeps its own role names, its diagram color roles, its print rules, and its contrast floor, whatever the file syntax.
* Agents should be able to find and read a kit's design intent in a format they already know.

## Considered Options

* Keep the home-grown `tokens.json` shape.
* Move the kit onto the W3C Design Tokens Community Group format (2025.10), with light and dark as two token sets.
* Keep the home-grown shape as the source, and export to the design-tokens format and to brand.yml.
* Make DESIGN.md the source, and use its own CLI to export the design-tokens format.

## Decision Outcome

Chosen option: "Move the kit onto the W3C Design Tokens Community Group format", because changing the format is cheapest now, and it lets designers start from tokens they already keep. The toolkit's role names and contrast floor stay the toolkit's own; the published format fixes only the file syntax.

The kit also gets a DESIGN.md export, checked with the DESIGN.md linter. The design-tokens file stays the single source of truth, and DESIGN.md is generated from it.

### Consequences

* Good, because tools that read the design-tokens format, such as Style Dictionary 4, Tokens Studio and Terrazzo, can read or produce kits without a custom converter.
* Good, because a generated DESIGN.md gives coding agents a familiar description of each kit and a second contrast lint.
* Bad, because `scripts/tokens_lib.py` and `themes/default/tokens.json` must be ported, and the generated CSS must be re-verified byte for byte.
* Bad, because light and dark values rely on two token sets; the companion resolver module is newer, and the toolkit must not depend on it.
* Neutral, because DESIGN.md is in alpha and may change, so the export may need updates; it is never the source, so a change cannot break existing kits.

### Confirmation

The port is confirmed when `scripts/build_tokens.py` regenerates `themes/default/tokens.css` unchanged from the ported kit, and `scripts/check_contrast.py` still passes every check. The export is confirmed when the generated DESIGN.md passes the DESIGN.md linter.

## Pros and Cons of the Options

### Keep the home-grown shape

* Good, because it costs nothing now.
* Bad, because every design tool needs a custom converter, and a later change breaks outside kits.

### Design-tokens syntax as the source

* Good, because it is a published, stable format with tool support.
* Bad, because it is a community report rather than a W3C standard, and tool handling of separate light and dark sets is untested here.

### Home-grown source with exports

* Good, because nothing existing changes.
* Bad, because tokens can go out but a designer's tokens cannot come in.

### DESIGN.md as the source

* Good, because its linter and its export to the design-tokens format already exist, and agents recognize the file.
* Bad, because it is in alpha and covers application interfaces only, with nothing on print, PDF output, or diagram color roles, so the toolkit's own rules would have to live outside it.

## More Information

The maintainer chose the design-tokens syntax on 2026-11-23 and the DESIGN.md direction on 2026-11-30, during a walk of the project's direction decisions. The format references are the Design Tokens Community Group format 2025.10 and the google-labs-code/design.md specification.
