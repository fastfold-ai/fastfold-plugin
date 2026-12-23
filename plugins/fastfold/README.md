# Fastfold

Run structure prediction, binder design, molecular dynamics, ADMET, codon scoring, and
cell models from Cursor and other agents. The plugin adds MCP skills, a Fastfold rule,
and the hosted Fastfold MCP server (`https://mcp.fastfold.ai`).

## Install

### Cursor

Open **Customize → Plugins**, import `fastfold-ai/fastfold-plugin`, and install **Fastfold**.
Approve the Fastfold MCP server in the browser when Cursor asks. The plugin adds skills,
the `fastfold` rule, the `fastfold` agent, and the commands `/fastfold:apps`,
`/fastfold:runs`, and `/fastfold:account`.

### Claude Code

In Claude Code:

```
/plugin marketplace add fastfold-ai/fastfold-plugin
/plugin install fastfold@fastfold
```

Or from a shell:

```bash
claude plugin marketplace add fastfold-ai/fastfold-plugin
claude plugin install fastfold@fastfold
```

On Claude Code 2.1.275 or later you can also install in one step:

```
/plugin install fastfold --marketplace fastfold-ai/fastfold-plugin
```

Restart Claude Code after installing. The first time a Fastfold tool is used, Claude Code
opens Fastfold sign-in (OAuth). This package does not contain an API key.

To make the plugin available to everyone working in a repository, add it to that
repository's `.claude/settings.json`:

```json
{
  "extraKnownMarketplaces": {
    "fastfold": {
      "source": { "source": "github", "repo": "fastfold-ai/fastfold-plugin" }
    }
  },
  "enabledPlugins": { "fastfold@fastfold": true }
}
```

## What it does

Ask for a structure, a binder, a molecular dynamics run, an ADMET score, a codon ranking,
or a cell-response prediction. `explore-models` helps choose the app. The other skills
cover fold, BoltzGen, OpenMM, OpenMMDL, BioEmu2, ADMET, CodonFM, CellGemma, DeNovo-Pinal,
and Evolla. Each skill reads the app guide, starts the run, waits until it finishes, and
returns the scores, the files, and a `dashboard_url`. That page is the 3D view. Runs spend
credits from the workspace you choose.

## Data and sign-in

The agent talks to `https://mcp.fastfold.ai`. You approve that server once in the browser.
After approval, the server can read the workspace you chose, start runs from the inputs
you give the agent, read run status and results, and spend credits from that workspace.

Runs are private. The agent makes a run public only when you ask to share it. The plugin
stores nothing on your machine. Fastfold keeps the inputs and results of each run in your
workspace, as the privacy policy describes.

- Documentation: https://docs.fastfold.ai/agents/mcp
- Privacy policy: https://fastfold.ai/privacy-policy
- Terms of use: https://fastfold.ai/terms-of-use
- Support: https://fastfold.ai/contact

## External services

| Service | What is sent |
| --- | --- |
| Fastfold MCP (`https://mcp.fastfold.ai`) | OAuth tokens, workspace, sequences, SMILES and other run inputs, run ids, and requests for scores and result files |
| Fastfold (`https://fastfold.ai`) | Your browser session, when you open the `dashboard_url` |

The plugin talks to Fastfold. It does not call other hosts, run local commands, or install
packages.

## License

Apache-2.0. The hosted Fastfold MCP server is a separate work, governed by Fastfold's
terms of use.
