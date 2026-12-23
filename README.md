<p align="center">
  <img src="plugins/fastfold/assets/logo.png" width="88" alt="Fastfold">
</p>

<h1 align="center">Fastfold</h1>

<p align="center">
  Run structure prediction, binder design, molecular dynamics, and ADMET<br>
  from Cursor, Claude, and Codex. One plugin, one sign-in.
</p>

<p align="center">
  <a href="https://cursor.com/install-mcp?name=fastfold&config=eyJ1cmwiOiJodHRwczovL21jcC5mYXN0Zm9sZC5haSJ9">Add to Cursor</a>
  ·
  <a href="https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Fastfold&connectorUrl=https%3A%2F%2Fmcp.fastfold.ai">Add to Claude</a>
  ·
  <a href="https://docs.fastfold.ai/agents/mcp">MCP</a>
</p>

The plugin bundles MCP skills and the hosted Fastfold MCP server (`https://mcp.fastfold.ai`).
You approve once in the browser. The agent starts the run and brings back the scores, the
files, and a link to the 3D view. Runs spend credits from the workspace you choose.

## Install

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

The directory listing, once it is published, is a separate install from inside Claude.
Until then, the marketplace commands above are the way to install this plugin in Claude Code.

### Cursor

Use [Add to Cursor](https://cursor.com/install-mcp?name=fastfold&config=eyJ1cmwiOiJodHRwczovL21jcC5mYXN0Zm9sZC5haSJ9)
to connect the MCP server. To install the plugin, open **Customize → Plugins**, import
this repository, and install **Fastfold**. Cursor reads `.cursor-plugin/marketplace.json`.

### Codex

In the Codex app, open **Plugins → Add → Add plugin marketplace**, enter
`fastfold-ai/fastfold-plugin` as the source and install **Fastfold**. Or from a shell:

```bash
codex plugin marketplace add fastfold-ai/fastfold-plugin
codex plugin add fastfold@fastfold
```

Codex reads `.agents/plugins/marketplace.json`. The listing name, logo, and starter
prompts come from `plugins/fastfold/plugin.json`.

## What's included

| Component | What it is |
| --- | --- |
| Skills | `explore-models` chooses the app. Other skills cover fold, BoltzGen, OpenMM, OpenMMDL, BioEmu2, ADMET, CodonFM, CellGemma, DeNovo-Pinal, and Evolla. Each skill reads the app guide, starts the run, waits, and returns the results. |
| Rule `fastfold` | Tells Cursor to use the Fastfold MCP server, OAuth sign-in, and the matching skill. |
| Agent `fastfold` | A Cursor agent that runs Fastfold models and returns the dashboard link. |
| Commands | `/fastfold:apps`, `/fastfold:runs`, and `/fastfold:account`. |
| MCP server `fastfold` | Hosted at `https://mcp.fastfold.ai`. Tools cover listing apps, reading a guide, starting a run, waiting, fetching results, and reading the signed-in account |

A typical request is: fold a sequence, design a binder, run molecular dynamics, score
ADMET, rank codon variants, or predict a cell's response to a perturbation. The skills
ask `get_app_guide` for the inputs and the meaning of the result fields.

## External services

The plugin talks to Fastfold. It does not call other hosts.

| Service | Used by | What is sent |
| --- | --- | --- |
| Fastfold MCP (`https://mcp.fastfold.ai`) | The skill, after you approve the connector | OAuth tokens, the workspace you chose, sequences, SMILES, and other run inputs, run ids, and requests for scores and result files |
| Fastfold (`https://fastfold.ai`) | You, when you open the `dashboard_url` the agent returns | The browser session for that run's 3D view and files |

Sign-in is OAuth. The plugin folder contains no API key. Runs are private. The agent
makes a run public only when you ask to share it. See the
[privacy policy](https://fastfold.ai/privacy-policy) and
[terms of use](https://fastfold.ai/terms-of-use). The plugin runs no local commands and
installs no packages. Support is at [fastfold.ai/contact](https://fastfold.ai/contact).

## Repository layout

The plugin itself lives in [`plugins/fastfold/`](plugins/fastfold): its manifests, MCP
skills, MCP config, license, and icon. The repository root holds the Claude, Cursor, and
Codex marketplace files. Local test steps and directory submission notes are in
[PUBLISHING.md](PUBLISHING.md).

The local skills that run scripts with an API key stay in
[fastfold-ai/skills](https://github.com/fastfold-ai/skills). The plugin skills are the
MCP versions of those workflows.

## Licensing

Licensed under the [Apache License, Version 2.0](LICENSE). The hosted Fastfold MCP
server is a separate work, governed by Fastfold's terms of use.
