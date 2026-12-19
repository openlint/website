---
layout: post
title: "Sourcemeta One now ingests OpenAPI, and OpenLint is on its roadmap"
author: Kin Lane
summary: "Sourcemeta One, the self-hosted JSON Schema registry, can now ingest OpenAPI 3.0, 3.1 and 3.2. Next on its list is OpenLint, for rules at the OpenAPI level alongside its JSON Schema linter."
crumbs:
  - name: blog
    url: /blog/
---

[Sourcemeta One](https://github.com/sourcemeta/one) is a self-hosted JSON Schema registry. It takes the Git repositories where your schemas already live and turns them into a searchable catalog with governance built in. This week [Sourcemeta announced](https://lnkd.in/p/gFF_A6d2) that One can now ingest OpenAPI descriptions as well as schemas.

## What One does with OpenAPI now

- **Versions 3.0, 3.1 and 3.2**, including standalone 3.0 Schema Objects.
- **References in both directions.** An OpenAPI description can reference individual schemas in the registry, and other OpenAPI descriptions.
- **Custom dialects** in 3.1 and 3.2.
- **Most of the operations One already runs on schemas**, such as bundling, linting and search, now work on OpenAPI descriptions too.

## Where OpenLint comes in

Sourcemeta has three things on its "coming soon" list. The first is automatic upgrades for OpenAPI descriptions, to match the automatic upgrades it already does for JSON Schema. The third is proxy and gateway support. The second is an integration with OpenLint, for custom lint checks at the OpenAPI level that complement One's JSON Schema linter.

That split is the right one. A JSON Schema linter checks the shape of the data. An OpenLint ruleset checks the API: how paths are named, whether operations have IDs and descriptions, how errors and pagination look, which security schemes are allowed. Organizations write those rules down as rulesets, and the [OpenLint specification](https://spec.openlint.org) defines the format so those rulesets run the same way in any linter that implements it.

A registry is a natural place to run them. When the schemas and the API descriptions that use them sit in one catalog, the same governance can run over both at the moment they are published, not later in someone's CI pipeline.

## Why this matters for the specification

Every new place that runs OpenLint rulesets makes them more useful. [vacuum already runs them](/blog/2026/12/07/vacuum-runs-openlint-rulesets/). The OpenLint CLI, the [MCP server](https://github.com/openlint/mcp) and the VS Code work run them in a terminal, an agent and an editor. A schema registry would add a fourth place: the catalog itself. The [conformance tests](https://conformance.openlint.org/) are there so each of those places can show it gets the same answers.

We'll share more as the integration takes shape. If you run a registry, a gateway or any other tool that could run OpenLint rulesets, we'd like to hear from you.

## Get involved

- Try Sourcemeta One: [github.com/sourcemeta/one](https://github.com/sourcemeta/one), with a [live sample instance](https://schemas.sourcemeta.com)
- Try OpenLint: `npm install -g openlint`, then `openlint lint your-api.yaml`
- Read and comment on the [specification](https://spec.openlint.org)
- Join [office hours](/meetings/) on Thursdays or the [newsletter](https://usecommune.com/n/openlint)
