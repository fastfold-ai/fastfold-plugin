---
name: fold
description: Predict a 3D structure with a Fastfold fold model. Use when the user wants to fold a protein, RNA, DNA, or complex, score binding affinity, or compare Boltz-2, OpenFold 3, Chai-1, ESMFold2, AlphaFold 2, and the other fold apps.
---

# Fold a structure on Fastfold

Use the Fastfold MCP server. Sign in once in the browser if the connector is not connected.

## When to use this skill

- The user wants a structure from one or more sequences.
- The user names a fold model, or asks which fold model to use.
- The user wants affinity to a ligand. Prefer Boltz-2, or Nesso-1 when they want affinity only.

Do not use this skill for binder design, ADMET, codon scoring, or molecular dynamics.

## Run

1. Call `list_apps` and pick a fold `app_key`. If the user does not name a model, use `boltz-2`.
2. Call `get_app_guide` for that `app_key`. Copy the shape of an example.
3. Call `run_app` with that input. Give the person the `run_id` and `dashboard_url` at once.
4. Call `wait_for_run`, then `get_results`.

Fold apps include `boltz-2`, `boltz-1`, `openfold-3`, `chai-1`, `intellifold`, `mol1`,
`esmfold2`, `nesso`, `alphafold-2`, `simple-fold`, `simple-fold-2`, and `esm-1b`.

## Reading the result

`get_results` returns the structure file URL, mean pLDDT, and metrics when the model writes
them. Mean pLDDT is 0 to 100. Higher is more confident. Always hand over the `dashboard_url`.

Leave `isPublic` false unless the person asks to share the run.
