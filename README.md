# RS Digital – Ayurvedic Digital Marketing Proposal Site
Single-file site (`index.html`), no build step, works on GitHub Pages.

## Upload to GitHub / replace index.html
1. Open https://github.com/rishabhsingh200612-sketch/rishabh-freelancer-portfolio
2. Add file > Upload files. Drag in `index.html`, `favicon.svg`, `.nojekyll`, `README.md` and the `assets` folder. Same-named files are replaced. Commit.

## Enable GitHub Pages
Settings > Pages > Source: Deploy from a branch > `main` / root > Save. Live at https://rishabhsingh200612-sketch.github.io/rishabh-freelancer-portfolio/

## Add Meta / Google screenshots
Only upload **anonymized** images (no campaign, client, phone or account details). Never upload originals.
Save as WebP in `assets/images/` using the names `meta-result-1..6.webp` and `google-result-1..5.webp`, or add a line to the `META` / `GOOGLE` arrays near the top of the `<script>` in `index.html`. Missing images are hidden automatically. The three old Google URLs are unverified and also hide themselves if they fail.

## Add website projects
Add an object to `PROJECTS` (name, cat, url, img, show:true). Add a preview image to `assets/images/`. Projects with `show:false` are hidden until you verify the link and have permission. Describe only what you have checked.

## Update prices
Edit `PRICES` (cards), `PK` (packages) and the `<option value>` prices in the calculator section.

## Update contact details
Search `index.html` for `919711459192` and `rishabhsingh200612@gmail.com`.
