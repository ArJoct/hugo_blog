---
title: "Firebase Hosting Config, Explained Line by Line"
date: 2026-08-03
draft: false
tags: ["firebase", "hosting"]
categories: ["tutorial"]
---

`firebase.json` for a Hugo site is short, but every line does something
specific worth understanding rather than copy-pasting blindly.

```json
{
  "hosting": {
    "public": "public",
    "ignore": ["firebase.json", "**/.*", "**/node_modules/**"],
    "cleanUrls": true,
    "rewrites": [
      { "source": "**", "destination": "/index.html" }
    ]
  }
}
```

**`public`** — points Firebase at Hugo's build output folder. Hugo writes
the generated site to `public/` by default, so this has to match wherever
`hugo` actually puts the files.

**`ignore`** — keeps dotfiles, `firebase.json` itself, and any stray
`node_modules` out of the deployed bundle. Doesn't affect the build, just
keeps the deployed artifact clean.

**`cleanUrls`** — strips `.html` from served URLs, so `/posts/my-post.html`
becomes `/posts/my-post`. Matches how Hugo's `cleanUrls`-style permalinks
already look, so links stay consistent.

**`rewrites`** — sends every unmatched route to `index.html`. This is a
single-page-app pattern, and it's technically unnecessary for a fully
static multi-page Hugo site — but it's harmless here and mainly useful if
the site later adds a client-side-routed section.

## One-time setup

None of this file needs to change often. The only thing worth revisiting
per-project is `public` — if you ever change Hugo's `publishDir` in
`config.toml`, update this to match or the deploy will silently serve an
empty (or stale) directory.
