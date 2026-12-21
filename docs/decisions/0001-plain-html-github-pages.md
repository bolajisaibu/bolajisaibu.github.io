# 0001: Plain HTML site on GitHub Pages, free github.io address

**Status:** Proposed (December 2026)

## Context

Bolaji wants a personal website for AI engineering roles, on the GitHub Free plan.

## Options considered

1. Turn on Pages for the profile repo. That gives an awkward address and only renders the README.
2. A user site repo, `bolajisaibu.github.io`, built with a framework like Jekyll or Astro.
3. A user site repo built with plain HTML, CSS and SVG.

## Decision

Option 3.
It gets the clean root address, there is nothing to install or break, and every line is readable while Bolaji is learning to code.

## Trade-offs accepted

- Adding pages later means copying shared styles by hand. Revisit if the site grows past three or four pages.
- No custom domain for now. It can be added later without changing the code.

## Guardrails

- The repo is public because Pages requires that on Free. The Go-Public Gate must pass before the first push.
- Public facts only about any employer. No client details, pricing, email address or phone number.

## How to reverse

Unpublish in Settings, then Pages. Public is permanent, though: assume anything published was copied.
