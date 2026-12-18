# Changelog

## 1.10.11 — Prepared

- Mirror the agent-workflows, innovation-capture and setup skills from the canonical agent-plugin release 5.8.4.
- Send the agent's questions to the user, and answer only with what the user gave or approved. Start an agent workflow with the inputs that the user gave or approved for the request.
- When a finished agent workflow names a saved report or an app that displays its result, show it with that tool.
- Bump the package version so installed clients can detect the update. Tools and sign-in behaviour are unchanged. Host acceptance and publication remain separate.

## 1.10.8 — Prepared

- Route lightweight ideas to innovation assets; recommend the advertised journey for disclosure detail capture, with direct template authoring by user preference or when the journey is unavailable. Preserve the same task after a journey starts and keep patent-service submission separate.

- Consolidate guided capture, source exploration and direct saves from the canonical agent-plugin release 5.7.5.
- Use the advertised capture journey for guided work, including an unsaved read-only draft; preserve attributed source passages and verify direct saves.
- Remove the retired innovation-tool fallbacks. Missing shared reads or disclosure writers leave the work pending with a Lightbringer continuation.
- Retain the released Strategy purpose and scope guidance, report presentation, all eleven workflows and the canonical-source contribution policy.
- Host acceptance and publication remain separate from source and package validation.

## 1.10.7 — Prepared

- Clarify that shared skills are edited only in the canonical agent-plugin repository; release preparation replaces the mirrored skill tree here. Includes #39.
- Bump the package version so installed clients can detect the documentation update. Skills, tools and sign-in behaviour are unchanged. Host acceptance and publication remain separate.

## 1.10.6 — Prepared

- Start Strategy work with an evidence-based purpose and scope for the user to correct, including when no product is defined.
- Mirror the current eleven canonical workflow skills, including shared disclosure capture, report presentation and record comments.
- Preserve the existing plugin identity, directory metadata and bundled icon.

## 1.10.5 — Prepared

- Move the contributor policy into `CONTRIBUTING.md` and remove the agent instruction files `AGENTS.md` and `.claude/CLAUDE.md`, which the directory no longer accepts in plugin packages. The README links to the contributor guide. Skills, tools and sign-in behaviour are unchanged.
- Bump the package version so installed clients can detect the change. Host acceptance and publication remain separate.

## 1.10.4 — Prepared

- Describe the bundled icon in the README's directory listing section without naming its file path. The icon and manifest are unchanged. Skills, tools and sign-in behaviour are unchanged.
- Bump the package version so installed clients can detect the change. Host acceptance and publication remain separate.

## 1.10.3 — Prepared

- Reword one sentence in the README section on directory listing maintenance. Skills, tools and sign-in behaviour are unchanged.
- Bump the package version so installed clients can detect the change. Host acceptance and publication remain separate.

## 1.10.1 — Prepared

- Reword the confidential know-how register description in the README and listing keywords. Skills, tools and sign-in behaviour are unchanged.

## 1.10.0 — Prepared

- Choose a journey from the `start_journey` description, which names each journey that the connection can start, with its inputs and what it delivers. The skills no longer depend on a separate journey list.
- `innovation-capture`, `ip-strategy`, `setup` and `novelty-exploration` check the journeys named in the `start_journey` description first, and follow the `journeys` skill when one fits. Otherwise they continue with their own workflow and do not mention journeys.
- Includes everything prepared for 1.9.2.
- Bump the package version so installed clients can detect the change. Host acceptance and publication remain separate.

## 1.9.2 — Prepared

- Start a journey only when the connection also offers `answer_agent` and a `get_task_status` that can wait for changes, so the journey's questions can be answered and its result read. Otherwise continue with the relevant workflow. Follow `next_step` when a result includes it.
- Align with Lightbringer service 4.26.0, which makes the journey tools available in production. Includes everything prepared for 1.9.1.
- Bump the package version so installed clients can detect the change. Host acceptance and publication remain separate.

## 1.9.1 — Prepared

- Reconcile portfolio presentation, illustration and vault file workflows, focused invention feedback and approved collaborator invitations from #21, #22, #23 and #24. Supersede the separate 1.7.3, 1.8.0 and 1.9.0 candidates.
- Mirror all eleven canonical skills and self-contained references, including restored patent review and conditional journeys. The pause-and-resume guidance for running journeys applies to unrelated user messages; replies about the journey follow its current workflow.
- Preserve explicit save and invitation approval, source support, partial-tool fallbacks and separate patent-preparation decisions.
- Bump the package version so installed clients can detect the content changes. Host acceptance and publication remain separate.

## 1.7.2 — Published baseline verified 2026-11-13

- Make each skill self-contained, as the Agent Skills specification requires: copy shared guidance into each skill that uses it and name related workflows instead of linking into other skills.
- The published repository commit includes eleven skills: restored patent-review guidance and conditional journeys were added after the initial nine-skill package without another version bump.

