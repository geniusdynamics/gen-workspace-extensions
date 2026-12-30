# Gen Workspace Extensions

This is the Genius Dynamics catalog for the Admin library and release checks in [Gen Workspace](https://github.com/geniusdynamics/gen-workspace). Consumers read the public [`extensions.json`](https://raw.githubusercontent.com/geniusdynamics/gen-workspace-extensions/main/extensions.json). Older builds may still use the [Cowork.inc catalog](https://github.com/coworkinc/extensions); changing this file does not change an installed build.

The 30 active entries pin reviewed follow-up commits in the named `geniusdynamics` plugin repositories. The follow-ups update the READMEs, retain the original copyright and add Genius Dynamics credit, and use the private, host-provided `@genius/workspace-plugin-sdk`. Each entry's notes trace the original verified MIT upstream import separately from the follow-up. The [current Email snapshot](https://github.com/geniusdynamics/gw-plugin-app-mail/commit/6b71c366dde021f86e32863f3ff3a1dd5b7a7208) also includes the earlier [type-only compatibility fix](https://github.com/geniusdynamics/gw-plugin-app-mail/commit/7914e30a07a368000991c64ee0f35942a195ac8e). All plugin IDs and package versions are unchanged. `email-spamml` lives in `geniusdynamics/gw-spamml`, and `tracking` remains an alias for `email-tracking`.

These snapshots have no GitHub releases, version tags or release assets. The package version is compatibility metadata: it does not identify the source, and a same-numbered upstream tag may be AGPL. To use these snapshots, a Gen Workspace build must both support the new SDK name and pin the same source commits in its trusted source lock. Older builds continue to use their configured sources; a catalog listing cannot authorize a download or substitute a tag for a locked snapshot.

The catalog has its own [MIT license](LICENSE). Check the license and any nested notices at each pinned plugin commit before reuse. The `email-spamml` snapshot retains its [model MIT license][model-mit], [Apache-2.0 license][model-apache] and [model notice][model-notice]. Gen Workspace's combined tests, strict typecheck, and default Worker and Node builds passed against the exact follow-up sources. This verification does not independently clear dependencies or assets.

For the 29 December 2026 imports, see the [license history audit](docs/audit/plugin-license-history.md) and [initial import provenance](docs/audit/plugin-import-provenance.json). These records cover the original upstream snapshots and their exact-tree imports. Use [`extensions.json`](extensions.json) for the current catalog pins.

## Entry fields

| Field | Meaning |
| --- | --- |
| `id`, `name`, `kind`, `description`, `author` | From the plugin's `package.json` (`mailflare` block). `author` is `null` when absent. `kind` is `app`, `feature`, `provider`, `database`, `sending` or `receiving`. |
| `icon`, `content` | A pinned icon URL (or `null`) and Markdown links to the pinned README and licenses. |
| `repository`, `sourceCommit` | The `owner/repository` and full commit SHA of the published snapshot. |
| `version`, `publishedAt`, `notes` | The snapshot's package version, release timestamp (`null` for a commit-only snapshot) and source provenance. |
| `mailflare`, `sdk`, `requires` | Supported Gen Workspace and SDK version ranges, and hard plugin dependencies. |
| `oldNames` | Optional, verified former IDs. |
| `app` | For apps, the `href`, `pages` and `routes` declared by the snapshot. |

Keep `format: 1` and one entry per plugin, sorted by `id` with tab indentation. IDs and aliases must be unique and must not overlap.

## Review and sync

1. Review the candidate commit in an isolated source clone. Verify the package ID and version, root license and package declaration, nested notices and changed files. Review the exact tree even when the version has stayed the same.
2. Publish the reviewed snapshot to its Genius Dynamics plugin repository and verify the public commit and tree. Keep the upstream commit ID and notices. Review upstream changes by source commit; do not merge upstream catalog or plugin histories, import tags, or copy old AGPL material into active listings.
3. Open a pull request against this repository's `main` with the updated listing. Verify that the Gen Workspace trusted source lock agrees on the plugin ID, version, repository and commit before offering a new source for installation. Check aliases, dependencies and version ordering; do not replace a listing with an older package or use an upstream tag as a fallback.

Catalog updates are reviewed in Git; there is no automatic rebuild or sync.

## Excluded entries

The [previous catalog][previous] preserves the old release listings for reference. The active catalog supersedes those upstream listings and does not carry forward `email-nightmail` (`owaiss0/coworkinc-email-nightmail`, `0.1.0`), a third-party entry outside the verified snapshot set. `gw-plugin-email-inbuxa` and `gw-plugin-storage-gendrive` are separate skeleton repositories and are not listed.

[previous]: https://github.com/geniusdynamics/gen-workspace-extensions/blob/87a206bc88cc94b334cfd234f10b6c7d2c237355/extensions.json
[model-mit]: https://github.com/geniusdynamics/gw-spamml/blob/3cd470b4e7cb7a3d6c338c86c09ef8fe25631928/src/model/LICENSE
[model-apache]: https://github.com/geniusdynamics/gw-spamml/blob/3cd470b4e7cb7a3d6c338c86c09ef8fe25631928/src/model/LICENSE-APACHE-2.0
[model-notice]: https://github.com/geniusdynamics/gw-spamml/blob/3cd470b4e7cb7a3d6c338c86c09ef8fe25631928/src/model/NOTICE
