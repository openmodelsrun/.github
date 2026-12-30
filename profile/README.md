# OpenModels

[![OpenModels - Open Registry for AI Infrastructure](https://raw.githubusercontent.com/openmodelsrun/.github/main/profile/og-image.jpg)](https://openmodels.run/)

**Open Registry & Telemetry for AI Infrastructure**

OpenModels is a community-maintained registry of AI models and inference providers. Compare prices, context windows, and response limits for the same model across providers. Follow the source links to check a provider’s terms, then try its API with a Quick Start example.

[Website](https://openmodels.run/) · [Documentation](https://docs.openmodels.run/) · [API reference](https://api.openmodels.run/api/docs) · [Latest registry release](https://github.com/openmodelsrun/openmodels/releases/latest)

## Registry snapshot

| Models | Inference providers | Model–provider mappings | Agent skills | MCP servers |
|:---:|:---:|:---:|:---:|:---:|
| 271 | 72 | 497 | 270 | 249 |

Verified on December 30, 2026. The [active catalog](https://api.openmodels.run/api/catalog/routes) lists 493 routes. The registry also retains four mappings for the deprecated [Gemini 4 Argon](https://openmodels.run/models/gemini-4-argon).

[Live registry statistics](https://api.openmodels.run/api/stats) · [Skills catalog](https://openmodels.run/skills) · [611 tools across 249 MCP servers](https://api.openmodels.run/api/v1/mcp/stats)

## Recent additions

Since [v1.30.0](https://github.com/openmodelsrun/openmodels/releases/tag/v1.30.0), [Flatkey](https://openmodels.run/providers/flatkey), [MartLLM](https://openmodels.run/providers/martllm), and [DropRouter](https://openmodels.run/providers/droprouter) have added 25 routes served by partners.

Try [GLM-5.4](https://openmodels.run/models/glm-5-4#providers) to see how routing works. Compare the three providers’ prices and limits, then open Quick Start for TypeScript, Python, and cURL examples. Mistral EU is the default example.

## What OpenModels covers

- **Models and providers.** Check capabilities, licenses, benchmarks, and the model ID to send in an API request. [Models](https://openmodels.run/models) · [Providers](https://openmodels.run/providers)
- **Provider restrictions.** Check whether a partner serves requests, which inputs a route accepts, and whether the provider advertises tool calling. [Compare routes for DeepSeek V4.1 Flash 1214](https://openmodels.run/models/deepseek-v4-1-flash-1214#route-linkrra)
- **Comparison and cost.** Compare models side by side, estimate API costs for your own workload, or find routes that fit a monthly budget. [Compare](https://openmodels.run/compare) · [Cost calculator](https://openmodels.run/calculator) · [Budget finder](https://openmodels.run/budget)
- **Radar and telemetry.** Follow model releases, price changes, and endpoint retirements. Check provider availability, 30-day uptime history, and latency data where available. [Model Radar](https://openmodels.run/radar) · [Provider status](https://openmodels.run/status)
- **Tools for agents.** Browse AI agent projects and frameworks, reusable skills, and MCP servers with tools, transports, and installation metadata. [Agents](https://openmodels.run/agents) · [Skills](https://openmodels.run/skills) · [MCP](https://openmodels.run/mcp)
- **Insights.** Read analysis and practical guides on choosing models, buying inference, and building with agents. [Insights](https://openmodels.run/insights)
- **API and CLI.** Query the registry through the public REST API or run `npx openmodels-cli models list` to browse from a terminal. [API reference](https://api.openmodels.run/api/docs) · [CLI documentation](https://github.com/openmodelsrun/cli#readme)

The site interface is available in English, Russian, Spanish, German, French, Portuguese, Turkish, Polish, Simplified Chinese, Japanese, and Korean.

## Public repositories

| Repository | Contents |
| --- | --- |
| [openmodels](https://github.com/openmodelsrun/openmodels) | Model and provider records, deployment mappings, schemas, and validation |
| [skills](https://github.com/openmodelsrun/skills) | Community-maintained catalog of AI agent skills |
| [mcp](https://github.com/openmodelsrun/mcp) | MCP server definitions and installation metadata |
| [cli](https://github.com/openmodelsrun/cli) | Command-line client for the public registry |
| [docs](https://github.com/openmodelsrun/docs) | Documentation, API guides, and contribution instructions |

## Contributing

The registries are community-maintained. To add or correct an entry, open a pull request in the corresponding repository and include sources for the data you change. [Contribution guide](https://openmodels.run/contribute)
