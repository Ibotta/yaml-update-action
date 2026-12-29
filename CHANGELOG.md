# Changelog

## 0.18.0

* Retry the commit when the branch moves during an update, instead of failing with "Update is not a fast forward" or "Reference already exists". New `retries` input, default 3. The action still fails if a concurrent commit changed the same file, so it does not overwrite another update. The `commit` output now lists only commits that landed. (#20)
* Upgrade runtime dependencies to clear security alerts: `@actions/core` 2.0.3, `@octokit/rest` 20.1.2, `js-yaml` 4.3.3, `jsonpath` 1.3.0, and `underscore` 1.13.8 (#26, #27, #31)
* Octokit 20 uses the built-in Node `fetch`, which does not read `HTTPS_PROXY`. Runners behind a proxy may fail to reach the GitHub API.
* Pin workflow actions to commits, skip npm install scripts in CI, and add CODEOWNERS (#23)
* Manage npm and GitHub Actions dependencies with Renovate (#22, #24, #25, #28)
* Queue test runs so that they do not share test branches (#25)
* Add CONTRIBUTING.md and this changelog (#30, #31)

## 0.17.0 and earlier

These versions come from upstream [fjogeleit/yaml-update-action](https://github.com/fjogeleit/yaml-update-action).
