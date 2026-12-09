---
layout: post
title: "We launched OpenLint at apidays Paris"
author: Kin Lane
image: /assets/blog/2026-12-09-apidays-paris-press-conference.jpg
image_alt: "Black and white photo of Kin Lane at the FOST Beat booth at apidays Paris, pointing to a screen during the OpenLint press conference while someone in the foreground films on a handheld camera"
summary: "OpenLint officially launched at apidays Paris, with two press releases, a press conference at the FOST booth on 3 December, and talks from community members across the week. Here's what we announced, where it was covered, and what's next."
crumbs:
  - name: blog
    url: /blog/
---

Last week OpenLint officially launched at [apidays Paris](https://www.apidays.global/events/paris), part of [FOST, the Future of Software Technologies](https://joinfost.io/events/paris), at CNIT Forest from 1 to 3 December. On Thursday 3 December we held a press conference at the FOST Beat booth to walk through the project, the specification and the tools.

## Two announcements

**The launch.** The first release, [OpenLint launches at apidays Paris](https://natlawreview.com/press-releases/openlint-launches-apidays-paris-open-vendor-neutral-standard-api-governance), went out through EIN Presswire on 30 November and was republished by The National Law Review, among others. It covers what the project publishes:

- **The [OpenLint specification](https://spec.openlint.org)**, which defines the ruleset format: how a ruleset declares rules, which parts of a document each rule targets, which functions check them, and what severity each result has. It has numbered MUST and SHOULD requirements, a JSON Schema and conformance tests, so any linter can implement it.
- **The [OpenLint toolbox](https://www.npmjs.com/package/openlint)**, the command-line linter and libraries forked from Spectral, now at 1.3. It runs existing Spectral rulesets unchanged.
- **[conformance.openlint.org](https://conformance.openlint.org/)**, a daily comparison of how six linters handle the specification's tests, and **[performance.openlint.org](https://performance.openlint.org/)**, timing and memory for each release on real API descriptions.
- **[rules.openlint.org](https://rules.openlint.org/)** and **[learn.openlint.org](https://learn.openlint.org/)**, the rules catalog and guides.

**The Dutch government.** The second release, [The Dutch government moves its API standard's tooling to OpenLint](https://www.einnews.com/pr_news/959386263/the-dutch-government-moves-its-api-standard-s-tooling-to-openlint-the-open-successor-to-spectral), went out on 3 December, the morning of the Europe API sessions. [developer.overheid.nl](https://developer.overheid.nl) moved its tooling, including the DON Checker for the national [API Design Rules](https://gitdocumentatie.logius.nl/publicatie/api/adr/), to OpenLint in November, and its rulesets run without changes. Members of that team co-authored the specification, and its lead maintainer, Joost Farla, comes from it.

## OpenLint across the week

OpenLint came up in talks from community members across the event:

- **Matthias Keckl**, "Stop Throwing Away Your Data: Towards Data-Driven API Governance"
- **Miriam Greis**, "API Developer Experience as Strategic Lever"
- **Andrzej Jarzyna**, "Sovereign DevOps-Driven API Governance in Practice: Open Source and Agent-Ready in Hours"
- **Pavel Kornev**, "Your AI Agent Is Only as Good as Your API Description — Ensuring OpenAPI Quality at Enterprise Scale"
- **Dimitri van Hees**, "How API and AI Tools Work Together Across the Netherlands Government"
- and my own three: "You Cannot Bolt Agent Readiness Onto Ungoverned APIs", "Agents Inherit Your Governance, Whether You Meant Them To or Not", and the Europe API keynote, "What Europe's Government APIs Look Like From the Outside-In"

Thank you to everyone who spoke, stopped by the booth, or asked a hard question about rulesets.

## Since the launch

The work didn't stop for Paris:

- [vacuum now runs OpenLint rulesets](/blog/2026/12/07/vacuum-runs-openlint-rulesets/) and reports passing all 254 conformance tests, making it a second implementation of the specification.
- The [OpenLint MCP server](https://github.com/openlint/mcp) reached v0.4.0, published on npm as `@openlint/openlint-mcp`, so agents can lint API descriptions with the same rulesets as the CLI.
- New reviewers are reading the specification closely, with fresh issues on [result ranges](https://github.com/openlint/spec/issues/33) and [JSONPath unions](https://github.com/openlint/spec/issues/34).

## Get involved

- Try it: `npm install -g openlint`, then `openlint lint your-api.yaml`
- Read and comment on the [specification](https://spec.openlint.org)
- Join [office hours](/meetings/) on Thursdays, the [Slack](https://join.slack.com/t/openlintworkspace/shared_invite/zt-4hgoweggz-~h3UNfIyoy~pYUgQ_ivwow), or the [newsletter](https://usecommune.com/n/openlint)
- Fund the work on [Open Collective](https://opencollective.com/openlint)
