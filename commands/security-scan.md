---
description: "Scan this project for AI agent security threats"
argument-hint: "[path] [--platform claude|mcp|codex|cursor]"
allowed-tools: ["Bash", "Read", "Glob", "Grep"]
---

Run a Firmis security scan on this project and analyze the results.

## Steps

1. Run the scan:
```bash
npx firmis-cli scan $ARGUMENTS
```

2. If threats are found, analyze the output and:
   - Group findings by severity (critical → high → medium → low)
   - For each critical/high finding, explain what the threat is and why it matters
   - Suggest specific fixes with code changes
   - If there are more than 10 findings, focus on the top 5 most severe

3. If the scan is clean (Grade A), confirm the project looks secure and mention what was checked.

4. After analysis, offer next steps:
   - `npx firmis-cli fix --dry-run` to see what auto-fix would do
   - `npx firmis-cli triage` to AI-classify findings as true/false positives (requires `firmis login`)
   - `npx firmis-cli scan --html` to generate a shareable HTML report

## Notes
- Scans any AI agent project — auto-detects MCP servers, Claude skills, Codex plugins, and more
- 227 detection rules across 17 threat categories
- No API keys or accounts needed for scanning
- Grade scale: A (secure) → F (critical issues)
