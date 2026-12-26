# quqland.com

Personal academic website of Yen-Ku (Ricky) Yeh, built with Jekyll and served by GitHub Pages.

## What to edit

| File | Content |
| --- | --- |
| `_data/about.yml` | Name, photo, links (Email / CV / GitHub / Scholar), bio paragraphs, interests |
| `_data/news.yml` | News, one line per item, newest first |
| `_data/publications.yml` | Publications (grouped by `group`), with Project / arXiv / Paper / Code links |
| `_data/experience.yml` | Experience & education |
| `assets/doc/Yen-Ku_Yeh_CV.pdf` | CV linked from the page (copy of the research CV). Its links carry `?v=<build time>`, so browsers fetch the new file after each deploy |
| `assets/img/pubs/` | Optional publication teaser images (set `image:` in publications.yml) |
| `_posts/YYYY-MM-DD-slug.md` | Blog posts in Markdown, served at `/blog/slug/`. Front matter: `title`, `category` (a key from `_data/blog.yml`), optional `lang: zh-Hant`. Images go in `assets/img/blog/slug/`. Posts are listed only on `/blog/` (the Blog link in the top bar), not on the home page |
| `_data/blog.yml` | Blog intro line and categories (Paper Reading, Ramblings) |

Layout: `_layouts/main.html` (blog posts: `_layouts/post.html`, list: `blog/index.html`), sections: `_includes/*.html`, style: `styles/styles.css`.

Push to `main` and GitHub Pages rebuilds the site. Do not delete `CNAME`.
