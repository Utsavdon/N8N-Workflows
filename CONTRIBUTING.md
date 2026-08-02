# Contributing

Contributions are welcome, whether that's fixing a bug in an existing workflow, improving documentation, or adding a new one from the roadmap in the [README](README.md).

## Adding a new workflow

1. Create a folder under `workflows/` named `NN-short-descriptive-name` (next available number).
2. Build and test the workflow in a real n8n instance before exporting.
3. Export via **Workflows → Download** (or the three-dot menu → Download) to get `workflow.json`. Strip any real credentials, API keys, or personal data before committing — n8n exports reference credentials by name only, but double-check `parameters` for anything hardcoded (webhook URLs, emails, tokens).
4. Add a `README.md` in the same folder using the template below.
5. Add a row to the appropriate table in the root `README.md` and remove the idea from the roadmap list if it was sourced from there.

## Workflow README template

```markdown
# Workflow Name

## Overview
One paragraph: what problem this solves and who it's for.

## How it works
1. Trigger — what starts the workflow
2. Step-by-step description of each stage
3. Output — what the end result is

## Requirements
- n8n version (if using newer node features)
- Accounts/credentials needed (e.g. OpenAI API key, Slack app, Shopify store)
- Any external services (vector DB, Google Sheet template, etc.)

## Setup
1. Import `workflow.json`
2. Configure credentials: X, Y, Z
3. Update placeholder values (channel names, sheet IDs, etc.)
4. Test with a sample trigger

## Customization ideas
- A couple of ways someone could extend or adapt this
```

## Style guidelines

- Keep node graphs as simple as the problem allows — clarity over cleverness.
- Use n8n's built-in nodes over custom code (`Code` node) where a native node exists; it's easier for others to adapt.
- For agentic workflows, document the system prompt, tools given to the agent, and memory strategy explicitly in the README — that reasoning is the valuable part, not just the JSON.
- No real API keys, tokens, webhook URLs, or personal data in committed files.

## Reporting issues

If a workflow is broken or a node is deprecated in current n8n, open an issue with your n8n version and the error message.
