# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a GitHub Pages personal website repository. It deploys automatically to `https://jengfad.github.io` when changes are pushed to `master`.

## Tech Stack

- **Framework**: Jekyll (via GitHub Pages default)
- **Theme**: Minima
- **Hosting**: GitHub Pages — auto-deploys from `master`

## Folder Structure

```
_posts/          ← blog posts, named YYYY-MM-DD-title.md
assets/images/   ← images embedded in posts
_config.yml      ← site title, description, theme
index.md         ← homepage (uses `layout: home` to list posts)
```

## Writing Posts

Create a file in `_posts/` following the naming convention:

```
_posts/YYYY-MM-DD-your-post-title.md
```

Each post requires this front matter:

```yaml
---
layout: post
title: "Your Post Title"
date: YYYY-MM-DD
---
```

## Embedding Images

Place images in `assets/images/` and reference them in posts:

```markdown
![Alt text](/assets/images/filename.png)
```

## Local Development

```bash
bundle exec jekyll serve
```

The site will be available at `http://localhost:4000`. Requires Ruby and Bundler — run `bundle install` once before first use.
