---
name: update-github-info
description: Refresh the GitHub Info page with useful, sourced updates from the GitHub Blog, Changelog, and Awesome Copilot workflows.
intent: Keep Mona's GitHub Info page current with concise, practical guidance backed by official GitHub sources.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
network:
  allowed:
    - github.blog
    - github.com
    - release-assets.githubusercontent.com
    - awesome-copilot.github.com
tools:
  edit: true
  web-fetch: {}
safe-outputs:
  create-pull-request:
    allowed-files:
      - site/content/github-info.md
    base-branch: main
    draft: false
engine:
  id: copilot
  copilot-sdk: true
  model: gpt-5.6-luna
steps:
  - name: Trust workspace for Copilot
    shell: bash
    run: |
      mkdir -p "$HOME/.copilot"
      config="$HOME/.copilot/config.json"
      if [ -f "$config" ]; then
        jq --arg folder "$GITHUB_WORKSPACE" \
          '.trustedFolders = (((.trustedFolders // []) + [$folder]) | unique)' \
          "$config" > "$config.tmp"
      else
        jq -n --arg folder "$GITHUB_WORKSPACE" \
          '{trustedFolders: [$folder]}' > "$config.tmp"
      fi
      mv "$config.tmp" "$config"
---

# Update GitHub Info

Read `notes/mona-notes.md` first. Fetch and review all three sources:

- https://github.blog/latest/
- https://github.blog/changelog/
- https://awesome-copilot.github.com/workflows/

Use web fetch to review the Awesome Copilot workflows source.

Compare relevant, verifiable information from those sources with
`site/content/github-info.md`. Update that file only when you find a useful,
current addition for developers that fits Mona's editorial notes. Keep the
writing short and practical, and link each update to its source. Do not invent
details or make unrelated edits.

When you make a substantive update, open one pull request for Mona to review.
Describe the changes and cite their sources in the pull request. Do not write
directly to `main` or use any write path other than the configured
`create-pull-request` safe output. If none of the sources has a useful update,
or the page already covers the relevant information, call `noop` with a brief
reason.
