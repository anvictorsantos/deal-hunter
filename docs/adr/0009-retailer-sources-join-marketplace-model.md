# ADR 0009: Retailer chains join the Marketplace model; no separate Retailer concept

- Status: Accepted
- Date: 2026-12-10

## Context

OLX.pt is a classifieds marketplace: adverts published by individual sellers, matched to a Game, with a Seller and a trust score. The next sources are retailer chains — CeX, Worten, Fnac, CashConverters — which publish a fixed catalogue product per title, have stock instead of adverts, and have no seller. Adding them raises three questions: whether they are a different domain concept, whether they share the Listing pipeline, and how new-retail prices sit beside used-OLX prices.

Research (2026-12-10) found no official product API at any of the four. Worten exposes JSON-LD and an unauthenticated same-origin product API; CeX exposes an unauthenticated detail API keyed by EAN; CashConverters renders JSON-LD on clean product URLs; Fnac is behind DataDome and needs a browser. CashConverters' `robots.txt` carries a bad-bot block that appears to end in `Disallow: /` for `User-agent: *`, so it is not cleared for scraping.

## Decision

Treat retailer chains as Marketplaces. No new `Retailer` term, no `kind` column, no separate pipeline.

- A retailer Listing has `seller` null, `externalId` = the product's SKU/EAN, `condition` from the product (`isNewBox` at CeX, condition in JSON-LD elsewhere).
- Reuse `Listing`, `PriceSnapshot`, `matchesGame` and `refreshListingsForGame`. In-stock only: an out-of-stock product's Listing is deleted; its snapshots remain.
- CeX `sellPrice` is the Listing price; `cashPrice` is a trade-in signal, not a buy price. CeX ships as a deep link for now: its sitemap lists ~140k EANs with no titles, and every catalogue/search endpoint returns 403 while robots.txt disallows `stext` search. Per-EAN detail calls cannot serve discovery.
- Comparison ranks priced Listings cheapest-first with condition; sources without a reachable scrape appear as search links, never as fabricated prices.
- A blocked or unmatched source degrades to a deep link.
- Scraping stance matches OLX: low-volume, public product pages, no bulk catalogue dumps. All four retailer chains ship as deep links; none has a discovery path that is both robots-compliant and reachable from a headless server.

## Consequences

- `prisma/schema.prisma` needs no change: `sellerId`, `condition` and `marketplace` are already nullable/plain.
- Trust scoring and Seller resolution are skipped for retailer Listings; callers that assume a seller must tolerate null.
- Retailer titles carry edition/region tokens; matching requires the platform token and must drop ambiguous titles rather than guess.
- The retailer-vs-classifieds distinction lives in behaviour (no seller, stock, role split), not in the model. If a third source type appears (auction, rental), revisit.
- robots.txt and anti-bot behaviour are external and can change; each source must be re-verified before shipping.
