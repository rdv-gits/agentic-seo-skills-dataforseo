# DataForSEO tool reference

Shared by all eight skills. This fork replaces the Semrush MCP, SerpAPI and most Firecrawl calls with
the DataForSEO MCP server. Google Search Console and GA4 stay on the GSC MCP, because DataForSEO does
not replace first-party data.

## Defaults for every call

- `location_name: "United States"` and `language_code: "en"` unless the user names another market.
- `limit: 20` for analysis. Raise it only when the workflow needs the full set, and say why.
- Large responses (ranked keywords, historical SERPs, LLM mentions) can run to hundreds of
  kilobytes. Save them to a file and parse them instead of reading them into context.
- DataForSEO bills per request. Batch where an endpoint accepts several targets, and do not re-run
  a call whose result is already saved.
- All DataForSEO figures are third-party estimates. Label them as estimates in the output and never
  present them as the site's own analytics.

## Replacement map

| Need | DataForSEO tool | Notes |
|---|---|---|
| Keywords a domain ranks for | `dataforseo_labs_google_ranked_keywords` (target = domain) | `order_by: ["keyword_data.keyword_info.search_volume,desc"]`; filter with `ranked_serp_element.serp_item.rank_group` |
| Keywords a single URL ranks for | `dataforseo_labs_google_ranked_keywords` (target = full URL with `https://`) | Without the protocol it returns the whole domain |
| Domain visibility now | `dataforseo_labs_google_domain_rank_overview` | Position buckets and estimated traffic (ETV) |
| Domain visibility over time | `dataforseo_labs_google_historical_rank_overview` | Monthly buckets with new, up, down and lost counts. If a long range errors, shorten `date_from` |
| Estimated traffic for many domains or URLs | `dataforseo_labs_bulk_traffic_estimation` | Organic estimate only. There is no Similarweb-style total traffic |
| Pages that drive a domain's traffic | `dataforseo_labs_google_relevant_pages` | Use for "which pages moved" |
| Organic competitors | `dataforseo_labs_google_competitors_domain`, `dataforseo_labs_google_serp_competitors` | |
| Shared and gap keywords | `dataforseo_labs_google_domain_intersection`, `dataforseo_labs_google_page_intersection` | |
| Keyword expansion | `dataforseo_labs_google_keyword_ideas`, `dataforseo_labs_google_keyword_suggestions`, `dataforseo_labs_google_related_keywords` | |
| Keyword metrics and intent | `dataforseo_labs_google_keyword_overview`, `dataforseo_labs_search_intent`, `dataforseo_labs_bulk_keyword_difficulty` | |
| Search volume | `kw_data_google_ads_search_volume` | |
| Demand trend | `dataforseo_labs_google_historical_keyword_data`, `kw_data_google_trends_explore` | |
| Live SERP, features and AI Overview | `serp_organic_live_advanced` | Returns `ai_overview` items with their cited references |
| SERP over time | `dataforseo_labs_google_historical_serps` | Top-10 snapshots roughly every six to eight weeks; omit `date_from` if it errors |
| Where a domain is cited in AI Overviews | `dataforseo_labs_google_ranked_keywords` with `item_types: ["ai_overview_reference"]` | |
| Backlink profile | `backlinks_summary`, `backlinks_referring_domains`, `backlinks_anchors` | |
| Referring domains for many URLs | `backlinks_bulk_referring_domains`, `backlinks_bulk_ranks` | |
| Links into specific pages | `backlinks_domain_pages`, `backlinks_backlinks` | |
| Brand and competitor mentions in AI answers | `ai_opt_llm_ment_search`, `ai_opt_llm_ment_agg_metrics` | |
| Most-cited domains and pages in AI answers | `ai_opt_llm_ment_top_domains`, `ai_opt_llm_ment_top_pages` | |
| Run a prompt set against an AI engine | `ai_optimization_llm_response`, `ai_optimization_chat_gpt_scraper` | Store each response and its cited sources |
| Read a single live page | `on_page_content_parsing`, `on_page_instant_pages` | Fall back to `web_fetch` |
| Performance and Core Web Vitals for one page | `on_page_lighthouse` | GSC MCP `pagespeed_analyze` also works |
| Technologies on a site | `domain_analytics_technologies_domain_technologies` | |

## What DataForSEO does not do here

- **Full-site crawls.** The MCP checks one page at a time. It has no Site Audit project. Use a
  Screaming Frog or Sitebulb export, an existing Semrush Site Audit export, or Firecrawl
  `firecrawl_crawl`. The bundled scripts read Screaming Frog, Sitebulb and Semrush export headers.
- **Rank tracking projects.** There is no saved keyword set. Keep the tracked keywords in a file and
  check them with `serp_organic_live_advanced`, or read trends from `historical_serps`.
- **First-party performance.** Clicks, impressions, indexation and conversions come from the GSC
  MCP and GA4.
