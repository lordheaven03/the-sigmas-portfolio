# THE SIGMAS — Eight Independent Website Demo Concepts

**These are fictional demo concepts, NOT previous client work.** All brand names, descriptions, locations, services and products are illustrative. All illustrations are original locally bundled SVGs.

## Open

Open `index.html` in a modern browser to see the portfolio showcase, or host the folder on a static website server. The showcase contains an interactive desktop/mobile viewport switch and project filters. Every demo has a responsive mobile menu, anchored sections, accessible FAQ accordion, working collection filters where applicable, and an HTML-validated local enquiry modal.

## Projects

1. FORM & FIELD — architecture/interior studio (`form-and-field/`)
2. STILLWELL — wellness and Pilates studio (`stillwell-studio/`)
3. NORTHLINE — specialty coffee café (`northline-coffee/`)
4. AURELIA — skincare boutique (`aurelia-skin/`)
5. WESTBRIDGE — boutique legal firm (`westbridge-legal/`)
6. FLOWSTATE — SaaS landing page (`flowstate-analytics/`)
7. TIDEHOUSE — boutique coastal stay (`tidehouse-stays/`)
8. REDLINE — auto detailing service (`redline-detailing/`)

## Deploy

Upload the whole folder contents to a GitHub repository. In Settings → Pages, publish from your main branch, root directory. The resulting URL opens the portfolio `index.html`. You can also deploy the root folder on Netlify or Cloudflare Pages as a static site. Do not upload the ZIP as-is unless the platform extracts it.

## Customize

Each demo's headline, sections, and text are editable directly in its `index.html`. Global demo styles are in `shared/site.css`; interactions are in `shared/site.js`. Brand colors are defined in the page-specific `:root` inline style. Portfolio styling is in `shared/portfolio.css`, and portfolio interactions in `shared/portfolio.js`. All illustration assets live in `assets/`.

**Forms:** Deliberately front-end only. They validate inputs and display demo-only feedback. No email, reservation, payment, customer data storage, analytics, account integration, or product checkout is active. Do not imply those capabilities in client pitches. For real clients, connect a trustworthy form handling service or their preferred booking solution after agreeing on scope and cost.

**Visuals:** Bundled SVG concept illustrations make this package work offline. Google Fonts may load when internet is available; system fallbacks are provided. There are no external image dependencies. For real paid projects, replace any fictional copy and illustration with client-approved brand materials.

## Suggested positioning

"Here are eight original website concepts built to show the quality and scope of our work. They're demos, not client projects. We specialize in clean, fast-to-launch brochure websites, simple landing pages, and easy enquiry experiences for small businesses."

## GitHub Pages setup (lordheaven03)

The repository is intended to be `lordheaven03/the-sigmas-portfolio` (public, default branch `main`). Place the *contents* of this folder at repository root, not inside an extra `the-sigmas-portfolio/` folder.

1. Create a **public** repository named `the-sigmas-portfolio` at https://github.com/new. Initialize it with a README to create the `main` branch if uploading through the connected GitHub integration.
2. Commit all site files (including the hidden `.github/workflows/pages.yml` file) onto `main`.
3. In repository **Settings → Pages → Build and deployment → Source**, select **GitHub Actions**.
4. If an initial workflow run failed before Pages was enabled, open **Actions → Deploy THE SIGMAS portfolio → Run workflow** on `main`.
5. After successful deployment, the portfolio is normally available at `https://lordheaven03.github.io/the-sigmas-portfolio/`. Confirm live availability rather than assuming publication succeeded.

The Pages workflow redeploys whenever you push updates to `main`. GitHub's hosted site serves static HTML/CSS/JS, not backend form submission, payments, or live booking.