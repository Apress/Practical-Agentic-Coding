# Forecast Tracker

Chapter 16 names directions to plan against. This page records what first-party sources show for each one, with the date checked. It makes no new forecasts. The reasoning behind each direction is in the chapter section named in each row.

Each entry has four fields: the forecast as the chapter states it, what the source showed on the check date, the date checked, and one first-party source. Entries state what the source says. They do not grade the forecast. Read the chapter section first, then the entry.

All entries below were checked on December 7, 2026. Prices, quotas, and benchmark scores stay out of this page. Vendor documentation is the authoritative source for those.

**To add or refresh an entry:** open an issue or a pull request on this repository (see [Contributing.md](../Contributing.md)). Keep the four fields, cite a first-party source, and record the date you checked it. Tool and protocol changes go in [UPDATES.md](./UPDATES.md). Role and skill shifts go in [future-roles-and-skills.md](./future-roles-and-skills.md).

---

## Forecasts

### F1. Context windows

- **Forecast:** Table 16.2, Context windows: "1M tokens standard ... 2M+ on horizon".
- **Observation:** Anthropic's model overview lists every current Claude model at 1M tokens. Google's model page lists Gemini 4 Carbon, Neon, and Hydrogen at 1M tokens and Gemini 4 Live at 128K. Neither page lists a model above 1M.
- **Checked:** December 7, 2026
- **Sources:** [platform.claude.com/docs/en/models/overview](https://platform.claude.com/docs/en/models/overview), [aistudio.google.com/docs/models](https://aistudio.google.com/docs/models)

### F2. Token economics

- **Forecast:** Table 16.2, Token economics: "Per-token prices continue downward; tokens per task keep rising".
- **Observation:** Anthropic's model overview shows list prices for the Opus line stepping down twice since 2025: once between Opus 4.1 and Opus 4.5, and once between Opus 5 and Opus 5.5. Opus 4.5, 4.6, 4.7, 4.8, and Opus 5 share one list price. The Claude Code agent teams page (see F10) says teams "use significantly more tokens than a single session."
- **Checked:** December 7, 2026
- **Source:** [platform.claude.com/docs/en/models/overview](https://platform.claude.com/docs/en/models/overview)

### F3. Benchmark rotation

- **Forecast:** Table 16.2 and its footnote: benchmarks rotate as old ones saturate.
- **Observation:** METR's Q4 2026 capability update (November 20, 2026) says: "Within a year, models had saturated the TH1.1 suite, which includes tasks up to 30 hours." Across its TH1.1 and TH2 tasks, METR finds that "time horizons are doubling roughly every 3.61 months (95% CI 2.08-4.94), or 110 days".
- **Checked:** December 7, 2026
- **Source:** [metr.org/blog/2026-11-20-q4-2026-capability-update](https://metr.org/blog/2026-11-20-q4-2026-capability-update/)

### F4. Frontier release cadence

- **Forecast:** Section 16.2: "Each major lab now releases new frontier models every two to three months".
- **Observation:** Anthropic published Claude Fable 5.2 and Mythos 5.2 on November 9, 2026. METR's blog dates its pre-deployment evaluation of Claude Opus 5.5 to September 22, 2026. Google's Gemini 4 Argon reached general availability on October 13, 2026 and was deprecated on December 1, 2026 (see the 2026-10 and 2026-12 Argon entries in [UPDATES.md](./UPDATES.md)).
- **Checked:** December 7, 2026
- **Source:** [anthropic.com/claude-fable-and-mythos-5-2](https://www.anthropic.com/claude-fable-and-mythos-5-2)

### F5. Agent surfaces

- **Forecast:** Table 16.2, Agent surfaces: "Expanding ... Governance must follow the session".
- **Observation:** The Claude Code scheduling comparison table lists cloud scheduled tasks with "Requires machine on: No" and "Requires open session: No". Kiro Web automations run scheduled tasks against GitHub and GitLab repositories (see F11). GitHub Copilot became one connected cloud session across surfaces in October 2026 (see the 2026-10 entry in [UPDATES.md](./UPDATES.md)).
- **Checked:** December 7, 2026
- **Source:** [code.claude.com/docs/en/scheduled-tasks](https://code.claude.com/docs/en/scheduled-tasks)

### F6. Protocol maturation

- **Forecast:** Table 16.2, Protocol maturation: "MCP mainstream, A2A at v1.0 ... Stabilizing".
- **Observation:** The A2A project's GitHub releases page lists v1.0.0 (March 12, 2026) and v1.0.1 (May 28, 2026) as its two v1 releases, with v1.0.1 the latest. The A2A "What's New in v1" page says the v1 changes "provide a solid foundation for future protocol evolution within the v1.x line." MCP set a six-month specification release cycle on November 11, 2026 (see the 2026-11 MCP release-cycle entry in [UPDATES.md](./UPDATES.md)).
- **Checked:** December 7, 2026
- **Source:** [a2a-protocol.org/latest/whats-new-v1](https://a2a-protocol.org/latest/whats-new-v1/)

### F7. Skill ecosystems

- **Forecast:** Table 16.2, Skill ecosystems: "Cross-tool standardization".
- **Observation:** On October 22, 2026, the Agentic AI Foundation announced Agent Skills, Open Responses, OpenEnv, and OpenSandbox as hosted projects. The post says the additions "bring AAIF to 10 hosted projects in its first year, up from its three launch projects in December 2025." Tool-level details are in the 2026-10 Agent Skills entries in [UPDATES.md](./UPDATES.md) and in the chapter-04 and chapter-08 READMEs.
- **Checked:** December 7, 2026
- **Source:** [aaif.io/news/agentic-ai-foundation-announces-four-new-projects](https://aaif.io/news/agentic-ai-foundation-announces-four-new-projects)

### F8. Local models on operating-system developer platforms

- **Forecast:** Section 16.2: operating-system vendors moved local models onto their developer platforms.
- **Observation:** Microsoft's Foundry Local page (updated November 3, 2026) says: "Foundry Local supports Windows, macOS (Apple silicon), and Linux." Its catalog covers chat models such as "GPT OSS, Qwen, DeepSeek, Mistral, and Phi". Google's ML Kit GenAI page offers a `GenerativeModel` class and an `AgentRunner` class that automates "multi-step tool-calling loops" on devices with Gemini Nano 2, 3, and 4. No 2026 update to Apple's Foundation Models framework was found on the check date.
- **Checked:** December 7, 2026
- **Sources:** [learn.microsoft.com/en-us/azure/foundry-local/what-is-foundry-local](https://learn.microsoft.com/en-us/azure/foundry-local/what-is-foundry-local), [developers.google.com/ml-kit/genai](https://developers.google.com/ml-kit/genai)

### F9. Long-horizon agentic work on local hardware

- **Forecast:** Section 16.2: "nothing today puts long-horizon agentic work on local hardware".
- **Observation:** Apple Machine Learning Research (October 15, 2026, "Local and Distributed Large LLM Inference with MLX and RDMA on Mac Studio") ran Muse Spark Open, an open mixture-of-experts model with 816B total and 42B active parameters, across two and four Mac Studios (up to 512GB of unified memory each) using MLX and RDMA over Thunderbolt. On four machines it "generates over 36 tokens per second" at a context size of 8,192 tokens. The post points the OpenCode coding tool at the cluster.
- **Checked:** December 7, 2026
- **Source:** [machinelearning.apple.com/research/mlx-distributed-inference](https://machinelearning.apple.com/research/mlx-distributed-inference)

### F10. Agent teams as experimental features

- **Forecast:** Section 16.7: agent teams "shipped as experimental product features".
- **Observation:** The Claude Code documentation says: "Agent teams are experimental and disabled by default. Enable them by setting `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` in your settings." It adds that agent teams "use significantly more tokens than a single session." Antigravity labels its `/swarm` command preview (see the 2026-12 Antigravity entry in [UPDATES.md](./UPDATES.md)). The switch instructions are in the [chapter-10 challenge lab](../chapter-10/challenge-lab/README.md).
- **Checked:** December 7, 2026
- **Source:** [code.claude.com/docs/en/agent-teams](https://code.claude.com/docs/en/agent-teams)

### F11. Loop engineering products

- **Forecast:** Section 16.7: products ship goal, loop, and schedule controls (Kiro automations among them), with the cost warning from Chapter 10, Section 10.2.
- **Observation:** Claude Code documents `/loop`, `/goal`, Desktop scheduled tasks, and cloud scheduled tasks (see F5). Its scheduling page says: "Recurring tasks automatically expire 30 days after creation. The task fires one final time, then deletes itself." and "Before v2.1.330, the limit was 7 days". Kiro's automations page says: "Scheduled tasks are available on Pro, Pro+, Pro Max, and Power plans." Each schedule runs in Hourly, Daily, or CRON mode; for CRON, "Custom schedules can run at most once per hour."
- **Checked:** December 7, 2026
- **Source:** [kiro.dev/docs/web/automations](https://kiro.dev/docs/web/automations/)

### F12. Measuring developer productivity

- **Forecast:** Section 16.7: measurement is harder than expected (the 19% slowdown study).
- **Observation:** METR's February 24, 2026 post "We are Changing our Developer Productivity Experiment Design" reports, for the subset of original developers who returned, "a speedup of -18% with a confidence interval between -38% and +9%", and for newly recruited developers "a speedup of -4%, with a confidence interval between -15% and +9%". METR writes: "Our raw results show some evidence for speedup." It also writes that the new data "gives us an unreliable signal of the current productivity effect of AI tools", because more developers declined to take part rather than work without AI. METR redesigned the experiment.
- **Checked:** December 7, 2026
- **Source:** [metr.org/blog/2026-02-24-uplift-update](https://metr.org/blog/2026-02-24-uplift-update/)

### F13. EU AI Act applicability

- **Forecast:** Section 16.2: "the EU AI Act's broad-applicability phase began in August 2026".
- **Observation:** The European Commission's AI Act page (last update November 27, 2026) says the Act "became applicable on 2 August 2026, with some exceptions". The rules for high-risk use cases in Annex III apply from 2 December 2027. The rules for high-risk systems embedded in regulated products (Annex I) have a transition period until 2 August 2028. The AI Omnibus "entered into force on 27 July 2026" (see the 2026-07 entry in [UPDATES.md](./UPDATES.md)).
- **Checked:** December 7, 2026
- **Source:** [digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai](https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai)

### F14. DORA research

- **Forecast:** Sections 16.4 and 16.6: the DORA amplifier finding (2025 report).
- **Observation:** The DORA research page lists the 2025 report ("AI acts as an amplifier, but the greatest returns come from focusing on the underlying sociotechnical systems") as the latest. No 2026 report was listed on the check date.
- **Checked:** December 7, 2026
- **Source:** [dora.dev/research](https://dora.dev/research/)

### F15. Forward Deployed Engineer postings

- **Forecast:** Section 16.5: Forward Deployed Engineer postings up about 800% (Indeed data, via a secondary source).
- **Observation:** Indeed Hiring Lab's November 18, 2026 post says the Indeed AI Tracker, "which measures the share of Indeed job postings containing AI terms to proxy AI labor demand", "has effectively doubled, rising from 3.6% in September 2025 to 7.2% in September 2026". It also says: "71% of the increase in Software Development job postings were for senior roles, and 37% explicitly mentioned AI in their title." The post does not mention Forward Deployed Engineer roles. The Q3 2026 tech labor market figures are recorded in [future-roles-and-skills.md](./future-roles-and-skills.md).
- **Checked:** December 7, 2026
- **Source:** [hiringlab.indeed.com/2026/11/18/there-is-no-ai-jobpocalypse](https://hiringlab.indeed.com/2026/11/18/there-is-no-ai-jobpocalypse/)

### F16. Role mix in the Stack Overflow survey

- **Forecast:** Section 16.5: "Architect" at 6.1% of respondents (Stack Overflow Developer Survey 2025).
- **Observation:** The 2026 Stack Overflow Developer Survey is published (sixteenth edition, 30,903 responses). Its Work page says: "The percentage of people saying it was just them in an org jumped from 4% to 10% this year." The table row "Just me - I am a freelancer, sole proprietor, etc." reads 10.5% of 21,115 respondents, and the chart rounds it to 11%. The developer-type breakdown was not found on the pages checked, so the 2026 Architect share is not recorded here.
- **Checked:** December 7, 2026
- **Source:** [survey.stackoverflow.co/2026/work](https://survey.stackoverflow.co/2026/work)

### F17. Framework release activity

- **Forecast:** Section 16.7: frameworks "maintain active repositories with frequent updates", so check quarterly for upgrades.
- **Observation:** AI-DLC workflows: the latest stable release is v2.11.5 (November 25, 2026), followed by dated preview builds on most days, the most recent v2.11.6-preview.20261206.1 (December 7, 2026). Spec Kit: v1.4.0 (November 10, 2026) through v1.4.5 (November 25, 2026), then v1.4.6 to v1.4.8 (December 1 to 4, 2026).
- **Checked:** December 7, 2026
- **Sources:** [github.com/awslabs/aidlc-workflows/releases](https://github.com/awslabs/aidlc-workflows/releases), [github.com/github/spec-kit/releases](https://github.com/github/spec-kit/releases)
