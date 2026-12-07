# Changelog

## v1.3.0: Chapter 16 forecast tracker, December 7, 2026

- New file `chapter-16/forecast-tracker.md`: one entry per forecast the chapter makes (17 in all), with what the first-party source shows as of December 7, 2026, the date checked, and the source link. Observations state facts and leave the judgment to the reader. The Chapter 16 README links it.
- `chapter-16/future-roles-and-skills.md` records the first two demand shifts: Indeed's share of job postings that mention AI, and Stack Overflow's survey share of developers who are the only AI user in their organization.
- `chapter-16/UPDATES.md` gains the MCP six-month specification release cycle entry (next revision 2027-03-30). The Chapter 16 README now says the log is current as of December 7, 2026.

## v1.2.0: Part III and Part IV updates, December 7, 2026

A feature release for Chapters 9 to 15 and the case study, plus a new quick reference on local inference. Every item was checked against vendor documentation and release notes and re-checked by a second pass. Code paths that changed were run.

New file:

- `chapter-15/local-inference-cost-guide.md`: which agent work to move to a local model, what to measure first, how to start Ollama, llama.cpp, vLLM, or LM Studio, how to point the Chapter 4, 9, 10, and 11 labs at a local endpoint, what each Part II tool supports, and the caveats. The ROI worksheet gains a Step 6 local-offload check and a local inference row.

Chapter 9:

- The Anthropic memory tool needs no beta header. A dated note pairs a memory backend with the Messages API's on-demand and threshold compaction.

Chapter 10:

- Turning on agent teams changes ordinary delegation in the same project. The challenge lab recommends the one-session form of the switch and explains the shared task list's opt-in on current models.
- The hands-on lab documents an optional local-model run through `ANTHROPIC_BASE_URL`, tested with Ollama and `qwen3:8b`.

Chapter 11:

- `iac-agent.py` pins `mcp-proxy-for-aws-cli@2.0.0`, the distribution AWS now documents for `uvx`, with a dated note on the difference from the printed listing.
- Go further list: AWS Ops Agent investigation replay and grading, skill sandbox and access profiles, code change risk analysis, staged mitigation plans and specialists, AI budgets in AWS Billing and Cost Management, CodeRabbit review policy in Markdown and formal verification, Seer Agent's Linear and Supabase connections. AWS Continuum and the preview Ops Agent specialists sit in dated notes.
- The self-healing pipeline README shows how to replace the `_llm_classify` stub with a call to a local model.
- The gates workflow notes that `ubuntu-latest` maps to Ubuntu 26.04.

Chapter 12:

- The model access policy README adds Bedrock data retention modes, the zero-retention SCP, and trusted access programs as a fifth control.
- Go further list: the MCP Security Best Practices guide updated for spec 2026-07-28, OWASP's Securing Agentic Applications V2 and data security guidance. Bedrock Guardrails stateful guardrails sit in a dated note.

Chapters 13 to 15 and the case study:

- AI-DLC 2.11.5 is the stable release. The Chapter 14 notes cover the integration branch line and the Copilot CLI `--allow-tool` form.
- DORA reports five delivery metrics. The dashboard template and the case-study worksheet gain an optional deployment rework rate row.
- The ROI worksheet points to DORA's ROI report and calculator, splits seats from pooled or metered usage, and notes Claude Code's list-price default and the `modelPricing` setting.
- The KPI reference and dashboard template warn against ranking people by vendor usage dashboards and add a team-total AI spend row.
- The case study's Bedrock Agents Classic notes cover the AgentCore managed harness route and Claude Managed Agents for Amazon Bedrock.

Chapter 16:

- `UPDATES.md` gains entries for DORA's five metrics, the Claude memory tool leaving beta, AI-DLC 2.11.4 and 2.11.5, Bedrock data retention, and local inference. The AWS Ops Agent entry points to the Chapter 11 list.

## v1.1.0: Part II capability updates, December 7, 2026

A feature release for Chapters 4 to 8. It adds the capabilities each tool shipped between the book's cut-off and December 7, 2026, to the "Go further" lists and the quick references, with one first-party link per item. Features a vendor still labels preview or experimental sit in dated notes instead. Every item was checked against vendor documentation and release notes, then re-checked by a second pass before it was applied. Nothing in the labs changed.

Chapter 4:

- Skills over MCP: Claude Code 2.1.331 and VS Code 1.147 support it in interactive sessions. A dated note lists which plans, sign-in methods, and surfaces have it.
- Agent Skills is an Agentic AI Foundation project since October 2026. The A2A note names the foundation's other hosted projects.
- A2A CLI: local card files, the install script, and OAuth sign-in (v0.5.0). A new `a2a-serve` bullet (v0.1.0, macOS and Linux) for testing against a local agent.

Chapter 5:

