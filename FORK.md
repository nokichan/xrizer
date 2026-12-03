# nokichan's xrizer fork

This fork tracks [Supreeeme/xrizer](https://github.com/Supreeeme/xrizer) and keeps
[PR #429](https://github.com/Supreeeme/xrizer/pull/429) applied on top of `main`.

## Branches

- `main`: upstream `main` plus PR #429.
- `fix/input-action-binding-info`: development branch for PR #429.

## Automatic upstream sync

[`.github/workflows/fork-sync.yml`](.github/workflows/fork-sync.yml) runs daily
(and can also be triggered manually from the Actions tab). It merges both
`upstream/main` and the PR branch into `main`.

If a merge conflict occurs, the workflow does not push anything and opens (or
comments on) an issue titled **Upstream sync failed: manual conflict resolution
needed**, with the list of conflicted files and the workflow run URL.

## Releases

Custom releases use tags such as `v0.6-custom.1`. Pushing one of those tags, or
running the **Release custom build** workflow manually, builds a release with
static OpenXR and publishes these assets:

- `xrizer-<tag>.zip` — the runtime directory (`bin/linux64/vrclient.so`).
- `dependencies.zip` — vendored Rust dependencies.

The inherited upstream release workflow only reacts to upstream-style tags
(`v0.6`, `v0.7.1`, ...), so it ignores `-custom` tags.

To create a new custom release from the current `main`:

```bash
git fetch upstream main
git checkout main
git merge upstream/main
git push origin main

git tag v0.6-custom.2
git push origin v0.6-custom.2
```

Then watch the **Release custom build** workflow in the Actions tab.
