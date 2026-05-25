# Prestofatto Pizzeria 🍕

> A vibrant, inviting, and highly responsive static landing page for **Prestofatto** (Pizzeria al taglio & fast gastronomy in Bra, Italy), fully optimized for Cloudflare Pages.

---

## 🔗 Live Links & Repository

*   **Live Deployment URL:** [https://prestofatto.pages.dev](https://prestofatto.pages.dev)
*   **GitHub Repository:** [https://github.com/V1b3Harshal/prestofatto-landing-page](https://github.com/V1b3Harshal/prestofatto-landing-page)

---

## 🎯 Project Overview & Brand Identity

This website serves as a digital gateway for Prestofatto's gourmet slice shop and quick gastronomy. Designed to capture the energetic culinary atmosphere of the shop, it emphasizes speed, flavor, and daily specials.

### Core Visual & Functional Features:
*   **Signature Color Palette:** Derived directly from the Prestofatto logo — utilizing warm reds, vibrant yellows, deep blacks, and spacious off-whites to trigger culinary interest.
*   **Categorized Menu Tabs:** An interactive tab-switching layout allowing users to toggle seamlessly between pizza slices, stuffed focaccias, and gourmet daily dishes.
*   **Live Open Indicator:** JavaScript scheduling logic that informs customers immediately whether the shop is open, closing soon, or closed based on their local time.
*   **Proposals Marquee Ticker:** A dynamic text ticker showcasing hot daily specials and chef recommendations.

---

## 🛠️ Technology Stack & Optimization

*   **Markup:** Pure semantic **HTML5** layout containing structured SEO tags, canonical definitions, OpenGraph metadata, and structured JSON-LD schemas.
*   **Styling:** Custom responsive **CSS3** utilizing grids, flexbox, transitions, custom-tailored active menus, and full cross-device styling compatibility.
*   **Logic:** Native **Vanilla JavaScript** (ES6+) governing menu category transitions, mobile drawers, and real-time schedule calculations.
*   **PWA Assets:** Configured with a `manifest.json` and a full suite of custom favicon/app badges.
*   **Deployment Setup:** Integrated with Cloudflare Pages via:
    *   `wrangler.toml`: Configured to serve assets cleanly from the root directory.
    *   `package.json`: Configured with a dummy build script to guarantee smooth automated builds.

---

## ⚙️ How to Run & Build

### Local Preview
Simply open `index.html` in your browser or run a lightweight static file server in the project directory.

### Local Cloudflare Pages Emulation
1. Run Wrangler dev server:
   ```bash
   npx wrangler pages dev .
   ```

---

## ☁️ Cloudflare Pages Deploy Configuration

*   **Framework preset:** `None`
*   **Build command:** `npm run build` *(runs our lightweight echo script)*
*   **Build output directory:** `/` *(or leave empty / default to root)*
