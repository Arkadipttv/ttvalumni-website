# Tribeni Tissues Vidyapith Alumni Association

The association website is a static, single-page site in `index.html`; no build tools are needed. Edit the text, event details, committee placeholders, and contact information directly in that file, then push changes to `main`. The GitHub Actions workflow deploys the site automatically after GitHub Pages is enabled for the repository.

## GitHub Pages setup

In the repository, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**. The workflow in `.github/workflows/deploy.yml` then publishes the site on pushes to `main`.

## Custom domain

`CNAME` contains `ttvalumni.org`. In your DNS provider, point the apex (`@`) to GitHub Pages' current A/AAAA records, and optionally point `www` to `Arkadipttv.github.io` with a CNAME. Verify the recommended records in **Settings → Pages** and allow time for DNS propagation and HTTPS provisioning. The association membership form currently validates in the browser only; it does not transmit submissions.