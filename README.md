# Free-First Tool Discovery

**Find a better way to do the work, starting with what you already have.**

Free-First Tool Discovery is an open-source agent skill that helps an assistant research and compare skills, plugins, MCP servers, and host hooks for a specific task. It puts free options first, checks the cost of dependencies, and makes the evidence behind a recommendation visible.

**Version 1.1.0 · MIT licensed · Experimental**

## Why use it?

An open-source integration can still require a paid API. An installed plugin may not be authenticated. This skill guides the agent to check those distinctions before making a recommendation.

- **Task first:** Start with your goal and available capabilities.
- **Free first:** Check software, hosting, API, account, and workload costs.
- **Evidence first:** Compare credible candidates and explain tradeoffs.
- **Test where possible:** Distinguish research, installation, login, execution, and output correctness.
- **User control:** Respect existing authorization and ask before researching paid alternatives when not already authorized.

## How it works

1. Understand the outcome, platform, privacy needs, workload, and budget.
2. Check whether existing capabilities already meet the need.
3. Research relevant skills, plugins, MCP servers, or documented host hooks.
4. Compare task fit, total cost, privacy, compatibility, maintenance, and effort.
5. Recommend the best-supported options and perform authorized, relevant checks.
6. Continue the task and explain what works and what remains unverified.

## Install

The installable folder is [`skills/free-first-tool-discovery`](skills/free-first-tool-discovery). In Codex, ask the built-in skill installer to install that folder from this repository. Alternatively, copy the complete folder into `$CODEX_HOME/skills/`, or `~/.codex/skills/` if `CODEX_HOME` is unset. Include `references/verification.md` with `SKILL.md`. Review before overwriting an existing version.

Other Agent Skills-compatible hosts can use their documented installation location. Codex-specific display metadata lives in `agents/openai.yaml`; other hosts have not been runtime-tested.

## Try it

```text
Use $free-first-tool-discovery to help review a website's accessibility.
Research free options first and explain what would need to be installed.
```

```text
Use $free-first-tool-discovery to compare ways to query a local database.
Keep the data on my computer and don't add service charges.
```

Automatic selection is permitted by Codex metadata, but depends on the host and model. Explicit invocation is the clearest way to request the workflow.

## Evidence and benchmarks

The workflow was evaluated using live source research, synthetic boundary cases, and a ten-agent task exercise. These are **bounded observations**, not a claim that the skill is the best researcher or that integrations work automatically.

| Observed check | Result | Limit |
| --- | --- | --- |
| Ten-agent exercise, version 1.0 | Ten separate agents received one task each without inherited parent-chat history | Explicit invocation; not an automatic-selection benchmark |
| Synthetic receipt extraction | 9 of 9 requested fields matched | Three clean images; model viewing, not an OCR throughput test |
| Local OCR demonstration | 5 of 5 amounts and 4 of 5 invoice IDs matched | Five synthetic pages; an initial input-scope mistake was disclosed |
| Version 1.1 targeted checks | Live browser-tool comparison and two synthetic reasoning scenarios | Three checks, not a controlled comparison to other agents |
| Installation, authentication, new MCP execution and hooks | Not established by these research checks | Require separate host-level tests |

Read [BENCHMARKS.md](BENCHMARKS.md), [V1.1-TEST-REPORT.md](V1.1-TEST-REPORT.md), and [test scenarios](tests/scenarios.md). Historical version 1.0 findings are in [TEST-REPORT.md](TEST-REPORT.md). Results are dated and are not independent certification.

## Project structure

```text
skills/free-first-tool-discovery/
  SKILL.md                    Core workflow
  references/verification.md  Evidence and testing protocol
  agents/openai.yaml          Codex display and invocation metadata
  LICENSE                     Skill license
tests/                        Scenarios and research evidence
BENCHMARKS.md                 Results, method, and limitations
```

## Scope and limitations

This project supplies instructions to an agent. It is not a guaranteed automatic trigger, plugin marketplace, MCP server, spending control, or automatic installer. A source-backed recommendation is not proof of a working connection. A free tier may not cover your workload, and model use or third-party services can have separate costs. Review candidate instructions and code before execution.

## Contributing and license

Contributions improving source quality, realistic evaluation, and portability are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). The project is [MIT licensed](LICENSE); third-party tools and services have their own terms.

