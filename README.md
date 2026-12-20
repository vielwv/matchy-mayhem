# Matchy Mayhem — official site

Apple-style static site for **Matchy Mayhem**: one tiny 1930s rubber-hose matchstick vs. portals, Creeper explosions, baby dragons and fighter jets.

**Reality is boring. Let's burn it down.** 🔥🎩

## Structure

- `index.html` — the whole site (inline CSS/JS, no dependencies, no CDNs)
- `assets/` — optimized images (hero, banner, episode covers, art)

Works from `file://`, any static host, and GitHub Pages subpaths (all paths are relative).

## Publish on GitHub Pages

1. Create a GitHub repo (e.g. `matchy-mayhem-site`) and push this folder's contents to `main`.
2. Repo **Settings → Pages → Source: Deploy from a branch → `main` / `/ (root)`**.
3. The site goes live at `https://<username>.github.io/<repo>/`.

## Custom domain (later)

When a domain is bought:

1. Add a file named `CNAME` in this folder containing only the domain, e.g. `matchymayhem.com` (no `https://`).
   - ⚠️ Intentionally **not** created yet — add it only once the domain exists, otherwise GitHub Pages will redirect to a dead domain.
2. At the DNS provider, point the domain to GitHub Pages:
   - Apex domain: `A` records to `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `www`: `CNAME` record to `<username>.github.io`
3. In repo **Settings → Pages**, enter the custom domain and enable **Enforce HTTPS** once the certificate is issued.

## Links

- YouTube: https://www.youtube.com/@TheWachyWorld
- Instagram: https://www.instagram.com/matchyhere
- TikTok: https://www.tiktok.com/@matchyhere
- Pinterest: https://www.pinterest.com/matchymayhem/
- Facebook: Matchy Mayhem page

© 2026 Matchy Mayhem. All wrong universes reserved.

![Matchy](assets/matchy-hero.jpg)
![Daily Shorts](https://img.shields.io/badge/Shorts-daily-orange) ![Cards](https://img.shields.io/badge/Trading%20Cards-collect%20them%20all-red) ![Chaos](https://img.shields.io/badge/Chaos-100%25-yellow)
## 🃏 Trading Cards · 🔥 Flame cursor · ✨ Click sparks · 📈 Daily chaos counter
YouTube https://www.youtube.com/@TheWachyWorld · Instagram https://instagram.com/matchyhere · TikTok https://tiktok.com/@matchyhere · Pinterest https://pinterest.com/matchymayhem · Facebook https://facebook.com/matchyhere
