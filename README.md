# SUNPAT website

A lightweight, responsive static landing page for SUNPAT, featuring the MEGA-RRTMIAS initiative.

## Files
- `index.html` — page content and metadata
- `styles.css` — responsive styling
- `favicon.svg` — browser icon
- `CNAME` — custom domain for GitHub Pages

## Publish with GitHub Pages
1. Create a **public** GitHub repository named `sunpat-website`.
2. Upload all files from this folder to the repository root (not the ZIP itself).
3. In repository **Settings → Pages**, select **Deploy from a branch**, choose `main` and `/(root)`, then Save.
4. In **Settings → Pages → Custom domain**, enter `sunpat.in` and Save.
5. In Spaceship DNS, add the four A records and the `www` CNAME listed in the deployment guide.
6. After DNS propagates, return to Settings → Pages and enable **Enforce HTTPS**.

Do not remove existing Zoho MX, SPF, DKIM or domain-verification records.

## Update links
Edit `index.html` to add the official YouTube channel and app-store URL when available. The current page intentionally labels these as coming soon rather than linking to placeholders.
