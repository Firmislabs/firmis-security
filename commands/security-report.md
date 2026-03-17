---
description: "Generate a full AI agent security report for this project"
argument-hint: "[path] [--platform claude|mcp]"
allowed-tools: ["Bash", "Read", "Glob", "Grep"]
---

Run a comprehensive security assessment and generate reports.

## Steps

1. Discover all AI agent platforms in the project:
```bash
npx firmis-cli scan --verbose $ARGUMENTS
```

2. Generate an HTML report:
```bash
npx firmis-cli scan --html --output firmis-report.html $ARGUMENTS
```

3. Summarize the results for the user:
   - Security grade (A-F)
   - Platforms detected and component counts
   - Threat breakdown by severity and category
   - Top 3 most important findings with remediation advice
   - Compliance coverage (SOC 2, EU AI Act, GDPR, NIST AI RMF, OWASP)

4. Let the user know about the HTML report file and offer:
   - `npx firmis-cli triage` for AI-powered true/false positive classification
   - `npx firmis-cli compliance report` for compliance evidence
   - `npx firmis-cli bom` for Agent Bill of Materials (CycloneDX)

## Notes
- HTML report is saved to the project directory
- JSON output (`--json`) is available for CI/CD integration
- SARIF output (`--sarif`) integrates with GitHub Security tab
