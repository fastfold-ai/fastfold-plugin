---
name: openmmdl
description: Run all-atom protein-ligand molecular dynamics with OpenMMDL on Fastfold. Use when the user has a PDB or CIF topology and optional ligand files and wants a simulation plus interaction analysis.
---

# Run OpenMMDL on Fastfold

Use the Fastfold MCP server. Sign in once in the browser if the connector is not connected.

## When to use this skill

The user has a topology file and wants all-atom dynamics, optionally with ligands. Use
OpenMM instead for coarse-grained CALVADOS dynamics of a protein alone.

## Run

1. Call `get_app_guide` with `app_key` `openmmdl`.
2. Save the topology, and any ligand files, with `save_to_library`.
3. Pass each file as `{libraryItemId, fileName}` using the stored file name.
4. Call `run_app`, give the `dashboard_url`, then `wait_for_run` and `get_results`.

## Reading the result

Return the analysis and trajectory links from `get_results`, and the `dashboard_url`.
The account has a maximum simulation length.
