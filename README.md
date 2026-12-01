# jaidevshastri.github.io

Personal site built with Hugo and the PaperMod theme.

## Everyday tasks

| To do this | Do this |
|---|---|
| Preview locally | `hugo server -D` then open http://localhost:1313 |
| Write a post | `hugo new posts/my-post.md`, write it, set `draft: false`, push |
| Add a bug | Add an entry under `bugs:` in `data/bugs.yaml`, push |
| Update bug counts | Edit the `tools:` list in `data/bugs.yaml`, push |
| Add a paper | Add an entry in `data/publications.yaml`, push |
| Update the CV | Replace `static/cv/JaidevShastri_CV.pdf`, push |
| Update the theme | `git submodule update --remote themes/PaperMod`, push |

Every push to `main` rebuilds and deploys the site through GitHub Actions.
