# Connect Rankium to Cline

Rankium is a hosted MCP server. This repository contains client configuration and instructions. The service runs on Rankium infrastructure.

## Cline CLI

Run the following command in a terminal with Cline CLI installed.

```sh
cline mcp add rankium --transport streamable-http https://rankium.io/mcp --yes
```

## Cline editor extension

Open MCP Servers, choose Remote Servers, enter the name `rankium` and URL `https://rankium.io/mcp`, and select Streamable HTTP if prompted. Add the server.

## Authorization and verification

Complete OAuth in the browser when Cline prompts you. Sign in to Rankium and review the permissions. Never paste passwords or tokens into chat. If prompted to authorize after setup, use the server's authentication control in Cline. No local Rankium package or API key is required.

Ask Cline to list your Rankium website projects, then ask it to compare search clicks before and after a release for a site you manage. Detailed intelligence requires an active trial or paid plan. Results depend on the connected providers and tracker coverage. Scans and refreshes may consume plan quotas.

[Integration guide](https://rankium.io/integrations) · [Privacy](https://rankium.io/privacy) · [Support](https://rankium.io/contact)
