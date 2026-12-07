# Key Advancements in Agentic Coding

Chapter 16, Section 16.7 of *Practical Agentic Coding* says that the companion repository tracks significant enhancements in the agentic AI coding industry. This file is that log. It lists key advancements in the tools and practices the book covers, current as of December 7, 2026.

**What belongs here:** advancements large enough to affect how you apply the book. Examples:

- tool renames and successions
- framework releases that change a workflow taught in a chapter
- protocol shifts
- billing model changes
- deprecations

Routine version bumps and feature-level details do not belong here. Vendor documentation remains the authoritative source for those.

**How to read an entry:** each entry says what changed, why it matters, and which chapters it affects. Use it to find the chapter text to re-read.

- Entries are in date order, oldest first. The newest entry is at the bottom.
- Before you adopt anything you find here, run the seven checks in Chapter 16, Section 16.6.

**To report a missing advancement:** open an issue or a pull request on this repository (see [Contributing.md](../Contributing.md)). Use the template below.

This file covers changes in the industry. Corrections to book content go in [errata.md](../errata.md) instead.

## Entry template

```markdown
### YYYY-MM: Short title

- **Area:** (tools / models / frameworks / protocols / billing / other)
- **What changed:** one or two sentences on the shift.
- **Chapters affected:** which chapters' content or labs this touches, and whether the book's guidance still holds as written.
```

---

## Entries

### 2026-01: DORA reports five software delivery metrics

