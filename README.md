# themarketingguy.in

Marketing education website for Indian business owners — performance marketing made simple. Static multi-page site (HTML + CSS + vanilla JS), deployed on Vercel.

## Pages

- `index.html` — Homepage
- `resources.html` — Free guides & PDFs (with category filter)
- `learn.html` — ₹99 blueprints + ₹999 masterclass
- `about.html` — Aditya Khandelwal's story
- `blog.html` — Articles (with search + category filter)
- `contact.html` — Work-with-me form

## Local preview

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy

Connected to Vercel — every push to `main` deploys to production.

## Stack

- Plain HTML / CSS / vanilla JS — no build step
- Plus Jakarta Sans + DM Mono (Google Fonts)
- Tabler Icons (CDN)
- `vercel.json` enables clean URLs (`/resources` instead of `/resources.html`)
