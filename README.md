<!-- Ownership class: Personal. Public by design (GitHub Pages site). -->

# bolajisaibu.github.io

Bolaji Saibu's personal website: **https://bolajisaibu.github.io**

## What it is

A one-page portfolio for AI engineering roles: positioning, agent architecture, selected builds, toolkit and career path.

## How it's built

- Plain HTML, CSS and SVG. No framework, no build step.
- Styles live in `assets/site.css` and scripts in `assets/site.js`. No inline code, so a strict Content Security Policy can block anything injected.
- A small script fades sections in on scroll. The page works fully without it.
- Brand: Bolaji Saibu personal brand v1 (Obsidian, Bone, Marigold, Steel, Mist).
- Fonts: Fraunces and IBM Plex Sans, self-hosted in `assets/fonts` under the SIL Open Font License (licence files included).

## How to run it locally

Open `index.html` in a browser.

## How it deploys (CI/CD)

| Step | What runs | Workflow |
|---|---|---|
| Open a pull request | Secret scan, HTML validation, broken-link check | `checks.yml` |
| Merge to `main` | The same checks again, then publish to GitHub Pages | `deploy.yml` |
| Weekly | Dependabot opens PRs when any Action releases a new version | `dependabot.yml` |

If any check fails, nothing is published. The live site stays as it was.
To redeploy without a code change: Actions tab, "Deploy site", "Run workflow".

## Security

- HTTPS is enforced by GitHub Pages on the `github.io` address.
- Content Security Policy: only this site's own scripts, styles and images can load.
- No forms, no cookies, no tracking, no third-party scripts.
- Outbound links use `noopener noreferrer`.
- Limits of GitHub Pages: custom HTTP headers can't be set, so protection against framing (clickjacking) isn't available. Low risk for a static page with no sign-in or forms.

## Status

v1.0.0, first launch.
