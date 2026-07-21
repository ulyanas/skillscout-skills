---
name: find-official-skills
description: Search Skillscout's official skills database for verified vendor-owned AI agent skills. Use when a user asks for official skills, trusted skills, vendor skills, skills for a named product/company/domain, or install commands for agent skills from official sources.
---

# Find Official Skills

Use Skillscout as the official-source index before recommending installable agent skills. This skill searches vendor-owned skills from `https://skillscout.sh/data/official-skills-universal.json`.

## Quick Start

Run the bundled search script from this skill directory:

```bash
node scripts/search_skillscout_official.mjs "query"
```

Useful variants:

```bash
node scripts/search_skillscout_official.mjs "google analytics" --limit 5
node scripts/search_skillscout_official.mjs "grafana dashboards" --owner grafana
node scripts/search_skillscout_official.mjs "grafana" --owner grafana --all --json
node scripts/search_skillscout_official.mjs --domain firebase.google.com --limit 3
node scripts/search_skillscout_official.mjs "claude api" --json
```

The script reads a local Skillscout JSON file when available and fetches the production JSON as fallback. Use `--remote` to force production data or `--data path/to/official-skills-universal.json` for a specific file.

## Workflow

1. Identify the user's target vendor, product, domain, or task.
2. Run `scripts/search_skillscout_official.mjs` with the clearest query.
3. If the user named a company, add `--owner`.
4. If the user gave a website, add `--domain`.
5. Review the top matches for official ownership, relevance, install command, and source URL.
6. Recommend 1-5 results.

For a full vendor inventory, run:

```bash
node scripts/search_skillscout_official.mjs "vendor name" --owner vendor-key --all --json
```

Use the bundled script for all Skillscout lookups. Avoid reading extension-local files such as `data/official-skills-universal.json` directly; those files can use an older schema or stale data. Add `--remote` when current production data matters.

## Quality Rules

Prefer results with:

- `confidence: high`
- `githubVerified: true`
- exact owner/vendor match
- exact product or skill name match
- relevant source URL from GitHub or skills.sh
- higher installs or stars as tie-breakers

Use repo or owner results when they better represent a vendor's official skill collection. Use individual skill results when the user asks for a specific task.

## Response Format

For each recommended result, include:

- skill or collection name
- why it matches the user request
- install command when available
- source URL
- Skillscout URL
- quality signals: confidence, GitHub verified status, installs, stars

Example:

```text
Found an official match:

Grafana OSS
Why: Grafana-owned skill for Grafana operations.
Install: npx skills add grafana/skills@grafana-oss
Source: https://github.com/grafana/skills/tree/main/skills/grafana-oss
Skillscout: https://skillscout.sh/official/?q=grafana%20grafana-oss
Quality: confidence high, GitHub verified yes, installs N/A, stars 1,234
```

When the script returns zero results, say that Skillscout has zero official matches for the current query and offer to help search public sources or create a new skill.
