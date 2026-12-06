# lars

A minimal personal blog built with Jekyll. In GitHub Pages settings, choose **Deploy from a branch** and select the publishing branch and **/ (root)**.

## Write a post

1. Open [Pages CMS](https://app.pagescms.org), sign in with GitHub, and open this repository on its publishing branch. Choose **Posts → Add**, then save the entry. Turn off **Published** to keep a saved post out of the site.
2. To write locally, create `_posts/YYYY-MM-DD-slug.md`, add front matter and Markdown, then commit and push. The date can be omitted from front matter to use the filename date.

```markdown
---
title: A note
date: 2026-12-06
description: An optional summary.
published: true
---

Write the post here.
```

## Projects

1. In [Pages CMS](https://app.pagescms.org), choose **Projects → Add** to create a project. To post an update, open the project and add an item to **Updates**.
2. To edit locally, create `_projects/slug.md` with front matter and append entries to `updates`:

```markdown
---
title: Example project
summary: One line about what it is.
status: active        # active | paused | done
started: 2026-12-06
updates:              # append new updates here
  - date: 2026-12-06
    body: |
      Markdown text of the update.
---

Optional longer intro.
```

## Preview locally

With Ruby and Bundler installed, run:

```sh
bundle install
bundle exec jekyll serve
```

Open [the local site](http://localhost:4000). Edit `title` and `description` in `_config.yml` to change the site title and home page subtitle.

## Private write/edit links

Open any page with `?author=on` (e.g. `https://lsawadsky.github.io/?author=on`) once in each browser you write from.
The header then shows `write` (or `new project` under Projects) and, on posts, projects and About, an `edit` link that
opens the right page in Pages CMS. Visitors never see them. `?author=off` hides them again.
