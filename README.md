# Sufficient Grace and Truth International Ministries

Static website for Sufficient Grace and Truth International Ministries (SGTIM),
Rehoboth Arena, Arena Bus-Stop, Igbokiti-Oba Road, Okinni, Osun State, Nigeria.

## Structure

- `index.html` — the whole site (markup, styles and scripts in one file)
- `assets/` — church photographs and logo images referenced by `index.html`

## Local preview

Serve the folder with any static file server, for example:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Deploy

Deployed as a static site on Vercel (production). No build step and no
environment variables are required; publish the repository root as-is.

Live site: https://sgtim.com
