# gh-workflows

## Release all

Actions → Release all → Run workflow. Choose `all`, `ct`, or `ms`. `dry_run` defaults to true: the run lists the repositories it would release and dispatches nothing.

```bash
gh workflow run release-all.yaml -R Pineapple-of-Evolution/gh-workflows -f target=ct -f dry_run=true
```

The workflow starts `create_new_version.yaml` on `main` in each selected Pineapple-of-Evolution repository with `create_release=true`, then stops. Release a single repository from that repository's own Actions tab.

### Secret

`GITHUB_TOKEN` in this repository has no access to the other repositories. Create `RELEASE_ALL_TOKEN` on `Pineapple-of-Evolution/gh-workflows` (Settings → Secrets and variables → Actions): a fine-grained personal access token, resource owner `Pineapple-of-Evolution`, the `ct-*` and `ms-*` repositories in the list, permission **Actions: Read and write**.

### Adding a repository

Append one `repo group` line to `RELEASE_REPOS` in `.github/workflows/release-all.yaml`. The group is `ct` or `ms`. A `#` starts a comment and that line is skipped. The repository must be under `Pineapple-of-Evolution` and must have `create_new_version.yaml` with the `create_release` input on `main`.
