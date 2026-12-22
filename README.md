# Ryan Mondong — Portfolio

Personal portfolio site for **Ryan Ferdinand Mondong**, full-stack software
engineer at Nexxup and computer vision researcher at Michigan State University.

## Structure

Deliberately framework-free, one file per concern:

| File         | Purpose                                        |
| ------------ | ---------------------------------------------- |
| `index.html` | Content and semantic structure                 |
| `style.css`  | All styling — dark theme, Spartan-green accent |
| `script.js`  | Mobile nav, scroll reveal, active-section highlighting, footer year |

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Responsive

Three breakpoints, verified at phone, tablet, and desktop widths:

- **Phone** (< 720px): single column, hamburger nav
- **Tablet** (720–1024px): two-column project grid
- **Desktop** (> 1024px): full three-column layout, capped at 960px

## Going live (GitHub Pages)

The repo is private while under construction. To publish:

1. Settings → General → change visibility to **Public** (Pages on a free plan
   requires a public repo; GitHub Pro also allows private-repo Pages).
2. Settings → Pages → deploy from branch `main`, folder `/ (root)`.
3. The site will be served at `https://vantablack321.github.io/portfolio/`.

Before going public, double-check anything personal in the repo (this page
intentionally lists no phone number).
