# Skillscout Skills

Find official AI agent skills from the tools and companies people already use.

This repository contains Skillscout skills for discovering vendor-owned agent skills from the Skillscout catalog. The first skill, `find-official-skills`, lets an agent answer questions like “what skills exist for Grafana?” or “find official skills for Google Analytics” with install commands and source links.

## What It Does

`find-official-skills` turns Skillscout into an agent-native catalog search.

It helps agents:

- find official skills for a product, company, website, or task
- recommend useful starting points from a large vendor skill collection
- return exact `npx skills add` install commands
- link to the source repository for inspection
- link back to Skillscout for browsing more official skills

The skill is designed for product-facing answers. It keeps lookup details internal and responds with clear recommendations, install commands, and links.

## Why Official-Only

Official-only discovery keeps recommendations tied to vendor-owned or vendor-verified sources.

Skillscout prioritizes skills from:

- official GitHub organizations
- vendor-owned repositories
- verified organization profiles
- official skill directories indexed by Skillscout

This makes the results better for users who want trusted setup instructions for real tools such as Grafana, Google Analytics, Claude, Firebase, Metabase, Snyk, and other product ecosystems.

## Install

Install the skill from GitHub:

```bash
npx skills add ulyanas/skillscout-skills@find-official-skills -y
```

After installation, ask your agent:

```text
What skills exist for Grafana?
Find official skills for Google Analytics.
Find trusted vendor skills for Claude API.
Show official Metabase skills.
What official skills are available for Firebase?
```

## Examples

### Vendor Overview

```text
User: What skills exist for Grafana?

Agent: Grafana has official skills in Skillscout.

Best starting points:
- grafana-oss — configure Grafana OSS, data sources, and dashboard provisioning.
  Install: npx skills add grafana/skills@grafana-oss
- dashboarding — build and update Grafana dashboard JSON.
  Install: npx skills add grafana/skills@dashboarding
- promql — write and optimize PromQL for Grafana and Prometheus.
  Install: npx skills add grafana/skills@promql

Browse all Grafana skills: https://skillscout.sh/official/?q=grafana
```

### Task Match

```text
User: Find official skills for Google Analytics.

Agent: The best official match is google-analytics-data-api-basics.

Install:
npx skills add google/skills@google-analytics-data-api-basics

Source:
https://github.com/google/skills/tree/HEAD/skills/analytics/google-analytics-data-api-basics
```

### Full Vendor Inventory

For a complete vendor list, run the bundled script from this repository:

```bash
node skills/find-official-skills/scripts/search_skillscout_official.mjs "grafana" --owner grafana --all --json
```

## Direct Script Search

You can also run the search script directly:

```bash
node skills/find-official-skills/scripts/search_skillscout_official.mjs "google analytics" --limit 3
```

Use `--remote` when you want current production Skillscout data:

```bash
node skills/find-official-skills/scripts/search_skillscout_official.mjs "claude api" --remote --limit 3
```

## Skillscout

Browse official skills on Skillscout:

https://skillscout.sh/official/
