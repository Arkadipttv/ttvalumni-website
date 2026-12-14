# Tribeni Tissues Vidyapith Alumni Association

The association website is a static, single-page site in `index.html`; no build tools are needed. Edit the text, event details, committee placeholders, and contact information directly in that file, then push changes to `main`. The GitHub Actions workflow deploys the site to GitHub Pages automatically.

## Custom domain

`CNAME` contains `ttvalumni.org`. In your DNS provider, point the domain to GitHub Pages: configure the apex (`@`) with GitHub Pages' current A/AAAA records, and optionally point `www` to `Arkadipttv.github.io` with a CNAME. Verify the recommended records in GitHub under **Settings → Pages** and allow time for DNS propagation and HTTPS provisioning. The association membership form currently validates in the browser only; it does not transmit submissions.