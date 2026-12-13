# WTU-Docs Community Content

Community-written guides, strategies, and blog posts for [wtu-docs.pages.dev](https://wtu-docs.pages.dev).

## Folder Structure

All content lives under `/by/{username}/` (use your in-game name or GitHub username, lowercase, no spaces):

```text
/by/
  yourname/
    _author.md          # Optional profile bio
    astral-strategy.md  # Guide or blog post
    assets/
      screenshot1.png   # Optional images for your posts
```

## How to Submit a Post

1. Create a folder under `/by/{username}/` if you don't have one yet.
2. Add a new `.md` file (e.g. `early-game-astrals.md`) using the template below.
3. Open a Pull Request (you can do this directly in GitHub's web editor without installing Git).

### Post Template

```markdown
---
title: Early Game Astral Priority
type: article
date: 2026-12-13
tags: [astrals, beginner]
---

Write your guide here using standard Markdown headings, lists, and tables.

To embed an image from your `assets` folder:
![Astral setup](./assets/screenshot1.png)
```

* **`type`**: `article` (guides/strategies) or `blog` (updates/opinions). Defaults to `article`.
* **`date`**: `YYYY-MM-DD` format (optional).
* **`tags`**: Comma-separated list in brackets (optional).

### Optional Profile (`_author.md`)

Create `/by/{username}/_author.md` to customize your author page:

```markdown
---
name: YourDisplayName
server: CET-123 / EST-123 / SGT-123
discord: Your nickname on the wartune ultra discord
---

Short bio, class, or favorite setups...
```

## Guidelines & License

* Keep images compressed (PNG/JPG/WebP, under ~2 MB each).
* No raw HTML or `<script>` tags—stick to standard Markdown.
* This is a hobby project; PRs are reviewed when time permits.
* By submitting a Pull Request, you agree to license your contribution under this repository's [CC BY 4.0](LICENSE.md) license and allow `wtu-docs` to publish it on the site.