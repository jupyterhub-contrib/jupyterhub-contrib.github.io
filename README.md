# jupyterhub-contrib.github.io

The landing page for the [jupyterhub-contrib organization](https://github.com/jupyterhub-contrib), served at <https://contrib.hub.jupyter.org>.

## How it works

The site is a small [MyST Markdown](https://mystmd.org) project in `docs/` with some content generated at build time by `noxfile.py`:

- `docs/index.md` mirrors the [org-wide README](https://github.com/jupyterhub-contrib/.github/blob/main/profile/README.md).
- `docs/repos.yml` lists the org's repositories (via the `gh` CLI), and `docs/repositories.md` renders it as a table with the [myst-listing](https://github.com/myst-contrib/myst-listing) plugin.

The [deploy workflow](.github/workflows/deploy.yml) rebuilds on push and on a daily CRON job.

To update the content of the site, edit the org README in [`jupyterhub-contrib/.github`](https://github.com/jupyterhub-contrib/.github) and then wait for the next build.

## Build locally

Use [nox](https://nox.thea.codes), which regenerates the content above and runs MyST for you:

```sh
nox -s docs       # build static HTML in docs/_build/html
nox -s docs-live  # start a live development server
```
