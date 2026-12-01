# Margot Madina

Brand / portfolio site for a double vocation:

- **Events** — planning and production of weddings and gatherings
- **Language & Tech** — research into language technology for people with disabilities (secondary)

Static site, no build step. Open `index.html`, or serve it:

    python3 -m http.server 4321

## Structure

    index.html          single page; sections commented in order
    styles/main.css     design tokens at the top, then section by section
    scripts/main.js     scroll reveal, nav, capabilities sync, word fade, clock
    events.html         full events gallery
    404.html            not-found page
    assets/             served imagery (assets/cv/ holds the CV PDF)
    images/             source originals — kept locally, gitignored, not served
    blog/ cv/ news/ …   redirects from the old site's URLs to the homepage
    writing.html, writing/  redirects: the articles were removed from the site
                        (archived outside the repo in ../notesbymm-writing)

## Page order

    hero        statement + gateway cards [01] Events / [02] Language & Tech (→ #about)
    #about      portrait right, scroll-driven word fade
    #events     (Selected Events.) — 5-column grid, bottom-aligned
    #contact    three rows
    footer      one line

## Imagery

Source files live in `images/`. Convert before use — browsers cannot render HEIC:

    sips -s format jpeg -s formatOptions 82 -Z 1800 images/NAME.HEIC --out assets/NAME.jpg

## Design system

Everything tunable is in `:root` in `styles/main.css` — palette, three font
families, a fluid type scale, gutters, section rhythm, easing. Changing
`--cream`, `--ink` and `--olive` re-skins the whole site.

## Deploy

Pushing to `main` runs `.github/workflows/deploy.yml`, which publishes the
static files to the `gh-pages` branch.
