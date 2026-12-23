---
name: admet
description: Score molecules on ADMET endpoints with Fastfold. Use when the user asks about absorption, distribution, metabolism, excretion, toxicity, solubility, hERG, BBB, CYP, or wants to compare SMILES side by side.
---

# Score ADMET on Fastfold

Use the Fastfold MCP server. Sign in once in the browser if the connector is not connected.

## When to use this skill

The user has one molecule or a series and wants ADMET or drug-likeness numbers. Do not use
this skill for structure prediction or binding affinity to a named protein.

## Run

1. Call `get_app_guide` with `app_key` `admet`.
2. Pass `smiles` as a list, and optional `names` in the same order.
3. Call `run_app`, give the `dashboard_url`, then `wait_for_run` and `get_results`.

A run usually finishes in a few seconds.

## Reading the result

`result.rows` has one row per molecule. Classification endpoints such as hERG, AMES, DILI,
and BBB are probabilities from 0 to 1. Regression endpoints use their own units. Each
endpoint also has a DrugBank approved percentile; read the direction per endpoint.
