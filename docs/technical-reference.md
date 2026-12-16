# Technical reference

This reference covers the plugin's MCP connection and tool behaviour. For
installation and examples, see the [README](../README.md). Use the tool definitions
available in the current connection: server capabilities, host approval, plugin
versions and user permissions can change independently.

## Connection and permissions

The MCP endpoint is `https://mcp.lightbringer.com/mcp`. It uses OAuth 2.1
(Authorization Code with PKCE S256) and Dynamic Client Registration. The server
advertises its authorization server through RFC 9728 protected-resource metadata
at `/.well-known/oauth-protected-resource`.

Sign-in binds the connection to the selected organisation. Existing record access
rules still apply. The connection supports `mcp:read` and `mcp:write` permissions and an
additional permission for listing the confidential know-how register. Clients
that request every supported scope present them together at sign-in. Older
connections may need renewed consent for additional features; when the client
does not offer this automatically, remove and re-add the connection.

Document storage search and reads currently require write consent as well as the
user's document storage permissions. Company-context updates require write consent
and moderator rights. Missing access does not mean that no records exist.

## Instructions and workflow skills

The plugin contains eleven skills:

| Skill | Purpose |
| --- | --- |
| [setup](../skills/setup/SKILL.md) | Orientation and a practical first IP plan |
| [innovation-capture](../skills/innovation-capture/SKILL.md) | Early ideas, invention descriptions and updates |
| [novelty-exploration](../skills/novelty-exploration/SKILL.md) | Preliminary exploration of public patent publications |
| [ip-strategy](../skills/ip-strategy/SKILL.md) | Drafting and maintaining Strategies |
| [patent-preparation](../skills/patent-preparation/SKILL.md) | Explicit requests for professional patent preparation |
| [patent-review](../skills/patent-review/SKILL.md) | Reading and responding to reviews |
| [patent-portfolio](../skills/patent-portfolio/SKILL.md) | Saved applications, publications and patent families |
| [lightbringer-navigation](../skills/lightbringer-navigation/SKILL.md) | Product guidance and document access |
| [company-context](../skills/company-context/SKILL.md) | A shared company brief |
| [agent-workflows](../skills/agent-workflows/SKILL.md) | Starting and following Lightbringer agent workflows |
| [trade-secrets](../skills/trade-secrets/SKILL.md) | Explaining the confidential know-how register and listing accessible entries |

MCP startup instructions provide service-wide rules. Tool definitions describe
individual operations. Capture guides returned by the service provide interview
questions, readiness criteria and the schema for saving a record. Plugin skills
coordinate these operations and guide reasoning about the user's request.

MCP prompts are optional starters. A natural-language request does not require
selecting one. Reading or updating part of an existing record does not require
repeating the capture interview.

## Ideas, invention descriptions and preparation requests

An early idea uses `create_asset` with `type: innovation`. It can retain unknowns
without a disclosure interview. A detailed invention description uses
`type: invention_disclosure`.

For guided disclosure capture, use the invention-capture agent workflow when it
is available. When the user prefers to work with the current assistant, or that
workflow is unavailable, direct authoring uses `get_innovation_template` followed
by `create_asset`. Both routes save the same kind of invention disclosure.

`search` finds records, `fetch` with `include_asset: true` reads their structured
state, and `update_asset` changes them using the current revision. Direct
disclosure creation validates the description in the save request. Validation
errors leave nothing registered; a successful save returns the record ID/link and
may include non-blocking warnings. Report a failed save as not saved. If the
outcome is uncertain, check the current state before retrying; do not imply that
the save will complete automatically.

The retired `list_innovations`, `get_innovation`, `register_innovation` and
`update_innovation` tools return guidance naming their replacements. Calling a
retired tool reads and writes nothing.

`request_patent_preparation` records an explicit request for professional
preparation. It returns an innovation ID/link and
`outcome: requested | already_requested`, without a task ID. Saving a disclosure
does not make this request automatically, and a preparation request does not
confirm completed preparation or filing. There is no MCP endpoint for tracking
professional-service milestones. Refinement and automated feedback are optional;
an explicit preparation request does not require either first. Agents cannot make payments.

Where supported, `contact_channel` selects `email` (the default), `phone` or
`meeting`. For a phone reply, use `check_contact_phone` to check whether the
user needs to supply `phone_number` with a country code. For a meeting, confirm
the user's chosen free slot before sending `meeting_start_time` in UTC and
`meeting_timezone` as an IANA time zone. This books a meeting and sends an
invitation. Report a booking only when the result confirms the booked time.

