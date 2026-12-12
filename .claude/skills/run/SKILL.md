---
name: run
description: Serve and smoke-test this static contact card locally. Use when asked to run, start, preview, or verify the site after a change.
---

# Running this site

```bash
python3 -m http.server 8000
```

Open http://localhost:8000. Stop with `Ctrl+C`.

## Smoke-test checklist

1. Card renders centered on the dark gradient, with no console errors or 404s.
2. Links: LinkedIn, GitHub and Email open the right targets (mailto opens a mail client).
3. Narrow mobile width (about 360px): card fits, no horizontal scroll.
4. Keyboard Tab shows a visible focus ring on each button.
