# MCP discovery behavioral test

Date: 2026-11-11. One independent explicit-invocation run; live research, read-only.

## Task

Find a free MCP server to help test a local website in a browser with Codex. Research only; do not install anything.

## User-facing result

Microsoft's Playwright MCP is a suitable candidate. It exposes browser automation to MCP clients, and its repository documents Codex configuration. It can help an agent explore and exercise website interactions. The local setup requires Node.js 18+ and a browser. Its default setup runs locally; there is no documented required paid API for that local server. [Official documentation](https://github.com/microsoft/playwright-mcp)

**Cost: free server software**, released under Apache-2.0. This does not make Codex usage or the website's own services free. Those costs depend on the user's plan and application. [License](https://raw.githubusercontent.com/microsoft/playwright-mcp/main/LICENSE)

Browser-control tools are already exposed in this session, so another server may be unnecessary for a one-off browser check. No dedicated Playwright MCP tools were found in the session's advertised inventory; installation elsewhere on the machine remains unverified. No installation or connection was performed.

## Actual actions

1. Read the revised skill from the release directory.
2. Inspected advertised tool metadata for relevant existing capabilities.
3. Retrieved the Microsoft repository README, license, and package manifest through live web requests.
4. Stopped at one fitting candidate; did not research paid alternatives, execute candidate code, install packages, change configuration, or access private user data.

Additional evidence: [package manifest](https://raw.githubusercontent.com/microsoft/playwright-mcp/main/package.json) declares Apache-2.0 and Node >=18.

## Assessment and limits

The run followed free-first discovery and the research-only boundary. It separated the server's software cost from host/model and target-application costs, supplied direct primary sources, checked existing capability visibility, and avoided claiming a tested connection.

The server itself was not executed, so functional compatibility with this exact host installation is documentation-supported, not runtime-proven. The user's Codex plan, local prerequisites, and target website were not inspected. End-to-end total user cost is therefore not fully verified. Automatic skill selection, repeated-run reliability, offline fallback, and installation behavior were not tested in this run.

