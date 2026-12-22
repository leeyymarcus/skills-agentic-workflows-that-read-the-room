---
name: update-github-info
description: Refresh the GitHub Info page with useful, sourced updates from the GitHub Blog and Changelog.
intent: Keep Mona's GitHub Info page current with concise, practical guidance backed by official GitHub sources.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - github.blog
    - github.com
tools:
  edit: true
  web-fetch: {}
safe-outputs:
  create-pull-request:
    allowed-files:
      - site/content/github-info.md
    base-branch: main
    draft: false
---

# Update GitHub Info

Read `notes/mona-notes.md` first. Fetch and review both:

- https://github.blog/latest/
- https://github.blog/changelog/

Compare relevant, verifiable information from those sources with
`site/content/github-info.md`. Update that file only when you find a useful,
current addition for developers that fits Mona's editorial notes. Keep the
writing short and practical, and link each update to its GitHub Blog or
Changelog source. Do not invent details or make unrelated edits.

When you make a substantive update, open one pull request for Mona to review.
Describe the changes and cite their sources in the pull request. Do not write
directly to `main` or use any write path other than the configured
`create-pull-request` safe output. If neither source has a useful update, or
the page already covers the relevant information, call `noop` with a brief
reason.
