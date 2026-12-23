---
name: boltzgen
description: Design protein, peptide, or nanobody binders with BoltzGen on Fastfold. Use when the user wants new binder designs against a target structure, a peptide, or a small molecule.
---

# Design binders with BoltzGen

Use the Fastfold MCP server. Sign in once in the browser if the connector is not connected.

## When to use this skill

The user wants new binder designs for a target. This is design, not screening of sequences
they already have.

## Run

1. Call `get_app_guide` with `app_key` `boltzgen`.
2. Save each design-spec YAML, and any structure file it references, with `save_to_library`.
3. Put the library item id and stored file name into the workflow input, using the guide example.
4. Start with `numDesigns` 1 and `budget` 1 to confirm the spec, then scale up if they ask.
5. Call `run_app`, give the `dashboard_url`, then `wait_for_run` and `get_results`.

A design spec lists entities, for example a designed chain `sequence: 120..140` and a fixed
target chain with its sequence. The workflow needs one start job and a connected path to end.

## Reading the result

Results are ranked designs with metrics, plus CIF files as library items. Hand over the
Composer `dashboard_url`.