- Enterprise Management is generally available: one policy in Kiro Governance Language for the IDE, CLI, Web, and Crew, with the client minimums and the OpenTelemetry event timing.
- Kiro for VS Code, shared Kiro Crews, memory sync across devices and Kiro Web, and remote development (Connect to Host, Reopen in Container) join the Go further list.
- Dated notes cover Amazon Ergo in Kiro, the Kiro reviewer, Kiro Mobile, the Effort slider, Workspace Trust hardening, organization sign-in for MCP servers, and Powers from GitLab URLs.
- The hooks README lists the trigger types Kiro added, including Prompt Submit blocking.
- The daily briefing agent README notes Amazon Ergo on Bedrock. The Chapter 14 AI-DLC note records the Kiro CLI 3.8.1 prompt before certain V2 AWS calls.

Chapter 6:

- Go further list: the Orchestrator (planner and executor models), `pluginControls` for organizations, Stop hook continuation state, the PreToolUse fail-open change in agy 1.5.25, Eclipse among the IDE extensions.
- Swarm (`/swarm`) sits in a dated note because Google labels it preview.
- CLI guide: `agy usage`, `/usage`, and `agy conversations` rows; the user-global `~/.agents/skills` folder.
- Setup tutorial: Claude Sonnet 5.5 and Opus 5.5 on paid plans with their separate quota.

Chapter 7:

- Cursor: multiplayer Projects, multiplayer cloud agents started from Slack, Teams, Linear, Jira, or GitHub, the `cursor-agent worker` commands, glob-scoped team rules, `CLAUDE.md` read as an always-applied rules file, extension install cooldowns, the Grok Build Router modes, and `bugbot run verbose=true`. The Cursor IDE 3.x release notes are no longer published, so items that depended on them carry no version tag.
- GitHub Copilot: Adaptive review effort, secret detection, dependency and license scans, Repository insights, `strictPluginOnlyCustomization` and team plugin defaults, connectors, browser use, per-user pull request counts in the usage metrics API, and bring-your-own-model setup in VS Code. Copilot Evals sits in a dated note because GitHub labels it public preview.
- Chapter 15's ROI worksheet notes the per-model token counts in the AI credit usage API.

Chapter 8:

- Go further list: the PreSkillShellCommand hook event and fail-closed MCP tool hooks.
- Dated notes: the announced `--bare` default for `claude -p` (not shipped as of 2.1.337), the exit-1 behavior when auto mode cannot check an action, managed-marketplace auto-update, skills served by MCP servers with their scope limits, `/autocompact`, `claude mcp add --web`, piping MCP server JSON on stdin, and `/status` reporting unmatched hook matchers.
- Additional Resources cites the Agent Skills announcement and governance for the foundation.

Chapter 12 and Chapter 16:

- The model access policy note states that Amazon's own models, such as Amazon Ergo, are served on `bedrock-runtime` only.
- `chapter-16/UPDATES.md` gains four entries: Agent Skills joins the Agentic AI Foundation, Kiro Enterprise Management, Antigravity's Orchestrator and swarms, and headless Claude Code runs. The MCP skills entry names the clients that support it.

## v1.0.2: dependency and link fixes, December 7, 2026

- Chapter 6: refreshed `moneymind/package-lock.json` to clear the open security advisories that had a compatible fix. Next.js moves to 15.5.29, Genkit to 1.44.0, Genkit CLI to 1.46.0, and the transitive packages (cross-spawn, websocket-driver, ws, adm-zip, hono, fast-xml-parser, and others) to patched releases. `package.json` gains an `overrides` block for `postcss` and `uuid`. Advisories in packages pinned by Genkit 1.44 (OpenTelemetry 1.25, Zod 3) and in the Jest and Google Cloud toolchains stay open until those projects release fixes. Verified with `npm ci`, `npm run typecheck`, `npm test`, `npm run build`, and a Genkit server start on Node.js 24.
- Chapter 6: Genkit CLI 1.46.0 prints a deprecation notice for `init:ai-tools`, so Step 2.1 of the lab and the Genkit tutorial now run the Genkit Agent Skill install and the agy MCP registration directly. The book's command stays listed.
- All chapters: GitHub changelog links use blog.github.com, the address the pages resolve to, in place of a mix of github.blog and blog.github.com.

## v1.0.1: tool fixes as of December 7, 2026

A fix release. It corrects steps, settings, pins, and model names that changed between November 7 and December 7, 2026. Every changed note carries the date "As of December 7, 2026". Notes that did not need a change keep "As of November 7, 2026". No lab was restructured.

Across chapters:

- Pinned the MCP filesystem server to `@modelcontextprotocol/server-filesystem@2.4.2` in every configuration that starts it with `npx -y` (Chapters 4, 5, 7, and 8). Earlier versions carry a published security advisory.
- Added eleven entries to [chapter-16/UPDATES.md](chapter-16/UPDATES.md): the EU Digital Omnibus on AI, Kiro's "Accept file changes" rename, the VS Code Local harness retirement, the Antigravity CLI's Auto default, Claude Tag replacing Claude Code in Slack, Cursor becoming Grok Build, Antigravity's model lineup by plan, Amazon Ergo, the Gemini 4 Argon deprecation, AWS Ops Agent, and Sentry Seer billing. Extended the MCP 2026-07 and Gemini 4 Argon 2026-10 entries.
- Added the first entry to [errata.md](errata.md): Chapter 12, Section 12.1 cites the EU AI Act amendment by the wrong instrument. The correct one is Regulation (EU) 2026/1744.

