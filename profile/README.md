<p align="center">
  <img src="https://raw.githubusercontent.com/synclane-dev/synclane/main/assets/icon.png" width="96" alt="SyncLane">
</p>

<h1 align="center">SyncLane</h1>

<p align="center">
  <b>Sync jobs against other people's APIs, from one PostgreSQL table you own.</b><br>
  A .NET library: history loaded in slices, periodic refreshes, a cursor saved after every page,<br>
  retries that resume where they stopped, and rate limits shared across every instance.
</p>

<p align="center">
  <a href="https://www.nuget.org/packages/SyncLane"><img src="https://img.shields.io/nuget/v/SyncLane?style=flat-square&color=004880&label=NuGet" alt="NuGet"></a>
  <a href="https://www.nuget.org/packages/SyncLane"><img src="https://img.shields.io/nuget/dt/SyncLane?style=flat-square&color=2EA043&label=downloads" alt="Downloads"></a>
  <a href="https://github.com/synclane-dev/synclane/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/synclane-dev/synclane/ci.yml?branch=main&style=flat-square&label=CI" alt="CI"></a>
  <a href="https://github.com/synclane-dev/synclane/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-Apache%202.0-blue?style=flat-square" alt="License"></a>
  <img src="https://img.shields.io/badge/.NET-10-512BD4?style=flat-square" alt=".NET 10">
  <img src="https://img.shields.io/badge/PostgreSQL-14%E2%80%9318-336791?style=flat-square" alt="PostgreSQL 14 to 18">
</p>

---

### Start here

| | |
| --- | --- |
| 📘 [Documentation](https://synclane-dev.github.io/synclane/) | What SyncLane is, the quick start, and every page |
| 🧭 [Integrating](https://synclane-dev.github.io/synclane/docs/integrating.html) | Adding SyncLane to an existing application, step by step; written to be handed to an AI assistant |
| 🧾 [Recipes](https://synclane-dev.github.io/synclane/docs/recipes.html) | Reading an API page by page from a JSON file instead of request code |
| 🖥️ [Watching it run](https://synclane-dev.github.io/synclane/docs/monitoring.html) | The monitor, live changes, metrics and health checks |

### Packages

| Package | |
| --- | --- |
| [**SyncLane**](https://www.nuget.org/packages/SyncLane) | The engine: planning, leases, retries, rate budgets, the monitor |
| [**SyncLane.Http**](https://www.nuget.org/packages/SyncLane.Http) | Declarative HTTP recipes: no request code for paged JSON APIs |
| [**SyncLane.AspNetCore**](https://www.nuget.org/packages/SyncLane.AspNetCore) | The monitor over HTTP, listed in the application's OpenAPI document |
| [**SyncLane.Cli**](https://www.nuget.org/packages/SyncLane.Cli) | `synclane`: a recipe from a curl, tested for two pages, and served to AI assistants over MCP |

```bash
dotnet add package SyncLane
```

### For AI assistants

`synclane mcp` is in the [MCP Registry](https://registry.modelcontextprotocol.io/) as `io.github.synclane-dev/synclane` and runs without installing: `dnx SyncLane.Cli --yes mcp`.
The documentation is on [Context7](https://context7.com/) as "SyncLane for .NET", and in [`llms.txt`](https://synclane-dev.github.io/synclane/llms.txt) and [`llms-full.txt`](https://synclane-dev.github.io/synclane/llms-full.txt).

---

<p align="center">
  <sub>Free and open source under Apache 2.0. Built and maintained by <a href="https://github.com/ferhatblnk">Ferhat Talha Bulanık</a>.</sub>
</p>