- **Area:** other
- **What changed:** DORA's metrics guide, last updated January 5, 2026, lists five software delivery metrics: change lead time, deployment frequency, change failure rate, failed deployment recovery time (renamed from time to restore service in 2023), and deployment rework rate (added in 2024). The book's Chapter 15 worksheets use the four keys. Sources: [dora.dev/guides/dora-metrics](https://dora.dev/guides/dora-metrics/), [dora.dev/insights/dora-metrics-history](https://dora.dev/insights/dora-metrics-history/).
- **Chapters affected:** Chapter 15, Sections 15.2 and 15.3, and Chapter 13's case-study worksheet. The book's guidance holds. Add deployment rework rate as an optional row when your deployment tooling can count it. The repository's dashboard template and case-study worksheet carry the row.

### 2026-02: The Claude memory tool leaves beta

- **Area:** models
- **What changed:** Since February 17, 2026, the Anthropic memory tool is added with the tool type `memory_20250818` and no beta header. The SDK helper classes still sit in the SDK's beta namespace. Server-side compaction of a conversation, on demand (beta header `compact-2026-09-04`, September 14, 2026) or at a token threshold, pairs with a memory backend so that facts survive the compacted turns. Sources: [memory tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool), [compaction](https://platform.claude.com/docs/en/build-with-claude/compaction).
- **Chapters affected:** Chapter 9, Sections 9.2 and 9.5. The book calls the memory tool beta. The book's memory architecture guidance holds as written. The repository's Chapter 9 notes carry the request shape.

### 2026-07: The Digital Omnibus on AI moves the EU AI Act's high-risk dates

- **Area:** other
- **What changed:** Regulation (EU) 2026/1744, the "Digital Omnibus on AI", took effect on July 27, 2026. It moved the EU AI Act's high-risk obligations to December 2, 2027 for Annex III systems and to August 2, 2028 for Annex I systems. The rest of the Act applied from August 2, 2026, with some exceptions. On December 2, 2026, a new prohibition took effect on systems that generate non-consensual sexual content or child sexual abuse material, and the transitional period ended for Article 50(2) marking of synthetic content by systems already on the market before August 2, 2026. Sources: [European Commission, AI Act policy page](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai), [AI Act implementation timeline](https://ai-act-service-desk.ec.europa.eu/en/ai-act/timeline/timeline-implementation-eu-ai-act), [Regulation (EU) 2026/1744](http://data.europa.eu/eli/reg/2026/1744/oj).
- **Chapters affected:** Chapter 12, Section 12.1 says the Act "reached full applicability in August 2026". That is an erratum (see [errata.md](../errata.md)). Chapter 12, Section 12.6 and Chapter 16, Section 16.2 hold as written. The compliance mapping in Chapter 12 still applies; only the dates by which a high-risk system must meet it moved.

### 2026-07: MCP specification 2026-07-28 makes the protocol stateless

- **Area:** protocols
- **What changed:** The Model Context Protocol's current revision, 2026-07-28, drops the `initialize` handshake and protocol-level sessions. Every request carries its protocol version and client capabilities. Servers describe themselves through a new `server/discover` call. The revision deprecates Roots, Sampling, and Logging. It formally deprecates the older HTTP+SSE transport in favor of Streamable HTTP. It also defines how to interoperate with clients and servers on 2025-11-25 and earlier. Version 2 of the official TypeScript SDK (`@modelcontextprotocol/server` and `@modelcontextprotocol/client`, July 2026) and Python SDK (`mcp` 2.0, July 2026) implement it. The TypeScript v1 line (`@modelcontextprotocol/sdk`) stays on 2025-11-25 and receives fixes for at least six months after v2's release. Sources: [modelcontextprotocol.io/specification/2026-07-28/changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog), [github.com/modelcontextprotocol/typescript-sdk](https://github.com/modelcontextprotocol/typescript-sdk).
- **Chapters affected:** Chapter 4, Section 4.2; Chapter 8, Section 8.4; Chapter 11, Sections 11.2 and 11.4; Chapter 16, Section 16.2. The book's guidance holds as written. The `mcpServers` entries it shows (stdio commands and `"type": "http"` endpoints) are unchanged. The Chapter 8 lab's custom server is built on the v1 SDK. The SDK's maintainers keep v1 on bug fixes and security updates for at least six months after the v2 release of July 27, 2026, so that window ends no earlier than January 27, 2027. Pin `@modelcontextprotocol/sdk@1` for the lab, and plan a move to v2 after that. Source: [github.com/modelcontextprotocol/typescript-sdk](https://github.com/modelcontextprotocol/typescript-sdk).

### 2026-09: TypeSafe introduces System One models and Jev

- **Area:** models
- **What changed:** TypeSafe introduced System One models, "a new class of frontier models built to make fast, structured decisions that software can use directly," trained with a method it calls Reinforcement Learning for Calibrated Decisions (RLCD). Its first public model, Jev, returns typed decisions with calibrated probabilities instead of text. Jev is in early access. Jev 1.14.0 followed in October 2026. Sources: [typesafe.ai/blog/introducing-system-one-models-and-jev](https://typesafe.ai/blog/introducing-system-one-models-and-jev), [docs.typesafe.ai](https://docs.typesafe.ai).
- **Chapters affected:** Chapter 4, Section 4.3 (foundation models) and Chapter 16, Sections 16.2 and 16.7. The book's guidance holds as written. Run the Section 16.6 checks before you adopt it.

### 2026-10: Claude Code adds mods

- **Area:** tools
- **What changed:** On October 1, 2026, Claude Code 2.1.287 introduced Claude Mods. Mods are plugins written as JavaScript or TypeScript event handlers that run inside Claude Code. A mod can hold or answer tool calls, draw panes, and add commands that run without a Claude turn. The documentation calls the settings-file hooks that Chapter 8 teaches "settings hooks" to tell the two apart. Administrators can limit mods to their own through managed settings. Sources: [github.com/anthropics/claude-code/blob/main/CHANGELOG.md](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md), [code.claude.com/docs/en/plugins/mods/overview](https://code.claude.com/docs/en/plugins/mods/overview), [code.claude.com/docs/en/plugins/mods/admin](https://code.claude.com/docs/en/plugins/mods/admin).
- **Chapters affected:** Chapter 8, Sections 8.3 and 8.4, and Chapter 10, Section 10.6. See the ["Go further with Claude Code" list](../chapter-08/README.md#go-further-with-claude-code) for details. The book's guidance holds as written. The Chapter 8 hooks still work. A mod runs with your permissions, so install mods only from sources you trust.

### 2026-10: Gemini 4 Argon becomes Google's flagship reasoning model

- **Area:** models
- **What changed:** Google released Gemini 4 Argon (`gemini-4-argon`) to general availability on October 13, 2026. The Gemini API documentation calls it Google's flagship reasoning model. Antigravity offers it on Google AI Pro (paid, or a trial on eligible premium devices), Ultra, and Enterprise plans. Genkit's `googleAI` plugin lists it from Genkit 1.43.0. Sources: [ai.google.dev/gemini-api/docs/changelog](https://ai.google.dev/gemini-api/docs/changelog), [antigravity.google/docs/models](https://antigravity.google/docs/models/), [Genkit JS 1.43.0](https://github.com/genkit-ai/genkit/releases/tag/genkit%401.43.0).
- **Chapters affected:** Chapter 6, Sections 6.1, 6.3, 6.5, and 6.6 (model tiers). The book describes tiers rather than model names, so its guidance holds. Where it asks for a Pro-class or thinking-tier model, pick the deepest reasoning model your plan lists. The Genkit plugin lists the `gemini-flash-latest` and `gemini-pro-latest` aliases that the MoneyMind prompts use. Run the Section 16.6 checks before you adopt it. Update, December 7, 2026: Gemini 4 Argon left Antigravity's Pro and Ultra plans on November 30, 2026 (Enterprise keeps it), and the Gemini API deprecated `gemini-4-argon` on December 1, 2026. See the 2026-12 entry below.

### 2026-10: Cursor releases its Agent SDK

- **Area:** tools
- **What changed:** On October 20, 2026, Cursor made its Agent SDK generally available. An agent is a versioned project. It holds instructions, typed tools, skills, MCP connections, and channels such as pull request events, Slack, webhooks, and schedules. You test it with evals and deploy it to Cursor's hosting or your own infrastructure. Sources: [cursor.com/changelog/agent-sdk](https://cursor.com/changelog/agent-sdk), [cursor.com/docs/agent-sdk](https://cursor.com/docs/agent-sdk).
- **Chapters affected:** Chapter 10, Section 10.5 (building custom agents) and Chapter 11, Section 11.2 (the AI DevOps ecosystem). The book's guidance holds as written. Run the Section 16.6 checks before you adopt it.

### 2026-10: MCP servers can serve Agent Skills

- **Area:** protocols
- **What changed:** On October 23, 2026, version 2.4.0 of the official MCP TypeScript SDK implemented the Skills over MCP extension (SEP-2640). With it, an MCP server can publish folders of Agent Skills (a SKILL.md file plus supporting files). Clients list and read them through MCP resources. Like every MCP extension, it stays off until both client and server opt in. Claude Code (v2.1.331, November 2026) and VS Code (1.147, November 2026) support it in interactive sessions. Other clients vary, and availability in Claude Code depends on plan and sign-in method (see the Chapter 4 list). Sources: [modelcontextprotocol.io/extensions/overview](https://modelcontextprotocol.io/extensions/overview), [modelcontextprotocol.io/extensions/skills/overview](https://modelcontextprotocol.io/extensions/skills/overview), [TypeScript SDK v2.4.0](https://github.com/modelcontextprotocol/typescript-sdk/releases/tag/v2.4.0).
- **Chapters affected:** Chapter 4, Section 4.2; Chapter 7, Section 7.2; Chapter 8, Section 8.4. See the ["Go further with MCP and A2A" list](../chapter-04/README.md#go-further-with-mcp-and-a2a) for details. The book's guidance holds as written. Skills checked into the repository still load the way the chapters show. This extension adds a way to share one set across many repositories.

### 2026-10: Agent Skills joins the Agentic AI Foundation

- **Area:** protocols
- **What changed:** On October 22, 2026, the Agent Skills format (the `SKILL.md` skill folders at agentskills.io, originally released by Anthropic) became a hosted project of the Linux Foundation's Agentic AI Foundation, alongside MCP, goose, AGENTS.md, and other hosted projects. Source: [AAIF announcement](https://aaif.io/blog/agent-skills-sharing-team-expertise-across-ai-agents).
- **Chapters affected:** Chapter 4, Section 4.2, and Chapter 8, Section 8.4. The book describes Agent Skills as an open format released by Anthropic. Stewardship has moved to the foundation. The book's guidance holds as written.

### 2026-10: GitHub Copilot becomes one connected cloud session

- **Area:** tools
- **What changed:** On October 28, 2026, GitHub began rolling out Copilot in the cloud on every Copilot plan except Free. It is one session that you can start on github.com, GitHub Mobile, VS Code, the Copilot CLI, or the GitHub Copilot app, and continue on any of them. Sessions run in a GitHub-hosted cloud sandbox by default. GitHub Actions and your own registered machines are the other environments. A single Copilot in the cloud policy covers the cloud agent, Copilot Chat on github.com, and Copilot Mobile. Each of these had a separate policy before. In VS Code, the Copilot harness is the default for new chats from version 1.143. Sources: [blog.github.com/changelog/2026-10-28-work-from-anywhere-with-a-new-connected-copilot-cloud-experience](https://blog.github.com/changelog/2026-10-28-work-from-anywhere-with-a-new-connected-copilot-cloud-experience/), [blog.github.com/changelog/2026-10-28-github-copilot-in-vs-code-universe-releases](https://blog.github.com/changelog/2026-10-28-github-copilot-in-vs-code-universe-releases/), [docs.github.com/copilot](https://docs.github.com/copilot).
- **Chapters affected:** Chapter 7, Sections 7.3, 7.5, and 7.6 (Phase 4); Chapter 10, Sections 10.1 and 10.3; Chapter 11, Sections 11.2 and 11.5, which describe the cloud agent running in GitHub Actions sandboxes. The book's guidance holds. Assigning an issue to Copilot opens a pull request for you to review. You approve its workflow runs.

### 2026-10: GitHub Agentic Workflows generally available

- **Area:** tools
- **What changed:** GitHub made GitHub Agentic Workflows, an open-source GitHub Next project, generally available on October 28, 2026 for GitHub Free, Team, and Enterprise. You write the automation as natural-language Markdown files. They compile into standard GitHub Actions YAML and run a coding agent inside Actions. The default agent is GitHub Copilot CLI, which needs a Copilot license. You can choose another engine. The agent is read-only by default and sandboxed. Its outputs are validated before they are applied. Sources: [blog.github.com/changelog/2026-10-28-github-agentic-workflows-generally-available](https://blog.github.com/changelog/2026-10-28-github-agentic-workflows-generally-available/), [github.github.com/gh-aw](https://github.github.com/gh-aw/).
- **Chapters affected:** Chapter 11, Sections 11.2 and 11.5 (agents inside CI/CD), and Chapter 13, Section 13.5 (the GitHub case study runs on this system). The book's guidance holds as written. Run the Section 16.6 checks before you adopt it.

### 2026-10: Copilot Automations become shared, event-driven team workflows

- **Area:** tools
- **What changed:** On October 28, 2026, GitHub extended Copilot Automations. An automation pairs a prompt, triggers, and allowed tools, and runs Copilot in the cloud. Shared automations belong to a repository and bill AI Credits to the repository owner. The update added:
  - GitHub event triggers (issues, pull requests, discussions, and security alerts)
  - an API trigger for external systems
  - chaining on another automation's success or failure
  - custom MCP tools
  - credit limits per run, day, week, or month
  - proposed prompt changes that you review before they apply

  VS Code 1.144 added cloud automations to its Agents window. Sources: [blog.github.com/changelog/2026-10-28-build-shared-workflows-for-your-team-with-copilot-automations](https://blog.github.com/changelog/2026-10-28-build-shared-workflows-for-your-team-with-copilot-automations/), [blog.github.com/changelog/2026-10-28-new-tools-triggers-and-cost-controls-for-copilot-automations](https://blog.github.com/changelog/2026-10-28-new-tools-triggers-and-cost-controls-for-copilot-automations/), [blog.github.com/changelog/2026-10-28-create-and-manage-copilot-automations-in-visual-studio-code](https://blog.github.com/changelog/2026-10-28-create-and-manage-copilot-automations-in-visual-studio-code/).
- **Chapters affected:** Chapter 7, Section 7.3; Chapter 10, Section 10.3 (handoffs between agents); Chapter 11, Sections 11.2 and 11.5 (event-triggered agents in delivery pipelines). See the "Go further" lists in [Chapter 7](../chapter-07/README.md#go-further-with-cursor-and-github-copilot) and [Chapter 11](../chapter-11/README.md#go-further-with-ai-devops-tools) for details. The book's guidance holds as written. Scope each automation's tools tightly. Set a credit limit before you let it run on events.

### 2026-11: Kiro CLI 3.0 makes the V3 agent harness the default

- **Area:** tools
- **What changed:** On November 3, 2026, Kiro CLI 3.0.0 shipped as one standalone `kiro-cli` binary. It starts interactive sessions on the V3 agent harness by default. Existing V2 users are asked before the V3 default applies. `kiro-cli --v2` keeps V2. V2 custom agents are upgraded automatically, with a `.json.bak` copy of each. The release retired the Classic interface, the macOS desktop app, and inline shell autocomplete. It also retired the `autocomplete`, `inline`, `translate`, `theme`, and `dashboard` commands. Sources: [kiro.dev/changelog/cli/3-0](https://kiro.dev/changelog/cli/3-0/), [kiro.dev/blog/cli-3](https://kiro.dev/blog/cli-3/), [kiro.dev/docs/cli/agent-harness](https://kiro.dev/docs/cli/agent-harness/).
- **Chapters affected:** Chapter 5, Section 5.1, which names the Kiro CLI. See the ["Go further with Kiro" list](../chapter-05/README.md#go-further-with-kiro) for details. The book's guidance holds as written. The book mentions the Kiro CLI by name and teaches none of the retired commands.

### 2026-11: Kiro Enterprise moves to pooled credits

- **Area:** billing
- **What changed:** On November 4, 2026, Kiro introduced credit pooling, labeled Credit sharing in the Kiro console. Each Kiro Enterprise seat adds its monthly credits to one shared pool. Admins cap usage per user, per group, or per profile. At introduction it was the only option for Kiro profiles created from then on. Existing customers switch with a one-way wizard that cancels each user's individual subscription. Sources: [kiro.dev/changelog/general/credit-pooling](https://kiro.dev/changelog/general/credit-pooling/), [kiro.dev/docs/enterprise/credit-pooling](https://kiro.dev/docs/enterprise/credit-pooling/).
- **Chapters affected:** Chapter 15, Section 15.7 (price a Kiro rollout as seats plus pooled credits instead of per-user plans) and Chapter 14 (set group limits for each pilot team). See the ["Go further with Kiro" list](../chapter-05/README.md#go-further-with-kiro) for details. Chapter 5, Section 5.1 holds as written. Credits remain the unit, and each model has its own credit cost.

### 2026-11: Kiro Enterprise Management becomes generally available with policy as code

- **Area:** tools
- **What changed:** On November 30, 2026, Kiro made Enterprise Management generally available. Admins write one policy in Kiro Governance Language (a YAML format) in the AWS console, with the AWS CLI, or with the API. Kiro applies it in the IDE, the CLI, Kiro Web, and Kiro Crew, including steering files, Skills, and Powers distributed to every developer. The same day, memory sync across devices and shared Kiro Crews for teams arrived, and the Kiro for VS Code extension (November 20, 2026) extended the `.kiro/` workflow to VS Code. Sources: [kiro.dev/changelog/general/enterprise-management-generally-available](https://kiro.dev/changelog/general/enterprise-management-generally-available/), [kiro.dev/docs/enterprise/enterprise-management](https://kiro.dev/docs/enterprise/enterprise-management/), [kiro.dev/blog/kiro-for-vs-code](https://kiro.dev/blog/kiro-for-vs-code/).
- **Chapters affected:** Chapter 5, Sections 5.4, 5.5, and 5.8. The book's guidance holds as written. Global steering as the chapter describes it now has an organization-wide form in distributed steering. The ["Go further with Kiro" list](../chapter-05/README.md#go-further-with-kiro) has the details.

### 2026-11: AI-DLC 2.11.4 and 2.11.5 change team work and Copilot CLI runs

- **Area:** tools
- **What changed:** AI-DLC 2.11.4 (November 13, 2026) reads a team's integration branch from a `- **Integration branch**` line under `## Way of Working`. An agent records the line itself on the first team step. Agentless `aidlc unit` scripts without the line exit 1. GitHub Copilot CLI jobs in CI pass `--allow-tool='shell(.aidlc/bin/aidlc-engine)'` and hold installs on finished or archived work in unattended runs. AI-DLC 2.11.5 (November 25, 2026) is the stable release on `main`. Sources: [AI-DLC 2.11.4 release notes](https://github.com/awslabs/aidlc-workflows/releases/tag/v2.11.4), [AI-DLC 2.11.5 release notes](https://github.com/awslabs/aidlc-workflows/releases/tag/v2.11.5).
- **Chapters affected:** Chapter 14, Sections 14.3 and 14.5 (the AI-DLC migration lab). The book's phased migration guidance holds. Readers running the lab on a current AI-DLC follow the dated notes in `chapter-14/hands-on-lab/UPDATES-AIDLC-2.0.md`.

### 2026-11: Amazon Bedrock data retention modes and trusted access programs

- **Area:** models
- **What changed:** Amazon Bedrock sets a data retention mode per Region, for the account and for each project (`none`, `default`, `aws_review`, the legacy `provider_data_share`, and `inherit`). Some models run only under `aws_review`, which keeps prompts and outputs inside AWS for up to 30 days for review. Pinning `none` makes those models unavailable unless the account holds a per-model zero-data-retention approval. On November 23, 2026, AWS added trusted access programs, provider offers that change where retained data is stored and who reviews it, with IAM and SCP controls for opt-in. Sources: [Data retention](https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html), [Trusted access programs](https://docs.aws.amazon.com/bedrock/latest/userguide/trusted-access-programs.html).
- **Chapters affected:** Chapter 12, Section 12.2. The book's guidance holds as written. The model allowlist and the retention mode are separate controls, and developer-tooling accounts, where the prompts are the code, should pin `none` by SCP. See item 5 in [chapter-12/code-examples/model-access-policies/README.md](../chapter-12/code-examples/model-access-policies/README.md).

### 2026-11: Kiro renames Autopilot to Accept file changes

- **Area:** tools
- **What changed:** On November 10, 2026, Kiro IDE 1.4.154 replaced the Autopilot switch in chat with a permission mode menu. The modes are Supervised, Accept file changes (formerly Autopilot), and Approve for me. Accept file changes works the way Autopilot did. Chats where Approve for me is not available still show the Autopilot switch. Sources: [kiro.dev/changelog/ide/1-4-154](https://kiro.dev/changelog/ide/1-4-154/), [kiro.dev/docs/ide/chat/autopilot](https://kiro.dev/docs/ide/chat/autopilot/).
- **Chapters affected:** Chapter 5, Section 5.7, Phase 1, which names Auto-Pilot mode and links footnote 18 to a page that has moved. The book's guidance holds. Read "Accept file changes" wherever the book says Auto-Pilot, and keep the lab in Supervised mode as it instructs.

### 2026-11: VS Code retires the Copilot Local harness

- **Area:** tools
- **What changed:** VS Code 1.146 (November 11, 2026) deprecated the Local harness for Copilot chat. It is frozen and is removed in February 2027, together with the enterprise setting `vscode.temporaryDefaultToLocalHarness`. The Copilot harness, the default for new sessions since 1.143, does not load `*.prompt.md` prompt files, chat participants, or user-defined tool sets. It reads custom agents and instructions from `.github/agents` and `.github/instructions`, and MCP servers from `.mcp.json` instead of `.vscode/mcp.json`. Hooks need manual conversion. Sources: [code.visualstudio.com/updates/v1_146](https://code.visualstudio.com/updates/v1_146), [blog.github.com changelog, November 16, 2026](https://blog.github.com/changelog/2026-11-16-vs-code-retires-the-local-harness-in-february-2027/).
- **Chapters affected:** Chapter 7, Sections 7.3 and 7.6. The book's guidance on instructions files and agent mode holds. Before February 2027, start a new session with Copilot as the Session Target, run Chat: Open Customizations, and review the Migrations list. The repository's Chapter 7 README and lab notes say what moved.

### 2026-11: The Antigravity CLI makes Auto the default agent mode

- **Area:** tools
- **What changed:** agy 1.5.7 (November 12, 2026) changed the default Agent Mode from Default to Auto. Sessions with no saved mode, including headless `agy -p` runs, start in Auto wherever Auto is available. In Auto, workspace edits and sandboxed or safe commands run without approval, and commands that would leave the sandbox go to Auto's reviewer first. To keep the earlier behavior, choose Default for Agent Mode in `/config`, which writes `"agentMode": ""`, and pin the mode in CI. Source: [Antigravity CLI changelog](https://github.com/google-antigravity/antigravity-cli/blob/main/CHANGELOG.md).
- **Chapters affected:** Chapter 6, Sections 6.4 and 6.6. The book describes Default as the starting mode. Read its approval steps as the behavior of Default mode, and set the mode explicitly in scripts and CI. The repository's Chapter 6 notes carry the exact settings.

### 2026-11: Claude Code in Slack retires in favor of Claude Tag

- **Area:** tools
- **What changed:** The earlier Claude Code in Slack is retired, and Claude Code 2.1.334 (December 1, 2026) removed its remaining answers in workspaces not connected to Claude Tag. On Team and Enterprise plans, Claude Tag replaces it as a new version of the same `@Claude` app. An Owner sets it up once, it acts under one team identity in channels, and its GitHub access must be configured again. Claude Tag is not offered on Pro, Max, and Ultra plans. Those users start tasks in Projects or cloud sessions. Sources: [code.claude.com/docs/en/slack](https://code.claude.com/docs/en/slack), [Claude Tag migration guide](https://claude.com/docs/claude-tag/admins/migrate-from-earlier).
- **Chapters affected:** Chapter 8, Section 8.4 lists Claude Code in Slack among the deployment surfaces. The book's guidance on multi-platform deployment holds. Read "Claude Tag" for the Slack surface, and plan for one team identity when you set channel permissions.

### 2026-11: Cursor becomes Grok Build

- **Area:** tools
- **What changed:** On November 30, 2026, Cursor's maker brought Cursor and its other coding products together under one name, Grok Build. The Cursor desktop app is now the Grok Build desktop app, and the Grok Build terminal product carries Cursor's agent harness. The announcement says the IDE, agent sessions, and third-party models work as before, and that command-line and API automations that call `agent` keep working. The download page, the `cursor` package, `cursor-agent`, and the `.cursor/` configuration paths keep the Cursor name. From December 7, 2026, tag `@Build` instead of `@Cursor` in Slack, GitHub, Linear, Jira, and other apps. The same day, cloud agents started from shared surfaces became multiplayer by default: an agent runs under the identity and billing of the teammate steering it, uses a team-owned service account on its machine, and no longer loads personal secrets, files, or skills. The product documentation moved from cursor.com/docs to [docs.grok.com/build](https://docs.grok.com/build). Sources: [grok.com/news/cursor-is-now-grok-build](https://grok.com/news/cursor-is-now-grok-build), [cursor.com/changelog](https://cursor.com/changelog).
- **Chapters affected:** Chapter 7 names Cursor throughout, and Chapter 10, Section 10.3 and Chapter 12, Section 12.3 discuss who an agent acts as. The book's guidance holds as written. Read "Cursor" as the product now called Grok Build where the name matters, and move team secrets and skills to team or environment configuration before you use shared agents.

### 2026-11: Antigravity changes its Gemini model lineup by plan

- **Area:** models
- **What changed:** On November 30, 2026, Gemini 3.8 Flash left the Antigravity Free, Plus, Pro, and Ultra plans, and Gemini 4 Argon left Pro and Ultra. Both remain on Enterprise. Gemini 4 Hydrogen is now the only Gemini model on Free and Plus, and the default there. Paid plans get Gemini 4 Neon, Gemini 4 Carbon, and the Orchestrator, and Claude Sonnet 5.5 and Claude Opus 5.5 replaced the Claude 4.6 models with a separate quota. No Gemini 4 model carries a Flash or Pro name. Source: [antigravity.google/docs/models](https://antigravity.google/docs/models/).
- **Chapters affected:** Chapter 6, Sections 6.1, 6.3, and 6.6. The book describes model tiers rather than fixed names, so its guidance holds. Where it says the Flash-class model, pick Gemini 4 Hydrogen on Free and Plus. The repository's Chapter 6 setup notes list the current picker.

### 2026-11: MCP moves to a six-month specification release cycle

- **Area:** protocols
- **What changed:** On November 11, 2026, the Model Context Protocol project announced a regular six-month schedule. Specification releases land on the last Tuesday of March and September. The next revision targets March 30, 2027 (identifier `2027-03-30`). A soft freeze comes two and a half months before a release, Tier 1 SDK betas one and a half months before, and a hard freeze one month before. The announcement says existing clients and servers need no change because of the schedule. Source: [blog.modelcontextprotocol.io/posts/mcp-release-cycle](https://blog.modelcontextprotocol.io/posts/mcp-release-cycle/).
- **Chapters affected:** Chapter 16, Section 16.2 (protocol maturation) and Section 16.7 (the quarterly framework check), and Chapter 4, Section 4.2. The book's guidance holds. Plan MCP SDK upgrades around the March and September releases, and read the soft-freeze draft in January and July to see what is coming.

### 2026-12: Amazon Ergo, an open-weights model for software engineering

- **Area:** models
- **What changed:** On December 1, 2026, Amazon released Amazon Ergo, "a frontier open weight model for software engineering and agentic workflows". It is a 1.1-trillion-parameter mixture-of-experts model with 55 billion active parameters and a 1M-token context window. The weights are on Hugging Face under the Amazon Ergo Open-Weights License, which allows commercial use under its acceptable use policy. The hosted model runs on Amazon Bedrock and in the Bedrock AgentCore harness as `amazon.ergo-1.0`. Kiro offers it as an experimental model on paid plans. The smallest checkpoint is about 626 GB and the model card gives no hardware guidance, so treat self-hosting as a server-class deployment. Sources: [aws.amazon.com/ergo](https://aws.amazon.com/ergo/), [huggingface.co/Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo), [kiro.dev/blog/ergo](https://kiro.dev/blog/ergo/).
- **Chapters affected:** Chapter 5, Section 5.1 (model choice in Kiro) and Chapter 16, Section 16.2 (local and open models). The book's guidance holds as written. Kiro's Auto model selection does not route to experimental models, so the Chapter 5 lab is unchanged. Run the Section 16.6 checks before you adopt it.

### 2026-12: Gemini 4 Argon is deprecated in favor of Gemini 4 Carbon

- **Area:** models
- **What changed:** On December 1, 2026, Google deprecated `gemini-4-argon` in the Gemini API. From December 15, 2026, its requests route to `gemini-4-carbon` with the same schema and rate limits. Carbon may use more thinking tokens, so check `thinking_level`, `max_output_tokens`, and client timeouts. The same day, `gemini-2.5-pro` requests began routing to `gemini-3.8-flash` and `gemini-2.5-flash` to `gemini-3.5-flash-lite`; Google asks 2.5 Pro users to check the migration guide for breaking API changes. Source: [aistudio.google.com/docs/changelog](https://aistudio.google.com/docs/changelog).
- **Chapters affected:** Chapter 6, Sections 6.1, 6.3, 6.5, and 6.6. This supersedes the entry "2026-10: Gemini 4 Argon becomes Google's flagship reasoning model" above. The book describes tiers rather than model names, so its guidance holds. Where it asks for the deepest reasoning model, pick Gemini 4 Carbon. The MoneyMind lab uses the `-latest` aliases, which Google has not tied to this change.

### 2026-12: AWS DevOps Agent becomes AWS Ops Agent

- **Area:** tools
- **What changed:** On December 2, 2026, AWS announcements began calling AWS DevOps Agent "AWS Ops Agent (formerly DevOps Agent)" and described it as going deeper into networking (preview), AI workload operations (Amazon Bedrock, AgentCore, and SageMaker), FinOps (preview), and Well-Architected optimization. Code change risk analysis, which reviews code changes for production risks before deployment, became generally available the same day. It is available at no additional cost through February 2, 2027; after that, static analysis and verification testing are billed as separate line items. The documentation path, the `aws devops-agent` CLI command, and the IAM prefix are unchanged. Sources: [AWS Ops Agent adds domain expertise](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-ops-agent-adds-domain-expertise/), [code change risk analysis](https://aws.amazon.com/about-aws/whats-new/2026/12/ops-agent-code-change-analysis/).
- **Chapters affected:** Chapter 11, Sections 11.2 and 11.4. The book's guidance holds as written. Where the chapter says "AWS DevOps Agent", read "AWS Ops Agent". Update, December 7, 2026: the repository's Chapter 11 "Go further" list now covers the agent's investigation replay and grading, skill sandbox and access profiles, staged mitigation plans, and AI workload operations skills.

### 2026-12: Sentry removes Seer Code Review and bills Seer by usage

- **Area:** billing
- **What changed:** On December 8, 2026, Sentry removes Seer Code Review. Automatic reviews and `@sentry review` stop on that date. Autofix, the Seer feature the book covers, stays. On the same date, Seer billing moves from active-contributor pricing to usage-based credits held in a Seer Wallet, which has a daily spend limit. Source: [docs.sentry.io/product/ai-in-sentry/seer](https://docs.sentry.io/product/ai-in-sentry/seer/).
- **Chapters affected:** Chapter 11, Sections 11.2 and 11.5. The book's guidance on Seer Autofix holds. Size the "adopt" side of the Section 11.2 trade-off on credits, and set the wallet's daily limit before you turn Seer on for a team.

### 2026-12: Antigravity adds the Orchestrator, swarms, and Claude 5.5 partner models

- **Area:** tools
- **What changed:** Antigravity's model selector and the agy `/model` command gained an Orchestrator that plans on a top reasoning model and executes on a faster one (agy 1.5.10, November 17, 2026; App 2.34.0, November 20, 2026). `/swarm <task>` turns a conversation into a coordinator with parallel worker agents on a shared board (agy 1.5.5, November 10, 2026; App 2.31.0, November 9, 2026; Google labels it preview). Paid Google AI Pro, Ultra, and Enterprise plans list Claude Sonnet 5.5 and Opus 5.5 (thinking) with a separate quota. `agy usage` reports quota from a script (agy 1.5.22, December 2, 2026), and user or workspace PreToolUse hooks fail open on execution errors (agy 1.5.25, December 5, 2026). Sources: [antigravity.google/docs/models](https://antigravity.google/docs/models/), [antigravity.google/docs/swarm](https://antigravity.google/docs/swarm/), [agy changelog](https://github.com/google-antigravity/antigravity-cli/blob/main/CHANGELOG.md).
- **Chapters affected:** Chapter 6, Sections 6.3 and 6.4. The book's tier-based model guidance holds. The Orchestrator does the Pro-class and Flash-class split from Section 6.3 inside one task. Readers who wrote a PreToolUse gate that relied on a crashing hook to block a call must now exit 0 with `{"decision": "deny"}`. The chapter-06 README "Go further" list and the CLI guide carry the details.

### 2026-12: Headless Claude Code runs move toward bare mode and fail on unchecked actions

- **Area:** tools
- **What changed:** The Claude Code docs say `--bare`, which skips CLAUDE.md, hooks, skills, subagents, MCP servers, and auto memory, will become the default for `claude -p` in a future release. As of 2.1.337 (December 4, 2026) it is still opt-in, and a plain `-p` run loads a project's hooks and `.mcp.json` servers with no trust prompt. From 2.1.337, a `-p` run in auto mode that could not check an action exits 1 with `is_error: true`.
- **Chapters affected:** Chapter 8, Section 8.5 and Challenge Lab 3, and Chapter 11, Sections 11.2 and 11.5. The book's guidance holds. Pass `--bare` explicitly in CI, pass CLAUDE.md rules with `--append-system-prompt-file` when a gate needs them, and treat exit 1 from an auto-mode run as a failed gate. The repository's Chapter 8 listings note has the details.

### 2026-12: Local inference becomes a documented path for narrow agent work

- **Area:** models
- **What changed:** Ollama, llama.cpp, vLLM, and LM Studio all document OpenAI-compatible and Anthropic-compatible endpoints, so the repository's Python labs can run narrow, high-volume calls (embeddings, memory extraction, failure classification, fast-tier routing) on a local model with a base URL change. Vendor positions differ. Anthropic does not support routing Claude Code to non-Claude models through a gateway. VS Code adds providers and local models through Chat: Manage Language Models and the Ollama extension, in chat only. The Antigravity Python SDK runs agents on local or on-device models while the App and IDE do not. Cursor and Kiro document no local path. Sources: [Ollama OpenAI compatibility](https://docs.ollama.com/api/openai-compatibility), [Claude Code LLM gateways](https://code.claude.com/docs/en/llm-gateway), [VS Code model providers](https://code.visualstudio.com/docs/agent-customization/model-providers), [Antigravity SDK local models](https://antigravity.google/docs/sdk/local-models/).
- **Chapters affected:** Chapter 15, Section 15.7, and Chapter 16, Section 16.2. The book's guidance holds. Local models remain a lever on the token line, not a replacement for frontier models on long-horizon work. Setup, measurement, and per-tool support are in `chapter-15/local-inference-cost-guide.md`, and the ROI worksheet gained a Step 6 local-offload check.
