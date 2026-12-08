# innovaxons-site

Static bilingual website for **InnovAxons** (`https://innovaxons.com`), hosted on GitHub Pages with Cloudflare DNS.

## Files

- `index.html` — English landing page (`/`)
- `ar/index.html` — Arabic RTL landing page (`/ar/`)
- `404.html` — Custom 404 page
- `style.css` — Shared stylesheet (light/dark via `color-scheme` + `prefers-color-scheme`, CSS logical properties for RTL, zero external requests)
- `CNAME` — Custom domain (`innovaxons.com`)
- `.nojekyll` — Bypass Jekyll processing on GitHub Pages
- `robots.txt` & `sitemap.xml` — Search engine directives
- `assets/` — Favicon, touch icon, logo mark, and `1200x630` Open Graph image (`og-image.png`)

## Local Preview

```sh
python3 -m http.server 8080
```

Then open `http://localhost:8080/` and `http://localhost:8080/ar/`.
