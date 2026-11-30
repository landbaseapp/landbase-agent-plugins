# Landbase for Codex

Connect to Landbase with OAuth and use the 12 bundled MCP skills to find,
research and analyze companies and people. This native package uses
`https://mcp.landbase.com/mcp/openai` with the Codex client hint.

Register the repository marketplace and install the native plugin:

```sh
codex plugin marketplace add landbaseapp/landbase-agent-plugins
codex plugin add landbase@landbase-codex-plugins
```

Complete the OAuth sign-in when prompted. If sign-in has not started, run
`codex mcp login landbase`. Start a fresh chat, select this
connection and verify it with only `list_accounts`. Existing connections can
share the same server name; verify the selected plugin before counting a test.
Do not run a search or other paid action during installation verification.

This folder contains the native Codex manifest and HTTP configuration. The
repository root separately contains the portable package and its OpenAI OAuth
metadata; those portable files must not be added to this native folder.

General installation help and support: https://www.landbase.com/docs/install-mcp
