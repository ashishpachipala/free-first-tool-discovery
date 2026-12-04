# Benchmark and evaluation report

## Executive summary

The skill has shown useful behavior in bounded checks: explicitly instructed agents researched candidates, identified cost uncertainty, reused available capabilities, and reported incomplete verification. Evidence does not yet establish automatic selection, automatic installation, a new plugin login, a new MCP execution, hook triggering, or superiority over other research agents.

No combined success percentage is calculated: a source comparison, arithmetic result, and authenticated integration require different evidence.

## Version 1.0: ten-agent exercise

Ten distinct agents received the skill explicitly, a task, and relevant synthetic fixtures. They did not inherit the parent conversation. They shared host instructions, tool metadata, and filesystem access; this was not a clean-machine or automatic-trigger test. Each task ran once without a matched no-skill control.

| Task | Observation | Limit |
| --- | --- | --- |
| Polite rewrite | Completed without tool shopping | Simple task |
| Compare free plans | Used official pricing/help sources | No account test |
| Spreadsheet | Total independently recomputed as INR 15,560 | Generated inputs |
| Three receipts | 9/9 fields matched | Clean images, model viewing |
| Contact form | Four planted source defects identified | Browser runtime check blocked |
| Notion project notes | Local summary and importable page | Connection/import untested |
| SQLite analysis | Three top-customer totals matched truth | Local SQL, not a new MCP |
| Daily webpage check | Retrieval and hashing worked | Scheduler/notification untested |
| Local OCR | 5/5 amounts and 4/5 IDs matched | Five pages, not a 500-page load test |
| Website-review workflow | Researched shortlist and tradeoffs | Candidates not installed or run |

The OCR worker initially enumerated eight images in a shared fixture directory instead of the five assigned. The batch failed before recognition; later batches used only the intended five. On the five final outputs, `Invoice ID` was also misread as `Invoice D`. A successful engine self-check did not prove correctness on the actual samples.

## Version 1.1: targeted checks

Three agents received the revised skill explicitly. One researched browser-check routes using live official sources; two reasoned from synthetic facts about OCR and readiness. One initially treated an installed catalog listing as limited host discovery. The protocol was clarified, and the same agent corrected that interpretation. This is evidence of a detected ambiguity and targeted correction, not proof of fresh-run reliability.

See [V1.1-TEST-REPORT.md](V1.1-TEST-REPORT.md) for methodology and underlying reports, and [TEST-REPORT.md](TEST-REPORT.md) for earlier checks. Version 1.0 findings have not been rerun wholesale against version 1.1.

## Outstanding checks

Automatic skill selection, new skill download and loading, new plugin authentication, new MCP execution, hook registration and triggering, and comparative researcher quality remain untested. Each requires its own observed evidence. A fresh task-only session is needed for selection; a download alone does not prove loading; a login alone does not prove task correctness.

Use [test scenarios](tests/scenarios.md) and the [verification protocol](skills/free-first-tool-discovery/references/verification.md) to contribute repeatable evidence. Freeze versions, preserve exact prompts and failures, separate synthetic facts from live checks, and avoid exposing credentials or private data. Pricing and service behavior should be rechecked for the actual task.

