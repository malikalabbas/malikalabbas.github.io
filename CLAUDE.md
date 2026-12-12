# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Serve locally with live reload
bundle exec jekyll serve

# Build the site (outputs to _site/)
bundle exec jekyll build

# Install dependencies
bundle install
```

The site runs at `http://localhost:4000` by default. Changes to `_config.yml` require a server restart — other files hot-reload.

## Architecture

This is a Jekyll 4 static site deployed to GitHub Pages at `https://malikalabbas.github.io/`.

**Collections** (defined in `_config.yml`):
- `_projects/` → `/projects/:name/` — project write-ups
- `_blog/` → `/blog/:name/` — blog posts and notes
- `_blog` entries are also exposed under the name `musings` in some nav contexts (`/musings/` permalink shows in `_site/`)

**Lists of posts/projects** are plain inline lists rendered by `_includes/entry-list.html` (`{% include entry-list.html items=site.blog %}`), showing title + optional `description` front matter. Used on the homepage (`index.markdown`) and the index pages (`blog.md`, `projects.md`). There is no header nav bar: the homepage links to sections inline, and inner pages (`_layouts/page.html`) show a small "← Malik Alabbas" link above the title.

**Layouts**:
- Theme is `no-style-please`; `_layouts/default.html`, `home.html` (homepage) and `page.html` (everything else) override it

**Styling** (`assets/main.scss`): overrides on top of the theme's `/assets/css/main.css` — entry lists, homepage photo float, embed sizing, footer.

**MathJax**: LaTeX rendering is loaded globally via `_includes/footer.html`. Use standard LaTeX delimiters (`$$...$$` for display, `\\(...\\)` for inline) in any page.

**Footer** (`_includes/footer.html`): inline GitHub/LinkedIn/email links from `_config.yml` fields `github_username` and `linkedin_username`, plus the MathJax CDN script.
