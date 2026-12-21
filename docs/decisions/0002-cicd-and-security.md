# 0002: Deploy through GitHub Actions, gated on checks, with a strict security policy

**Status:** Proposed (December 2026)

## Context

The site is public and will be updated over time.
Publishing straight from a branch would put any merge live even if a check failed.

## Decision

- Set Pages to deploy from **GitHub Actions**, not from a branch.
- `deploy.yml` re-runs the full `checks.yml` on every merge to `main` and publishes only if all checks pass.
- Branch protection on `main` requires the three PR checks to pass before merging.
- Dependabot keeps the Actions current. Workflows pin major versions (for example `@v7`).
- All CSS and JavaScript live in files under `assets/`, so the Content Security Policy needs no `unsafe-inline`.

## Why

- Two gates: the PR checks before merge, and the same checks again before publishing.
- Actions versions go stale: `gitleaks-action@v2` stopped working in September 2026 when GitHub removed Node 20. Dependabot surfaces updates like that as reviewable PRs.

## Trade-offs accepted

- Public repos get free Actions minutes, so cost is not a factor. A private repo would draw on a limited monthly allowance.
- Major-version pins (not commit hashes) are easier to read while learning. Pinning to full commit hashes is stronger and worth adopting later.
- GitHub Pages cannot set HTTP headers, so framing protection is not available. Accepted for a static page with no forms or sign-in.

## How to reverse

Settings, then Pages, then Source: "Deploy from a branch". Delete `deploy.yml`.
