# ADR 0010: Per-source discovery; no shared search API

- Status: Accepted
- Date: 2026-12-10

## Context

`MarketplaceSource.search(query)` exists so sources are interchangeable, but the four retailer sites expose different discovery surfaces, and only some are reachable:

| Source | Discovery | Notes |
| --- | --- | --- |
| Worten | unauthenticated same-origin search API; JSON-LD on `/produtos/` | robots disallows `/search` and `/api`; the product API path is distinct |
| CeX | sitemap lists every product URL (`product-detail/?id=<EAN>`); detail API by EAN | site search is Cloudflare-challenged; detail is not |
| CashConverters | category HTML tiles → product JSON-LD | no sitemap; robots ambiguity above (ADR 0009) |
| Fnac | `SearchResult` pages and product JSON-LD | DataDome: headless browser required; curl gets the maintenance page |

## Decision

Keep `MarketplaceSource` as the caller-facing contract but let each implementation choose its discovery mechanism:

- Worten and Fnac: per-Game title search.
- CeX: build a local title→EAN index once from the sitemap and detail headers, then look up locally per Game.
- CashConverters: category crawl, only if ADR 0009's robots check clears it; otherwise deep link.

Refresh cadence: 24h for second-hand sources (stock churns), 72h for new-retail sources (prices move rarely), cron covers wishlisted Games only — same stale-check as OLX.

Rollout order: CeX → Worten → CashConverters (conditional) → Fnac, each gated on a live per-Game lookup working end-to-end.

## Consequences

- No shared "search the internet for this title" layer; each source owns its quirks and can break independently.
- The CeX index is a new local artefact that needs re-sync and may go stale; lookups must tolerate a miss by falling back to a deep link.
- Fnac runs a headless browser in the same process as OLX seller-profile scraping; if that proves unstable, Fnac remains a deep link.
- Adding eBay later still fits the interface, but should be treated as a fifth discovery mechanism, not an argument for a unified one.
