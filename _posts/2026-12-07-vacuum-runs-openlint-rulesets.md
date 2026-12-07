---
layout: post
title: "vacuum now runs OpenLint rulesets"
author: Kin Lane
image: /assets/blog/2026-12-07-vacuum-openlint.jpg
image_alt: "A stack of rule bars between two different engines, a node network and a compact canister, with one mint-green squiggle running through both and resolving into a check mark"
summary: "vacuum, the Go API linter, has an --openlint mode that runs OpenLint rulesets and ships the openlint:openapi rules built in. It passes all 254 conformance tests for the OpenLint v1 draft. That makes it the second linter to implement the specification."
crumbs:
  - name: blog
    url: /blog/
---

[vacuum](https://quobix.com/vacuum/), Dave Shanley's API linter written in Go, can now run OpenLint rulesets. Since [v0.40.0](https://github.com/daveshanley/vacuum/releases/tag/v0.40.0), released 12 November, it has an OpenLint mode, documented on its [OpenLint compatibility page](https://quobix.com/vacuum/openlint/). This is what the [specification](https://spec.openlint.org) is for: one ruleset format that any linter, in any language, can implement and give the same results with.

## How it works

Add `--openlint` and pass your ruleset with `-r`:

```
vacuum lint api.yaml --openlint -r rules.yaml
```

The flag works with vacuum's `lint`, `report`, `spectral-report`, `html-report`, `dashboard` and `language-server` commands. Without it, vacuum runs its own native rules as before.

vacuum also ships the `openlint:openapi` ruleset built in, so it works offline, with no Node.js or package download:

```yaml
extends: ["openlint:openapi"]        # the 43 recommended rules
# extends: [[openlint:openapi, all]]  # all 48 rules
```

Your own rules work too, including custom JavaScript functions through `functions` and `functionsDir`.

## Following the specification, not just the code

OpenLint mode follows the specification's behaviour where it differs from vacuum's native mode. Empty objects and arrays count as truthy. String lengths are measured in UTF-16 code units. Schema validation defaults to JSON Schema draft 7. Overrides apply per file. Results use zero-based source ranges, and findings inside resolved references point at the definition they came from.

vacuum reports passing **254 of 254** conformance tests for the [OpenLint v1 draft](https://github.com/openlint/spec/tree/066003d95e23656a0525d8da96d925d1d6c86ea4), and runs the suite on every pull request and main build, so a mismatch fails its build. You can see how each linter handles the specification's tests at [conformance.openlint.org](https://conformance.openlint.org/).

## Things to know

- OpenLint mode needs an explicit ruleset. It doesn't load vacuum's recommended rules or download rules for you.
- Autofix uses native mode, so don't combine `--openlint` with `--fix`.
- The specification is still a draft, and vacuum pins the revision it tests against.

## Why it matters

A ruleset is only portable if more than one tool runs it the same way. With vacuum, a team can write its rules once and run them in the OpenLint CLI from Node.js, or in vacuum as a single Go binary. Our [performance benchmarks](https://performance.openlint.org/) show vacuum is also fast on large API descriptions.

Thank you to Dave for the work, and for testing against the conformance suite from the start. If you maintain a linter and want to implement OpenLint, the [specification](https://spec.openlint.org) and its tests are open, and we'd like to hear from you at [office hours](/meetings/) or on [GitHub](https://github.com/openlint/spec).
