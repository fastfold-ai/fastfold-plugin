---
name: evolla
description: Ask a natural-language question about a protein structure with Evolla on Fastfold. Use when the user wants a description of what a structure is or does, from the PDB, UniProt, a library file, or a finished fold job.
---

# Ask Evolla about a structure

Use the Fastfold MCP server. Sign in once in the browser if the connector is not connected.

## When to use this skill

The user wants a natural-language answer about a protein structure. This does not replace
folding or design.

## Run

1. Call `get_app_guide` with `app_key` `evolla`.
2. Set `targetSource` to `pdb`, `uniprot`, `library`, or `sequence`, and pass the matching id.
3. For a finished fold job, read the job run id, the protein sequence id, and the CIF URL
   from `get_results` first.
4. Call `run_app`, give the `dashboard_url`, then `wait_for_run` and `get_results`.

## Reading the result

The answer is in `result.answer`. The question is echoed in `result.question`. Hand over
the `dashboard_url`.
