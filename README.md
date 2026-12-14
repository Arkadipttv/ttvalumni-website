# TTVians Alumni Association

The site is a static, single-page website in `index.html`; no build tools are needed. Edit the copy, Alumni Meet details, gallery labels, or office-bearer information there, then push changes to `main`. The GitHub Actions workflow deploys the site automatically.

## GitHub Pages and domain

In **Settings → Pages**, keep **Build and deployment → Source** set to **GitHub Actions**. The custom domain is `www.ttvalumni.org` and is recorded in `CNAME`.

At BigRock, point the apex (`@`) to GitHub Pages using its four current A records, and point `www` to `Arkadipttv.github.io` with a CNAME. Confirm the current recommendations in **Settings → Pages**. DNS changes propagate automatically; after they resolve, use **Check again** and enable **Enforce HTTPS** when available.

Membership registration opens soon. There is no registration form on this site; use the membership enquiry email link to contact the association.
