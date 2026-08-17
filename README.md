# Blogging with Hugo and Cloud Build

A static blog about building and shipping static sites — built with
[Hugo](https://gohugo.io/), styled with the **Hello Friend NG** theme, and
automatically built & deployed to **Firebase Hosting** via a **Google
Cloud Build** pipeline.

> This project was originally assembled while working through a Google Cloud
> Skills Boost / Qwiklabs-style tutorial on CI/CD for static sites. It's now
> a fully working site with real content, not just a scaffold.

**Site purpose:** short, practical posts about the exact stack this site
runs on — Hugo, Cloud Build, and Firebase Hosting — written as reference
notes for setting this pipeline up again in the future. Includes:

- An [About](content/about.md) page explaining the stack
- Three real posts walking through why this stack was chosen, how the
  `cloudbuild.yaml` pipeline works, and what each line of `firebase.json`
  does
- Working tags, categories, RSS feed, dark/light theme toggle, and social
  links — all enabled via `config.toml`

---

## What this project actually is

| Piece | Role |
|---|---|
| **Hugo** | Generates the static site (HTML/CSS/JS) from Markdown content in `content/`. |
| **Hello Friend NG theme** | Provides the look & feel — dark/light mode, syntax highlighting, social icons, etc. Lives in `themes/hello-friend-ng/`. |
| **Google Cloud Build** | CI pipeline that installs Hugo + the Firebase CLI, builds the site, and deploys it — defined in `cloudbuild.yaml`. |
| **Firebase Hosting** | Serves the built site (the `public/` folder) — configured in `firebase.json`. |

In short: push content changes → Cloud Build builds the site with Hugo →
Firebase Hosting serves the result. No manual deploy steps required once the
trigger is wired up.

---

## Project structure

```
.
├── config.toml              # Hugo site configuration
├── cloudbuild.yaml           # CI/CD pipeline: build + deploy
├── firebase.json             # Firebase Hosting configuration
├── .gitignore
├── archetypes/
│   └── default.md            # Template used by `hugo new`
├── content/
│   ├── about.md               # About page
│   └── posts/
│       ├── why-hugo-cloud-build-firebase.md
│       ├── setting-up-cloud-build-for-hugo.md
│       └── firebase-hosting-config-explained.md
├── layouts/                  # (optional) site-specific layout overrides
├── static/                   # (optional) static assets (images, files)
├── data/                     # (optional) data files for templates
└── themes/
    └── hello-friend-ng/       # Third-party theme (MIT licensed)
        ├── theme.toml
        ├── README.md
        ├── CHANGELOG.md
        ├── CONTRIBUTING.md
        ├── LICENSE.md
        └── .eslintrc.yml
```

---

## Getting started locally

**Prerequisites:** [Hugo (extended)](https://gohugo.io/installation/) and
the [Firebase CLI](https://firebase.google.com/docs/cli) installed.

```bash
# Serve the site locally with live reload
hugo server -D

# Create a new post
hugo new posts/my-new-post.md
# then edit content/posts/my-new-post.md and set draft: false when ready

# Build the static site into ./public
hugo
```

## Deploying manually

```bash
firebase login
firebase deploy --project <your-firebase-project-id> --only hosting
```

## Deploying via Cloud Build (automated)

`cloudbuild.yaml` defines a pipeline that:

1. Downloads the Firebase CLI.
2. Downloads the pinned Hugo release (`_HUGO_VERSION` substitution).
3. Runs `hugo` to build the site.
4. Runs `firebase deploy` against the project set in `_FIREBASE_PROJECT_ID`.

To use it, connect this repo to Cloud Build and set the substitution
variables (or edit the defaults directly in `cloudbuild.yaml`):

```yaml
substitutions:
  _HUGO_VERSION: "0.96.0"
  _FIREBASE_PROJECT_ID: "your-firebase-project-id"
```

> ⚠️ The original file had a Firebase project ID hardcoded to a temporary
> lab environment (`qwiklabs-gcp-...`). That's been replaced with a
> substitution variable — set `_FIREBASE_PROJECT_ID` to your real project.

---

## Notes on cleanup

- `firebase-debug.log` (from the original upload) was a leftover local debug
  log from an interrupted `firebase init` run — it's not part of this
  project and is safely ignored via `.gitignore`.
- `.hugo_build.lock` is created automatically by Hugo during builds and
  should never be committed — it's covered by `.gitignore` too.

---

## License

The **Hello Friend NG** theme is MIT licensed — see
[`themes/hello-friend-ng/LICENSE.md`](themes/hello-friend-ng/LICENSE.md).
Site content in `content/` is yours to license as you see fit.
