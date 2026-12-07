# Chapter 11: Integrating Agentic Coding with DevOps and Cloud Infrastructure

Code examples, hands-on lab, and challenge lab for Chapter 11.

> **Update to Section 11.2 (as of December 7, 2026).**
>
> - Amazon DevOps Guru stopped accepting new customers on October 29, 2026. It reaches end of support on September 30, 2027. AWS points anomaly detection to Amazon CloudWatch. It points AI-assisted investigation to AWS Ops Agent (formerly AWS DevOps Agent), which is generally available. The docs URL (`docs.aws.amazon.com/devopsagent/`), the `aws devops-agent` CLI command, the API, IAM actions, and managed policy names did not change ([AWS Ops Agent release history](https://docs.aws.amazon.com/devopsagent/latest/userguide/whats-new.html)). See the [DevOps Guru end-of-support notice](https://docs.aws.amazon.com/devops-guru/latest/userguide/devops-guru-end-of-support.html).
> - Microsoft archived the AI Shell project in January 2026 and does not maintain it. Azure Copilot runs in the Azure portal and the Azure mobile app ([Azure Copilot overview](https://learn.microsoft.com/en-us/azure/copilot/overview)).
> - Sentry's MCP server searches each dataset with its own tool: `search_errors`, `search_logs`, `search_traces`, `search_metrics`, `search_profiles`, and `search_replays`. The `search_events` tool that Section 11.2 names remains only as a deprecated alias. It does not appear in the tool list. `search_issues` is unchanged ([Sentry changelog](https://sentry.io/changelog/), [toolkit pull request](https://github.com/getsentry/toolkit/pull/1374)).
> - Sentry removes Seer Code Review on December 8, 2026. Automatic reviews and `@sentry review` stop on that date. Seer Autofix, which Section 11.2 describes, stays. On the same date, Seer billing moves from active-contributor pricing to usage-based credits. You fund a Seer Wallet in organization settings and can set a daily spend limit ([Seer docs](https://docs.sentry.io/product/ai-in-sentry/seer/)).
> - AWS Ops Agent specialists for networking and for FinOps (formerly AWS FinOps Agent) are in preview. The Well-Architected optimization specialist is not ([AWS Ops Agent release history](https://docs.aws.amazon.com/devopsagent/latest/userguide/whats-new.html)).

> **Update to Section 11.5 (as of December 7, 2026).**
>
> - AWS Continuum also has a software supply chain service (preview). It checks open-source packages and MCP servers before an agent or a build installs them, and blocks ones it identifies as malicious ([AWS announcement](https://aws.amazon.com/about-aws/whats-new/2026/12/continuum-software-supply-chain-preview/)).

## What's here

| Directory | What it is | Book section |
|-----------|-----------|--------------|
| `code-examples/` | Standalone Python scripts for the chapter's patterns. Each one runs on its own. | 11.3, 11.4, 11.5 |
| `hands-on-lab/` | The Zero-Downtime Deployer you build. It covers canary deploy, health validation, progressive traffic shift, and automatic rollback. | 11.6 |
| `hands-on-lab/challenge-lab/` | Open-ended extension. Deploy several services and roll them back in reverse dependency order. | 11.7 |

## Directory structure

```text
chapter-11/
├── README.md                        # This file
├── code-examples/                   # Patterns from the chapter sections
│   ├── README.md
│   ├── self-healing-pipeline.py     # 11.3: memory-first failure classification
│   ├── iac-agent.py                 # 11.4: IaC via MCP tools + drift analysis
│   ├── security-gates.py            # 11.5: SecurityComplianceAgent + SecurityGate
│   ├── cost-guardrails.py           # 11.5: budget gate on a Terraform plan
│   ├── github-actions-gates.yml     # 11.5: wiring the gates into CI/CD
│   ├── fixtures/                    # Sample Infracost payload + budget limits
│   ├── finops-agent.py              # Bonus: cost analysis and rightsizing
│   ├── predictive-scaling.py        # Bonus: predictive autoscaling
│   ├── multi-cloud-orchestrator.py  # Bonus: cross-cloud failover
│   └── requirements.txt
└── hands-on-lab/                    # Zero-Downtime Deployer (Section 11.6)
    ├── README.md                    # Setup and instructions, start here
    ├── docker-compose.yml           # Optional Prometheus + Grafana + mock API
    ├── prometheus.yml               # Scrape config for the above
    ├── requirements.txt
    ├── .env.example                 # Configuration template
    ├── verify_setup.py              # Prerequisite check
    ├── starter/                     # Your working copy, with TODOs
    │   ├── deployer.py              # The TODOs you complete
    │   ├── config.py                # Settings loaded from .env
    │   ├── infrastructure_client.py # Deploy/traffic operations (ready to use)
    │   ├── health_monitor.py        # Metric collection (ready to use)
    │   ├── memory_integration.py    # Simplified deployment memory (ready to use)
    │   └── tests/                   # Tests that check your implementation
    ├── complete/                    # Reference solution, same structure
    ├── exercises/                   # Step-by-step exercise guides
    ├── integrations/                # Optional Sentry, Prometheus, Grafana wiring
    ├── challenge-lab/               # Multi-service deployment (Section 11.7)
    └── data/memory/                 # Where your deployment memory persists
                                     # (tests use per-test temp dirs instead)
```

## Section map

| Section | Topic | Where the code is |
|---------|-------|-------------------|
| 11.1 | The shift from CI/CD to CA/CD | Conceptual (no code) |
| 11.2 | The AI DevOps ecosystem: what already exists | Conceptual (tool survey) |
| 11.3 | Self-healing pipelines | `code-examples/self-healing-pipeline.py` |
| 11.4 | Infrastructure as Code with MCP tools | `code-examples/iac-agent.py` |
| 11.5 | Security and cost gates in the pipeline | `code-examples/security-gates.py`, `cost-guardrails.py`, `github-actions-gates.yml` |
| 11.6 | Hands-on lab: Zero-Downtime Deployer | `hands-on-lab/` |
| 11.7 | Challenge lab: multi-service deployment | `hands-on-lab/challenge-lab/` |

## Go further with AI DevOps tools

These capabilities build on Chapter 11. Plans, pricing, and availability change. Each item links to the vendor page with current details.

- **Seer Agent with Grafana.** Seer Agent investigates problems in Sentry from natural-language questions. After you link a Grafana account, it correlates your Sentry errors, traces, and logs with Grafana telemetry. It can also connect to a Linear workspace and a Supabase organization. Introduced in November 2026 (Grafana) and December 2026 (Linear, Supabase). [Sentry changelog](https://sentry.io/changelog/)
- **CodeRabbit CLI severity gate.** `cr review --gate major` exits with code 2 when the review finds a major or critical issue. A pipeline step can then fail on review results like any other quality gate. Introduced in CodeRabbit CLI v0.9.1 (October 2026). [CodeRabbit changelog](https://docs.coderabbit.ai/changelog)
- **CodeRabbit Security merge check.** On GitHub Cloud, admins can publish a CodeRabbit Security check with a severity threshold. Once you make that check required in GitHub, it blocks merges while Security comments are unresolved. Introduced in October 2026. [CodeRabbit changelog](https://docs.coderabbit.ai/changelog)
- **CodeRabbit Fix comments and Autofix.** Fix comments (`@coderabbitai fix comments`) fixes the review comments you pick. Autofix works a coding agent's pull request through review feedback and failing CI to completion. Introduced in October 2026. At that time CodeRabbit renamed its earlier Autofix to Fix comments and its earlier Autopilot to Autofix. [CodeRabbit changelog](https://docs.coderabbit.ai/changelog)
- **CodeRabbit review policy in Markdown.** On GitHub Cloud, put review instructions and pre-merge checks in Markdown files under `.coderabbit/`. Your `.coderabbit.yaml` keeps working. CodeRabbit also reads a `SKILL.md` in your coding agent's skills folder as a review guideline, so your coding agent and your reviewer follow the same rules. Introduced in November 2026. [CodeRabbit changelog](https://docs.coderabbit.ai/changelog)
- **CodeRabbit formal verification.** For findings that depend on the order of events or on one unusual input, CodeRabbit can write a small model of the logic and run it through a formal tool such as a TLA+ model checker. On GitHub, select View evidence on the finding in CodeRabbit Explain to see the outcome. A check never decides a finding alone, and there is nothing to turn on. Introduced in November 2026. [CodeRabbit changelog](https://docs.coderabbit.ai/changelog)
- **AWS Continuum for code vulnerabilities.** Finds code vulnerabilities. It checks in an isolated sandbox whether each one is exploitable, ranks findings by business impact, and opens fix pull requests. It starts in Learn mode, where you approve each fix. Once it shows enough precision, it can move to Enforce mode, where it acts within guardrails you set. Consider it when you decide whether to adopt or build your security gate. Introduced in October 2026. [AWS announcement](https://aws.amazon.com/about-aws/whats-new/2026/10/aws-continuum-for-code-vulnerabilities-is-now-generally-available/)
- **AWS Ops Agent investigation replay.** AWS Ops Agent (formerly AWS DevOps Agent) can rerun a finished investigation with your changed skills, memories, or instructions. Compare the replay with the original by grader score, duration, and timeline. Quality dashboards show how often the agent finds the root cause and how operators rated its plans. Introduced in November 2026. [AWS Ops Agent release history](https://docs.aws.amazon.com/devopsagent/latest/userguide/whats-new.html)
- **AWS Ops Agent sandbox and access profiles.** Put your team's diagnostic script in a skill. The agent runs it in a sandbox with read-only AWS access. Use access profiles to limit which Identity Center users can create or update the Agent Space's skills, memories, and other assets. Introduced in November 2026. [AWS Ops Agent release history](https://docs.aws.amazon.com/devopsagent/latest/userguide/whats-new.html)
- **AWS Ops Agent code change risk analysis.** AWS Ops Agent reviews a code change before deployment against the dependencies and topology it learned from your repositories and environments. It reports whether the change breaks alarms or metrics, whether production IAM or resource policies block it, and whether data flows fail in the target environment. Turn on automatic pull request analysis, or set review depth per branch in `.aws-code-review.yaml` at the repository root. Treat it as another gate beside the Section 11.5 gates. Introduced in December 2026. [AWS Ops Agent code change risk analysis](https://docs.aws.amazon.com/devopsagent/latest/userguide/working-with-devops-agent-code-change-risk-analysis-index.html)
- **AWS Ops Agent mitigation plans and specialists.** In chat, AWS Ops Agent runs an investigation's mitigation plan one stage at a time and asks you before each stage. A change it may not make becomes a manual step with the CLI command to run. This is the staged autonomy Chapter 11 recommends, built in. You can also add a Well-Architected optimization specialist to an Agent Space, and AI workload operations skills that check a Bedrock or AgentCore deployment's permissions, token spend, and guardrails. Introduced in December 2026. [AWS Ops Agent release history](https://docs.aws.amazon.com/devopsagent/latest/userguide/whats-new.html)
- **AI budgets in AWS Billing and Cost Management.** The AI Cost Dashboard shows Bedrock spend by account, model, and IAM principal within minutes. An AI budget, set from the organization's management account, can stop new Bedrock spend for an account when it is hit. Use one as the hard stop behind the Section 11.5 cost gate, which only sees planned infrastructure cost. Introduced in December 2026. [AI cost governance](https://aws.amazon.com/aws-cost-management/ai-cost-governance/)

## Quick start

### Code examples

Every script runs standalone on Python 3.11+ with no external services (on Windows, use `py` in place of `python3`):

```bash
cd code-examples
python3 self-healing-pipeline.py
python3 iac-agent.py
python3 security-gates.py
python3 cost-guardrails.py
```

The scanner, MCP, and cloud calls are simulated, so the scripts run anywhere.
`github-actions-gates.yml` is a workflow file. Copy it into `.github/workflows/`
in your own repository.

### Hands-on lab: Zero-Downtime Deployer

You build a deployment agent. It runs a canary, validates health, and shifts
traffic in stages. It rolls back on its own when a check fails. Memory from past
deployments sets how cautious it is.

**Prerequisites**: Python 3.11+ and Git.

- Docker and an API key are optional.
- You need no Kubernetes cluster. The lab runs against mock infrastructure.

**Time**: about 2 to 4 hours including first-time setup.

Start with [hands-on-lab/README.md](./hands-on-lab/README.md).

### Challenge lab: multi-service deployment

Extend the deployer to three interdependent services: database, API, and
frontend. Deploy them in dependency order. When any one fails, roll all of them
back in reverse order. See [hands-on-lab/challenge-lab/README.md](./hands-on-lab/challenge-lab/README.md).

**Time**: 2-3 hours, on top of the hands-on lab.

## Suggested order

1. Read Chapter 11, Sections 11.1 and 11.2.
2. Run the `code-examples/` scripts alongside Sections 11.3 to 11.5.
3. Build the hands-on lab (Section 11.6).
4. Try the challenge lab (Section 11.7).

## Related chapters

- **Chapter 9**: Agent Memory and Context Models. This lab's deployment memory is a simplified version of the Chapter 9 memory system.
- **Chapter 10**: Orchestrating Multiple AI Agents. The drift and gate agents escalate through its coordination and blackboard patterns.
- **Chapter 12**: Security, Privacy, and Ethical Considerations. It covers safety for agents that hold infrastructure access.
