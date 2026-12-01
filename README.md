# ChainBreak — supplier obligation state engine

Single-page site for **ChainBreak**, a supplier obligation state engine. It
monitors whether suppliers actually satisfy their contractual obligations —
certifications, registrations, compliance documents — and reports a breach when
they do not, with the exposure, the regulatory flags and an intact audit chain
attached to each finding.

Static HTML. One file, no build step, no dependencies, no backend.

## Contents

- `index.html` — the entire site: hero, the breach-detection terminal
  walkthrough, "how it works", and the pilot request form.

## Run locally

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>. Opening `index.html` directly from disk also
works; fonts are fetched from Google Fonts, everything else is inline.

## Deploy

Any static host. This repository is currently deployed on Vercel at
<https://zorynex-web.vercel.app>.

## Pilot requests

The form builds a `mailto:` link and hands it to the visitor's mail client. It
does not post to a backend, so nothing submitted is stored by the page.

## Related

- `chainbreak-ui-` — the React dashboard that reads live obligation, supplier
  and breach data from the ChainBreak API.
