# Rama Pithani — Portfolio

A static personal portfolio site (HTML, CSS, vanilla JS). There is no build step and nothing to install.

## Files
- `index.html`: all page content and SEO metadata
- `styles.css`: styles, including light and dark themes
- `script.js`: theme toggle, mobile menu and scroll animations
- `RamaPithaniResume.pdf`: the resume the download buttons link to
- `favicon.svg`, `og-image.svg`, `site.webmanifest`, `robots.txt`, `sitemap.xml`, `vercel.json`

## Run locally
```bash
npx serve .
```

## Deploy
1. Push this folder to GitHub.
2. In Vercel, choose **Add New > Project**, import the repository and keep the defaults (Framework: Other, no build command).
3. If your domain is not `rama-pithani.vercel.app`, replace that URL in `index.html`, `robots.txt` and `sitemap.xml`.
