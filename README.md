# monzero.cv

A free, beginner-friendly community site about Monzero (XMZ): a tap game
(Block Rush), ten small arcade games, plain-English guides (what XMZ is,
XMZ vs Monero, mining, wallets, trading, FAQ, links) and a small news
section with RSS.

Live site: https://www.monzero.cv/

This is an independent community site. It is not monzero.org. Nothing here
is financial advice; there are no price predictions, bets, deposits or paid
items in the games. Never share your seed phrase with anyone.

## How it is built

Plain HTML, CSS and JavaScript in static files. No framework, no build
step, no external libraries, no analytics and no trackers set by the site
itself. Each page carries its own inline styles and scripts.

- `index.html` — main tap game, the ten arcade games, live network stats
  (fetched from the public pool API; the games still work if it is down)
- Guide pages: `what-is-xmz.html`, `xmz-vs-monero.html`, `mining.html`,
  `wallets.html`, `trade.html`, `faq.html`, `links.html`
- `news.html` + `news/` — articles and `news/feed.xml` (RSS)
- `robots.txt`, `sitemap.xml`, `llms.txt`, `llms-full.txt`, `_headers`,
  `404.html`, icons and `og.png` (social preview image)

Scores and bests are saved only in the player's own browser
(localStorage). There is no backend, database or account system.

One labelled "Sponsored" ad slot (A-Ads) sits below the guides on the
home page; it is lazy-loaded and collapses if no ad loads. The "Ask AI"
button links to a Telegram guide (referral link, labelled on the site).

## How to publish

The site is hosted on Cloudflare Pages (free plan) with the custom domain
www.monzero.cv (the apex redirects to www, preserving the path).

Current method (direct upload): zip the contents of this folder (files at
the zip root, no wrapper folder) and upload it as a Production deployment
in the Cloudflare Pages project.

Planned method (git): connect this repository to Cloudflare Pages so every
push to the main branch publishes automatically. Note: a Pages project
created by direct upload cannot simply be switched to git integration —
a new Pages project is created from the repo, tested on its pages.dev
address, and only then is the custom domain moved to it (see the
maintainer notes before doing this; do not move the domain until the new
project is verified).

## How to roll back

- Direct upload: in Cloudflare Pages, open the project's deployments and
  roll back / redeploy the previous Production deployment.
- Git (once connected): revert the bad commit and push; Cloudflare
  republishes the previous version. Every version stays in git history,
  so a bad edit can be undone in about a minute.

## Licence

Licence choice is pending the site author's confirmation (MIT suggested —
see below). Until a `LICENSE` file is added, no reuse rights are granted
beyond viewing the code.

- **MIT** (suggested): anyone may copy, change, reuse and even sell the
  code, as long as they keep the copyright and licence notice. The author
  gives no warranty. Simple and permissive; forks do not have to share
  their changes back.
- **GPL** (alternative): anyone may copy and change the code, but if they
  distribute a changed version they must also publish their source under
  the same GPL terms. This keeps derivatives open, but is stricter and
  can deter some reuse.

## Assets that are not the site author's to licence

The following are excluded from any licence the author grants for this
repository; they belong to their respective owners and are used here only
to identify/link to those projects:

- The Monzero name, logo and coin artwork in `og.png`, `icon-192.png`,
  `apple-touch-icon.png` and `favicon.ico` (supplied via the Monzero
  community kit).
- Names, tickers and logo-style marks of other coins drawn in the games
  (e.g. BTC, ETH, XMR and the other privacy/big coins) — trademarks of
  their respective projects, drawn in code for identification in gameplay.
- Some starting texts/structure supplied by the Monzero community kit and
  an AI-generated starter game file that the author then adapted; treat
  those parts as community/AI-assisted material, not solely the author's
  original work.
- External services linked or embedded (pool API, A-Ads, Telegram) remain
  under their own terms.

Sounds are generated in code with WebAudio; there are no audio files.
