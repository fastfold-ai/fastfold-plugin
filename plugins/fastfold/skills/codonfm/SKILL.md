---
name: codonfm
description: Score codon variants with CodonFM on Fastfold. Use when the user asks about a synonymous or missense codon change, wants a codon scan, or wants to rank encodings of the same protein.
---

# Score codons with CodonFM

Use the Fastfold MCP server. Sign in once in the browser if the connector is not connected.

## When to use this skill

The user has a coding sequence and wants to judge a codon change, scan for alternative
codons, or compare encodings of one protein.

## Run

1. Call `get_app_guide` with `app_key` `codonfm`.
2. Pass a coding DNA or RNA `sequence` whose length is a multiple of 3.
3. Codon positions are 0-based. The first codon is `codon_position` 0.
4. Call `run_app`, give the `dashboard_url`, then `wait_for_run` and `get_results`.

## Reading the result

`score` is the reference log-probability minus the alternate log-probability. A positive
score favours the original codon. `mean_log_likelihood` is comparable between encodings of
the same protein, not across different proteins.
