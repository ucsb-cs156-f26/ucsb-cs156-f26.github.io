# ucsb-cs156-f26.github.io

The overview page of this course's team repositories, published at
<https://ucsb-cs156-f26.github.io/>: one row per team repository, grouped by
project, with live badges for the checks of main, the commit deployed to prod
and to qa, open pull requests, the last commit to main and commits per week,
the newest commit on main, and a link to each team's own site.

## Changing the list of repositories

Edit [`_data/projects.yml`](_data/projects.yml): each project, followed by its
repositories in this organization, in the order the page shows them. A
repository is a mapping with its name and the URLs of its prod and qa
deployments; the page shows the commit each one reports at `/api/systemInfo`.

```yaml
proj-courses:
  - name: proj-courses-f26-01
    prod: https://courses.dokku-01.cs.ucsb.edu
    qa: https://courses-qa.dokku-01.cs.ucsb.edu
  - name: proj-courses-f26-02
    prod: https://courses.dokku-02.cs.ucsb.edu
    qa: https://courses-qa.dokku-02.cs.ucsb.edu
```

`prod` and `qa` are https URLs without a trailing slash, since the page
appends `/api/systemInfo`. Either may be left out, and a repository with no
deployments may be listed as a plain name; the cells it has no URL for are
empty.

```yaml
team01:
  - team01-f26-01
```

A push to main publishes the page again
([`.github/workflows/publish.yml`](.github/workflows/publish.yml)). The
workflow fails, and publishes nothing, if a name in the list is not a
repository of this organization, or if a `prod` or `qa` value is not an https
URL.

The badges are fetched by the reader's browser each time the page is opened, so
the page does not need publishing again to stay current. The "prod SHA" and
"qa SHA" badges are shields.io's dynamic JSON badge, which reads `commitId`
from `/api/systemInfo` on shields.io's servers (the apps send no CORS headers,
so the browser could not read it itself). The "main SHA" column is not a
badge: a script in the page reads `https://<organization>.github.io/<repo>/main.json`,
which workflow `01-gh-pages-pr-table` of ucsb-cs156/workflows publishes on each
team's site on every push to main (ucsb-cs156/workflows#116). It is on this
page's own origin, so there is no CORS and no GitHub API rate limit; a site
that has not run that workflow since the file was introduced shows "not
published". The same script fetches each prod and qa badge as text, compares
the SHA in it with main, and adds ✅ when they are the same and ❌ when main has
moved on; no mark when either could not be read.

## Files

| File | What it is |
|---|---|
| `_data/projects.yml` | The projects and their team repositories, with the prod and qa URL of each. |
| `index.html` | The page (Jekyll), with the script that fills the "main SHA" column and marks the deployed SHAs. |
| `_config.yml` | Jekyll settings. The workflow adds the organization's name. |
| `.github/workflows/publish.yml` | Checks the list, builds the page and publishes it to GitHub Pages. |

## For a new quarter

1. Create a public repository named `<organization>.github.io` in the new
   organization, for example `ucsb-cs156-w27/ucsb-cs156-w27.github.io`, with a
   copy of these files.
2. Replace the lists in `_data/projects.yml`, with the new deployment URLs,
   and the name at the top of this README.
3. In Settings > Pages, set Source to **GitHub Actions**.
4. Push to main, or run the workflow from the Actions tab.

Nothing in the page or the workflow names the organization: both take it from
the repository.

Each team repository's own site, `https://<organization>.github.io/<repository>/`,
is not affected by this one: GitHub serves a repository's own Pages site at its
path before this site.

Background: ucsb-cs156/workflows#97.
