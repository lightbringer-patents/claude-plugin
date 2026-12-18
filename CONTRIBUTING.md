# Contributing

This policy applies to everyone who changes this repository, including coding agents.

## Public repository rules

This repository is public. Treat every GitHub write as publication, including
files, commit messages, branch and tag names, PR titles and descriptions, comments,
release notes, logs, screenshots, and packaged artifacts. Draft PRs are public too.

- Describe public product behavior using public product names, documented API/tool
  names, and public package versions.
- Do not add internal organization or repository names, private links or PR
  references, internal ticket IDs, codenames, backend release versions, deployment
  procedures, infrastructure details, credentials, or customer data.
- Keep internal evidence and cross-repository coordination in private records.
  Private records may link to public work; public content must not link back to
  private records. Do not copy internal release notes or agent transcripts here.
- Existing disclosures are not permission to repeat them. Do not include actual
  internal identifiers even as prohibited examples in public policy or checks.
- Before publishing, review the complete outgoing content and metadata, including
  every outgoing commit and generated artifact. CI and review after publication
  cannot prevent the initial disclosure.
- If disclosure is uncertain, omit the detail and resolve it privately with a
  maintainer. Report existing leaks privately; do not quote them in a public issue.

## Plugin directory rules

The whole repository is the plugin package that the Claude plugin directory
checks. Keep it to files the directory accepts:

- Ship only Markdown, JSON, the licence and the bundled PNG icon. Do not add
  scripts, package-manager files or other file types.
- Do not add agent instruction files such as `AGENTS.md`, `CLAUDE.md`,
  `CLAUDE.local.md` or anything under `.claude/`. This guide holds the policy instead.
- Do not name image or font files in the README or other text; describe them
  in words. Only `plugin.json` refers to the icon.
- Do not add credentials such as passwords, access keys, client secrets or
  tokens, real or placeholder. The connector signs in with OAuth and needs none.

## Pull requests

Start development from `dev` and target `dev` with your pull request. Both
branches are public. Keep the package version, bundled icon and shared skills
unchanged during development. Reserve `main` for reviewed releases.

Both branches require a pull request, resolved discussions, a current
`validate` status and a merge commit. Peer approval is optional on `dev`
and required on `main`. A maintainer runs validation outside the plugin
package. See [maintenance and releases](docs/maintenance.md#branches-and-validation).

## Skills

Lightbringer maintains the skills outside this repository and publishes them in
`skills/` with each package release. Leave `skills/` unchanged here; to suggest a
change to a skill, open an issue.

Read the repository-root `README.md` for repository-specific work.
