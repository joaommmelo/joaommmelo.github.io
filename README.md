# João Melo — Personal Portfolio

> Technical Product Owner leading product strategy and technical direction for Aptoide Connect, a global B2B platform used by over 100,000 developers.

A single-page personal portfolio, published with **GitHub Pages** at
**[joaommmelo.github.io](https://joaommmelo.github.io/)**. Plain HTML and CSS, plus one small inline script that runs the Expertise diagram; no build step.

## Files

- `index.html` — the whole site: markup and inline styles. Light and dark themes follow the visitor's system setting.
- `fonts/` — self-hosted IBM Plex Sans (variable, Latin subset) and IBM Plex Mono 400 (SIL Open Font License).
- `cv/cv.html` — editable source of the CV. `Joao-Melo-CV.pdf` is printed from it.
- `images/og-image.html` — source of the Open Graph image `images/og-image.png` (1200 × 630).
- `images/` — portrait (JPG source + WebP), touch icon, Open Graph image, legacy console screenshots (not referenced by the page).
- `favicon.svg` — site icon. `favicon.jpg` is the previous icon, kept for old links.

## Regenerating the CV PDF

```sh
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --no-pdf-header-footer \
  --print-to-pdf="$PWD/Joao-Melo-CV.pdf" "file://$PWD/cv/cv.html"
```

Keep the CV within two A4 pages and single-column, so applicant tracking systems read it in order.

## Regenerating the Open Graph image

Serve the folder (`python3 -m http.server`), open `images/og-image.html` at a 1200 × 630 viewport and take a screenshot,
for example with Chrome DevTools → "Capture screenshot".

## Experience

| Period              | Role                    | Company      | Location      |
| ------------------- | ----------------------- | ------------ | ------------- |
| May 2021 — Present  | Technical Product Owner | Aptoide      | Portugal      |
| Sep 2018 — May 2021 | Software Engineer       | Aptoide      | Portugal      |
| Feb 2016 — Sep 2018 | Software Engineer       | INCA Digital | Cambridge, UK |
| Oct 2012 — Feb 2016 | Software Engineer       | ARKCLS       | Bedford, UK   |

## Contact

- [jm.melo26@gmail.com](mailto:jm.melo26@gmail.com)
- [linkedin.com/in/joao-miguel-melo](https://www.linkedin.com/in/joao-miguel-melo)
- [CV (PDF)](https://joaommmelo.github.io/Joao-Melo-CV.pdf)

---

© 2026 João Melo · Portugal
