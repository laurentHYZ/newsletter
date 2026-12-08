# The Blue Ocean Letter

Landing page for a weekly newsletter about ocean technology, marine science and the people
building businesses on the sea.

- Live (Coolify): https://newsletter.apps.blueocean.monster
- Live (GitHub Pages): https://laurenthyz.github.io/newsletter/

## What is here

| File | Purpose |
| --- | --- |
| `index.html` | The whole site — HTML, CSS and JS in one self-contained file, no build step |
| `nginx.conf` | Cache policy (no-cache + ETag), gzip, dotfile denial |
| `Dockerfile` | `nginx:1.27-alpine`, copies `nginx.conf` and `index.html`, health check on `/` |

Dark by default. The colour system is copied from the academy site: five themes (Abyss, Lagoon,
Drift, Shoal, Dusk) declared as `:root` / `html[data-theme="…"]` token blocks — `--bg`, `--bg2`,
`--ink`, `--muted`, `--accent`, `--warm`, `--line`, `--glow` — and switched from the header chips.
The choice is remembered in `localStorage` under `boa-newsletter-theme`. Type is Fraunces
(display) and Inter (text), loaded from Google Fonts.

## Sections

1. **Hero** — headline, inline subscribe form, latest-issue preview card
2. **Recent issues** — three archive entries
3. **What's inside** — dark band, three numbered promises
4. **About** — author strip
5. **Join the next issue** — repeated subscribe form
6. **Footer**

## Demo limitations

This is a **demo**. Read before showing it to anyone as a working product:

- The subscribe forms validate the address and show a confirmation, but **nothing is sent
  anywhere** — there is no backend, no list provider, no storage.
- The issue titles, dates and the author paragraph are **sample copy** written to fill the
  design. Replace them with real content before launch.
- Counters such as "47 issues published" are placeholders.

To make the forms real, point them at a provider (Buttondown, Mailchimp, ConvertKit) — usually a
single `action` attribute plus removing the JS `preventDefault`.

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy with Docker

```bash
docker build -t newsletter .
docker run --rm -p 8080:80 newsletter
# open http://localhost:8080
```

## Deployment

- **Coolify** builds the `Dockerfile` from `main` of `laurentHYZ/newsletter` and serves it at
  `newsletter.apps.blueocean.monster`. Push to `main` to deploy.
- **GitHub Pages** serves the same `index.html` from `main` / root.

## Editing

Everything is in `index.html`. The theme block, the three `.issue` cards and the copy in
`<main>` are the parts most likely to change. There are no images to replace — the page is
deliberately typographic.
