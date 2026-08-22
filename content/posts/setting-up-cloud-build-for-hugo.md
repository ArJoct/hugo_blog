---
title: "Setting Up Cloud Build to Deploy a Hugo Site"
date: 2026-08-10
draft: false
tags: ["cloud-build", "hugo", "ci-cd"]
categories: ["tutorial"]
---

A minimal `cloudbuild.yaml` for deploying a Hugo site to Firebase Hosting
needs exactly three things: the Firebase CLI, a pinned Hugo binary, and a
deploy command.

## The pipeline, step by step

**1. Fetch the Firebase CLI** — downloaded directly as a binary rather than
via `npm install`, which keeps the build step fast and avoids Node version
drift between local and CI environments.

**2. Fetch a specific Hugo release** — pinning the version with a
substitution variable (`_HUGO_VERSION`) means builds stay reproducible even
after new Hugo versions ship. Nothing is worse than a deploy that only
breaks in CI because it picked up a newer compiler than what you tested
locally.

**3. Build and deploy** — run `hugo` to generate `public/`, then
`firebase deploy --only hosting` to push it. Scoping the deploy to
`--only hosting` avoids accidentally touching Firestore rules, functions,
or other project resources that might live in the same Firebase project.

## Substitution variables

Keeping the Hugo version and the target Firebase project as substitution
variables (rather than hardcoded) means the same `cloudbuild.yaml` can be
reused across a staging project and a production project just by changing
a trigger's variables — no code changes required.

## What to watch for

- Cloud Build's default image doesn't have Hugo preinstalled — always
  fetch a specific extended release if the theme uses SCSS.
- `firebase deploy` needs a service account with Hosting deploy
  permissions if it's running unattended in CI, not a personal login.
