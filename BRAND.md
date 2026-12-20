# Parapet brandbook

This is the source of truth for how Parapet looks, sounds, and what customers
are allowed to see. Hosted surfaces (site, dashboard, status, docs, email) follow
it. The self-hosted node admin UI uses the same name and mark, with an
operational light/dark theme.

Canonical assets live in [`parapetdns/parapet` `assets/brand/`](https://github.com/parapetdns/parapet/tree/main/assets/brand)
and are mirrored in this repo under `assets/`.

## Name

| Use | Form |
|---|---|
| Prose, titles, email, legal | **Parapet** |
| Logo lockup next to the mark | `parapet` (lowercase wordmark only) |
| Binary, image, config paths | `parapet` |
| Hosted product | Parapet. Do not say Parapet Cloud to customers. |

The operator is **McLaughlin Solutions LLC**. Support is `support@parapetdns.com`.

## Mark

The mark is a crenellated shield carrying a bolt: filtering that stays fast.

- Keep clear space of at least one battlement width.
- Do not recolour, rotate, outline, or add effects beyond the existing cyan glow on dark surfaces.
- Use `mark.svg` on product UI, `wordmark.svg` / `wordmark-dark.svg` on light / dark backgrounds, `app-icon.svg` for avatars.

## Colour

Hosted surfaces are dark only.

| Token | Hex | Role |
|---|---|---|
| Background | `#07080c` | Page |
| Background raised | `#0d0f16` | Alt bands |
| Surface solid | `#0e1017` | Cards, inputs |
| Text | `#eef1f7` | Body |
| Muted | `#9aa3b5` | Secondary |
| Dim | `#5f687b` | Meta, hostnames |
| Cyan | `#22d3ee` | Gradient start, links, eyebrows |
| Blue | `#3b5bfd` | Gradient mid, focus |
| Violet | `#a855f7` | Gradient end |
| OK | `#34d399` | Allowed, operational |
| Warn | `#fbbf24` | Paused, caution |
| Bad | `#fb7185` | Blocked, outage |
| Rewrite | `#c4b5fd` | Local / rewrite results |

Gradient: `linear-gradient(100deg, #22d3ee, #3b5bfd 50%, #a855f7)`.

The older ink `#0b1220` is retired. New work uses `#07080c`.

Node admin (self-hosted) keeps light and dark operational palettes. Accent stays
in the same blue family. It does not use the marketing aurora.

## Type

- UI and site: Inter, then `system-ui`, `-apple-system`, `Segoe UI`, Roboto.
- Code, DNS names, keys: `ui-monospace`, SFMono-Regular, Menlo, Consolas.
- Hosted body: 16–17px site, 14px dashboard.
- Headings: tight tracking, heavy weight. Gradient on one phrase, never on a whole paragraph.

## Layout and motion

- Dark page, faint grid, three aurora blobs. Motion stops under `prefers-reduced-motion`.
- Cards: 16px radius on the site and status page; 10–16px on the dashboard.
- Pills and primary buttons use the gradient or a solid blue fill with white text.
- Focus: 2px cyan or blue outline, never removed.
- No emoji in product UI. Icons are 24px stroke SVGs.

## Voice

Plain, short, specific. Talk to a person setting up a phone or a router.

- Say what happened and what to do.
- Prefer “DNS server”, “profile”, “device”, “blocklist”.
- Do not name competitors.
- Do not name hosting vendors, regions, clusters, or internal tools.
- Do not say “upstream”, “node sync”, “homelab”, “datacenter”, or “PoP” to customers.

Examples:

- Yes: “DNS servers now pick up your profile changes more reliably.”
- No: “iad2 snapshot poll retry.”

## Surfaces

| Surface | Theme | Wordmark |
|---|---|---|
| parapetdns.com | Dark neon | lowercase lockup |
| app.parapetdns.com | Dark neon | lowercase lockup |
| status.parapetdns.com | Dark neon | lowercase lockup |
| Account email | Plain text, branded | “Parapet” |
| Node admin UI | Light / dark operational | “Parapet” |
| blocklists README | GitHub light/dark | wordmark images |

Status components use customer names only: Dashboard, API, DNS, DNS (second
server). Do not print internal hostnames or site codes.

## Customer disclosure

Customers may see:

- Public hostnames: `parapetdns.com`, `app.`, `api.`, `dns.`, `status.`
- The anycast or service IP published in the docs
- Their own profile IDs, device keys, and query logs
- Protocol, device name, and whether filtering is paused

Customers must not see:

- Site or node codes (`iad1`, `iad2`, and similar)
- Which server answered a query, link, or check
- Control-plane internals: snapshot, node tokens, `/v1/nodes/…`
- Hosting, region, cluster, or vendor names
- Software versions of the DNS servers
- Other customers’ data, or secrets in logs and error pages

CHAOS `id.server`, NSID, and version answers stay off on hosted DNS servers.
The Check my DNS reply does not include a site code.

## Implementation

- Site tokens: `parapet-cloud/internal/site/static/style.css`
- Dashboard tokens: `parapet-cloud/web/src/app.css`
- Status tokens: `parapet-cloud/internal/status/style.go`
- Node admin tokens: `parapet/web/src/app.css`
- Copy tests: `parapet-cloud/internal/site/site_test.go` and `parapet-qa` `site.copy-hygiene`

A user-visible change also gets a changelog bullet on parapetdns.com/changelog.
