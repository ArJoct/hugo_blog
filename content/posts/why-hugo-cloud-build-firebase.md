---
title: "Why Hugo + Cloud Build + Firebase"
date: 2026-08-17
draft: false
tags: ["hugo", "cloud-build", "firebase", "devops"]
categories: ["blog"]
---

There are dozens of ways to host a blog. Here's why this one is built on
Hugo, Google Cloud Build, and Firebase Hosting specifically.

## Hugo: fast, no runtime

Hugo compiles Markdown into plain HTML/CSS/JS at build time. There's no
server-side runtime to patch, no database to back up, and builds finish in
well under a second for a site this size. That simplicity is the whole
point — fewer moving parts means fewer things that break at 2am.

## Cloud Build: the pipeline, not the point

Cloud Build handles two jobs: pull the Hugo binary and Firebase CLI, then
run `hugo` and `firebase deploy`. It's intentionally boring — a shell
script wrapped in YAML. The value isn't in the tool being clever, it's in
never having to remember the deploy steps manually again.

## Firebase Hosting: CDN + SSL, zero config

Firebase Hosting gives free SSL, a global CDN, and clean URL rewriting out
of the box. For a static site, that's basically the entire hosting problem
solved without touching a load balancer or DNS provider directly.

## The result

Push a Markdown file → Cloud Build rebuilds the site with Hugo → Firebase
serves the new version. That's the whole workflow this blog is built to
demonstrate, one post at a time.
