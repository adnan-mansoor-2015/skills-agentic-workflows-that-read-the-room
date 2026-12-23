---
name: update-github-info
description: Refresh the GitHub Info page with practical updates from official GitHub sources.
intent: Keep Mona's GitHub Info page useful and current with concise, source-backed guidance for developers.
strict: true
on:
  schedule: daily
  workflow_dispatch:
permissions:
  contents: read
checkout: {}
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed:
    - defaults
    - copilot
    - github.blog
    - github.com
tools:
  cli-proxy: false
  bash: false
  edit: true
  web-fetch: {}
safe-outputs:
  create-pull-request:
    title-prefix: "[GitHub Info] "
    base-branch: main
    draft: false
    max: 1
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info

Read `notes/mona-notes.md` and the current `site/content/github-info.md` before
making any changes. Fetch both official sources:

- https://github.blog/latest/
- https://github.blog/changelog/

Choose only timely, verifiable updates that help developers learn GitHub faster.
Keep the page concise and practical, preserve its existing editorial direction,
and link each new claim directly to its GitHub Blog or Changelog source. Do not
invent details or repeat material already covered by the page.

Edit only `site/content/github-info.md`. If either required file or source cannot
be read, or there is no useful update to make, do not open a pull request; report
the blocker or call `noop` with a brief reason.

When you make a meaningful update, open one non-draft pull request targeting
`main` using the configured `create-pull-request` safe output. Summarize the
changes and sources in the PR description and ask Mona to review it. Never write
directly to `main` or use another mechanism to create or push a branch or pull
request.
