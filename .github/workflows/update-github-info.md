---
name: update-github-info
description: Draft website updates for Mona's GitHub Info site from official GitHub sources.
intent: Keep Mona's GitHub Info page useful and current with concise, source-backed guidance for developers.
strict: true
on:
  workflow_dispatch:
  schedule:
    - cron: '17 9 * * *'
permissions:
  contents: read
checkout: {}
engine:
  id: copilot
  copilot-sdk: true
  model: claude-sonnet-5
model-routing: false
network:
  allowed:
    - defaults
    - copilot
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  cli-proxy: false
  bash: false
  edit: {}
  web-fetch: {}
safe-outputs:
  create-pull-request:
    title-prefix: "[mona] "
    base-branch: main
    reviewers: [mona]
    draft: true
    fallback-as-issue: false
    max: 1
    allowed-files:
      - site/content/github-info.md
---

# Update Mona's GitHub Info website

Read `notes/mona-notes.md` before making changes. Also read the current
`site/content/github-info.md` so updates are consistent with the existing site.
Use these sources:

- `notes/mona-notes.md`
- GitHub Blog: https://github.blog/latest/
- GitHub Changelog: https://github.blog/changelog/
- Awesome Copilot workflows: https://awesome-copilot.github.com/workflows/

Web fetch all three URLs above. Include direct links and source context for
claims based on any of these web sources.

Update `site/content/github-info.md` with timely, verifiable, concise and
practical information for readers. Preserve the existing editorial direction,
avoid repeating existing material, and include direct source links and context
for claims from the GitHub Blog, Changelog, or Awesome Copilot workflows. Do not
invent details.

Edit only `site/content/github-info.md`. Do not compile this workflow or edit
workflow source/lock files. If required files or sources cannot be read, report
the blocker and do not open a pull request. If there is no useful update, call
`noop` with a brief reason.

When you make a meaningful update, open one draft pull request targeting `main`
for Mona to review, using the configured `create-pull-request` safe output. Use a
title that mentions Mona or GitHub Info; the configured title prefix identifies
it as Mona's update. Summarize the changes and sources in the PR description.
Never write directly to `main` or use another mechanism to create or push a
branch or pull request.
