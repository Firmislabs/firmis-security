# Firmis Security — Claude Code Plugin

AI agent security scanning for Claude Code. Scan any project for credential harvesting, prompt injection, tool poisoning, and 14 more threat categories.

## Install

```bash
# In Claude Code:
/install-plugin firmislabs/firmis-security
```

Or add to a marketplace:
```bash
/plugin marketplace add firmislabs/firmis-security
/plugin install firmis-security@firmis-security
```

## Commands

| Command | Description |
|---------|-------------|
| `/security-scan` | Scan project for AI agent security threats |
| `/security-fix` | Auto-fix detected threats (dry-run first) |
| `/security-report` | Generate full security assessment + HTML report |

## What it does

- **Scans** any AI agent project — auto-detects MCP servers, Claude skills, Codex plugins, and more
- **227 detection rules** across 17 threat categories
- **Auto-fix** with backup/restore (Tier 1 auto-apply, Tier 2 with confirmation)
- **AI triage** classifies findings as true/false positives (requires free account)
- **Compliance** maps to SOC 2, EU AI Act, GDPR, NIST AI RMF, OWASP

## How it works

The plugin wraps [`firmis-cli`](https://www.npmjs.com/package/firmis-cli) — the commands run `npx firmis-cli` under the hood. No global install needed.

## Examples

```
> /security-scan
# Scans current project, shows grade (A-F), lists threats by severity

> /security-scan --platform mcp
# Scan MCP server configurations only

> /security-fix --dry-run
# Shows what would be fixed without applying changes

> /security-report
# Full assessment with HTML report saved to project directory
```

## Links

- [Firmis Labs](https://firmislabs.com)
- [npm: firmis-cli](https://www.npmjs.com/package/firmis-cli)
- [GitHub: firmis-scanner](https://github.com/firmislabs/firmis-scanner) (open source)
