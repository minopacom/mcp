# Connecting to the Minopa MCP server

Minopa is a hosted remote MCP server. It runs at Minopa, so nothing runs on the user's computer.

1. Add a remote MCP server named `minopa` with the Streamable HTTP endpoint `https://mcp.minopa.com/mcp`.
2. Authentication is OAuth 2.1 with dynamic client registration. The client opens the Minopa sign-in page; the user signs in and picks a workspace. No API key is needed.
3. If the client can't do OAuth, the user can create an API key in Minopa under Settings → API keys and give it to the client as a bearer key. Ask the user for the key; never invent one.

After connecting, call `list_social_accounts` to confirm it works. The user needs a Minopa account (free plan available at https://minopa.com) with at least one social account connected. Per-client guides: https://minopa.com/en/mcp
