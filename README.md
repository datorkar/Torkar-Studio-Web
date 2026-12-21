# Portfolio + blog (Hugo)

Static site: Markdown in, plain HTML out. No database, no CMS, no theme dependency — every template is in `layouts/`.

## 1. Run it locally
Install Hugo (one binary): `winget install Hugo.Hugo.Extended` · `brew install hugo` · or `pip install hugo`.

```
hugo server -D        # http://localhost:1313, live-reloads, -D shows drafts
```

## 2. Make it yours
| What | Where |
|---|---|
| Name, role, email, social links, domain, "available" badge | `hugo.toml` |
| Home intro paragraph | `content/_index.md` |
| About / services page | `content/about.md` |
| Projects | `content/work/*.md` (`weight` = order, lower first) |
| Blog posts | `content/blog/*.md` |
| Images | `static/images/` → reference as `/images/file.jpg` |
| Colours, fonts, spacing | `assets/css/main.css` (variables at the top) |
| HTML structure | `layouts/` |

## 3. Write a post
```
hugo new blog/my-thought.md       # creates a draft with front matter
```
```yaml
---
title: "My thought"
date: 2026-12-10
tags: ["rendering", "ai"]         # becomes /tags/rendering/ etc.
draft: true                       # delete this line (or set false) to publish
---
Markdown here. Code blocks get syntax highlighting. Raw HTML (video embeds) works.
```
New project: `hugo new work/my-project.md`, fill in `summary`, `client`, `role`, `tools`, `cover`.

## 4. Host it
Build: `hugo --minify` → everything is in `public/`. Upload that folder anywhere.

**Option A — GitHub Pages (free, easiest, workflow included)**
1. Push this folder to a GitHub repo (branch `main`).
2. Repo → Settings → Pages → Source: **GitHub Actions**.
3. Every push now rebuilds and deploys. Custom domain: same Pages settings page + a CNAME DNS record.

**Option B — Cloudflare Pages / Netlify (free)**
Connect the repo; build command `hugo --minify`, output dir `public`, env var `HUGO_VERSION=0.172.0`.

**Option C — your own server (VPS / home box)**
Install [Caddy](https://caddyserver.com) (auto HTTPS) with a `Caddyfile`:
```
yourdomain.com {
    root * /var/www/site
    file_server
    encode gzip
}
```
Deploy: `hugo --minify && rsync -avz --delete public/ user@server:/var/www/site/`

Set `baseURL` in `hugo.toml` to your real domain before building for A/C-with-own-domain.
