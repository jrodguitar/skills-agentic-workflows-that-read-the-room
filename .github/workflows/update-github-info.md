---
name: update-github-info
description: Updates GitHub information using the latest GitHub Blog posts.

on:
  schedule:
    - cron: "0 13 * * *"
  workflow_dispatch:

permissions:
  contents: read
  pull-requests: read
  copilot-requests: write

engine:
  id: copilot
  copilot-sdk: true

network:
  allowed:
    - github.blog
    - github.com

tools:
  edit:
  web-fetch:
  github:
    toolsets: [repos]

safe-outputs:
  create-pull-request:
    title-prefix: "[GitHub Info] "
    draft: true
    # Add Mona's actual GitHub username:
    reviewers:
      - MONA_GITHUB_USERNAME

---

# Update GitHub Information

Your task is to maintain the GitHub information page using
the latest information published by GitHub.

## Instructions

1. Read the repository guidance and reference files:
   - `notes/mona-notes.md`

2. Retrieve the latest information from these public sources
   using web-fetch:
   - https://github.blog/latest/
   - https://github.blog/changelog/

3. Review the retrieved information and identify relevant
   updates that should be reflected in the site's GitHub
   information page.

4. Update:
   - `site/content/github-info.md`

5. Preserve the existing document structure, formatting,
   and writing style.

6. Do not invent information. Only include facts supported
   by the retrieved sources or repository documentation.

7. Avoid duplicating information that is already documented.

## Repository access requirements

- Use GitHub repository API tools to read repository files,
  including `notes/mona-notes.md` and existing documentation.
- Do not use terminal commands, GitHub CLI, or sandboxed
  shell commands to retrieve repository files.
- Use the edit tool to modify `site/content/github-info.md`.

## Pull request

After updating the documentation:

- Open a pull request containing the proposed changes.
- Explain which GitHub announcements were incorporated.
- Include links to the original sources.
- Request Mona's review.
- Do not merge the pull request.
- Do not write directly to the main branch.

The pull request is intended for human review and approval.
