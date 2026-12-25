# Developer Studio Website (Play Store Ready)

This static website is ready to host **100% free** on **GitHub Pages**, **Cloudflare Pages**, or **Netlify**, and includes everything Google Play & Google AdMob expect for a developer URL:

- **`index.html`** — Single-page site with smooth-scrolling **Home**, **Games**, **About Us**, and **Contact Us** navigation buttons, featuring **BlockDrop** and a template card for your upcoming games.
- **`privacy.html`** — Play-Store-ready Privacy Policy covering Google AdMob, Advertising ID (`AD_ID`), and UMP consent.
- **`app-ads.txt`** — Root file required by Google AdMob to verify authorized ad inventory for your Play Store apps.

## Before Hosting: Quick Customizations
1. Replace `Your Studio Name` / `YOUR STUDIO` in `index.html` and `privacy.html` with your studio or developer name.
2. Replace `support@yourdomain.com` in `index.html` (both link and script) and `privacy.html` with your real support email.
3. Replace `pub-0000000000000000` in `app-ads.txt` with your real AdMob Publisher ID once you set up AdMob.

## Free Hosting in 3 Minutes (GitHub Pages — $0/year)
1. Create a free GitHub account at https://github.com and create a public repo named `<your-username>.github.io`.
2. Upload `index.html`, `privacy.html`, and `app-ads.txt` to that repo.
3. Your site goes live automatically with HTTPS at `https://<your-username>.github.io`!
   - **Play Store Developer Website:** `https://<your-username>.github.io`
   - **Play Store Privacy Policy URL:** `https://<your-username>.github.io/privacy.html` (also paste this into `PRIVACY_POLICY_URL` in `BlockDropAndroid/gradle.properties`)
   - **AdMob Verification:** `https://<your-username>.github.io/app-ads.txt`

> **Optional Custom Domain:** If you later buy a `.com` domain (~$10/year at Cloudflare Registrar or Porkbun), you can connect it to GitHub Pages or Cloudflare Pages for free!
> *(Note: Carrd's free tier does not support uploading custom HTML/JS or root `app-ads.txt` files—GitHub Pages, Cloudflare Pages, or Netlify let you host this exact code free with full `app-ads.txt` support.)*