Chapter 4:

- Pinned the filesystem server in `basic_config.json` (Listing 4-1), the enterprise configuration, the exercise, and the tutorial test commands, with a dated note in the configuration README.

Chapter 5:

- Lab Step 2 describes Kiro's permission menu ("Accept file changes") in place of the Autopilot toggle, and the footnote link now points at the current page.
- README notes that Approve for me runs in the IDE and Kiro Web, and that credit sharing lives under Pool and Access Management.
- The daily briefing agent README carries the Bedrock lifecycle dates for the model IDs the reference snapshot uses.

Chapter 6:

- `agy` 1.5.7 made Auto the default agent mode. The CLI guide, lab, exercise 2, scaffolding script, and CI workflow say how to set Default back (`"agentMode": ""`) and pin the mode in CI.
- Model lineup notes record that Gemini 3.8 Flash and Gemini 4 Argon left the Free, Plus, Pro, and Ultra plans on November 30, 2026, and that the Gemini API deprecated `gemini-4-argon` on December 1, 2026.
- Genkit CLI 1.46.0 deprecated `genkit init:ai-tools`. The lab and the Genkit tutorial give the replacement and note that the lab lockfile still works.
- The CI workflow header no longer names a runner image version.

Chapter 7:

- Cursor is now Grok Build. Each entry-point file carries a dated note on what keeps the Cursor name (download page, `cursor` package, `cursor-agent`, `.cursor/` paths) and what moved. Documentation links point at their new targets under docs.grok.com/build.
- Agent requests from versions older than 3.18 stop working on December 14, 2026. Prerequisites say so.
- The terminal Cmd+K prompt bar and the "New Cursor Rule" command are gone. Steps use the current paths.
- Copilot's `/init` left the VS Code pages. Steps use Chat: Open Customizations as the fallback and keep the CLI command.
- The VS Code Local harness is retired. The lab drops the `@github` prefix and the README has a harness bullet.
- Notes on Copilot code review billing, the closing of targeted organization model rules, and the `.github/skills/` folder.
- Pinned the filesystem server in `mcp.json`.

Chapter 8:

- Sandbox settings: `autoAllowBashIfSandboxed` defaults to false since 2.1.324, and `denyInsteadOfPrompting` cannot be set in project settings. The listing copy and README say so.
- Sub-agent model values include `fable`.
- Claude Code in Slack is retired. The Go further list names Claude Tag.
- Pinned the MCP TypeScript SDK to `@modelcontextprotocol/sdk@1` in the MCP exercise and tutorial. Version 1 support ends on or after January 27, 2027.
- Fixed the Claude Platform link and the `/simplify` reference row.

Chapter 10:

- The lab defaults to `claude-sonnet-5-5`. `claude-sonnet-4-5` retired on November 30, 2026. The base agent no longer sends `temperature`, sends the between-tools thinking setting only to Sonnet 5.5 models, and returns the first text block. The `anthropic` pin is `>=0.47.0,<1.0`.
- The ASH install command pins `@v3.8.0`. The pre-commit hook passes `--no-fail-on-incomplete-scanners --allow-stale-content-db` and documents the exit codes.
- A prerequisites bullet covers pinning models for Bedrock and Foundry deployments.

Chapter 11:

- Sentry SDK 3.0 rejects `profiles_sample_rate`. The exercise, setup guide, and connection test drop it and pin `sentry-sdk>=2.0.0,<3.0`.
- Pinned Trivy 0.77.0 and Infracost ci-0.10.54 in the gates workflow, and Grafana 12.4.16 in the compose file.
- AWS DevOps Agent is now AWS Ops Agent. Sentry removes Seer Code Review on December 8, 2026 and bills Seer by usage.

Chapter 12:

- The budget guard maps to the OWASP Top 10 for LLM Applications 2026 (Unbounded Consumption is LLM06 and Improper Output Handling is LLM10).
- README states the EU AI Act dates after the Digital Omnibus on AI. The model access policy README uses Azure's current policy name.

Chapter 14:

- The Kiro trust prompt reads "Trust, continue". The AI-DLC update note records the Kiro V3 harness default.

Chapter 15:

- Copilot code review billing moves to the organization default on December 30, 2026. The ROI worksheet says so.
- GitHub usage reports gained a `user_id` column on December 2, 2026, and the billing usage report API returns 24 months from January 1, 2027. The KPI quick reference says to read columns by header name.

Case study:

- The Bedrock Agents Classic note states that AWS has announced no end-of-life date.

## v1.0: first release

The first release of the companion repository for *Practical Agentic Coding* (Apress, 2026): code examples, hands-on labs, challenge labs, tutorials, templates, and worksheets for all 16 chapters.

The labs, tutorials, and configuration files reflect each tool's documentation and releases as of November 7, 2026. Where a tool works differently from the printed book, the chapter README or the lab step says so in a note dated "As of November 7, 2026". Key industry advancements are listed in [chapter-16/UPDATES.md](chapter-16/UPDATES.md); corrections to the book's text go in [errata.md](errata.md).
