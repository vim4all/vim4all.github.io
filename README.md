# vim4all.github.io

Source of [vim4all.github.io](https://vim4all.github.io), the personal site and blog of
Bohdan Pakhaliuk: embedded systems, wireless power transfer, electronics and Linux notes.

Built with [Jekyll](https://jekyllrb.com) and the [Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy) theme.
Every push to `main` is built, link-checked and deployed by
[`.github/workflows/pages-deploy.yml`](.github/workflows/pages-deploy.yml).

## Layout

| Path | What it holds |
| --- | --- |
| `_posts/` | Blog posts, named `YYYY-MM-DD-slug.md`. The URL is `/posts/slug/`. |
| `_tabs/about.md` | About page: CV, publications, patents, projects |
| `assets/img/`, `assets/images/` | Post images |
| `_config.yml` | Site title, description, social links, theme options |
| `_data/contact.yml` | Icons in the sidebar |

## Writing a post

Create `_posts/YYYY-MM-DD-slug.md`:

```yaml
---
title: Post title
date: 2026-12-12 12:00:00 +0200
categories: [electronics]        # or programming, linux
tags: [python, pyspice]
description: One sentence for search engines and link previews.
math: true                        # only if the post has $$ formulas $$
---
```

## Run locally

With Ruby 3.1 or newer:

```bash
bundle install
bundle exec jekyll serve      # http://127.0.0.1:4000
```

Or without installing Ruby, in Docker:

```bash
docker run --rm -it -p 4000:4000 -v "$PWD":/srv -w /srv ruby:3.3 \
  bash -c 'git config --global --add safe.directory /srv && bundle install && bundle exec jekyll serve -H 0.0.0.0'
```

To run the same checks as CI:

```bash
JEKYLL_ENV=production bundle exec jekyll build
bundle exec htmlproofer _site --disable-external
```

## License

Site template from [Chirpy Starter](https://github.com/cotes2020/chirpy-starter), MIT licensed (see `LICENSE`).
