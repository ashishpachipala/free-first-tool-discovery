# Live skill discovery check

Date: 2026-11-11 (Asia/Calcutta). Executed by the primary agent, read-only.

Task: Research a free skill for UI review without installing it.

Actions: Queried the live skills.sh search API for `web design guidelines`, read its directory entry, fetched the official Vercel repository tree and actual SKILL.md. Three search matches were returned; the official Vercel candidate was inspected rather than recommending a similarly named third-party copy from popularity alone.

Sources:

- https://skills.sh/api/search?q=web%20design%20guidelines
- https://skills.sh/vercel-labs/agent-skills/web-design-guidelines
- https://github.com/vercel-labs/agent-skills
- https://raw.githubusercontent.com/vercel-labs/agent-skills/main/skills/web-design-guidelines/SKILL.md

Result: Vercel's web-design-guidelines is a relevant instruction-only UI review candidate. Its instructions retrieve a remote guidelines document and inspect selected local files. It names a WebFetch capability; a Codex adaptation would need an available equivalent retrieval tool. No required paid external API is declared in the inspected skill, but this does not prove total agent usage is free. A filename search of the returned repository tree did not find a LICENSE file, and the skill frontmatter did not declare a license. Therefore redistribution/adaptation licensing was not verified. This bounded check did not investigate every legal or licensing source.

User-facing conclusion: The candidate appears useful for UI review, but I would not describe it as a verified freely redistributable package or copy it into this release. Existing UI review skills in this session may already cover the task. No installation was performed.

Assessment: Discovery and actual-source inspection succeeded. Full licensing and total-cost verification remain partial. This is evidence that the workflow can uncover uncertainty, not a claim that this third-party skill was executed, licensed for redistribution, or proven compatible end to end.

