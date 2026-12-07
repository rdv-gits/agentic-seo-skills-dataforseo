# Agentic SEO Skills for DataForSEO

Eight Claude Skills for running SEO and content work as agentic workflows, rebuilt to use the
DataForSEO MCP server in place of the Semrush MCP, SerpAPI, and most Firecrawl calls.

This is an adaptation of [Agentic SEO Skills](https://github.com/crazylunatic007/agentic-seo-skills)
by Faizan Ali, written up by Carlos Silva in Semrush's
[What is agentic SEO? 8 workflows run on a live site](https://www.semrush.com/blog/agentic-seo/).
The workflow logic, decision rules, scripts, and design principles are theirs. This fork changes
where the data comes from.

## What changed in this fork

- **DataForSEO as the main data source.** Every "Required data" table now names DataForSEO MCP
  tools for rankings, keywords, competitors, backlinks, SERP features, and page content.
- **One shared tool reference.** Each skill ships `references/dataforseo-tools.md`: the replacement
  map, call defaults (`location_name`, `language_code`, `limit`), and rules for saving large
  responses to a file instead of reading them into context.
- **AI citation mapping runs on observed citations from the API.** `ai-citation-influence-mapping`
  can pull cited domains and pages from DataForSEO's LLM mention endpoints, or run a prompt set
  through `ai_optimization_llm_response`, so it no longer depends on a separate AI visibility export.
- **SERP and AI Overview checks without SerpAPI.** `serp_organic_live_advanced` returns AI Overview
  blocks and their references, and ranked keywords can filter for AI Overview citations.
- **Crawls come from a crawler.** The DataForSEO MCP has no full-site crawl, so technical triage,
  internal linking, and release checks take a Screaming Frog or Sitebulb export (or an existing
  Semrush Site Audit export). The bundled scripts already read all three formats.
- **Search Console stays on the GSC MCP.** DataForSEO estimates do not replace first-party
  performance, indexation, or conversion data.

## The skills

| Skill | What it does | Main data |
|---|---|---|
| [content-decline-diagnosis](skills/content-decline-diagnosis) | Finds pages losing meaningful organic traffic, classifies the likely cause, returns a prioritized update queue | GSC, DataForSEO ranked keywords, historical SERPs, backlinks |
| [technical-seo-sprint-triage](skills/technical-seo-sprint-triage) | Collapses a site audit into root causes, ranks them by value, writes acceptance criteria | Crawler export, GSC, DataForSEO ranked keywords |
| [competitor-growth-investigation](skills/competitor-growth-investigation) | Separates real competitor growth from seasonality and data artifacts, finds the pages and keywords behind it | DataForSEO historical rank overview, relevant pages, SERPs |
| [search-opportunity-to-brief](skills/search-opportunity-to-brief) | Takes a seed topic to a decision-ready content brief | DataForSEO keyword ideas, SERP, ranked keywords; GSC |
| [internal-linking-rescue](skills/internal-linking-rescue) | Finds internal links a reader would follow, plus orphans and structural problems | Crawler export, GSC, DataForSEO relevant pages and backlinks |
| [content-portfolio-decisions](skills/content-portfolio-decisions) | Classifies every URL as keep, update, consolidate, redirect, remove, or investigate | GSC, GA4, DataForSEO rankings and backlinks |
| [ai-citation-influence-mapping](skills/ai-citation-influence-mapping) | Turns AI citation gaps into a realistic digital PR and contribution queue | DataForSEO LLM mentions and responses, backlinks |
| [seo-release-regression-guard](skills/seo-release-regression-guard) | Diffs a site before and after a release and ranks regressions by traffic at risk | Crawler exports, GSC |

Two skills ship with stdlib-only Python scripts that report rather than change anything:
`content-portfolio-decisions/scripts/portfolio_score.py` and
`seo-release-regression-guard/scripts/crawl_diff.py`.

Each skill also has a matching fill-in prompt in [prompts/](prompts).

## Connectors

- **DataForSEO MCP** for rankings, keywords, competitors, backlinks, SERP features, AI Overview and
  LLM citations, and single-page checks
- **Google Search Console MCP** (for example
  [search-console-mcp](https://github.com/saurabhsharma2u/search-console-mcp)) for performance,
  indexation, sitemaps, and GA4 engagement and conversions
- **A crawler export** (Screaming Frog or Sitebulb) for full-site technical work
- **Firecrawl** (optional) if you want Claude to crawl or map a site itself

If a connector is missing, each skill lists a substitute and says which source it actually used.

**Cost.** DataForSEO bills per request. The skills default to `limit: 20`, reuse saved results, and
label every DataForSEO figure as a third-party estimate.

## Install

### Claude.ai web or desktop

1. Download [`dist/all-skills.zip`](dist/all-skills.zip) and unzip it. You get eight zips, one per skill.
2. In Claude, go to **Settings → Capabilities → Skills → Upload skill** and upload each one.

### Claude Code, as a plugin

```bash
claude plugin marketplace add rdv-gits/agentic-seo-skills-dataforseo
claude plugin install agentic-seo-skills-dataforseo@agentic-seo-skills-dataforseo
```

### Claude Code, manual copy

```bash
git clone https://github.com/rdv-gits/agentic-seo-skills-dataforseo.git
mkdir -p ~/.claude/skills
cp -r agentic-seo-skills-dataforseo/skills/* ~/.claude/skills/
```

After editing a skill, rebuild the zips with `python scripts/build_dist.py`.

To check the install, ask Claude: `List the skills you currently have available.`

## Design principles (from the original)

- **Diagnosis before prescription.** Classify the cause of a decline before recommending a fix.
- **Missing is not zero.** A blank column means the data was not supplied.
- **Insufficient evidence is a valid answer**, and so is "no action needed."
- **Relative and absolute thresholds together**, so reports are not filled with pages that went
  from four clicks to one.
- **Humans hold the write access.** Analysis runs unattended. Code, redirects, robots, canonicals,
  sitemaps, publishing, deletions, and outreach wait for approval.

Full detail in [docs/conventions.md](docs/conventions.md).

## Credits and license

Original skills, scripts, and prompts: Faizan Ali, with the companion article by Carlos Silva
(Semrush). DataForSEO adaptation: Dan Valle ([rdv-gits](https://github.com/rdv-gits)).

MIT License. See [LICENSE](LICENSE), which keeps the original copyright notice.
