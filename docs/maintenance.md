# Maintenance and releases

This guide is for package maintainers. For installation and usage, see the
[README](../README.md). Repository changes, host review and publication are separate
outcomes; a prepared package is not proof of directory availability.

## Package contents and skill ownership

Read [CONTRIBUTING.md](../CONTRIBUTING.md) before changing this repository. It is public, and the guide sets out what may be published here.

The `skills/` tree is identical to the one in
[agent-plugin](https://github.com/lightbringer-patents/agent-plugin). Lightbringer
maintains the shared skills outside these distribution repositories and publishes
them with each package release. A direct edit here would be overwritten; propose
skill changes through an issue. Keep Claude-specific metadata in `.claude-plugin/`
and `.mcp.json` separate from the shared skills. See the
[distribution guide](https://github.com/lightbringer-patents/agent-plugin/blob/main/DISTRIBUTION.md).

## Branches and validation

Use `dev` for integration. After reviewing the proposed changes, a maintainer
runs the external package validator on the proposed merge. It checks the
branch, package contents, managed files and manifests, then reports the
`validate` status to GitHub. Repeat validation if either branch moves.
Keep validation scripts and workflows outside this repository.

Prepare releases from the current `dev` revision on a `release/service-*`
branch and open a pull request to `main`. A passing check does not authorize
a release. Observe any release hold, including for documentation changes.
After a release merges, branch from `dev` as `sync/main-<version>`, merge
`main` into that branch and open a pull request to `dev`. Preserve the
released version, icon and skills together with any newer development work.

## Validate and release

From the repository root, validate both manifests and the skills:

```sh
claude plugin validate .claude-plugin/plugin.json --strict
claude plugin validate .claude-plugin/marketplace.json --strict
claude plugin validate skills --strict
```

Then run `claude --plugin-dir .` and exercise the bundled skills and OAuth connection. Verify installation and the workflows in each target Claude app before claiming compatibility; structural validation alone does not test authenticated behaviour.

For each package release, bump `version` in `.claude-plugin/plugin.json` and add an entry to [CHANGELOG.md](../CHANGELOG.md). Claude Code uses this explicit version to detect updates; a new commit with the same version does not update existing installations. See [Anthropic's version management reference](https://code.claude.com/docs/en/plugins-reference#version-management). Claude package versions can advance independently for packaging changes while the shared skills remain identical to `agent-plugin`.

## Directory listing maintenance

The directory reads listing metadata from `.claude-plugin/plugin.json` and the README. Keep `description` aligned with the short listing description, and keep the product overview here current. Declare `icon` explicitly in the manifest and keep the bundled square image in every Claude package. Maintain `author`, the listing search terms, `documentationUrl`, `supportUrl`, `privacyPolicyUrl` and `termsOfServiceUrl` in the manifest. The icon and directory URL fields belong only in `plugin.json`, not in `marketplace.json`. Validate these fields with Claude Code 2.1.281 or later; see the [manifest reference](https://code.claude.com/docs/en/plugins-reference#directory-listing-fields).

After merging a release to the directory's tracked branch:

1. Use **Check for new commits** in the developer portal.
2. Verify the imported metadata and scan result.
3. Follow the portal's publication step when required.
4. Check the live listing separately from the submission page.

If an uploaded icon is marked **Expired**, replace it with the bundled image or
select the repository icon when offered. An expired portal upload is separate
from the image in Git.

The portal's Listing tab may retain the original submission details after a new
version is published. Its notice says the public display name and short
description follow the live version. If other public fields remain stale after
publication, ask directory support to refresh the recorded metadata. See
[Anthropic's submission and update guide](https://claude.com/docs/plugins/submit).
