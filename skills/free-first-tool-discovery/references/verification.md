# Verification and benchmark protocol

Use only applicable checks. Report evidence for the exact host, version, account scope, inputs, and candidate identity tested. Existing user authorization governs actions; this protocol is not blanket permission to install, connect, register hooks, or spend money.

| Check | What qualifies as evidence | What does not |
| --- | --- | --- |
| Researched fit | Actual source/instructions, official pricing/license, dependencies and task comparison | A catalog title, stars or unsupported marketing |
| Explicit skill activation | The agent actually loads the intended skill for an explicit request | The file merely exists |
| Automatic activation | A fresh task-only host session with skill catalog availability, observed selection/loading, and no instruction naming or loading that skill | Explicit invocation, injected skill body, or a worker told to select it |
| Download | Intended files retrieved, exact destination/identity checked | A printed install command |
| Catalog listing | Host lists the candidate and its installed flag | Proof its skill is loadable or its tools are exposed |
| Host discovery | Intended skill is loadable or actual tool definitions are exposed after any required reload | Installer exit status or installed-list flag alone |
| Authentication | Harmless authenticated operation succeeds for the intended service/account scope | A suggestion card, installed flag or login window |
| Task execution | Relevant operation completes against synthetic/public or authorized inputs | Only a health or identity call |
| Correctness | Output compared with independently known expected values or task-specific acceptance criteria | Nonempty output, exit code zero or unrelated self-test |
| Hook registration | Intended documented event/action registered in scoped configuration | An ordinary script or scheduling plan |
| Hook triggering | Deliberate safe test event invokes the intended action exactly within its documented scope | Merely writing config or assuming an event fires |

For an authorized download/install, review source/license and trust boundaries first. Use a scoped folder or disposable configuration and retain an installation manifest. Prefer the host's installer; do not globally change configuration for an isolated test. Never overwrite unrelated user files. Confirm the files/tool inventory, then perform a harmless task check. Keep credentials and private data out of logs.

For runtime tests, use explicit selected file paths rather than all files in a shared folder. Confirm the count and expected identities before running. Compare results with withheld ground truth where available. Inspect difficult values such as identifiers and amounts separately; report exact-match errors and formatting errors instead of silently normalizing them. For local-only processing, verify the chosen code path does not invoke hosted processing; disclose that this is not a network audit unless one was actually performed.

For hooks, use a disposable host-supported configuration if possible, a harmless output marker, a known event, and a record of how to disable or undo registration. Check both the intended trigger and an unrelated event that should not trigger it. No destructive commands, credential access, external messages, or broad future execution permissions are needed for a smoke test. If a host has no verified hook support, label the check not applicable or unverified; do not rename a scheduler as a hook.

For benchmark reports, freeze the skill/candidate identity, save exact prompts/fixtures, and distinguish independent fresh agents from reused contexts. A worker created without parent chat history still has host instructions/tool metadata and may share filesystem state. Give workers no prior expected conclusions or other workers' outputs. Use separate fixture directories per case. Explain evaluator access to ground truth and whether action logs are independently captured or agent-reported.

Separate explicit-use tests from automatic-selection tests. To claim an improvement caused by this skill, compare matched tasks with and without it and repeat runs; one successful instructed run cannot establish causality, broad reliability, or 'top researcher' quality. State the search boundary, missing alternatives, sample size, costs not measured, and tests blocked by login or host policy. Research-quality assessment should check relevance, candidate coverage, source quality, tradeoff reasoning, and calibration, not just task completion.

Finish with a compact evidence table: check, status, evidence, limitation/next step. Not tested is a valid result. Do not merge research, installation, authentication, execution, and correctness into one success score.

