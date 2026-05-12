# Deploying the RDM Restoration site to GitHub Pages

This guide assumes the static site files live in `rdmRestoration/` (HTML at the folder root, with `css/`, `js/`, `images/`, etc.) and that you will publish them from a new repository under the **rdmRenovation** GitHub organization.

GitHub Pages documentation: [GitHub Pages quickstart](https://docs.github.com/en/pages/quickstart).

---

## 1. Create the repository

1. Sign in to GitHub and open the **rdmRenovation** organization.
2. **Repositories** → **New repository**.
3. Choose a name (examples: `rdm-restoration`, `website`, `rdm-restoration-site`). This name becomes part of the default Pages URL (see below).
4. Set visibility (**Public** is typical for a free public site; private repos can use Pages on paid plans—see GitHub’s current pricing docs).
5. Create the repository **without** adding a README, `.gitignore`, or license if you plan to push existing local files immediately; otherwise add them and clone instead of `git init` below.

---

## 2. Prepare and push the site (repository root = site root)

The simplest setup is a **dedicated** repo whose **root** contains `index.html` and the rest of the static assets (i.e. the contents of `rdmRestoration/`, not the parent monorepo folder unless that parent *is* the repo).

From your machine:

```bash
cd /path/to/msands/rdmRestoration

git init
git branch -M main
git add .
git commit -m "Initial site for GitHub Pages"

git remote add origin https://github.com/rdmRenovation/<REPO_NAME>.git
git push -u origin main
```

Replace `<REPO_NAME>` with the repository name you chose.

If GitHub shows **default branch** as `master`, either rename the default branch to `main` in the repository **Settings → General**, or push `master` and select that branch in Pages settings.

---

## 3. Enable GitHub Pages

1. On GitHub, open the new repository → **Settings** → **Pages** (under “Code and automation”).
2. Under **Build and deployment** → **Source**, choose **Deploy from a branch**.
3. **Branch**: `main` (or your default branch), folder **`/ (root)`**.
4. Save. After a short build, GitHub shows the site URL (often within a minute; first deploy can take a bit longer).

**Default project URL:**

`https://rdmrenovation.github.io/<REPO_NAME>/`

GitHub treats organization names as lowercase in URLs. All asset links in this project are **relative** (e.g. `css/main.css`, `about.html`), which is correct for a project site served under `/<REPO_NAME>/`.

---

## 4. Optional: site at the organization root

To serve the site at **`https://rdmrenovation.github.io/`** with no repository path segment, create a repository named exactly:

`rdmrenovation.github.io`

Put the same static files at the **root** of that repository and enable Pages from `main` and `/ (root)` as above. Only one such repo per org/user applies as the “user/org site.”

---

## 5. Optional: custom domain

1. In the repo **Settings → Pages**, set **Custom domain** and follow GitHub’s DNS instructions ([Managing a custom domain](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site)).
2. Add a `CNAME` file at the site root if GitHub’s workflow asks for it (GitHub can commit it from the UI).
3. Prefer **HTTPS** once DNS validates (enforced in Pages settings when available).

---

## 6. After deploy: quick checks

- Open the Pages URL and click through **Home**, **About**, **Portfolio**, **Testimonials**, and **Contact**; confirm styles and images load (no broken paths).
- Hard-refresh or try a private window if you see a cached old version.
- Contact form: static hosting does not run server code; wire the form to a provider (e.g. Formspree) as noted on the contact page when you are ready.

---

## If the site must stay inside the `msands` monorepo

Do **not** point Pages at the monorepo root unless `index.html` lives there. Instead, either:

- **Split:** keep a dedicated `rdmRenovation/<repo>` whose contents mirror or track `rdmRestoration/`, or  
- **Automate:** use [GitHub Actions](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site#publishing-with-a-custom-github-actions-workflow) to copy `rdmRestoration/` (or build output) into the published artifact on each push.

The branch-based “root” method above avoids Actions until you need them.
