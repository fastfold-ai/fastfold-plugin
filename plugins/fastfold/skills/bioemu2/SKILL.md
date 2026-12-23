---
name: bioemu2
description: Sample a protein's equilibrium ensemble with BioEmu2 on Fastfold. Use when the user asks how flexible a protein is, wants several conformations, or asks about RMSD, radius of gyration, or RMSF. Not for kinetics or a trajectory.
---

# Sample a BioEmu2 ensemble on Fastfold

Use the Fastfold MCP server. Sign in once in the browser if the connector is not connected.

## When to use this skill

The user wants the range of shapes a protein takes at rest. The samples are independent
draws, not a trajectory. Do not read a rate, a timescale, or a free-energy landscape from them.

## Run

1. Call `get_app_guide` with `app_key` `bioemu2`.
2. Send either a 4-character `pdb_id` or a `system` of the person's own molecules, not both.
3. A ligand entity carries exactly one of `ccd_code`, `smiles`, or `inchi`.
4. Call `run_app`, give the `dashboard_url`, then `wait_for_run` and `get_results`.

## Reading the result

Report ensemble RMSD, radius of gyration, and per-residue RMSF from `result.ensemble`.
Hand over the `dashboard_url` and the topology and trajectory files.
