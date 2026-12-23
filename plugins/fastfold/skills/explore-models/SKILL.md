---
name: explore-models
description: Explore Fastfold models and run the one that fits. Use when the user wants a protein structure, a binder design, molecular dynamics, ADMET, codon scoring, a cell-response prediction, a structure question, or help choosing among Fastfold apps.
---

# Explore Fastfold models

Fastfold runs biology models in the cloud. You reach them through the Fastfold MCP server
(`https://mcp.fastfold.ai`). The person approves that server once in the browser.

## When the server is not connected

Ask the person to sign in to the Fastfold connector. They choose a workspace in the browser
and click Allow. Then call `whoami` to confirm the connection.

Do not create an API key by hand, do not install a package to sign in, and do not download
a script and pipe it into a shell. Other ways to connect are at
https://docs.fastfold.ai/agents/mcp.

## Running something

1. Call `list_apps`.
2. Call `get_app_guide` for the app that fits. Use one of its examples as the shape of the input.
3. Call `run_app`. It returns at once with a `run_id` and a `dashboard_url`.
4. Call `wait_for_run` until it reports done, then `get_results`.

Always give the person the `dashboard_url`. That page is the 3D view. Runs spend credits
from the workspace they chose. Runs are private. Make one public only when they ask to share it.

If `list_apps` does not include an app, the account does not have access to it yet. Say so
and point them at https://fastfold.ai/apps. Do not invent inputs that the guide does not show.

## Choosing an app

- A structure from a sequence, with or without ligands: a fold model. Boltz-2 when they also
  want affinity to a ligand. Use the `fold` skill.
- A designed binder: BoltzGen. Use the `boltzgen` skill.
- A new sequence from a description: DeNovo-Pinal. Use the `denovo-pinal` skill.
- How a structure moves: OpenMM, or BioEmu2 for an equilibrium ensemble.
- All-atom protein-ligand dynamics: OpenMMDL.
- Drug-like properties of a molecule: ADMET.
- Codon variants: CodonFM. A gene-expression response: CellGemma.
- A question about a structure: Evolla.

`get_app_guide` is the source for inputs, cost, and what the result fields mean.
