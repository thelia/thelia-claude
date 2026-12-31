# HTTP layer and cache

## Costly 404s on static files

A missing static file (a deleted thumbnail, an old image, a robot probe, `apple-touch-icon.png`) is not answered by Apache: the rewrite rules hand it to the front controller, which boots Thelia, starts a session, runs SQL and renders the full 404 page.

Answer at the web server instead. Reject a missing file with a static extension, except for the routes Thelia itself serves with an extension:

```apache
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_URI} \.(?:jpe?g|png|gif|webp|avif|svg|ico|css|js|map|woff2?|ttf)$ [NC]
RewriteCond %{REQUEST_URI} !^/admin/
RewriteCond %{REQUEST_URI} !^/api/
RewriteCond %{REQUEST_URI} !^/robots\.txt$
# ... one line per route found below
RewriteRule ^ - [R=404,L]
```

Build the allow-list from the application, not from memory: `bin/console debug:router` and keep every route whose path ends with an extension or contains a placeholder that can carry one. Typical entries are the `/admin/` and `/api/` prefixes, media libraries, feeds and sitemaps, `robots.txt`, and image routes that carry a hash. When in doubt, a route goes to PHP: a wrong 404 is worse than a slow one.

Side effect to check: a RewriteUrl redirect rule that targeted an image no longer applies, since the request never reaches PHP. Search the rules for image targets before deploying, and move those redirects to the web server.

## Shared cache and reverse proxy

The mechanism is in the Thelia 3 skill, `references/front-office.md`, "Shared cache of public pages" (core 3.4 and later). The operations side:

- A proxy that passes whenever a cookie is present caches nothing on a shop that sets a session cookie. The core strips the session cookie on shared pages; check that the proxy sees the stripped response.
- A `Vary: User-Agent` header fragments the cache into one copy per browser string. It is often added by a hosting-provider macro, for example a `SameSite` cookie rule conditioned on the `User-Agent`. Have it removed once the payment modules are checked: when every bank and PayPal return comes back as a GET request (or as a server-to-server notification), `SameSite=Lax` keeps the session and the macro is not needed; a return posted by the bank to the shop still needs `SameSite=None`.
- Without a tag-based purge module on the proxy (`xkey` for Varnish), a purge by key does nothing and a page stays stale until its TTL (`shared_cache_ttl`). Pick the TTL knowing that.
- **After every deployment, purge the whole host.** Compiled asset names change, and a kept page then calls files that no longer exist.
- Verify with `curl -sI <url>` twice: the proxy's age header must rise on the second call. A page with a cookie, a cart or a form with a session token stays private, which is expected. To make a page with a form shareable, list the token id of the form (its name, unless it sets `csrf_token_id`) under `framework.csrf_protection.stateless_token_ids`.

## Assets served by PHP

A module that serves its JS or CSS through a route (an address like `/module/app.js?v=<hash>`) pays a kernel boot, a session and a `Set-Cookie` per request, and the proxy will not keep the response because of the cookie.

Publish those assets as real files under `public/` at deployment, at the same address. Add a deployment check that stops the release when the copy is missing: otherwise, after a module update, the web server serves the old file under the new `?v=` and browsers keep it for a year.

## Expiry headers

`ExpiresByType application/javascript` does not match a server that sends `.js` as `text/javascript`. Declare both types (and the matching CSS, font and image types) and verify the response header with `curl -sI`.

## LiveComponents that refresh on focus

The `live-refresh-on-focus` Stimulus controller re-renders a component each time the browser tab regains focus. On an expensive component, such as a cart summary that computes totals, that is a server render for each tab switch.

Replace it with a synchronisation between tabs (the `storage` event: the tab that changed the cart writes a key, the others refresh once), and compute only what the component displays.
