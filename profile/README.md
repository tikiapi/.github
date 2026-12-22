<p align="center"><a href="https://tikiapi.com"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tikiapi/.github/main/profile/assets/banner-dark.webp"><img src="https://raw.githubusercontent.com/tikiapi/.github/main/profile/assets/banner-light.webp" alt="TikiAPI: one API for video, images, audio and text" width="100%"></picture></a></p>

<p align="center"><b>One API and MCP server for AI video, images, audio and text.</b><br>Pick a model for each order and pay for the result. No subscription, and the balance never expires.</p>

<p align="center">
<a href="https://tikiapi.com/dashboard/keys"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tikiapi/.github/main/profile/assets/button-key-dark.webp"><img src="https://raw.githubusercontent.com/tikiapi/.github/main/profile/assets/button-key-light.webp" alt="Get an API key" width="188"></picture></a>
<a href="https://tikiapi.com/docs"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tikiapi/.github/main/profile/assets/button-docs-dark.webp"><img src="https://raw.githubusercontent.com/tikiapi/.github/main/profile/assets/button-docs-light.webp" alt="Read the docs" width="188"></picture></a>
<a href="https://tikiapi.com/create"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tikiapi/.github/main/profile/assets/button-create-dark.webp"><img src="https://raw.githubusercontent.com/tikiapi/.github/main/profile/assets/button-create-light.webp" alt="Try it in the browser" width="188"></picture></a>
</p>

## Examples you can run

<table><tr><td align="center" width="25%"><a href="https://github.com/tikiapi/seedance-2.6-api"><img src="https://raw.githubusercontent.com/tikiapi/.github/main/profile/assets/more/seedance-2-6.webp" alt="Seedance 2.6 API" width="250"><br><b>Seedance 2.6 API</b></a></td><td align="center" width="25%"><a href="https://github.com/tikiapi/wan-3.0-api"><img src="https://raw.githubusercontent.com/tikiapi/.github/main/profile/assets/more/wan-3-0.webp" alt="Wan 3.0 API" width="250"><br><b>Wan 3.0 API</b></a></td><td align="center" width="25%"><a href="https://github.com/tikiapi/kling-4.5-api"><img src="https://raw.githubusercontent.com/tikiapi/.github/main/profile/assets/more/kling-4-5.webp" alt="Kling 4.5 API" width="250"><br><b>Kling 4.5 API</b></a></td><td align="center" width="25%"><a href="https://github.com/tikiapi/nano-banana-3-api"><img src="https://raw.githubusercontent.com/tikiapi/.github/main/profile/assets/more/nano-banana-3.webp" alt="Nano Banana 3 API" width="250"><br><b>Nano Banana 3 API</b></a></td></tr></table>

Each repository has Python and Node.js examples, the price next to the maker's own, every field of the request and a webhook receiver.

## Start here

| Page | What is there |
| --- | --- |
| [Models](https://tikiapi.com/models) and [prices](https://tikiapi.com/pricing) | Every model with its live price and limits |
| [Docs](https://tikiapi.com/docs) | The first video in three steps, every endpoint and error |
| [OpenAPI file](https://tikiapi.com/openapi.json) | The whole API in one file: import it or generate a client |
| [MCP server](https://tikiapi.com/mcp) | The same models in Claude, ChatGPT, Cursor, VS Code and Codex |
| [Skills](https://github.com/tikiapi/skills) | Open-source playbooks for AI assistants |
| [Status](https://status.tikiapi.com) | The API and every model group, checked every minute |

Test keys (`tk_test_…`) are free and return sample results.

```bash
# every model with its price, no key needed
curl https://api.tikiapi.com/v1/models

# TikiAPI in Claude Code: then run /mcp and sign in
claude mcp add --transport http tikiapi https://mcp.tikiapi.com/mcp
```

Questions: [support@tikiapi.com](mailto:support@tikiapi.com)
