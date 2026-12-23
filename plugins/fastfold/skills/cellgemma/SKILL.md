---
name: cellgemma
description: Predict how a cell's gene expression changes after a drug, CRISPR knockdown, cytokine, or clinical treatment with CellGemma on Fastfold. Use when the user asks what a perturbation does to gene expression.
---

# Predict a cell response with CellGemma

Use the Fastfold MCP server. Sign in once in the browser if the connector is not connected.

## When to use this skill

The user wants the predicted transcriptional response to a perturbation, from a bundled
control cell or from their own expression profile.

## Run

1. Call `get_app_guide` with `app_key` `cellgemma`.
2. Set `intervention` to `small_molecule`, `crispr`, `cytokine`, or `clinical`, and fill the
   fields that intervention requires.
3. Use a bundled `dataset` or the person's own `source_genes` and `source_expression`.
4. When using a decoder, use the decoder with the same name as the dataset.
5. Call `run_app`, give the `dashboard_url`, then `wait_for_run` and `get_results`.

## Reading the result

Report the ranked genes in `result.up` and `result.down`. With a decoder, per-gene values
are in `result.expression.genes`. Expression values are log1p-normalized. `change` is
predicted minus control.
