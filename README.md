<img src=".github/assets/banner.webp" width="100%" alt="Spine Cookbook by Cerebellar: guides and examples for the CLI, the Python SDK and the MCP server.">

# Spine Cookbook

Guides and examples for `spine` `0.14.5` and the Training Spine API by [Cerebellar Superintelligence](https://cerebellar.si). Training Spine trains your own model on your own task: describe the goal, bring your data or a simulator, and keep the version that beats the method you use today. You reach it through the `spine` CLI, its full-screen terminal interface, the stdio MCP server or the Python SDK, all developed in [cerebellar-ai/spine](https://github.com/cerebellar-ai/spine).

You can read these guides as a website at **[cookbook.cerebellar.si](https://cookbook.cerebellar.si)**. The site adds search, dark mode, and a Markdown download button on every page.

<img src="docs/assets/interface/spine-showcase.gif" width="100%" alt="Spine's terminal interface: the workspace, a learning curve that rises above the current method, live answers, and token usage.">

## Where things stand

Background training and live answers are enabled gradually across organizations. Every account can manage API keys, inspect prepaid balances, review usage and organize projects. The [serving guide](docs/serving.md) covers answers, explanations and reporting outcomes.

## Start here

| Guide | What it covers |
| --- | --- |
| [Quickstart](docs/quickstart.md) | Install `spine`, sign in, and make your first request in about two minutes. |
| [Command-line tool](docs/cli.md) | Every `spine` command, the terminal interface with live learning curves, imports, the MCP server and exit codes. |
| [Python SDK](docs/sdk.md) | `spine.Client`, projects, experiences, trace and dataset imports, credentials, and errors. |
| [Serving an experience](docs/serving.md) | Put the winning version live, get answers, ask for explanations and report outcomes. |

## Examples

| File | What it does |
| --- | --- |
| [`examples/first_connection.py`](examples/first_connection.py) | Verifies an API key and prints the account, organization, and balance. |
| [`examples/usage_report.py`](examples/usage_report.py) | Sums the last seven days of GPU time by GPU type. |
| [`examples/ask_an_experience.py`](examples/ask_an_experience.py) | Turns serving on if needed, asks an experience for an answer, and restores the prior serving state. |
| [`examples/import_traces.py`](examples/import_traces.py) | Imports Langfuse traces or a Hugging Face dataset split into an experience (or exports locally) and follows status. |

Run an example after completing the quickstart:

```sh
python examples/first_connection.py
```

## Building the site

GitHub Actions builds `docs/` into [cookbook.cerebellar.si](https://cookbook.cerebellar.si) with Material for MkDocs on every push to `main` via `.github/workflows/docs.yml`. To preview a change locally, run:

```sh
pip install -r requirements-docs.txt
mkdocs serve
```

`mkdocs build --strict` fails on any broken link. List every page in `mkdocs.yml`, and embed example scripts on the examples page with `{{ example: examples/<file> }}`.

## Getting help

Open an issue in this repository if a guide is missing or wrong. Open an issue in [cerebellar-ai/spine](https://github.com/cerebellar-ai/spine/issues) for a bug in the command-line tool or the Python SDK. Write to hello@cerebellar.si for account questions.