See the [capture skill](../skills/innovation-capture/SKILL.md) and
[preparation skill](../skills/patent-preparation/SKILL.md) for the full workflows.

## Automated feedback and task retention

`start_innovation_feedback` returns one `task_id`. Use `get_task_status(task_id)`
to read status, progress and results. Poll while the task is `queued` or `running`;
stop at `succeeded`, `partially_succeeded` or `failed`. Preserve successful findings
and explain any per-analysis errors. Automated feedback is separate from
professional preparation and attorney review.

Tasks and findings expire 30 days after creation. Reading does not consume them
or extend retention. Use `list_tasks`, optionally filtered by `invention_id`, to
recover a lost task ID in the connected organisation. Follow `next_cursor` even
when access filtering produces an empty page. Listing reads recorded status; it
does not poll the analysis itself.

With write consent, `delete_task` permanently removes the user's task and findings
in any execution state. Deletion does not cancel the underlying analysis, delete
the invention or withdraw a professional-service request.

## Strategies and company context

Use the shared asset tools to create and update Strategies, and `search` / `fetch`
to find and read them when the required definitions are available. Deprecated
Strategy CRUD tools remain compatibility fallbacks. Both interfaces address the
same records; capture-guide and publication tools remain supported. The
[Strategy workflow](../skills/ip-strategy/references/mcp-workflow.md) lists the
dependencies and fallbacks.

`get_company_context` provides the shared company brief. Startup identity
information and `whoami` do not supply a complete business profile. Strategy
authoring follows the current `get_strategy_template` guide and uses revisions
when editing to protect collaborators' changes. Relevant patent records can be
imported as needed; an initial Strategy can identify evidence gaps before a
complete portfolio import.

Saving a draft and publishing a Strategy are separate actions. Engaging
Lightbringer to manage a portfolio is a separate service.

## Patent discovery and portfolios

`search_public_patents` finds public patent publications. `import_patent` saves
selected publications and attempts family grouping for own patents.
`refresh_patent_family` supports targeted updates to saved families. Family
grouping does not update patent text or legal status. Structured family overviews
depend on the connected service.

Public patent discovery and automated feedback do not establish novelty, freedom
to operate, current ownership or legal status. See the
[portfolio skill](../skills/patent-portfolio/SKILL.md) for reading, comparing and
updating saved records.

## Documents and illustrations

Document storage holds files in organisation folders independently of invention
records. Saving a document there does not link it to a case, add an illustration
or create an invention disclosure. Illustration uploads add images to selected
draft inventions.

The Claude app must support access to the original file and the required transfer
method. An upload is complete only when `register_upload` confirms the save;
obtaining an upload URL or finishing the transfer alone is insufficient. Report
transfer or confirmation failures accurately and use the application's document
page when the assistant cannot finish the upload.

Document search matches file names and folder paths, not file contents. Reading
the contents also depends on the host's supported file capabilities. See the
[file workflow](../skills/lightbringer-navigation/references/files.md) for exact
tool inputs, formats, limits, confirmation and recovery procedures. It uses the
API's existing destination and identifier names; those names are unchanged by
the document-storage terminology in this guide.

## Review comments

Request `include_asset_id: true` from `get_review` when supported. With an
`asset_id`, read the asset and its threads with `fetch`. After the user approves
the wording and destination, use `comment` on that asset for passage comments
and thread replies. Without an asset, keep that feedback as a draft and offer
to continue in Lightbringer. General review remarks use `add_discussion_comment`.

## Agent workflow compatibility

The `agent-workflows` skill uses `start_agent_workflow` only when the connection
also supports answering workflow questions and following progress. It selects a
workflow from the tool's description and reads the result from `agent_workflow`.
Where `show_report` is available, a saved report can open in its report view;
otherwise present it as text.

Where available, `show_next_steps` displays a completed Next steps workflow
result using its `task_id`. It does not start a workflow or approve any action.
If the view is unavailable, present the result as text.

Earlier plugin packages look for the retired `start_journey` tool. Update the
plugin to use the current agent workflows. If `start_agent_workflow` is unavailable
in the host's connected catalogue, the other skills can still be used. Package
installation, host tool approval and directory publication are separate steps.

## Developer feedback

When available, `send_developer_feedback` can report a tool issue or unresolved
customer problem. Describe the desired outcome, help already provided and the
remaining obstacle. Sending requires write consent and approval of the exact
report fields after explaining that they go to Lightbringer's engineering Slack
channel, which the user cannot access.

Reports exclude confidential content. No account or client metadata is
automatically attached. These reports are separate from patent-review comments
and professional-service requests. See the
[feedback guidance](../skills/lightbringer-navigation/references/unresolved-needs.md).
