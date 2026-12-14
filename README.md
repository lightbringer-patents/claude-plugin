# Lightbringer Plugin for Claude

**Patent service in your chat.** Connect Claude to your organisation's
[Lightbringer](https://lightbringer.com) workspace to develop invention descriptions,
plan your IP strategy, work with patent documents and respond to your patent team.
Lightbringer combines an AI-powered platform with qualified patent attorneys who
support patent preparation, filing and prosecution through grant.

You need a Lightbringer account with access to the organisation you want to connect.
Available features depend on your organisation's permissions, the connected service
and the Claude app you use.

## What you can do

- **Get started:** discuss your current IP situation and develop a practical plan.
  You do not need patent expertise to begin.
- **Capture inventions:** save an early idea, develop a detailed invention
  description, or identify inventions in documents you authorise Claude to read.
  Add illustrations to draft inventions and invite co-inventors to review saved work.
- **Get automated feedback:** identify gaps in an invention description's clarity
  and completeness, then work through improvements.
- **Build an IP strategy:** connect business objectives with protection priorities
  and next actions. Save a draft Strategy and publish it in Lightbringer when you
  choose.
- **Explore patents:** search public patent publications, investigate related work
  and save selected publications to your portfolio.
- **Review your portfolio:** read saved applications and patent families, compare
  publications and update portfolio records.
- **Work with your patent team:** read Strategies, reports and patent drafts;
  add comments and respond to review requests. Request patent preparation when
  you decide to pursue filing.
- **Use document storage:** find, read and save documents in Lightbringer folders.
  Search matches file names and folder paths, not document contents. Reading and uploads also depend
  on the capabilities of your Claude app.
- **Maintain company context:** keep a shared company brief to inform future work.
  Updating this brief requires moderator rights in Lightbringer.
- **Browse the confidential know-how register:** where your organisation and
  connection allow it, list accessible records by reference, title, status and
  date. Claude can list these records but cannot retrieve their contents through
  the connector.

The plugin includes eleven workflow skills that help Claude carry out these tasks.
For supported tasks, Claude can also start a Lightbringer agent workflow, follow
its progress and help you answer its questions.

## Install

### Claude web, Desktop Chat and Cowork

Plugins are available on Claude Pro, Max, Team and Enterprise plans, subject to
organisation policy. To install from this repository:

1. Open **Customize → Plugins**. In Cowork, open the Cowork tab first.
2. Under **Personal plugins**, select **+ → Add marketplace → Add from a repository**.
3. Enter `https://github.com/lightbringer-patents/claude-plugin` and add the marketplace.
4. Select **Lightbringer** and install it.
5. Follow the connection steps below.

You can also upload a complete Claude plugin package through the custom-plugin
upload option. Team and Enterprise owners can distribute it through an
organisation marketplace. See Anthropic's
[plugin installation guide](https://support.claude.com/en/articles/13837440-use-plugins-in-claude).

### Claude Code

```text
/plugin marketplace add lightbringer-patents/claude-plugin
/plugin install lightbringer@lightbringer
```

If Claude Code asks you to activate changes, run `/reload-plugins`. Use `/mcp` to
check the Lightbringer connection and start sign-in if needed.

### Connect your workspace

Sign in to Lightbringer when prompted, choose your organisation and review the
requested permissions. Your existing Lightbringer access permissions still apply.
Check that both the Lightbringer connection and the plugin's skills are available
in the Claude app you are using.

Some features need additional permissions. For example, an older connection may
not include permission to list the confidential know-how register. If a feature
asks you to sign in again, complete that step. If your Claude app does not offer
it, remove the Lightbringer connection and add it again to review the permissions.

Installation from this repository and publication in Anthropic's directory are
separate. Installing in Claude Code does not by itself install the plugin in every
Claude app or managed workspace. See the
[distribution guide](https://github.com/lightbringer-patents/agent-plugin/blob/main/DISTRIBUTION.md)
for package release information.

## Try it

Ask naturally, or choose a skill from the `/` or **+** menu in Claude chat and
Cowork. In Claude Code, you can also use the commands below.

| Task | Example request | Claude Code command |
| --- | --- | --- |
| Get started | “Help me understand our IP situation and decide what to do next.” | `/lightbringer:setup` |
| Capture an invention | “Help me describe this invention and save it in Lightbringer.” | `/lightbringer:innovation-capture` |
| Explore related patents | “Help me explore patents related to this technical approach.” | `/lightbringer:novelty-exploration` |
| Build an IP strategy | “Use our product plans to draft an IP strategy.” | `/lightbringer:ip-strategy` |
| Review patent documents | “Show me the reviews awaiting my response.” | `/lightbringer:patent-review` |
| Work with a portfolio | “Find the names our company files patents under and help me import our portfolio.” | `/lightbringer:patent-portfolio` |
| Request patent preparation | “I want Lightbringer to prepare this invention for patent filing.” | `/lightbringer:patent-preparation` |
| Find a stored document | “Find the product specification in our Lightbringer documents.” | `/lightbringer:lightbringer-navigation` |
| Update company context | “Help me describe our business and save a shared company brief.” | `/lightbringer:company-context` |
| Start an agent workflow | “Which Lightbringer agent workflows can help with this?” | `/lightbringer:agent-workflows` |

## Important distinctions

- **Saving an idea or invention description does not request patent preparation.**
  An early idea can be saved with open questions; a detailed invention description
  records the technical information needed for further work. Requesting professional
  preparation is a separate action. A confirmed request does not mean preparation
  or filing has been completed.
- **Lightbringer provides tools for searching published patents.** Using other
  web or patent search services sends query terms directly to those services,
  where Lightbringer cannot control their confidentiality. Those terms may
  reveal an unpublished invention. General technical terms can reduce disclosure
  risk. If the scope is unclear, Claude can explain what the outside service
  would receive and clarify which details to share.
- **An independent search may duplicate work already underway in a Lightbringer
  agent workflow.** Findings from separate searches should be distinguishable
  from the workflow result.
- **Automated feedback and public patent searches have limits.** They do not
  establish novelty, freedom to operate, current ownership or legal status, and
  automated feedback is not an attorney review. Professional services are delivered
  through the Lightbringer team.
- **Automated feedback results expire after 30 days.** Reading them does not extend
  that period. Deleting a feedback task permanently removes its saved results; it does not stop
  analysis already running, delete the invention or withdraw a professional-service
  request.
- **Documents and invention records are separate.** Saving a document to a
  Lightbringer folder does not attach it to a case or create an invention description.
  Reading stored documents currently requires the connection's write permission,
  as well as your document access permissions.
- **Some actions need the Lightbringer application or team.** If Claude cannot
  complete an action, it should explain the limitation and direct you to the
  appropriate next step. Agents cannot make payments.

## Help and further information

For help, [contact Lightbringer](https://www.lightbringer.com/contact/get-in-touch).
Where available, you can also ask Claude to report a tool problem. Claude shows you
the proposed report and asks for approval before sending it to Lightbringer's
engineering team. Reports exclude confidential content and go to an internal Slack
channel that you cannot access.

- [Technical reference](docs/technical-reference.md): connection details, tool
  behaviour, permissions and compatibility.
- [Maintenance and releases](docs/maintenance.md): validation, package updates and
  directory listing maintenance.
- [Contributing](CONTRIBUTING.md): how to propose changes to this repository.
- [Privacy policy](https://lightbringer.com/about/legal/privacy-policy) and
  [terms of service](https://lightbringer.com/about/legal/terms-of-service).
