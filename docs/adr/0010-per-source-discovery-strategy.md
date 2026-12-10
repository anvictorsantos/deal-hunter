# ADR 0010: Per-source discovery; no shared search API

- Status: Accepted
- Date: 2026-12-10

## Context

`MarketplaceSource.search(query)` exists so sources are interchangeable, but the four retailer sites expose different discovery surfaces, and only some are reachable:

| Source | Discovery | Notes |
| --- | --- | --- |
| Worten | same-origin search API + JSON-LD on `/produtos/` | headless Chrome gets Cloudflare 403; headed Chrome passes; API rejects requests without the browser clearance |
| CeX | sitemap lists every product URL (`product-detail/?id=<EAN>`); detail API by EAN | ~140k EANs with no titles; catalogue/search endpoints 403; robots disallows `stext` search |
| CashConverters | category HTML tiles → product JSON-LD | no sitemap; robots ambiguity above (ADR 0009) |
| Fnac | `SearchResult` pages and product JSON-LD | DataDome: curl and headless get the maintenance page/403 |

## Decision

Keep `MarketplaceSource` as the caller-facing contract but let each implementation choose its discovery mechanism:

- Worten and Fnac: deep links. Both require a browser session that passes the site's bot check, which a headless container cannot do; no scraper ships.
- CeX: deep link only. An EAN index would need ~140k detail calls, and search is 403 plus robots-disallowed — not a viable discovery path.
- CashConverters: category crawl, only if ADR 0009's robots check clears it; otherwise deep link.

Refresh cadence: 24h for second-hand sources (stock churns), 72h for new-retail sources (prices move rarely), cron covers wishlisted Games only — same stale-check as OLX.

Outcome: no retailer scraper ships. All four sources are deep links on the Game page; OLX remains the only priced source.

## Consequences

- No shared "search the internet for this title" layer; each source owns its quirks and can break independently.
- All four retailer sources contribute only links until a robots-compliant, headless-reachable discovery path appears; the comparison for those sources has no price. A headed browser or residential proxy is the upgrade trigger, not a code change.
- The OLX seller-profile scrape still uses headless Chromium; do not reuse it for retailer discovery — those pages reject it.
- Adding eBay later still fits the interface, but should be treated as a fifth discovery mechanism, not an argument for a unified one.
