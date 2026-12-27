# Contributing a Android App to whynotopen.com

Every Android app on **whynotopen.com** is a single folder in `TRUCE-and-PEACE/wno-androidapp`.

## 1. Copy `_example/`

Create a lowercase folder `<app-slug>/` matching `^[a-z0-9][a-z0-9_-]{0,63}$` with:

``text
<app-slug>/
├── README.md       # YAML frontmatter (title, homepage, tagline, version, tags)
└── releases.conf   # github_sources = owner/repo, tag_prefix = v
``

## 2. Rules

- **Supported assets:** Attach `.apk`, `.aab` to your GitHub Releases.
- **Safe URLs only:** `homepage` in `README.md` must use `https://` or `http://`, and `github_sources` in `releases.conf` must be `owner/repo`.
- **Direct download:** Users download straight from your GitHub Release asset via `/api/download/<app-slug>?platform=android` without leaving `whynotopen.com`.
- **No auto-merge:** PRs are validated automatically and merged after maintainer review.
