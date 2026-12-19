<div align="center">
  <img src="docs/favicon.svg" width="96" alt="gandhi.biz monogram">

  # gandhi.biz

  *A quiet, typographic welcome page for the Gandhi family's domain*

</div>

Static landing page for **gandhi.biz**. One HTML file, one stylesheet, two self-hosted font
files. It makes no third-party requests and needs no build step.

## Design

- **Typographic**: a large serif wordmark, a short line of text and a quotation, set as an
  editorial spread on wide screens and stacked on narrow ones.
- **Warm paper and ink**: light and dark palettes that follow the visitor's system setting.
  Every text colour meets WCAG AA contrast (values are noted in `style.css`).
- **Quiet motion**: supporting elements fade in once on load. There is no motion when the
  visitor has asked for reduced motion.

## How it works

- **Quotations** are stored in the page (`QUOTES` in `docs/index.html`). Each one has been
  checked word for word against the public-domain text it cites. A script picks one at random
  before first paint, and the "Another quotation" button cycles through them. Without
  JavaScript the page shows the Frost quotation written into the HTML, and the button stays
  hidden. When you add a quotation, copy it exactly from its source and cite the work.
- **Fonts**: [Newsreader](https://github.com/productiontype/Newsreader) (SIL OFL 1.1, see
  `docs/fonts/OFL.txt`), self-hosted. Each file is one static instance subset to Latin, about
  22 KB, so there are no requests to Google Fonts.

## Project structure

```
.
├── docs/                         # Published by GitHub Pages
│   ├── CNAME                     # Custom domain (www.gandhi.biz)
│   ├── favicon.svg               # Serif "G" monogram, drawn from the font's outline
│   ├── fonts/
│   │   ├── newsreader-roman.woff2
│   │   ├── newsreader-italic.woff2
│   │   └── OFL.txt               # Font licence
│   ├── index.html                # Page, quotations and the small script
│   └── style.css                 # Tokens, layout, components, motion
├── .editorconfig
├── LICENSE
└── README.md
```

## Local development

There is no build step. Serve the static files directly:

```bash
python3 -m http.server 8080 --directory docs
```

Then open `http://localhost:8080`.

## Deployment

GitHub Pages publishes the `docs/` folder of the `main` branch, so pushing to `main` deploys the
site. The custom domain is set by `docs/CNAME` and served through Cloudflare.

## Regenerating the fonts

The fonts come from the variable files in
[google/fonts `ofl/newsreader`](https://github.com/google/fonts/tree/main/ofl/newsreader),
built with [fontTools](https://github.com/fonttools/fonttools) (`pip install fonttools brotli`):

```bash
U="U+0020-007E,U+00A0-00FF,U+0131,U+0152-0153,U+02C6,U+02DA,U+02DC,U+2002-2003,U+2009,U+2013-2014,U+2018-201A,U+201C-201E,U+2022,U+2026,U+2039-203A,U+2044,U+20AC,U+2122"
fonttools varLib.instancer "Newsreader[opsz,wght].ttf" opsz=72 wght=340 -o roman.ttf
fonttools varLib.instancer "Newsreader-Italic[opsz,wght].ttf" opsz=36 wght=360 -o italic.ttf
for f in roman italic; do
  fonttools subset $f.ttf --unicodes="$U" --layout-features="kern,liga,clig,calt,onum,lnum,case" \
    --no-hinting --desubroutinize --flavor=woff2 --output-file=docs/fonts/newsreader-$f.woff2
done
```
