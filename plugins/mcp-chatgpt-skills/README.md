# Landbase workflow skills for ChatGPT

This package contains twelve skills and their supporting references. It does
not define an MCP server or include the Landbase CLI. Use a separate Landbase
MCP connection at `https://mcp.landbase.com/mcp/openai` and complete OAuth.

On Business, admins and owners create custom MCP connections. Enterprise/Edu
also allows members with the creation permission assigned through RBAC. Other
members install an admin-published Landbase connection from their workspace's
approved list, then complete their own Landbase sign-in. This workspace
connection is separate from the public store listing. Skills alone do not
provide tools or permission to create a connection. See
[OpenAI's connection permissions](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt).

Workspace admins can import this GitHub marketplace with repository
`https://github.com/landbaseapp/landbase-agent-plugins` and Path
`plugins/mcp-chatgpt-skills`. Review the import result and installation policy
before making it available. Ordinary personal chats cannot perform this
workspace import. Do not import the repository-root catalog for this route.

After installing, start a fresh ChatGPT web chat. Confirm that Landbase
Workflows exposes all twelve skills, load `advanced-search` without executing
its workflow, then call only your selected Landbase connection's
`list_accounts`. Skill installation and MCP authentication are separate checks.
If ChatGPT labels this package Desktop only, stop; that is not a web install.

See [the installation guide](https://www.landbase.com/docs/install-mcp)
for client-specific setup. GitHub sync updates the skills, not the separate
MCP connection or its permissions.
