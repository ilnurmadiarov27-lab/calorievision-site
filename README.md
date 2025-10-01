# CalorieVision Mini Site

Static site for the CalorieVision app. Contains:
- `index.html` — landing (links to Privacy & Support)
- `privacy.html` — Privacy Policy (EN + RU)
- `support.html` — Support & FAQ (EN + RU)
- `logo-apple.png` — app logo (red apple)
- `favicon.png` — favicon
- `robots.txt` — allow all + sitemap link
- `sitemap.xml` — homepage, Privacy, Support

## Quick Start (Vercel)

1. Create a new GitHub repo and push these files:
   ```bash
   git init
   git remote add origin https://github.com/<you>/calorievision-site.git
   git add .
   git commit -m "Initial commit: CalorieVision site"
   git push -u origin main
   ```

2. Go to https://vercel.com → **New Project** → import `calorievision-site`.
   - Framework: **Other**
   - Output directory: `.`
   - Click **Deploy**

3. Your site becomes available at `https://calorievision.vercel.app`.

### Custom domain (optional)
- Buy `calorievision.app` at your registrar (Namecheap/Google Domains/etc.).
- In Vercel → Project → **Domains** add `calorievision.app` and follow prompts to set nameservers.
- After propagation, your site is live at `https://calorievision.app`.

### App Store / Google Play URLs
- Privacy Policy URL: `https://calorievision.app/privacy.html`
- Support URL: `https://calorievision.app/support.html`

## Customization

- Replace placeholders in `privacy.html`: `[30 September 2025]`, `[ilnurmadiarov27@gmail.com]` (EN) and `[30 сентября 2025]`, `[ilnurmadiarov27@gmail.com]` (RU).
- Update support email in `support.html` if needed.
- Swap `logo-apple.png` / `favicon.png` for your own branding if you’d like.
- Edit texts freely — it’s a static site, no build step needed.

## Alternative Hosting: GitHub Pages

1. Push this folder to a public repo.
2. In the repo → **Settings** → **Pages** → *Deploy from branch* → `main` / `/ (root)`.
3. After a few minutes, your site is live at `https://<username>.github.io/<repo>/`.

## License

All texts & templates in this folder are provided for your app’s store presence.
You’re free to modify and publish them for CalorieVision.
