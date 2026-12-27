# Spine Cookbook

Guides and examples for `spine` `0.14.3` and the Training Spine API by [Cerebellar Superintelligence](https://cerebellar.si). Training Spine trains your own model on your own task: describe the goal, bring your data or a simulator, and keep the version that beats the method you use today. You reach it through the `spine` CLI, its full-screen terminal interface, the stdio MCP server or the Python SDK, all developed in [cerebellar-ai/spine](https://github.com/cerebellar-ai/spine).

![Spine's terminal interface: the workspace, a learning curve that rises above the current method, live answers, and token usage.](assets/interface/spine-showcase.gif)

!!! note "Where things stand"

    Background training and live answers are enabled gradually across organizations. Every account can manage API keys, inspect prepaid balances, review usage and organize projects. The [serving guide](serving.md) covers answers, explanations and reporting outcomes.

## Start here

| Guide | What it covers |
| --- | --- |
| [Quickstart](quickstart.md) | Install `spine`, sign in, and make your first request in about two minutes. |
| [Command-line tool](cli.md) | Every `spine` command, the terminal interface with live learning curves, trace imports, `spine mcp` and exit codes. |
| [Python SDK](sdk.md) | `spine.Client`, projects, experiences, imports, live answers, credentials, and errors. |
| [Serving an experience](serving.md) | Put the winning version live, get answers, ask for explanations and report outcomes. |
| [Examples](examples.md) | Short Python programs you can run after the quickstart. |

## In one minute

Install the command-line tool, sign in with an API key from the [console](https://cerebellar.si/platform/keys), and verify the connection:

```sh
curl -fsSL https://raw.githubusercontent.com/cerebellar-ai/spine/main/install.sh | sh
spine auth login
spine auth whoami
```

Run the same check in Python:

```python
import spine

client = spine.Client()
me = client.whoami()
print(f"Connected as {me.email} ({me.org_name})")
```

The [quickstart](quickstart.md) walks through each step in detail.

## The tool and the SDK

| | Command-line tool | Python SDK |
| --- | --- | --- |
| **Package** | `spine`, a single binary with no runtime dependencies | `cerebellar-spine`, imported in Python as `spine` |
| **Use it for** | Signing in, managing projects and experiences, launching the full-screen TUI, importing traces or datasets, running the `spine mcp` server, and calling `decide`, `ask`, and `outcome` | Calling the same API from your own Python programs |
| **Install** | `curl -fsSL https://raw.githubusercontent.com/cerebellar-ai/spine/main/install.sh \| sh` | `pip install "git+https://github.com/cerebellar-ai/spine.git#subdirectory=sdk"` |
| **Guide** | [Command-line tool](cli.md) | [Python SDK](sdk.md) |

Both tools read the same stored API key. Signing in once with `spine auth login` works for both.
