---
name: openmm
description: Run coarse-grained CALVADOS molecular dynamics with OpenMM on Fastfold. Use when the user wants a dynamics run on a folded protein or a disordered region, from a finished fold job or from PDB and PAE files.
---

# Run OpenMM dynamics on Fastfold

Use the Fastfold MCP server. Sign in once in the browser if the connector is not connected.

## When to use this skill

The user wants a molecular dynamics trajectory. Prefer a finished fold job when one exists.
Use BioEmu2 instead when they want an equilibrium ensemble, not a trajectory.

## Run

1. Call `get_app_guide` with `app_key` `openmm`.
2. From a fold job, read `jobRunId` and the protein sequence id from `get_results`. The
   structure and PAE are attached for you. Leave `files` as `{}`.
3. From the person's own files, save each one with `save_to_library` and pass its id and
   stored file name.
4. Call `run_app`, give the `dashboard_url`, then `wait_for_run` and `get_results`.

Metrics and plots can appear a little after the run reports done. If they are missing,
wait and call `get_results` again.

## Reading the result

Metrics, plots, and the trajectory are on the last task. Hand over the OpenMM
`dashboard_url`. Longer `sim_length_ns` costs more, and the account has a maximum length.
