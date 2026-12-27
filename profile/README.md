# OpenModels

[![OpenModels - Open Registry for AI Infrastructure](https://raw.githubusercontent.com/openmodelsrun/.github/main/profile/og-image.jpg)](https://openmodels.run/)

**Open Registry & Telemetry for AI Infrastructure**

Discover and compare language models, inference providers, MCP servers, and agent skills. OpenModels links registry data to its sources so you can check capabilities, context limits, prices, and API access terms before choosing a provider.

[Website](https://openmodels.run/) · [Documentation](https://docs.openmodels.run/) · [API reference](https://api.openmodels.run/api/docs) · [Latest registry release](https://github.com/openmodelsrun/openmodels/releases/latest)

## Registry snapshot

| Models | Inference providers | Model–provider mappings | Agent skills | MCP servers |
|:---:|:---:|:---:|:---:|:---:|
| 271 | 68 | 463 | 270 | 246 |

Counts verified on December 27, 2026. [Live registry statistics](https://api.openmodels.run/api/stats) · [Skills catalog](https://openmodels.run/skills) · [MCP catalog](https://openmodels.run/mcp)

[Registry v1.30.0](https://github.com/openmodelsrun/openmodels/releases/tag/v1.30.0) adds Arka 1.2 Max, INTELLECT-4, and Ling 3.3 Flash. See [Arka on BuildItOmi](https://openmodels.run/models/arka-1-2-max#route-builditomi) for an example of how a provider’s 262,144-token context window and 65,536-token response limit work together.

## What OpenModels covers

- **Models and providers.** Check model capabilities, licenses, and benchmarks. Compare API model IDs, prices, context windows, and response limits across providers. [Models](https://openmodels.run/models) · [Providers](https://openmodels.run/providers)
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
