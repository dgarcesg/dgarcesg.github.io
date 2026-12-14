# Diana Adriana Garcés García

My personal website: <https://dgarcesg.github.io>

Built with [Jekyll](https://jekyllrb.com/) and the [academic-homepage](https://github.com/luost26/academic-homepage) template. GitHub Actions builds it on every push to `main` and publishes it on the `gh-pages` branch.

## Where to edit

| What | File |
| --- | --- |
| Name, photo, links and "About Me" | `_data/profile.yml`, `assets/img/prof_pic.jpg` |
| Menu | `_data/navigation.yml` |
| Publications (`selected: true` puts one in "Selected Publications" on Home) | `_publications/` |
| Repositories (Repositories page and "Selected Repositories" on Home) | `_projects/` |
| CV page | `_data/cv.yml` |
| CV in PDF (the "Download PDF" button appears when this file exists) | `assets/pdf/CV_Adriana_Garces_Garcia.pdf` |

## Preview locally

```bash
bundle install
bundle exec jekyll serve
```

## Privacy

The `CV/`, `ACADEMIC BACKGROUND/` and `PROFILE PHOTO/` folders are in `.gitignore` on purpose: they hold personal data and must not be uploaded to this public repository. No phone number or email address is published on the site.

## Licence

The academic-homepage template is distributed under the MIT licence (see `LICENSE`).
