---
name: denovo-pinal
description: Design a new protein sequence from a plain-language description with DeNovo-Pinal on Fastfold. Use when the user describes the protein they want in words and wants candidate sequences back.
---

# Design a sequence with DeNovo-Pinal

Use the Fastfold MCP server. Sign in once in the browser if the connector is not connected.

## When to use this skill

The user describes a protein in words and wants candidate sequences. Use BoltzGen instead
when they want a binder against a named target structure.

## Run

1. Call `get_app_guide` with `app_key` `denovo-pinal`.
2. Put the plain-language description in the `sequence` field. The field name is `sequence`,
   but it holds the description, not amino-acid letters.
3. Call `run_app`, give the `dashboard_url`, then `wait_for_run` and `get_results`.

## Reading the result

Return the generated sequences and their scores, and the `dashboard_url`.
