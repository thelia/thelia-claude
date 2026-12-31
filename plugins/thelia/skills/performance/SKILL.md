---
name: performance
description: "Thelia 3 shop performance: slow shop, performance audit, shared cache or reverse proxy, sessions piling up, costly 404s, PHP-FPM access and slow logs, assets served by PHP, LiveComponent refreshes, MySQL tuning. Use when a shop is slow or before writing a performance ticket."
---

# Thelia 3 performance

Measure first, fix second, measure again off-peak. Most of the cost of a slow Thelia shop is requests that should never have reached PHP, not slow pages.

## Method

1. Read the PHP-FPM access log and the slow log before touching anything: [references/diagnosis.md](references/diagnosis.md).
2. Read the core code behind a suspicion before writing a ticket about it. Refute a hypothesis with a measurement when a measurement is cheap.
3. Fix at the cheapest layer: the web server answers what PHP does not need to see, the proxy keeps what is public, PHP only runs what is dynamic.
4. Measure again, outside the traffic peak, with the same aggregation.

## Index

| Symptom or question | Read |
|---|---|
| Where does the time go? Which requests cost the CPU? | [references/diagnosis.md](references/diagnosis.md) |
| Static files that 404, shared cache and proxy operations, assets served by PHP, expiry headers, LiveComponent refreshes | [references/http-and-cache.md](references/http-and-cache.md) |
| Session files piling up, RewriteUrl error table, InnoDB buffer pool, query cache | [references/sessions-and-database.md](references/sessions-and-database.md) |

How the core shares public pages (`shared_cache_mode`, `SharedCacheContributorInterface`) is documented in the Thelia 3 skill, `references/front-office.md`, section "Shared cache of public pages". This skill only covers the operations side.

## Always true

- A visitor who only reads pages gets no session: it opens on the first write (cart, login, a form token kept in the session). A module that writes to the session on every page gives each visit, bots included, a session file and a private page.
- Every request that reaches PHP boots the whole kernel. A missing static file, an asset served by a route or a refresh of an expensive component each pay that price.
- Anything the proxy can keep must not carry a cookie, a `Vary: User-Agent` or a session-dependent block.
