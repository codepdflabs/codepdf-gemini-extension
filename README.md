# CodePDF Extension for Google Gemini CLI

Connects **Google Gemini CLI** directly to CodePDF's remote Streamable HTTP MCP server (`https://codepdf.dev/api/mcp`) with bundled `GEMINI.md` context rules, `/codepdf:generate` slash command, and `codepdf` skill.

## Contents

- `gemini-extension.json` — Extension manifest wiring `https://codepdf.dev/api/mcp`
- `GEMINI.md` — 1-Call Fast Path instructions & preview/share workflow
- `commands/codepdf/generate.toml` — Custom `/codepdf:generate` command
- `skills/codepdf/SKILL.md` — Bundled skill

## Install

```bash
# Link locally from this repository
gemini extensions link ./integrations/plugins/gemini-extension

# Or add the remote MCP server directly without the extension
gemini mcp add --transport http codepdf https://codepdf.dev/api/mcp
```

## Usage

Inside Gemini CLI:

```text
/codepdf:generate SaaS annual invoice in python reportlab with line items table and QR code
```
