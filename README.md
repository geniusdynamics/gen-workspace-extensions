# Gen Workspace Extensions

This is the Genius Dynamics catalog for [Gen Workspace](https://github.com/geniusdynamics/gen-workspace), derived from [Cowork.inc's extension catalog](https://github.com/coworkinc/extensions). The public catalog is [`extensions.json`](https://raw.githubusercontent.com/geniusdynamics/gen-workspace-extensions/main/extensions.json).

This repository contains listing metadata. Plugin source, icons, version tags and releases stay in the individual repositories named by the entries. The catalog's MIT license covers this repository. Check each plugin's license at the listed tag before bundling it; the license on a repository's default branch can differ.

Published Gen Workspace builds currently fetch the upstream catalog for the Admin library and release checks. This catalog is a separate submission and review destination until the application switches its catalog URL. Existing `mailflare.config.json` pins, `coworkinc` package ownership and `@mailflare/plugin-sdk` imports are unchanged.

There is no automatic rebuild. To list a plugin or update a listing, use the [Gen Workspace publishing guide](https://github.com/geniusdynamics/gen-workspace/blob/main/docs/releasing-a-plugin.md) and open a pull request against this repository's `main`. A maintainer reviews and merges it.

## Entry fields

| Field | Meaning |
| --- | --- |
| `id`, `name`, `kind`, `description` | From the plugin's `package.json` (`mailflare` block). `kind` is `app`, `feature`, `provider`, `database`, `sending` or `receiving` |
| `author` | Optional, who made it |
| `icon` | Address of an image, or `null` |
| `content` | Plugin README text for catalog consumers that display it |
| `repository` | `owner/repository` where releases are published |
| `version`, `publishedAt`, `notes` | The listed GitHub release's version, publish time and release notes |
| `mailflare`, `sdk`, `requires` | Version ranges the plugin works with, and the plugins it needs |
| `oldNames` | Optional, former ids if the plugin was renamed |

Keep entries sorted by `id`, one entry per plugin, tabs for indentation. The `id` must not be used by another entry or be one of its `oldNames`. Change only your own entry.

## New version

Publish the release in the plugin's own repository first. Verify that its tag, manifest version and plugin ID match the listing. Then open a pull request that updates `version`, `publishedAt`, `notes`, the ranges, and `description` / `content` if they changed.

## Sync from upstream

In a clone of this repository, add `upstream` once if it is not already configured:

```sh
git remote add upstream https://github.com/coworkinc/extensions.git
```

Fetch both remotes, then merge on a review branch:

```sh
git fetch --tags upstream
git fetch origin
git switch -c sync/upstream-catalog origin/main
git log --oneline HEAD..upstream/main
git diff --stat HEAD...upstream/main
git merge --no-commit --no-ff upstream/main
```

Review the merged catalog and any conflicts before committing and opening a pull request. Keep the Gen Workspace links, upstream license notices and actual package coordinates. Review any new GitHub workflows before transferring refs. Keep unreviewed or divergent refs as local `upstream/*` tracking refs. Transfer an approved branch or tag by explicit ref only; if the destination already has a different tag or a branch that cannot fast-forward, leave it intact.
