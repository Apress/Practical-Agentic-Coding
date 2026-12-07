# Model-Access Policies (Chapter 12, Section 12.2)

Sample policies for the model-allowlist control. Each file implements it on
one cloud.

When to use this and why: Chapter 12, Section 12.2 ("Governing model access:
the platform layer").

> **As of November 7, 2026: Bedrock `bedrock-mantle` endpoint.** Bedrock also
> serves models on its `bedrock-mantle` endpoint. There, inference authorizes
> `bedrock-mantle:CreateInference`. The model is named in the
> `bedrock-mantle:Model` condition key instead of a resource ARN. So the AWS
> template has a second statement. It denies that action for every model ID
> outside the allowlist. As of December 7, 2026, Amazon's own models, such as
> Amazon Ergo (`amazon.ergo-1.0`), are served on `bedrock-runtime` only, so the
> first statement covers them.

| File | Cloud | Mechanism |
|------|-------|-----------|
| `aws-scp-model-allowlist.json` | AWS | Service control policy (or IAM policy) denying `bedrock:InvokeModel` / `bedrock:InvokeModelWithResponseStream` (which also cover Converse and ConverseStream) and `bedrock:CreateModelInvocationJob` (batch inference) for every model except the allowlisted ARNs. A second statement denies `bedrock-mantle:CreateInference` for every model ID outside the allowlist (see the note above). AWS documents this deny-first pattern. Otherwise, model access is enabled by default when the account has AWS Marketplace permissions. |
| `azure-policy-allowed-models.json` | Azure | Assignment of the built-in Azure Policy definition "[Preview]: Azure Machine Learning Deployments should only use approved Registry Models" (`12e5dd16-d201-47ff-849b-8454061c293d`) with `Deny` effect. A deployment of a model outside `allowedAssetIds` fails with an error. |
| `gcp-org-policy-allowed-models.yaml` | Google Cloud | Organization policy for the `vertexai.allowedModels` constraint. Values gate `predict`, `deploy`, and `tune` per model. |

## Before you use these

1. **Replace the placeholder values.** These are templates. Replace model
   IDs, versions, ARNs, and organization IDs with your own allowlist.
   Model identifiers change often.
2. **Check the current provider docs** (model IDs and links as of December 7, 2026):
   - AWS: docs.aws.amazon.com/bedrock/latest/userguide/security_iam_id-based-policy-examples.html,
     docs.aws.amazon.com/bedrock/latest/userguide/model-access.html, and
     docs.aws.amazon.com/bedrock/latest/userguide/endpoints.html (the IAM action each inference endpoint authorizes)
   - Azure: learn.microsoft.com/en-us/azure/foundry-classic/how-to/built-in-policy-model-deployment (the Foundry classic article; the policy definition ID is the same)
   - Google Cloud: docs.cloud.google.com/gemini-enterprise-agent-platform/models/control-model-access
3. **Test before you enforce.** On Azure, use `Audit` before `Deny`. On AWS,
   test SCPs in a sandbox OU. A mistyped allowlist locks every agent and
   developer out of inference.
4. **Configure the other controls separately.** Allowlisting is one of four
   controls at this layer. Invocation logging, data residency, and content
   guardrails are set up on their own. For how their settings differ
   between a business solution and developer tooling, see Chapter 12,
   Section 12.2.
5. **Pin data retention on AWS.** As of December 7, 2026. Bedrock sets a
   data retention mode per Region, for the account and for each project.
   Some models run only under `aws_review`. That mode keeps prompts and
   outputs inside AWS for up to 30 days, and AWS staff may review them.
   For developer tooling, where the prompts are your code, set `none` and
   deny every other mode with an SCP on the `bedrock-mantle:DataRetentionMode`
   and `bedrock:DataRetentionMode` condition keys. Include the project
   actions, because a project's mode overrides the account's. Pinning
   `none` makes every model that requires retention unavailable in that
   account. If you need one of them, ask your AWS account team about
   zero-data-retention (ZDR) approval instead of loosening the SCP.
   Trusted access programs change where retained data is stored and who
   reviews it. Deny opt-in with an SCP as well. The mode is set through
   the API, with no console setting yet. See
   docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html (the
   SCP examples) and
   docs.aws.amazon.com/bedrock/latest/userguide/trusted-access-programs.html
   (the programs and the opt-in SCP). For why the two consumers need
   different settings, see Chapter 12, Section 12.2.
