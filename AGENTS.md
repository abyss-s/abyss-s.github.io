# AGENTS.md

## Project

This repository hosts abyss-s's Korean developer blog. It uses AstroPaper v6, Astro 7, and Tailwind CSS 4. GitHub Actions deploys the site to GitHub Pages.

- Store each post in its own Markdown or MDX file under `src/content/posts/`.
- Edit `src/content/pages/about.md` to update the About page.
- Manage the site title, author, social links, and features in `astro-paper.config.ts`.
- Write repository prompts, commit messages, and code identifiers in English. Keep code comments and important explanations brief and in Korean.

## Branches and checks

- Create a new branch from the target branch before starting work. Use the `codex/` prefix for Codex branches.
- Use `develop` as the integration branch. CI checks pushes to `develop` and pull requests targeting `develop` or `main`.
- Review changes through pull requests. GitHub Pages deploys only from `main`.
- Use Node.js 24 LTS for local development and CI. Install dependencies with `npm ci`.
- Run `npm run dev` to start the development server. Run `npm run build` to check Astro types, build the static site, and generate the Pagefind search index.
- Run `npm run lint` and `npm run format:check` to check code. Use `npm run format` when formatting is needed.

## Blog posts

Write posts in Korean unless requested otherwise. For troubleshooting posts, follow `.claude/commands/write-til.md` and recount the debugging process in the Korean plain past-tense style (`~했다`). Revise drafts using `.claude/commands/humanize.md`, and check both new and edited posts against `.claude/commands/post-standards.md`.

```yaml
---
title: "Post title"
description: "Short description"
pubDatetime: 2026-07-21T12:00:00+09:00
tags:
  - tag1
draft: false
---
```

`pubDatetime` sets the post's publication date. The `scheduledPostMargin` setting affects when future-dated posts become public. Set `draft: true` to keep a post out of the published site.
