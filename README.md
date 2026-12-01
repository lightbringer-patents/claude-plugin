# Lightbringer Plugin for Claude

**Patent service in your chat.** [Lightbringer](https://lightbringer.com) helps technology companies manage the patent process end to end, combining an AI-native platform with qualified patent attorneys on our team. Our service covers innovation capture, IP strategy, novelty and freedom-to-operate assessments, patent application drafting and filing, and prosecution through grant.

The Lightbringer plugin connects Claude to your private organisation workspace. Capture and enrich innovations, get automated feedback on clarity and completeness, develop and save IP strategies, review and update saved patent portfolios, discover and import public patent publications, and respond to Strategies, reports and patent drafts with your Lightbringer patent team. Request patent preparation separately when you decide to pursue filing. Attorney-led services are delivered through the Lightbringer team; automated feedback and public patent discovery do not establish novelty, freedom to operate, current ownership or legal status.

Automated feedback and professional service requests have separate lifecycles. `start_innovation_feedback` returns one `task_id`; `get_task_status(task_id)` returns the same status/progress/results contract. Poll while `queued` or `running`; stop at `succeeded`, `partially_succeeded` or `failed`, preserving successful findings and explaining per-analysis errors. `request_patent_preparation` returns an innovation ID/link and `outcome: requested | already_requested`, with no task ID. It does not confirm completed preparation or filing. There is currently no MCP endpoint for tracking professional-service milestones.

Tasks and findings expire 30 days after creation; reading does not consume them or extend retention. Use `list_tasks`, optionally filtered by `invention_id`, to recover a lost task ID in the connected organisation. Follow `next_cursor` even if access filtering returns an empty page; listing reports recorded status without polling. `delete_task` permanently removes the user’s task and findings when requested, in any execution state, with write consent. Deletion does not cancel the analysis, delete the innovation or withdraw a service request.

## Included

The package includes eleven workflow skills. Patent discovery uses `search_public_patents`; `import_patent` saves publications and automatically attempts family grouping for own patents. `refresh_patent_family` supports targeted updates to saved families when needed. Use the tools available in the connected MCP catalog.

- **MCP connector:** `https://mcp.lightbringer.com/mcp`, with OAuth and organisation-scoped access.
- **setup:** get oriented from your current IP situation and develop a practical first plan, saved as a draft Strategy when requested. No patent expertise is needed.
- **novelty-exploration:** clarify a technical solution, explore related and competitor patents, and import selected references when authorised. Preliminary exploration does not establish novelty or freedom to operate.
- **lightbringer-navigation:** explain relevant skills and the patent process, choose a next step, and find, read or save vault files through the available tools. Provide platform or team continuations when execution is unavailable.
- **agent-workflows:** find a Lightbringer agent workflow that fits the request, start it with `start_agent_workflow` and the inputs already known, follow it to its outcome and deal with its questions. Use agent workflows only when the connected service advertises their tools. While an agent workflow runs for an invention, the assistant does not search prior art for it, and it never puts invention terms into searches outside Lightbringer tools. A report that an agent workflow saved opens in the report view where `show_report` is advertised, and is given as text otherwise.
- **innovation-capture:** hand guided disclosure capture to an advertised Lightbringer agent workflow, save or update records directly, and gather invention context from authorised sources. Preserve source facts and add illustrations to selected draft innovations. Once a record is saved, offer to invite co-inventors to validate it.
- **patent-preparation:** request preparation of a selected innovation for patent filing and report the confirmed status and next steps. Refinement is optional; an explicit request does not require an automated feedback or revision cycle.
- **patent-review:** read and respond to Lightbringer Strategy, report, patent-draft and validation reviews, starting from the review's instructions, including comments, discussion, country selection and formal responses.
- **patent-portfolio:** review saved applications and patent families, read selected patent sections, compare with public publications, carry out authorised imports or family updates, and read back the results. Structured family overviews depend on the connected service; family grouping does not update patent text or legal status.
- **company-context:** establish and maintain a shared company brief from conversation and evidence, for use across patent workflows. Context reads and saves depend on the connected tools; saves require moderator rights.
- **ip-strategy:** develop and revise an actionable company, product or technology strategy, connecting business objectives, evidence, protection options and next actions. Save and maintain a Strategy through the connected tools when available; publication is a separate explicit action. Offer to invite the people who own the decision once a Strategy is published.
- **Confidential know-how register:** explain how protecting confidential know-how differs from patenting, and how the Lightbringer register for it works. With the register permission and where the organisation allows it, list the register entries the user can open by reference, title, status and dates, without entry content. Where the organisation does not have the register, explain how to add it.

MCP startup guidance supplies service-wide rules and entry points. Tool descriptions define individual operations. Live capture guides own the interview, readiness and creation schema; skills coordinate evidence, decisions and handoffs. MCP prompts are optional task starters, including explicit requests to capture and save. Natural-language requests do not require selecting a prompt. Reading or making a targeted update to a saved record does not require restarting capture.

Strategy authoring uses the tools advertised by the connected service. Use shared asset writes and search/fetch reads when their required contracts are available. The superseded Strategy CRUD tools are deprecated and retained only as compatibility fallbacks; capture guidance and publication tools remain supported. Both interfaces address the same records. The [Strategy workflow](skills/ip-strategy/references/mcp-workflow.md) lists the read, capture and write dependencies and the fallbacks when tools or related skills are missing. Company background comes from `get_company_context` when available. The company-context workflow fills material gaps within the same conversation. Startup instructions and `whoami` supply identity, not a complete business profile. The assistant follows the current `get_strategy_template` guide, authors the document and uses revision-aware edits to preserve collaborators' changes. Import relevant existing patent records when needed for a decision; an initial plan can identify evidence gaps before a complete import. Engaging Lightbringer to manage the portfolio is a separate service. See [distribution and validation](https://github.com/lightbringer-patents/agent-plugin/blob/main/DISTRIBUTION.md) for package release status.

Files remain subject to the connected tools and host capabilities. Illustration uploads add images to draft innovations; vault uploads save files to folders without linking a case or creating a disclosure. The host must be able to transfer the original bytes, and registration must confirm the save. Vault search matches names and folder paths, and vault reads currently require write consent. See the [file workflow](skills/lightbringer-navigation/references/files.md) for supported reads, uploads and manual continuation.

Capture starts with the intended saved result. Save a lightweight idea through `create_asset` with `type: innovation`, retaining unknowns without a disclosure interview. For an invention disclosure toward patenting, the advertised invention-capture agent workflow is recommended for guided detail capture. If the user prefers the current assistant or the agent workflow is unavailable, direct authoring uses `get_innovation_template` and `create_asset` with `type: invention_disclosure`. Both disclosure paths produce the same kind of record; saving it does not request patent preparation.

Registration completes when `create_asset` with type `invention_disclosure` saves an invention disclosure. `search` finds innovations and disclosures, `fetch` with `include_asset: true` reads them, and `update_asset` changes them at the current revision. The earlier `list_innovations`, `get_innovation`, `register_innovation` and `update_innovation` tools are retired from the service; a client that still holds an older tool list and calls one receives guidance that names the replacement, and that call reads and writes nothing. The separate `request_patent_preparation` action requests patent preparation only when the user explicitly wants Lightbringer to patent that innovation. Ordinary capture never submits automatically. Direct disclosure registration uses `get_innovation_template` and validates before saving in the same request. Lightweight idea saves use the `innovation` asset schema. Validation errors leave nothing registered; successful saves return the ID/link and non-blocking warnings. Blocked saves are reported as pending registration. Agents cannot make payments.

## Install

You need a Lightbringer account with access to the organisation you want to connect.

### Claude web, Desktop Chat and Cowork

Plugins are available on Claude Pro, Max, Team and Enterprise plans. To install from this repository:

1. Open **Customize → Plugins**. In Cowork, open the Cowork tab first.
2. Under **Personal plugins**, select **+ → Add marketplace → Add from a repository**.
3. Enter `https://github.com/lightbringer-patents/claude-plugin` and add the marketplace.
4. Select **Lightbringer** and install it, then complete the connection steps below.

You can also upload a complete Claude plugin package through the custom-plugin upload option. Team and Enterprise owners can distribute the plugin through an organisation marketplace. Availability depends on organisation policy. See Anthropic's [plugin installation guide](https://support.claude.com/en/articles/13837440-use-plugins-in-claude).

### Claude Code

```text
/plugin marketplace add lightbringer-patents/claude-plugin
/plugin install lightbringer@lightbringer
```

If the installation summary asks you to activate changes, run `/reload-plugins`. Use `/mcp` to inspect the Lightbringer connection and start authentication if needed.

### Connect to Lightbringer

The connector uses OAuth 2.1 (Authorization Code + PKCE, S256) with Dynamic Client Registration. The server advertises its authorization server via RFC 9728 protected-resource metadata (`/.well-known/oauth-protected-resource`); on first use, clients prompt you to sign in to Lightbringer. Supported scopes are `mcp:read`, `mcp:write` and a third scope that allows listing the confidential know-how register. Clients that request every supported scope ask for it at sign-in. The sign-in screen lists it on its own line, and approving the sign-in grants all requested permissions together. Connections made before it was available may not include it. Some clients ask you to sign in again when a tool needs it; otherwise remove the Lightbringer connection and add it again.

When supported by the connected tool, `send_developer_feedback` can report tool issues or customer problems the available assistance could not resolve. Reports describe the desired outcome, help provided and remaining obstacle, without prescribing solutions. Sending requires write consent and explicit approval of the report fields after explaining the engineering Slack recipient. The user cannot view that channel. Reports exclude confidential content and receive no automatic account or client metadata; they are separate from patent-review comments and professional service requests.

Complete OAuth when prompted and select the organisation to connect. Existing record permissions apply. Confirm that the Lightbringer connector and the skills included in your installed package appear in that host.

This repository is Lightbringer's own marketplace. Inclusion in Anthropic's reviewed community catalog is a separate submission; inclusion in its curated official marketplace is Anthropic's decision. Claude Code installation does not itself establish availability in every Claude chat or managed workspace. Verify the installed skills and connector in each target host.

## Usage

Ask naturally, or select an installed skill from the `/` or **+** menu in Claude chat and Cowork. In Claude Code, use the namespaced commands below:

| Workflow | Claude Code command | Example request |
| --- | --- | --- |
| Get started | `/lightbringer:setup` | “Help me get started with Lightbringer and work out our next steps.” |
| Start an agent workflow | `/lightbringer:agent-workflows` | “Which Lightbringer agent workflows can help with this?” |
| Capture innovations | `/lightbringer:innovation-capture` | “Help me identify and register innovations in the work we’ve been discussing.” |
| Request patent preparation | `/lightbringer:patent-preparation` | “I want Lightbringer to prepare this innovation for patent filing.” |
| Respond to reviews | `/lightbringer:patent-review` | “Show the reviews awaiting my response and help me act on them.” |
| Import and refresh patents | `/lightbringer:patent-portfolio` | “Find the names our company files patents under and import our portfolio.” / “Import this publication.” / “Group these saved patents into families.” |
| Capture company context | `/lightbringer:company-context` | “Help me describe our business and save a shared company brief.” |
| Build or update an IP strategy | `/lightbringer:ip-strategy` | “Use our launch brief and saved innovations to build and save an IP strategy.” / “Update our existing strategy for the changed target market.” |

## Source and release

This package contains eleven self-contained workflow skills, portfolio presentation, illustration and vault file workflows, focused invention feedback and approved collaborator invitations. The skill that starts Lightbringer agent workflows is named `agent-workflows`. Agent workflows start only when the connection offers `start_agent_workflow` and can answer and follow them, and the skills choose an agent workflow from its description; four overlapping workflows check those agent workflows first. Without `start_agent_workflow`, the skills start no agent workflow and continue with their own steps. Strategy work proposes a correctable purpose and scope from the available evidence, including when no product is defined. Host acceptance and publication remain separate steps; see [distribution and validation](https://github.com/lightbringer-patents/agent-plugin/blob/main/DISTRIBUTION.md).

Read [CONTRIBUTING.md](CONTRIBUTING.md) before changing this repository. It is public, and the guide sets out what may be published here.

The `skills/` tree is identical to the one in [agent-plugin](https://github.com/lightbringer-patents/agent-plugin). Lightbringer maintains the skills outside both repositories and publishes them with each package release, so a skill edit made here does not last. To suggest a change to a skill, open an issue. Keep `.claude-plugin/` and `.mcp.json` metadata separate. See [the distribution guide](https://github.com/lightbringer-patents/agent-plugin/blob/main/DISTRIBUTION.md).

Before release, validate both manifests and the skills explicitly:

```sh
claude plugin validate .claude-plugin/plugin.json --strict
claude plugin validate .claude-plugin/marketplace.json --strict
claude plugin validate skills --strict
```

Then run `claude --plugin-dir .` and exercise the bundled skills and OAuth connection. Verify installation and the workflows in each target Claude app before claiming compatibility; structural validation alone does not test authenticated behaviour.

For each package release, bump `version` in `.claude-plugin/plugin.json` and add an entry to [CHANGELOG.md](CHANGELOG.md). Claude Code uses this explicit version to detect updates; a new commit with the same version does not update existing installations. See [Anthropic's version management reference](https://code.claude.com/docs/en/plugins-reference#version-management). Claude package versions can advance independently for packaging changes while the shared skills remain identical to `agent-plugin`.

## Directory listing maintenance

The directory reads listing metadata from `.claude-plugin/plugin.json` and the README. Keep `description` aligned with the short listing description, and keep the product overview here current. Declare `icon` explicitly in the manifest and keep the bundled square image in every Claude package. Maintain `author`, the listing search terms, `documentationUrl`, `supportUrl`, `privacyPolicyUrl` and `termsOfServiceUrl` in the manifest. The icon and directory URL fields belong only in `plugin.json`, not in `marketplace.json`. Validate these fields with Claude Code 2.1.281 or later; see the [manifest reference](https://code.claude.com/docs/en/plugins-reference#directory-listing-fields).

After merging a release to the directory’s tracked branch, use **Check for new commits** in the developer portal and verify the imported metadata and scan result. Follow the portal’s publication step when required, then check the live listing. If an uploaded icon is marked **Expired**, replace it with the bundled image or select the repository icon when offered; the expired upload is separate from the image in Git. The portal’s Listing tab may retain the original submission details even after a new version is published; its own notice says the public display name and short description follow the live version. Verify the live listing separately. If other public fields remain stale after publication, ask directory support to refresh the recorded metadata. See [Anthropic’s plugin submission and update guide](https://claude.com/docs/plugins/submit).
