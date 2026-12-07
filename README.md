# oluwasegunibrahim.com

A plain static site: one `index.html`, plus `assets/`. No Hugo, no build step.

## Edit
- **Bio, research, teaching, awards, contact:** edit the text directly in `index.html`.
- **Add a paper:** in `index.html`, find `const PUBS = [` and add a line like
  `{y:2027, f:"disease", t:"Title", a:"A. Author, O. M. Ibrahim", v:"Journal 1(2): 3", url:"https://doi.org/..."},`
  `f` is one or more of `disease crime numerical data` (space-separated); it drives the topic filters.
- **Photo:** replace `assets/avatar.jpg` (square, about 480×480).

## Deploy
Netlify copies `index.html` and `assets/` into `public/` and publishes that (see `netlify.toml`). Push to `main` and it goes live.
