# blog

A minimal Jekyll blog styled like [guzey.com](https://guzey.com/).

## Run it locally (Windows)

1. Install Ruby **with DevKit** from https://rubyinstaller.org/downloads/ (e.g. "Ruby+Devkit 3.3.x (x64)").
   At the end of the installer, leave "Run ridk install" ticked and press Enter to install MSYS2. Jekyll needs it.
2. Open a new terminal in this folder and run:

```
gem install bundler
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000.

## Write a post

Add a file in `_posts/` named `YYYY-MM-DD-title.md`:

```
---
layout: post
title: My post
tier: most-notable    # which homepage section (optional)
tags: [books, ideas]  # shown as #books #ideas on the homepage (optional)
toc: true             # table of contents from your ## headings (optional)
modified: 2027-01-05  # shown as "modified:" at the bottom (optional)
---
Your text here.

## A heading

Text with a sidenote.{% include sidenote.html id="1" text="The note. Use a new id for each one." %}
```

- The newest post is shown as **New post** at the top of the homepage.
- Posts with a `tier` are listed on the homepage under that section, and appear in the "random top posts" box beside essays.
- `##` and `###` headings in posts are numbered automatically.
- Footnotes work too: `text[^1]` and then `[^1]: The footnote.` at the bottom.

## Settings

All in `_config.yml`:

- `title` and `author`: your name, shown top-left.
- `email` and `twitter`: shown on the homepage when filled in.
- `home_sections`: the homepage groups, in order.
- `extra_links`: the smaller second row of header links.
- `substack`: your Substack name (the bit before `.substack.com`). Fill it in to show the grey signup box on the homepage, after posts and on /subscribe/.

The homepage intro text is at the top of `index.html`. An RSS feed is generated at `/feed.xml`.

## Put it online (GitHub Pages)

1. Create a repo called `yourname.github.io` and push this folder to it.
2. In the repo, go to Settings → Pages → Source: "Deploy from a branch", branch `main`.
3. The site appears at `https://yourname.github.io` after a minute or two. Set `url: "https://yourname.github.io"` in `_config.yml`.

If you name the repo something else (like `blog`), set `baseurl: "/blog"` in `_config.yml`.
