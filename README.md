# mollysec | Chess

A separate Hugo and PaperMod chess journal, published with GitHub Pages at
https://chess.mollysec.com/. The cybersecurity site is maintained independently.

## Run locally

Install Hugo Extended 0.146.0 and Git, then clone with the theme submodule:

```sh
git clone --recurse-submodules https://github.com/cspanias/chess-blog.git
cd chess-blog
hugo server
```

Open the local address printed by Hugo. If you already cloned without the
submodule, run `git submodule update --init --recursive` first.

## Write and preview

Create a draft with `hugo new content posts/my-article.md`. Edit the Markdown
file in `content/posts/`; tables, images and code blocks are supported. Store
images under `static/` and reference them from the site root.

Run `hugo server --buildDrafts` to preview drafts locally. Drafts are excluded
from production builds and RSS feeds, but their source files are visible in
this public repository. The Woodpecker Method article is a draft template:
replace its placeholders with actual information before setting `draft = false`
or `draft: false` and publishing it.

## Deploy

Push changes to `main`. The GitHub Actions workflow builds the site without
drafts and deploys it to GitHub Pages. Check the Actions tab for the result.
Pages must use **GitHub Actions** as its build and deployment source.

## Custom domain

The Pages custom domain is `chess.mollysec.com`; `static/CNAME` places the
corresponding `CNAME` file in the published site. Cloudflare's `chess` CNAME
points to `cspanias.github.io` with proxying disabled. In the repository's
Pages settings, keep the custom domain set to `chess.mollysec.com` and enable
**Enforce HTTPS** after GitHub has provisioned its certificate. DNS and
certificate changes may take time to propagate.

## Update Hugo and PaperMod

- Change `HUGO_VERSION` in `.github/workflows/hugo.yaml`, install the same
  Hugo Extended version locally, and test with `hugo --minify`.
- Update the PaperMod submodule to a reviewed revision, then commit the
  changed submodule pointer:

  ```sh
  git -C themes/PaperMod fetch origin
  git -C themes/PaperMod checkout <revision>
  git add themes/PaperMod
  ```

Test locally before pushing. The submodule pins the theme independently of
the cybersecurity site.