## 1.7.1 — Unreleased

- When the trade secret register listing is not available, explain that the organisation can add the register by contacting Lightbringer, instead of pointing to connection settings.
- Mention the trade secret register permission only if the user says the organisation already has the register.
- Retain the other eight mirrored workflow skills unchanged.

## 1.7.0 — Unreleased

- Give useful progress early and discover what still prevents the customer from moving forward.
- Share optional problem-focused reports across workflows, with exact-report consent and advertised feedback-tool scope.

- Add setup for an approachable introduction, current-situation discovery and a practical first Strategy.
- Reuse existing context and continue into the relevant workflow without a repeated interview.
- Allow initial planning before portfolio imports while retaining evidence requirements for substantive conclusions.
- Include nine mirrored skills: add navigation, preliminary novelty exploration and trade secret register guidance; remove the standalone review skill while retaining connected review tools.
- Handle innovation edit receipts and validation-country selection through available tools. Host acceptance and publication remain separate checks.

## 1.6.0 — Unreleased

- Prefer shared asset writes for Strategy when the connected tools and required read schemas support them.
- Use search and fetch for Strategy discovery and reading when supported; explicitly deprecate superseded Strategy CRUD tools and retain them only as compatibility fallbacks. Capture guidance and publication tools remain supported.
- Preserve record identity and separate publication, and reconcile conflicts or uncertain outcomes without replaying writes through another interface.
- Retain all six mirrored workflow skills, including company-context capture and focused patent-section reads.
- Request `include_asset: true` for complete Strategy edit state when advertised; retain the matching legacy read/edit path when it is unavailable.
- Acceptance must include populated multiline Strategy creation after the service 4.18.3 schema update is available in the host. This remains a prepared package; the schema update does not require an additional plugin version.

## 1.5.0 — Unreleased

- Add company-context for a reusable shared business brief and integrate capture into IP strategy.
- Clarify company-context permissions, revision conflicts, complete note replacement and legal applicant-name updates.
- Read selected patent sections with source attribution and complete pagination; retain unfiltered fetch for family readback.
- Preserve the 1.4.1 directory metadata and the review, notification and feedback guidance across all six mirrored skills.
- Company-context tools and focused fetch are advertised by service 4.15.0; authenticated acceptance and host publication remain unverified.

## 1.4.1 — Unreleased

- Declare the bundled icon and documentation, support and terms links for directory import.
- Align the short description and service overview with the Lightbringer patent-service narrative.
- Document directory refresh, publication checks and expired icon uploads.

## 1.4.0 — Unreleased

- Follow live innovation and Strategy capture guides; keep reads and targeted edits separate from new capture.
- Clarify Strategy context, tool dependencies and optional MCP prompts.
- Support Strategy review routing and the 2,000-character review-response limit.
- Correct preparation notification recipients and developer-feedback consent, privacy and delivery guidance.
- Mirror all five canonical workflow skills and align marketplace descriptions with the plugin manifest.

## 1.3.1 — Unreleased

- Include a square Lightbringer icon and the privacy policy URL for directory validation.
- Move repository contributor instructions to `.claude/CLAUDE.md`, preserving Claude Code project guidance without a root plugin-context warning.

## 1.3.0 — 2026-10-01

- Add `ip-strategy` for evidence-based Strategy capture, draft creation and revision-aware direct edits; publication remains explicit.
- Use relevant published Strategies during innovation capture and recommend creating a strategy when useful.
- Review saved portfolios and family members before deciding on updates.
- Distinguish families, applications and publications, with recorded statuses, priority provenance and coverage limits.
- Verify authorised imports and targeted family updates through saved-record readback.
- Keep review-only requests read-only and explain unsupported reconciliation operations.

## 1.2.0 — Unreleased

- Add `patent-portfolio` for assignee identification, single and portfolio imports, and patent family updates for saved own patents.
- Cover empty searches, publication/application identity, import receipts, bounded retries, conflicts and incomplete family coverage.
- Check connected tool availability and distinguish family refresh from text, asset and legal-status updates.
- Mirror the canonical skills tree and document portfolio acceptance cases; deployment and host acceptance remain separate checks.

## 1.1.1

- Display the plugin as **Lightbringer** and link directly to the setup guide from plugin and marketplace metadata.
- Add installation instructions for Claude web, Desktop Chat and Cowork, plus the three workflow commands and example requests.
- Document validation and version updates for future releases.

## 1.1.0 — 2026-09-15

- Add three workflows for capturing and enriching innovations, requesting patent preparation, and responding to patent-team reviews.
- Align the plugin with the Lightbringer MCP tools for innovation registration, automated feedback, and patent-preparation requests.
- Clarify automated feedback progress, partial results, task recovery and deletion, and 30-day retention.
- Explain OAuth connection, organisation selection, and the separate outcomes of registration and patent-preparation requests.
