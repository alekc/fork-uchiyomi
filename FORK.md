# alekc/fork-uchiyomi

This fork's `main` is [AngeloSha/uchiyomi](https://github.com/AngeloSha/uchiyomi) plus the patches below. Images are published as `ghcr.io/alekc/uchiyomi:v<upstream>-alekc.<n>`.

## How it is kept

- Upstream comes in with `git merge upstream/main`, usually at each upstream release. Nothing is rebased or force-pushed.
- Each patch lives on its own branch cut from `upstream/main` and is merged here with `git merge --no-ff`, so it is one merge commit that can be reverted.
- A branch with an upstream PR is not rebased after it lands here. Review follow-ups go on as new commits and the branch is merged again. Upstream merges PRs with merge commits, so once a PR is merged upstream the next sync absorbs it without conflict.
- If upstream rejects a patch or solves the problem differently, its merge commit is reverted here.
- Patches not meant for upstream use a `fork/` branch prefix.
- Tag `v<upstream>-alekc.<n>` on `main` to build an image (`.github/workflows/fork-image.yml`). `<n>` starts at 1 for each upstream version.
- Upstream's publishing workflows (`release.yml`, `engine-image.yml`, `engine-pack.yml`, `translate-pack.yml`, `desktop.yml`, `ios-release.yml`) are disabled in this fork's Actions settings, not edited, so syncs never conflict on them.

## Patches

| Patch | Branch | Upstream | Status |
| --- | --- | --- | --- |
| Accept empty chunked bodies with no Content-Type | `fix/issue-525-empty-chunked-body` | [#526](https://github.com/AngeloSha/uchiyomi/pull/526) | open |
| Release date per chapter in the preview list | `feat/preview-chapter-dates` | [#528](https://github.com/AngeloSha/uchiyomi/pull/528) | open |
| Preferred and blocked groups in the Add to library dialog | `feat/issue-531-addlib-group-prefs` | [#532](https://github.com/AngeloSha/uchiyomi/pull/532) (issue [#531](https://github.com/AngeloSha/uchiyomi/issues/531)) | open |
