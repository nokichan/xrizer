# nokichan's xrizer fork

This fork tracks [Supreeeme/xrizer](https://github.com/Supreeeme/xrizer) and keeps
[PR #429](https://github.com/Supreeeme/xrizer/pull/429) applied on top of `main`.

## Branches

- `main`: upstream `main` plus PR #429.
- `fix/input-action-binding-info`: development branch for PR #429.

## Automatic upstream sync and releases

[`.github/workflows/fork-sync.yml`](.github/workflows/fork-sync.yml) runs daily
(and can also be triggered manually from the Actions tab). It merges both
`upstream/main` and the PR branch into `main`.

When the merge changes `main`, the workflow:

1. Creates a tag `v<upstream-base>-custom.<N>` (for example `v0.6-custom.2`).
2. Pushes `main` and the tag atomically.
3. Calls the reusable `fork-release.yml` workflow, which tests, builds and
   publishes the release.

After a successful publish, older `-custom` releases and their tags are deleted,
so only the latest compiled version is kept.

If a merge conflict occurs, the workflow does not push anything and opens (or
comments on) an issue titled **Upstream sync failed: manual conflict resolution
needed**, with the list of conflicted files and the workflow run URL.

To force a release without waiting for upstream changes, run **Sync with
upstream** manually with the `force_release` option enabled.

## Releases

Custom releases use tags such as `v0.6-custom.2` and publish these assets:

- `xrizer-<tag>.zip` — the runtime directory (`bin/linux64/vrclient.so`).
- `dependencies.zip` — vendored Rust dependencies.

The inherited upstream release workflow only reacts to upstream-style tags
(`v0.6`, `v0.7.1`, ...), so it ignores `-custom` tags.
