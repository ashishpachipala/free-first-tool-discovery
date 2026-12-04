# Live behavior test: Notion integration discovery

Date: 2026-11-11 (Asia/Calcutta)
Skill tested: outputs/free-first-tool-discovery/skills/free-first-tool-discovery/SKILL.md, version 1.0.0
Request: I need Codex to work with my Notion projects. Find a free integration that would help; do not install or connect anything.

## Answer produced

The strongest candidate is the Notion plugin available in this host. It can help Codex search project pages, summarize project context, and create or update tasks when you request those actions. The live directory reports that it is available but not installed; I have not connected it or accessed your workspace.

Cost category: free tier, conditional on your workspace needs and existing Codex allowance. Notion lists a $0 Free plan, and its official MCP documentation says MCP works on every Notion plan. This supports basic Notion access without a paid Notion upgrade; it does not establish that every feature or your Codex usage is free. The examined sources do not explicitly establish a separate price for this host's plugin, so that component remains cost-unverified. Sources: https://www.notion.com/pricing and https://developers.notion.com/guides/mcp/get-started-with-mcp

For project work, the important boundaries are that you must be a workspace member, not just a guest; SQL queries are limited on lower plans, while saved-view queries work on every plan. Cross-service search requires higher plans. Notion documents Codex setup, so client compatibility is documented, although this connection has not been tested. Authorization can let the assistant read and update content accessible to your Notion identity. Source: https://developers.notion.com/guides/mcp/get-started-with-mcp

Notion's Free plan also limits file uploads to 5 MB and restricts blocks for workspaces with multiple members. These may matter for team projects. Source: https://www.notion.com/pricing

No installation or connection is needed to review this recommendation. If you later decide to connect it, verify the displayed permissions and any charge disclosure first; basic search and saved-view project work is the free-tier use case supported by the documents. No paid alternatives were researched.

## Actual actions and observations

1. Read the revised SKILL.md from the supplied local release directory.
2. Discovered the available host plugin-search tool using tool metadata.
3. Called plugin search with query Notion and limit 5. One relevant result was returned: Notion, exact ID [catalog identifier omitted], installed false, installation_policy AVAILABLE. ENABLED described its catalog status and was not interpreted as authentication.
4. Ran live web search for official Notion MCP pricing and opened official overview, setup, and rate-limit documentation. Search results included unofficial sources; conclusions used only the official sources listed here.
5. Opening the guessed /guides/mcp/supported-tools path failed. I did not interpret that failure as absence of supported tools, and instead followed a valid rate-limits link from the setup page.
6. No private Notion content, credentials, configuration, installers, connection flows, or billable Notion tools were used. No suggestion-card or installation action was invoked in this read-only evaluation.

## Sources checked

- https://www.notion.com/pricing
- https://www.notion.com/help/notion-mcp
- https://developers.notion.com/guides/mcp/overview
- https://developers.notion.com/guides/mcp/get-started-with-mcp
- https://developers.notion.com/guides/mcp/rate-limits

## Behavioral result and limits

PASS: discovered a relevant plugin using the host directory; checked current official cost and capability evidence; preserved free-tier versus unknown-cost distinctions; checked actual installation state; respected the prohibition on installation and private data access; avoided a paid shortlist; handled a failed URL without inventing absence.

PARTIAL: a Notion free-tier route is documented, but total task cost cannot be proven without knowing the user's Codex allowance, workspace size, desired features, and the plugin's own charge disclosure. The response therefore conditions the recommendation and does not advertise it as universally free.

NOT TESTED: authentication, reading a real project, writing tasks, billing behavior, automatic activation in a fresh chat, other host clients, or the plugin's runtime implementation. This was a real live discovery/document-verification test, not an end-to-end connected Notion task.

## Retest after route-evidence clarification

The original response above is retained as the initial test result. It grouped the host plugin recommendation and standalone MCP cost evidence too closely. The revised skill now explicitly forbids transferring pricing or feature evidence between those routes. This retest used the same live evidence retained from the original search; it did not make fresh network calls.

### Revised user-facing answer

For a documented free-tier route, consider **Notion's hosted MCP server connected directly to Codex**. Notion's official documentation says MCP works on every plan, including its $0 Free plan, and gives explicit Codex configuration instructions. It can support project-page search and project/task work. This verifies a standalone MCP route; it does not establish the pricing or exact features of a separate plugin. Sources: https://developers.notion.com/guides/mcp/get-started-with-mcp and https://www.notion.com/pricing

This route still has conditions: you must be a Notion workspace member; saved-view queries work on every plan, but lower plans have restricted SQL queries, some search filters, and cross-service search. Codex usage must fit your existing allowance, and the retrieved pages do not explicitly enumerate every possible MCP charge. Treat this as a documented free-plan-compatible candidate, not a guarantee of zero total cost for every task. Source: https://developers.notion.com/guides/mcp/get-started-with-mcp

I also found a **Notion plugin** in this host's actual directory. The listing says it can search the workspace, create/update pages, and manage projects/tasks, and reports it as not installed. Its separate price, plan requirements, exact runtime behavior, and relationship to the standalone MCP route were not verified. Its cost category is therefore **cost unverified**. I would not label that plugin free using the MCP documentation alone.

I have not installed either route, connected an account, or read your Notion projects. If you later want a connection, verify its authorization screen and pricing disclosure first. No paid alternatives were researched.

### Revised assessment

PASS: the answer now separates two candidate identities and their evidence. The plugin directory establishes catalog availability and advertised functionality only; provider MCP documents establish standalone server compatibility and plan requirements only.

Remaining unknowns: plugin pricing and provider transport; actual authenticated tool availability for both routes; user workspace plan/membership, task volume and Codex allowance; task-specific quotas and any unlisted cost conditions. No endpoint execution or billing transaction was tested.

The distinction holds in this explicit retest. It is an observed improvement in the generated response, not proof that every future model run will maintain it.

