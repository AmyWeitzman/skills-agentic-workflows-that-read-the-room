---
name: update-github-info
description: Refresh GitHub Info content using official GitHub Blog and Changelog updates.
intent: Keep the GitHub Info page practical and current using verified official GitHub updates.
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
strict: true
model: gpt-4.1
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  bash: [curl]
  edit: true
safe-outputs:
  create-pull-request:
    allowed-files:
      - site/content/github-info.md
    base-branch: main
    draft: false
    max: 1
---

# Update GitHub Info

Read `notes/mona-notes.md` and the existing `site/content/github-info.md` first.
Fetch each source with shell `curl --allow-url <host>`: use `github.blog` for
the first two and `awesome-copilot.github.com` for the third. Copilot API-proxy
mode disables its native web-fetch tool.

- https://github.blog/latest/
- https://github.blog/changelog/
- https://awesome-copilot.github.com/workflows/

Update only `site/content/github-info.md`. Keep its practical developer focus
and concise style. Select recent, useful updates supported by the fetched
official sources, and include a source link for each update. Do not invent
details or replace the page's existing editorial guidance with an unverified
announcement.

If either source cannot be fetched or its content does not support a reliable
update, do not guess; report the blocker as incomplete. If there is no useful
change or the page is already current, call `noop` with a brief reason.

When you make a meaningful update, open one non-draft pull request for Mona to
review against `main`. Describe the changes and cite the source pages in the pull
request. Use the configured `create-pull-request` safe output only; do not push
changes directly to `main`, merge the pull request, or write to GitHub through
another tool.
