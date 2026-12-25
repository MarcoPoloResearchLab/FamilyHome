# Repository Policy Sections

## Selected Manifest Contract

Apply this section when the task changes or validates a selected application manifest.

- Keep the selected application manifest versionless.
- Keep `owner`, `release`, and `lifecycle` as the required baseline fields.
- Use the fixed `artifacts`, `publications`, and `targets` catalogs.
- Use the typed `resources` catalog for independently managed provider objects.
- Keep resource references in the parameters of their consuming targets.
- Use explicit identity lists and ordered command lists.
- Declare CI and execution policy in the selected manifest's `lifecycle` field.
- Keep accepted field names, types, requirements, and functions after the approved source cutover.
- Add new fields to existing shapes only as optional fields with one canonical default.
- Normalize defaults before manifest identity calculation.
- Extend this same versionless schema for new capabilities.
- Reject unknown fields, obsolete collection shapes, and `schema_version`.

## Static Website Hosting

Apply this section to deployment or publication work for a browser frontend.

- Use GitHub Pages as the production host for each deployable browser frontend.
- Declare browser publication in `publications.github_pages.sites[]` and serving in `targets.github_pages.sites[]`.
- Use `gh-pages` as the publication branch.
- The GitHub Pages repository can differ from the application repository.
- Keep API and service routes on hostnames that differ from the website hostname.
- Reserve the GitHub Pages domain and its `www` hostname for GitHub Pages.
- Treat a container as an artifact source only when its static output goes to GitHub Pages.
- Verify publication through the public website and `/.mprlab-release.json`.
- Run the Governor check after each selected manifest change and before each release, publish, or deploy operation.

## Repository CI Requirements

GitHub Actions runs the full unit suite with `make test` for every pull request and every push to `master` through `.github/workflows/unit-tests.yml`. Keep this workflow. It is routine unit validation and does not replace the `make ci` gate.

Full CI, such as `make ci`, runs only inside a delivery command that the user authorizes, normally `make deploy`, or when the user names it in the current request. Use focused checks for all other work.
For read-only audits, use source inspection. For documentation-only changes, run the applicable document and repository checks. For changes confined to `.mprlab/`, run the Governor consistency check and `git diff --check`, and review changed prose.
