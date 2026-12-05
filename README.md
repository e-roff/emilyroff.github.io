# emilyroff.github.io

Personal academic website, built by GitHub Pages with Jekyll (no local build needed).

## Files you need to add

Copy these from the old site into this folder, keeping the same names and paths:

- `kobe.jpg` (photo on the home page)
- `ERoff_CV_2026.pdf`
- `structures.jpg`, `TiCT_programme.pdf`, `TiCT_2020.JPG` (home page)
- `PAF_scores.jpg`, `PAF_2019.jpg` (Conversations page)
- `CountMeIn.pdf`
- `slides/` folder: `Palermo.pdf`, `ERoff_BIMSA.pdf`, `SYCO10_slides.pdf`,
  `MLatCL_Cam_slides.pdf`, `ERoff_CT2024.pdf`, `Roff_Mag23_slides.pdf`,
  `CT2021_slides.pdf`, `Ed_Analysis_slides.pdf`
- `CLL/` folder: `CLL15_EmilyRoff.pdf`, `CLL19_EmilyRoff.pdf`

## Everyday updates

- **Talks:** edit `_data/talks.yml`. Add a block at the top of the right section.
  Mark future talks `forthcoming: true` and remove that line once given.
- **Papers:** edit `_data/papers.yml`. Move an entry from `preprints` to
  `publications` when it is accepted.
- **News:** add an entry at the top of `_data/news.yml`. The home page shows the
  newest few; change `news_items` in `_config.yml` to show more or fewer.
- **New CV:** upload the PDF and change the CV line in `_data/navigation.yml`.
- **Navigation menu:** `_data/navigation.yml` (one place for all pages).
- **Header, footer, page frame:** `_layouts/default.html`.
- **Styling:** `assets/style.css`.

The "Last updated" date in the footer is filled in automatically each time the site is rebuilt.
