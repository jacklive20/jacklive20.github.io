# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A [Hexo](https://hexo.io/) (v8.x) static blog for a personal site, themed with
[Butterfly](https://butterfly.js.org/) and deployed to GitHub Pages. Content is
written in Markdown under `source/_posts/`; Hexo generates a static site into
`public/` (gitignored).

## Commands

```bash
pnpm install            # install dependencies (pnpm-lock.yaml is tracked)
npm run server          # hexo server — local dev at http://localhost:4000
npm run build           # hexo generate — outputs the site to public/
npm run clean           # hexo clean — removes public/ and db.json
npm run deploy          # hexo deploy — git-pushes the built site to the gh-pages branch

npx hexo new post "Title"     # create a post (scaffolds/post.md)
npx hexo new draft "Title"    # create a draft (scaffolds/draft.md)
npx hexo new page "About"     # create a page (scaffolds/page.md)
```

Dependencies are pinned in `pnpm-lock.yaml`, but the GitHub Actions workflow
(`.github/workflows/pages.yml`) installs with `npm install` — both managers are
in use in this repo, so prefer whichever the lockfile you're matching implies.

## Configuration

- `_config.yml` — main Hexo config (site metadata, permalinks, theme selection,
  syntax highlighting, deployment).
- `_config.butterfly.yml` — Butterfly theme overrides. **Edit this file, not
  `themes/butterfly/_config.yml`**, which is a tracked submodule file. This is
  Butterfly's "alternate config" mechanism: Hexo merges it over the theme's own
  config.
- `_config.landscape.yml` — empty leftover from the default landscape theme; ignore it.

## Theme submodule

Butterfly lives at `themes/butterfly` as a git submodule (see `.gitmodules`,
pinned to `hexo-theme-butterfly` v5.7.3). On a fresh clone, run:

```bash
git submodule update --init --recursive
```

Do not edit files inside `themes/butterfly/` directly — changes there are lost
or conflict on submodule updates. All customization goes through
`_config.butterfly.yml`, or (for deeper changes) a child theme.

## Deployment

There are two overlapping deploy paths, both still present:

1. **GitHub Actions** (`.github/workflows/pages.yml`) — the primary path. On push
   to `main`, it builds with `npm run build` and deploys the `public/` artifact
   via GitHub Pages. No `hexo deploy` needed for publishing.
2. **`hexo deploy`** — `_config.yml`'s `deploy:` section configures
   `hexo-deployer-git` to push the built site to the `gh-pages` branch of
   `jacklive20.github.io`. This writes to the gitignored `.deploy_git/` directory.

If both paths run, they can conflict over the same GitHub Pages site; the CI
workflow is the one that publishes from this repo's default branch.

## Notable details

- `db.json` is Hexo's generated cache/database; it is gitignored and safe to delete
  (rebuilt on the next `hexo generate`).
- Site language is `ch` and posts use the `:year/:month/:day/:title/` permalink
  scheme — keep front-matter `title`/`date` consistent with that when writing posts.
