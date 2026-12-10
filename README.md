# veer-shah-dev.github.io

Source code for my personal portfolio website: **https://veer-shah-dev.github.io**

I'm Veer Shah, a B.Sc. IT student at LJ University in Ahmedabad, India. The site covers my projects, CV and public GitHub repositories.

## Built with

- [Jekyll](https://jekyllrb.com/) and the [al-folio](https://github.com/alshedivat/al-folio) starter (MIT licence, see `LICENSE`)
- Deployed to GitHub Pages by the `Deploy site` GitHub Actions workflow on every push to `main`

## Where things live

| What                                  | File                      |
| ------------------------------------- | ------------------------- |
| Home / about page                     | `_pages/about.md`         |
| Project pages                         | `_projects/*.md`          |
| CV page content                       | `assets/json/resume.json` |
| CV PDF download                       | `assets/pdf/Veer_CV.pdf`  |
| Email, GitHub, LinkedIn links         | `_data/socials.yml`       |
| Site title, description, SEO settings | `_config.yml`             |

## Run it locally

Needs Ruby 3.3 with Bundler, plus Python with `jupyter` and `nbconvert`.

```bash
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000.

For al-folio's own setup and customisation guides, see the `docs/` folder.
