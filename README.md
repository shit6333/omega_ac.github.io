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

Layout: `_layouts/main.html`, sections: `_includes/*.html`, style: `styles/styles.css`.

Push to `main` and GitHub Pages rebuilds the site. Do not delete `CNAME`.
