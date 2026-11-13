# Official n8n skills

Installed for this project in `.agents/skills/` from the official
[n8n-io/skills repository](https://github.com/n8n-io/skills).

- Upstream revision: [`626f50fdf2934116eea2c5469339e03d2d524e83`](https://github.com/n8n-io/skills/tree/626f50fdf2934116eea2c5469339e03d2d524e83)
- Installed: 2026-11-13
- Scope: this project
- Contents: all 15 skills and their bundled references, copied without changes
- License: Apache 2.0; see [the upstream license copy](licenses/n8n-skills-LICENSE)

## Included skills

- `n8n-agents-official`
- `n8n-ai-nodes-official`
- `n8n-binary-and-data-official`
- `n8n-code-nodes-official`
- `n8n-credentials-and-security-official`
- `n8n-data-tables-official`
- `n8n-debugging-official`
- `n8n-error-handling-official`
- `n8n-expressions-official`
- `n8n-extending-mcp-official`
- `n8n-loops-official`
- `n8n-node-configuration-official`
- `n8n-subworkflows-official`
- `n8n-workflow-lifecycle-official`
- `using-n8n-skills-official`

## Activation

The root `AGENTS.md` instructs agents to read
`using-n8n-skills-official/SKILL.md` first and follow its routing.
The installed skills are available from the next turn.

This is a plain skill installation. It does not install plugin hooks or configure
an n8n MCP connection. Instance operations require a separately configured MCP
connection, as described in the [upstream setup guide](https://github.com/n8n-io/skills#install).
