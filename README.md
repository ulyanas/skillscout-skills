# Skillscout Skills

Official Skillscout skills for finding and using trusted vendor-owned agent skills.

## Skills

### find-official-skills

Searches Skillscout for official vendor-owned skills and answers with useful recommendations, install commands, source links, and Skillscout browse links.

Install:

```bash
npx skills add ulyanas/skillscout-skills@find-official-skills -y
```

Example use after installation:

```text
Find official skills for Google Analytics
Find official skills for Grafana dashboards
Find trusted vendor skills for Claude API
What skills exist for Grafana?
```

Direct script test from this repo:

```bash
node skills/find-official-skills/scripts/search_skillscout_official.mjs "google analytics" --limit 3
```

Full vendor inventory:

```bash
node skills/find-official-skills/scripts/search_skillscout_official.mjs "grafana" --owner grafana --all --json
```

The skill keeps script output and index details internal. User-facing answers should read like Skillscout product results.
