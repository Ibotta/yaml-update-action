# Contributing

This repo is a fork of [fjogeleit/yaml-update-action](https://github.com/fjogeleit/yaml-update-action).

## How the action runs

GitHub runs `dist/index.js`, not `src/`. `dist/` is a bundle of `src/` and every runtime dependency, built with `ncc`. So any change to `src/` or `package-lock.json` needs a rebuilt `dist/` in the same PR.

## Local setup

```sh
npm ci --ignore-scripts
npm test
npm run lint
npm run bundle   # formats src/ and rebuilds dist/
```

## Rules on `main`

A PR can merge only when:

- `Check dist/` passes. It rebuilds `dist/` and fails if the result differs from the committed copy.
- `TypeScript Tests` passes.
- A code owner approves it (see `.github/CODEOWNERS`).

## Renovate npm PRs

Renovate updates `package.json` and `package-lock.json`, but it does not rebuild `dist/`. So `Check dist/` fails on every Renovate npm PR until a maintainer does this:

1. Check out the PR: `gh pr checkout <number>`
2. Install: `npm ci --ignore-scripts`
3. Rebuild: `npm run bundle`
4. Commit `dist/` and push.
5. Wait for `Check dist/` to pass, then approve and merge.

Merge npm PRs one at a time. Most of them change `package-lock.json` and `dist/index.js`, so the next PR often conflicts after a merge.

After you push to a Renovate PR, Renovate stops updating it. To bring the PR up to date with `main`, tick its rebase box on the Dependency Dashboard issue. Renovate then rebuilds the branch from `main` and drops your `dist/` commit, so repeat steps 1 to 5.

Renovate PRs for GitHub Actions do not touch `dist/`, so they need only a review.

## Releases

1. In the release PR, add an entry to `CHANGELOG.md` and bump the version: `npm version <x.y.z> --no-git-tag-version`.
2. After the PR merges, tag the merge commit and push the tag: `git tag v<x.y.z> <merge-sha> && git push origin v<x.y.z>`.
