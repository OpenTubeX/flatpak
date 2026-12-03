# OpenTubeX Flatpak

The OpenTubeX Flatpak for `x86_64` and `aarch64`, served from a signed remote at
[flatpak.opentubex.org](https://flatpak.opentubex.org). The runtime comes from
Flathub.

## Install

[flatpak.opentubex.org](https://flatpak.opentubex.org) has the setup commands,
including how to switch to nightly builds. Each release also has `.flatpak`
bundles on [GitHub Releases](https://github.com/OpenTubeX/flatpak/releases).

## Channels

| Branch    | Contents                                                 |
| --------- | -------------------------------------------------------- |
| `stable`  | The latest release                                       |
| `nightly` | The latest nightly, or the latest release if it is newer |

A release updates both branches and a nightly only updates `nightly`. Each
branch keeps its current build and two older ones to roll back to with
`flatpak update --commit`. Pruning older builds keeps the remote under the
GitHub Pages size limit.

## Publishing

When a release or nightly in
[OpenTubeX/OpenTubeX](https://github.com/OpenTubeX/OpenTubeX) has uploaded its
portable Linux archives, it sends this repository an `opentubex-release` or
`opentubex-nightly` dispatch with the tag. The **Build and Release Flatpak**
workflow then:

1. points `org.opentubex.OpenTubeX.yml` at the release archives and adds the
   release to the AppStream metadata. For releases, it adds the release notes
   and commits both files to `main`;
2. builds both architectures;
3. downloads the live remote from flatpak.opentubex.org, adds the new builds,
   signs it, and deploys it with the landing page to GitHub Pages;
4. attaches `.flatpak` bundles to a GitHub release. Nightlies are prereleases,
   and only the five newest are kept.

You can also run the workflow manually. Without a `tag` it builds the latest
release. With `pages_only`, it skips the build and redeploys the live remote
with the current landing page, which leaves both branches unchanged.

## Landing page

The landing page is in `pages/`. `style.css`, `site.js`, `mark.svg`, and
`fonts/` are the same in every OpenTubeX package repository, so copy changes to
them to the others.

## Maintainer setup

- The `FLATPAK_GPG_PRIVATE_KEY` secret holds the signing key
  (`FCB58AF1F41F6E3157A6496438960E78A4EE5B9C`, `flatpak@opentubex.org`). Its
  public key is the `GPGKey` in `pages/opentubex.flatpakrepo`, so a new key also
  needs that file updated, and existing users need to add the remote again.
- GitHub Pages uses GitHub Actions as its source, with `flatpak.opentubex.org`
  as the custom domain. Its DNS `CNAME` record points to `opentubex.github.io`.
- The `PUSH_TOKEN` secret in OpenTubeX/OpenTubeX needs write access to this
  repository to send the dispatches.

## Tests

The **Validate Flatpak metadata** workflow lints the manifest, desktop entry,
and AppStream metadata and runs the workflow tests on every push and pull
request. The tests need `ostree` and `flatpak`:

```sh
python3 -m unittest discover -s tests -v
```
