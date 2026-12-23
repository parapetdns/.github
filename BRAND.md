# Parapet brandbook

This is the source of truth for how Parapet looks, sounds, and what customers
are allowed to see. Hosted surfaces (site, dashboard, status, docs, email) follow
it. The self-hosted node admin UI uses the same name and mark, with an
operational light/dark theme.

Brand assets are published in this repo under [`assets/`](assets/). Product
repos carry copies of the same files.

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
- Do not recolour, rotate, outline, or add glow or other effects.
- Use `mark.svg` on product UI, `wordmark.svg` / `wordmark-dark.svg` on light / dark backgrounds, `app-icon.svg` for avatars.
- Every web surface sets a browser tab icon: `favicon.svg`, the bare shield with no tile.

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
| Cyan | `#22d3ee` | Links, small icons |
| Blue | `#3b5bfd` | Logo, primary buttons, selection, focus, charts |
| OK | `#34d399` | Allowed, operational |
| Warn | `#fbbf24` | Paused, caution |
| Bad | `#fb7185` | Blocked, outage |
| Rewrite | `#c4b5fd` | Local / rewrite results |

The logo is a solid blue shield with a white bolt. Do not use gradients on the
logo, text, buttons, borders, or backgrounds.

The older ink `#0b1220` is retired. New work uses `#07080c`.

Node admin (self-hosted) keeps light and dark operational palettes. Accent stays
in the same blue family.

## Type

- UI and site: Inter, then `system-ui`, `-apple-system`, `Segoe UI`, Roboto.
- Code, DNS names, keys: `ui-monospace`, SFMono-Regular, Menlo, Consolas.
- Hosted body: 16–17px site, 13px dashboard. Dashboard inputs are 16px on iPhone and iPad only, where a smaller size makes the browser zoom.
- Headings: tight tracking, weight 600. On the site a second phrase may be muted.
- Section labels are small, muted, and in sentence case. No all-caps.

## Layout and motion

Clean and quiet. Content first, one accent, nothing decorative.

- Flat dark page. No aurora, grid, glow, or gradient fills.
- Hairline borders separate things, not shadows. Shadows are for menus and dialogs only.
- Radius: 6px for controls, 8px for cards.
- One solid blue primary button per view. Everything else is neutral. Red is only for destructive actions.
- Row actions stay quiet until the row is hovered or focused, and are always visible on touch.
- Motion is short and functional, never hides content, and stops under `prefers-reduced-motion`.
- Focus: 2px cyan or blue outline, never removed.
- No emoji in product UI. Icons are stroke SVGs on a 24px grid.

### Dashboard

- Desktop: a fixed left sidebar holds the profile switcher, the profile's pages, workspace pages, help, and account. Each page has one slim header with its name, status, and actions.
- Phone: the sidebar becomes a drawer, and a bottom bar holds the most used pages. Buttons and fields are 32–36px tall on touch screens (28px inside segmented controls), and pages never scroll sideways.
- `Ctrl K` or `Cmd K` opens the jump menu.
- Settings are rows: name and help text on the left, control on the right. On/off settings are switches.
- Save lives in the page header, always in the same place.

## Voice

Plain, short, specific. Talk to a person setting up a phone or a router.

- Say what happened and what to do.
- Prefer “DNS server”, “profile”, “device”, “blocklist”.
- Do not name competitors.
- Do not name hosting vendors, regions, clusters, or internal tools.
- Do not say “upstream”, “node sync”, “homelab”, “datacenter”, or “PoP” to customers.

Examples:

- Yes: “DNS servers now pick up your profile changes more reliably.”
- No: “Second-site snapshot poll retry.”

## Surfaces

| Surface | Theme | Wordmark |
|---|---|---|
| parapetdns.com | Dark, flat | lowercase lockup |
| app.parapetdns.com | Dark, flat | lowercase lockup |
| status.parapetdns.com | Dark, flat | lowercase lockup |
| Account email | HTML with a plain text copy: dark card, logo, solid blue top strip and button | “Parapet” |
| Node admin UI | Light / dark operational | “Parapet” |
| blocklists README | GitHub light/dark | wordmark images |

Status components use customer names only: Dashboard, API, DNS, DNS (second
server). Do not print internal hostnames or site codes.

## Customer disclosure

Customers may see:

- Public hostnames: `parapetdns.com`, `app.`, `api.`, `dns.`, `status.`
- The DNS server addresses published in the docs
- Their own profile IDs, device keys, and query logs
- Protocol, device name, and whether filtering is paused

Customers must not see:

- Site or node codes, or anything that tells servers apart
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
