# viva-island-biogeography-sim

[![CI](https://github.com/vivarium-collective/viva-island-biogeography-sim/actions/workflows/ci.yml/badge.svg)](https://github.com/vivarium-collective/viva-island-biogeography-sim/actions/workflows/ci.yml)

The **simulator** for the
[viva-island-biogeography](https://github.com/vivarium-collective/viva-island-biogeography)
research program — extracted into its own repository so studies can pin a
specific simulator version for reproducibility, and so the processes/composites
can be reused independently of the investigation.

It installs as the **`viva_island_biogeography`** package (name unchanged on
purpose, so study `composite:` dotted paths resolve without edits).

A faithful **process-bigraph port** of the archived
[`vivarium-collective/island-biogeography`](https://github.com/vivarium-collective/island-biogeography)
Lotka-Volterra metacommunity model. Each island is a time-stepped `Process`; a
single migration coupler exchanges individuals between islands by distance. An
archipelago is a real composite: *N* island processes + 1 migration coupler.

## What it provides

- **Processes** (`processes.py`, `models_*.py`): `IslandProcess`,
  `MigrationProcess`, `MacArthurWilsonEquilibriumProcess`,
  `NeutralMetacommunityProcess`, `GeneralDynamicModelProcess`,
  `RescueEffectProcess`.
- **Composites** (`composites/`): `island_archipelago`, `island_food_web`,
  `mw_equilibrium`, `microbial_island`, `general_dynamic_model`,
  `rescue_effect`, `neutral_metacommunity`.
- **Evaluators** (`evaluators*.py`): derived-scalar computers that let the
  discovery engine grade behavior tests by code against emitted observables.
- **Visualization** (`viz.py`): plotly figures for the composites.
- **Registry** (`core.py`): `build_core()` registers the types and processes.

## Install

```bash
# compute core only — pulls process-bigraph, numpy, plotly (no framework)
pip install "viva-island-biogeography-sim @ git+https://github.com/vivarium-collective/viva-island-biogeography-sim.git@v0.1.0"

# with the study framework (workbench dashboards, discovery-engine evaluators)
pip install "viva-island-biogeography-sim[workspace] @ git+https://github.com/vivarium-collective/viva-island-biogeography-sim.git@v0.1.0"
```

## Core is framework-free

`import viva_island_biogeography` imports only `process_bigraph`, `numpy`, and
`plotly`. The study framework (`vivarium-workbench`, `viva-discovery-engine`) is
imported **lazily** inside `register()` functions and is provided by the
optional `[workspace]` extra — so the simulator can be installed and run in a
minimal environment.

## Provenance

This repo was extracted from `viva-island-biogeography` with `git filter-repo`
(package + sim tests, full history preserved). The investigation repo depends on
this package pinned by git tag and records the pinned simulator in every
`study.yaml` (`simulator: {package, ref, registry}`), so each run is
reproducible against the exact simulator version.
