# Publishing Fastfold

The plugin lives in `plugins/fastfold`. Nothing here has been submitted. Each directory
asks for an account you control, and each review is started by hand after the local test.

## Assets to upload

`plugins/fastfold/assets/logo.png` is a 1024×1024 square of the mark, and every manifest
points at it. Keep the plugin folder to Markdown, JSON, and that PNG: the Claude directory
refuses other file types, SVG and scripts included, from organizations that are not
Verified. Do not add a screenshot to the zip.

OpenAI only accepts screenshots when the MCP server returns a custom UI. This plugin
does not, so a screenshot in `plugin.json` fails the upload. Claude's connector carousel
is the same idea: 3 to 5 images, at least 1000 pixels wide, cropped to the app response.
Skip those until a structure viewer ships inside the chat.

The GitHub page uses the logo. Two pictures are worth adding there later, cropped so
they do not show a personal sidebar or account name: the connector dialog with the
Fastfold URL filled in, and one finished structure with its scores.

## Test on this machine first

**Cursor.** Copy the plugin folder into `~/.cursor/plugins/local/fastfold`. Do not use a
symlink to the repository: Cursor skips a local plugin whose symlink points outside that
folder. Reload the window (Developer: Reload Window). It shows up under Customize, Plugins.
Sign in to the Fastfold MCP server when Cursor says it needs login. Ask the agent to list
the Fastfold apps.

**Codex.** From this repository:

```bash
codex plugin marketplace add .
```

Restart Codex. The marketplace file is `.agents/plugins/marketplace.json`. Install Fastfold
from the local source and sign in when it asks. In the ChatGPT desktop app, open this
repository or refresh plugins and install Fastfold from the local source.

**Claude.** Zip the plugin folder and upload it. Do not submit it to the directory yet.

```bash
scripts/package.sh
```

In claude.ai: Customize, Plugins, Add, Upload plugin, and choose `dist/fastfold-0.2.0.zip`.
Connect the Fastfold connector and sign in. The same zip is what OpenAI's upload page takes.

`claude plugin validate ./plugins/fastfold` checks the Claude manifest when the Claude Code
CLI is installed.

## Cursor Marketplace

1. The repository has to be public.
2. Open https://cursor.com/marketplace/publish and submit `https://github.com/fastfold-ai/fastfold-plugin`.
3. Cursor reviews the source before it is listed. Updates are reviewed too. They do not pull
   from the repository on their own.

Publisher contact from their template, if the form is not enough: kniparko@anysphere.com.
Security reports go to security-reports@cursor.com, not to that address.

## Claude directory

Submit the MCP server first, as an MCP connector: `https://mcp.fastfold.ai`. Then submit the
plugin from the same Claude organization, so the two listings can be paired.

1. Connect the GitHub account that can push to `fastfold-ai/fastfold-plugin` on claude.ai.
2. Open https://claude.ai/directory/manage and choose Submit new, then Plugin bundle.
3. Repository `fastfold-ai/fastfold-plugin`, plugin path `plugins/fastfold`.
4. Validate, answer the data-handling questions, and submit.

For the data-handling questions: the plugin sends the signed-in user's run inputs (sequences,
SMILES) to the Fastfold API and reads their runs and results. It sends nothing to any other
service and stores nothing on the user's machine. Fastfold keeps run inputs and results in the
workspace, as the privacy policy describes. It is not for people under 18.

Before each submission, run both checks from the repository root:

```bash
claude plugin validate ./plugins/fastfold
claude plugin validate .
```

A plugin uploaded with Add, Upload plugin is the local test. It is not the directory listing.

## ChatGPT and Codex directory

1. In the OpenAI platform, pick the organization and complete identity verification
   (individual or business). Organization owners can submit. Others need Apps Management Write.
2. Open https://developers.openai.com/plugins and the Plugins page, then Upload plugin.
3. Upload `dist/fastfold-0.2.0.zip` from `scripts/package.sh`.
4. Wait for the metadata and MCP scans. Fix findings and upload again.
5. Add reviewer credentials for a Fastfold account the reviewer can sign in with, five cases
   that should work, three that should fail, a short screen recording, and release notes.
   Then submit. You choose when it goes live after approval.

The review requirements are at https://developers.openai.com/plugins/deploy/submission and
https://developers.openai.com/plugins/deploy/app-review.

Public plugins cannot ship a fixed API key. This one uses OAuth, which is what they accept.

## Structure viewer in ChatGPT

ChatGPT can show a tool result as an iframe through the MCP Apps standard
(https://developers.openai.com/plugins/build/chatgpt-ui). The tools have to keep working
with no UI, because Codex and Claude Code do not render it.

Do not bundle Mol* into the first submission. The viewer Fastfold already serves at the
`dashboard_url` of a run is the 3D view, and the skills tell the agent to hand that link
over. A later `show_structure` tool can return an MCP Apps resource that embeds the same
viewer. Mol* itself is large to inline, and the iframe may not be allowed to pull it from
a third-party CDN. The practical build is a page on `fastfold.ai` made to be framed, or a
small viewer bundled into the tool resource, attached only to that one tool so the other
tools stay text.

Claude Code already turns each skill into a slash command, such as `/fastfold:fold`.
Cursor also loads the `commands/` folder, so this plugin ships `/fastfold:apps`,
`/fastfold:runs`, and `/fastfold:account` for listing apps, recent runs, and the
signed-in account.
