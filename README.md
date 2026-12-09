# Sherif Ebrahim Salem, portfolio site

A static site. No build step, no framework, no dependencies. Open `index.html` or upload the whole folder.

## What's in here

```
index.html                      the page
styles.css                      all styling (dark and light themes)
main.js                         theme toggle, mobile menu, image lightbox, scroll reveal
assets/
  portrait.webp                 portrait, cropped to remove the table edge
  project1-overview.jpg         SaaS overview dashboard
  project1-customers.jpg        SaaS customer analysis dashboard
  project2-segmentation.jpg     customer segmentation dashboard
  project3-price.jpg            Amazon price and offers report
  project3-revenue.jpg          Amazon revenue report
  og-image.png                  1200x630 social preview card
  favicon.svg                   tab icon
  Sherif-Ebrahim-Salem-CV.pdf   one-page CV behind every "Download CV" button
robots.txt
```

## Deploy on Vercel

**Easiest route:** in the Vercel dashboard, open the project that serves
`portfolio-eosin-iota-28.vercel.app`, then use the CLI from this folder:

```bash
npx vercel --prod
```

Or drag the whole `portfolio-new` folder onto a new Vercel project. There is no
build command and no output directory to set; the folder is the site.

**If the repo on GitHub exists:** copy these files into the repo root, commit, push.
Vercel redeploys on push.

## Before you publish

1. **Domain.** Three places use the absolute URL `https://portfolio-eosin-iota-28.vercel.app/`:
   `<link rel="canonical">`, `og:url`, and the two `og:image` / `twitter:image` tags.
   If the site moves to a custom domain, change those four values in `index.html`.
   Social preview cards need the absolute image URL, a relative one will not render.
2. **CV.** The PDF in `assets/` is the file behind every download button. Replace it
   with a newer CV using the same filename and every button picks it up.
3. **GitHub.** There is no GitHub link on the site yet. If you want one, add it to the
   `hero-links` list and the `contact-grid` list in `index.html`.

## Notes

- Light and dark themes both pass WCAG AA contrast for body text, links and the accent.
- Add `?theme=light` or `?theme=dark` to the URL to force a theme, useful for screenshots.
- The dashboard screenshots are shown at their native resolution and open full size on click.
- The key numbers from each dashboard are also printed as text, so they stay readable on a phone.
