---
name: update-github-info
description: Keep Mona's GitHub Info page current with concise, practical updates from official GitHub sources.
intent: Keep Mona's GitHub Info page current with concise, practical, officially sourced updates for developers.
on:
  schedule:
    - cron: "0 9 * * *"
  workflow_dispatch:
  skip-if-match: 'is:pr is:open "gh-aw-workflow-id: update-github-info" in:body'
permissions:
  contents: read
  pull-requests: read
strict: true
engine:
  id: copilot
  copilot-sdk: true
tools:
  bash: false
  cli-proxy: false
  edit: true
  web-fetch:
network:
  allowed:
    - defaults
    - github
    - github.blog
    - github.com
safe-outputs:
  create-pull-request:
    allowed-files:
      - site/content/github-info.md
    base-branch: main
    draft: false
---

# Update GitHub Info for Mona

Read `notes/mona-notes.md` and the current `site/content/github-info.md`. Fetch both
https://github.blog/latest/ and https://github.blog/changelog/ on every run.

Identify only recent, official updates that are useful to developers and not
already covered by the page. Keep summaries short and practical, preserve the
page's existing useful content and editorial angle, and link each update to its
source. Do not add unsupported claims or make changes to any other file.

If either source cannot be fetched, or the available information is insufficient
to make a reliable update, do not edit the page; use `report_incomplete` with a
brief reason. If there is no new, useful information to add, use `noop` with a
brief reason.

When an update is warranted, edit only `site/content/github-info.md` and use the
configured `create-pull-request` safe output to open a pull request against
`main` for Mona to review. Include a concise summary and links to the source
items in the PR description. Never merge the pull request or write directly to
`main`.
