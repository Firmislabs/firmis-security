---
description: "Auto-fix AI agent security threats in this project"
argument-hint: "[path] [--severity high] [--dry-run]"
allowed-tools: ["Bash", "Read", "Glob", "Grep"]
---

Scan this project for security threats and apply fixes.

## Steps

1. First, do a dry run to see what would be fixed:
```bash
npx firmis-cli fix --dry-run $ARGUMENTS
```

2. Show the user the fix plan:
   - Tier 1 fixes (auto-apply, low risk): list them
   - Tier 2 fixes (need confirmation, may change behavior): list them
   - Explain what each fix does in plain English

3. Ask the user which fixes to apply. Then run:
```bash
npx firmis-cli fix $ARGUMENTS
```

4. After fixing, re-scan to verify improvements:
```bash
npx firmis-cli scan
```

5. Report the before/after: "Grade improved from D → B. Fixed 14 of 18 threats."

## Notes
- Firmis creates backups before applying any fix
- Tier 1 = safe to auto-apply (quarantine malicious files, redact exposed secrets)
- Tier 2 = may change behavior (tighten permissions, restrict shell access, disable MCP servers)
- Use `--yes` to auto-accept all Tier 2 fixes
- Use `--severity high` to only fix critical and high severity threats
