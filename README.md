# Security Landing Center prototype

An independent, interactive prototype for exploring Red Hat security information, CVEs, advisories, and related workflows.

## Live prototype

<https://fcartal-lgtm.github.io/Security-landing-Center/>

GitHub Pages publishes the `main` branch automatically. Allow about one minute after a commit, then add a cache-busting query such as `?v=YYYYMMDD-HHMM` when reviewing a new version.

## Project handoff

- `index.html` contains the page structure, styling, and prototype interactions.
- `assets/` contains the images and brand graphics used by the page.
- `rhds-elements-5.0.0.bundle.js` and `rh-table-lightdom-5.0.0.css` provide the local RHDS components and table styling.
- There is no build step or package installation. Keep relative file paths intact.
- Use the existing RHDS components, typography, spacing, and link patterns when extending the prototype.

## Preview locally

```sh
python3 -m http.server 8766
```

Then open <http://localhost:8766>.

## Making and publishing an update

1. Edit the relevant source or asset.
2. Preview locally and test the affected tab, links, and responsive layout.
3. Commit the change to `main` and push it to GitHub.
4. Confirm that the `pages-build-deployment` workflow completes successfully in GitHub Actions.
5. Review the live prototype with a fresh cache-busting query parameter.

## Before handing off a change

- Check all five primary tabs: Product Security, Vulnerabilities, Errata, Compliance, and Security Resources.
- Confirm that external links open the intended Red Hat destination.
- Keep section headings, cards, banners, and table typography consistent with the surrounding experience.
- Avoid unrelated layout changes when updating content.
