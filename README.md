# Last-mile Routing Template

Marketplace template repository for Ordo.

This repository contains both:

- `ordo-template.json`
  Single-file marketplace manifest used by Ordo's GitHub installer.
- `template/`
  Source template in the same multi-file layout used by built-in platform templates.

## Repository Metadata

- Template ID: `last-mile-routing`
- Difficulty: `intermediate`
- Icon: `truck`
- Marketplace topic: `ordo-template`

## What This Template Does

This template models a last-mile dispatch routing decision for logistics teams.

It evaluates:

- distance and delivery time window
- urban vs rural service zone
- cold-chain and hazardous handling requirements
- traffic pressure
- remaining driver shift time
- current vehicle capacity utilization

Decision outcomes:

- expedited cold-chain route
- urban expedited route
- long-haul route
- standard route
- manual review hold

## Files

Root marketplace entry:

- `ordo-template.json`

Raw source template:

- `template/meta.json`
- `template/facts.json`
- `template/concepts.json`
- `template/ruleset.json`
- `template/samples.json`
- `template/contract.json`
- `template/tests.json`
- `template/i18n/en.json`
- `template/i18n/zh-CN.json`
- `template/i18n/zh-TW.json`

## Install In Ordo

1. Open Marketplace or the `GitHub` tab inside `Start from Template`.
2. Search for this repository or search by topic `ordo-template`.
3. Install it into an organization as a new project.

## Notes

- The marketplace installer reads `ordo-template.json` from the repository root.
- The `template/` directory is included so the repository stays auditable and reusable outside the marketplace flow.
