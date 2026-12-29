# 20.14 Hands-On Lab: Optimizing a Generative AI Application's Cost

Companion lab for the book *Mastering AWS Certified Generative AI Developer – Professional (AIP-C01)* by SK Singh, published by KnoDAX.

## Lab Overview

This lab demonstrates how to estimate token consumption, compare prompt configurations, measure actual inference usage, and calculate potential cost savings for a generative AI application using Amazon Bedrock.

Learners compare an original prompt with an optimized prompt while evaluating token consumption, inference latency, estimated costs, and response quality.

The lab also demonstrates how to estimate potential monthly savings from application-level response caching.

## Lab Objectives

By completing this lab, you will learn to:

1. Estimate input token consumption using the CountTokens API where supported.
2. Measure actual input and output token consumption.
3. Optimize unnecessary prompt content.
4. Compare estimated inference costs.
5. Calculate token reduction and cost savings.
6. Measure inference latency.
7. Evaluate response quality.
8. Estimate monthly workload costs and potential caching savings.

**Estimated completion time:** 15–25 minutes.

## Prerequisites

- An active AWS sandbox account configured using the introductory section of the book.
- AWS CLI v2.
- Python 3.10 or later.
- An updated Boto3 library.
- A configured `genai-lab` AWS CLI profile.
- Access to the `GenAILabRole` IAM role.
- Access to Amazon Nova Micro in Amazon Bedrock.
- Applicable foundation model pricing information.

## Lab Environment

Use the US East (N. Virginia) Region (`us-east-1`) throughout this exercise.

| Setting | Value |
|---|---|
| Foundation model | Amazon Nova Micro |
| Model identifier | amazon.nova-micro-v1:0 |
| Inference type | On-demand |
| AWS Region | us-east-1 |
| Input token estimation API | CountTokens, where supported |
| Inference API | Converse |
| AWS CLI profile | genai-lab |
| Maximum output tokens | 200 |
| Temperature | 0.2 |
| Monthly workload projection | 100,000 requests |

> **Cost Warning:** Amazon Bedrock model invocations may incur AWS charges. This exercise uses only two inference requests during a standard successful execution and does not provision dedicated infrastructure.

## Lab Architecture

```mermaid
flowchart TD
    A[Source Document] --> B[Original Prompt]
    A --> C[Optimized Prompt]
    B --> D[CountTokens if Supported]
    C --> E[CountTokens if Supported]
    D --> F[Amazon Nova Micro]
    E --> F
    F --> G[Measure Actual Token Usage]
    F --> H[Measure Inference Latency]
    F --> I[Evaluate Response Quality]
    G --> J[Calculate Inference Costs]
    H --> K[Compare Results]
    I --> K
    J --> K
    K --> L[Monthly Cost Projection]
    L --> M[Optional Response Caching Projection]
    M --> N[Cost Optimization Decision]
```

The experiment uses the same foundation model, source document, and inference parameters for both prompt configurations.

This approach helps isolate the effect of prompt optimization on token consumption, response quality, and estimated inference costs.

## Files to Create

| File | Purpose |
|---|---|
| optimize_cost.py | Token estimation, model inference, cost comparison, and monthly cost projections |

## Step 1: Configure IAM Permissions

Using an authorized administrative identity, navigate to IAM → Policies → Create policy.

Create a customer-managed policy named:

```text
GenAILabCostOptimizationPolicy
```

Replace `123456789012` with your AWS account ID.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowNovaMicroTokenCounting",
      "Effect": "Allow",
      "Action": "bedrock:CountTokens",
      "Resource": "arn:aws:bedrock:us-east-1::foundation-model/amazon.nova-micro-v1:0"
    },
    {
      "Sid": "AllowNovaMicroInference",
      "Effect": "Allow",
      "Action": "bedrock:InvokeModel",
      "Resource": [
        "arn:aws:bedrock:us-east-1::foundation-model/amazon.nova-micro-v1:0",
        "arn:aws:bedrock:us-east-1:123456789012:project/default"
      ]
    }
  ]
}
```

Attach the policy to the existing `GenAILabRole`.

Verify the attachment:

1. Navigate to IAM → Policies.
2. Select GenAILabCostOptimizationPolicy.
3. Open the Entities attached tab.
4. Verify that GenAILabRole is listed.
5. Open the Policy versions tab.
6. Confirm that the intended version is marked as Default.
7. Navigate to IAM → Roles → GenAILabRole → Permissions.
8. Verify that the policy is attached.

Creating an IAM policy without attaching it to the appropriate role does not grant permissions.

Allow sufficient time for IAM changes to propagate.

The `bedrock:CountTokens` permission authorizes token estimation for the designated model where supported. It does not enable CountTokens functionality for models that do not support the API.

## Step 2: Prepare the Python Environment

Install or upgrade Boto3:

```bash
python3 -m pip install --upgrade boto3
```

On Windows, use `python` instead of `python3` if required.

Verify the configured AWS identity:

```bash
aws sts get-caller-identity --profile genai-lab
```

The returned ARN should reference the assumed GenAILabRole.

Configure the active AWS profile.

### macOS or Linux

```bash
export AWS_PROFILE=genai-lab
```

### Windows PowerShell

```powershell
$env:AWS_PROFILE = "genai-lab"
```

Enter the MFA code when prompted.

Boto3 may request another MFA code when establishing a new role session.

## Step 3: Review Foundation Model Pricing

Foundation model inference costs typically depend on the number of input and output tokens processed.

The following table uses AWS-published reference prices for Amazon Nova Micro standard on-demand inference.

| Pricing Component | Price per 1,000 Tokens | Price per 1 Million Tokens |
|---|---:|---:|
| Input tokens | $0.000035 | $0.035 |
| Output tokens | $0.000140 | $0.140 |

Verify the applicable Amazon Bedrock pricing for the selected model, AWS Region, and inference tier before executing the application.

Pricing may change over time. Replace the reference prices in the application if necessary.

### Estimated Inference Cost

When prices are expressed per million tokens:

```text
Estimated Inference Cost =
(Input Tokens / 1,000,000) × Input Price
+
(Output Tokens / 1,000,000) × Output Price
```

Input and output token prices may differ significantly.

Reducing total token consumption does not necessarily produce a proportional reduction in inference cost.

The application uses ordinary on-demand token pricing without prompt caching, guardrail evaluations, or additional service charges.

## Step 4: Create the Cost Optimization Application

Create a Python file named `optimize_cost.py`.

```python
import argparse
from decimal import Decimal

import boto3
from botocore.exceptions import BotoCoreError, ClientError

REGION = "us-east-1"

PROFILE = "genai-lab"

MODEL_ID = "amazon.nova-micro-v1:0"

# Reference prices in USD per million tokens.

INPUT_PRICE = Decimal("0.035")

OUTPUT_PRICE = Decimal("0.140")

MONTHLY_REQUESTS = 100_000

policy = """
Products may be returned within 30 days.
A valid receipt is required.
Customized products require separate review.
""".strip()

original_prompt = f"""
Please carefully read the following policy.
Review all the information provided and identify
the important details that should be included
in the summary.

Provide a concise summary containing exactly
three sentences. Preserve the return period,
receipt requirements, and restrictions on
customized products. Avoid unnecessary,
unrelated, or redundant information.

Policy:
{policy}
""".strip()

optimized_prompt = f"""
Summarize the policy in exactly three sentences,
preserving the return period, receipt requirement,
and customized product restriction.

Policy:
{policy}
""".strip()


def create_messages(prompt):

    return [
        {
            "role": "user",
            "content": [{"text": prompt}]
        }
    ]


def count_tokens(runtime, prompt):

    result = runtime.count_tokens(
        modelId=MODEL_ID,
        input={
            "converse": {
                "messages": create_messages(prompt)
            }
        }
    )

    return result["inputTokens"]


def invoke_model(runtime, prompt):

    response = runtime.converse(
        modelId=MODEL_ID,
        messages=create_messages(prompt),
        inferenceConfig={
            "maxTokens": 200,
            "temperature": 0.2
        }
    )

    answer = "".join(
        block["text"]
        for block in response["output"]["message"]["content"]
        if "text" in block
    )

    return {
        "answer": answer,
        "usage": response["usage"],
        "latency": response["metrics"]["latencyMs"],
        "stop_reason": response["stopReason"]
    }


def calculate_cost(usage):

    if (
        usage.get("cacheReadInputTokens", 0)
        or usage.get("cacheWriteInputTokens", 0)
    ):

        raise ValueError(
            "Cached tokens require separate pricing."
        )

    input_cost = (
        Decimal(usage["inputTokens"])
        * INPUT_PRICE
    )

    output_cost = (
        Decimal(usage["outputTokens"])
        * OUTPUT_PRICE
    )

    return (
        input_cost + output_cost
    ) / Decimal(1_000_000)


def percentage_reduction(original, optimized):

    if original == 0:

        return Decimal("0")

    return (
        (Decimal(original) - Decimal(optimized))
        / Decimal(original)
        * 100
    )


def display_result(name, result):

    usage = result["usage"]

    print(f"\n{name} prompt results")

    print("Answer:", result["answer"])

    print("Input tokens:", usage["inputTokens"])

    print("Output tokens:", usage["outputTokens"])

    print("Total tokens:", usage["totalTokens"])

    print("Latency:", result["latency"], "ms")

    print("Stop reason:", result["stop_reason"])

    cost = calculate_cost(usage)

    print(f"Estimated cost: ${cost:.9f}")

    return cost


def main():

    parser = argparse.ArgumentParser()

    modes = parser.add_mutually_exclusive_group()

    modes.add_argument(
        "--count-only",
        action="store_true"
    )

    modes.add_argument(
        "--skip-count",
        action="store_true"
    )

    args = parser.parse_args()

    session = boto3.Session(
        profile_name=PROFILE,
        region_name=REGION
    )

    runtime = session.client("bedrock-runtime")

    if not args.skip_count:

        original_count = count_tokens(
            runtime,
            original_prompt
        )

        optimized_count = count_tokens(
            runtime,
            optimized_prompt
        )

        print("Pre-inference token estimation")

        print(
            "Original input tokens:",
            original_count
        )

        print(
            "Optimized input tokens:",
            optimized_count
        )

        print(
            "Estimated input reduction:",
            f"{percentage_reduction(original_count, optimized_count):.2f}%"
        )

        if args.count_only:

            return

    original = invoke_model(
        runtime,
        original_prompt
    )

    optimized = invoke_model(
        runtime,
        optimized_prompt
    )

    original_cost = display_result(
        "Original",
        original
    )

    optimized_cost = display_result(
        "Optimized",
        optimized
    )

    original_input = original["usage"]["inputTokens"]

    optimized_input = optimized["usage"]["inputTokens"]

    input_reduction = percentage_reduction(
        original_input,
        optimized_input
    )

    savings = original_cost - optimized_cost

    savings_percent = percentage_reduction(
        original_cost,
        optimized_cost
    )

    print("\nCost comparison")

    print(
        f"Input token reduction: {input_reduction:.2f}%"
    )

    print(f"Cost difference: ${savings:.9f}")

    print(f"Cost savings: {savings_percent:.2f}%")

    print("\nMonthly cost projection")

    print("Monthly requests:", MONTHLY_REQUESTS)

    print(
        f"Original monthly cost: "
        f"${original_cost * MONTHLY_REQUESTS:.4f}"
    )

    print(
        f"Optimized monthly cost: "
        f"${optimized_cost * MONTHLY_REQUESTS:.4f}"
    )

    print(
        f"Projected monthly savings: "
        f"${savings * MONTHLY_REQUESTS:.4f}"
    )


if __name__ == "__main__":

    try:

        main()

    except (ClientError, BotoCoreError) as error:

        print("AWS error:", error)

        raise SystemExit(1)

    except ValueError as error:

        print("Calculation error:", error)

        raise SystemExit(1)
```

### Understanding the Application

Both prompt configurations perform the same intended task and preserve the same response requirements.

The optimized prompt removes redundant instructions while retaining the essential policy details.

The application uses the same foundation model, inference parameters, and source document for both requests.

Python's `Decimal` data type preserves precision when calculating small monetary amounts.

The application supports three execution modes.

| Execution Mode | Purpose |
|---|---|
| --count-only | Estimate input token consumption without invoking the model |
| --skip-count | Measure actual token consumption without pre-inference token estimation |
| Default | Perform token estimation followed by model inference |

The cost calculation deliberately rejects usage containing prompt cache read or write tokens because those tokens may require different pricing.

## Step 5: Estimate Input Token Consumption

Execute the application in token-counting mode:

```bash
python3 optimize_cost.py --count-only
```

Where supported, this mode uses the CountTokens API without invoking the foundation model.

### Illustrative Output

```text
Pre-inference token estimation

Original input tokens: 85
Optimized input tokens: 60
Estimated input reduction: 29.41%
```

Actual token counts depend on the selected model, tokenizer, document content, and prompt structure.

### Alternative When CountTokens Is Unavailable

CountTokens support depends on the selected model, Region, and inference endpoint.

If the service explicitly reports that the selected model does not support token counting, execute:

```bash
python3 optimize_cost.py --skip-count
```

This mode bypasses pre-inference token estimation and measures actual token consumption using the Converse API.

Do not use this alternative to bypass an IAM authorization error.

Correct authorization or credential errors before proceeding.

Learners wishing to demonstrate CountTokens independently can use another approved foundation model that explicitly supports the API, with the appropriate resource-specific permissions.

Token counts from a different model must not be used to estimate Nova Micro inference costs.

## Step 6: Measure Actual Inference Usage

If CountTokens is supported, execute the complete experiment:

```bash
python3 optimize_cost.py
```

Otherwise, execute:

```bash
python3 optimize_cost.py --skip-count
```

The application invokes Amazon Nova Micro twice, once with the original prompt and once with the optimized prompt.

### Illustrative Output

```text
Original prompt results

Answer: Products may be returned within 30 days.
A valid receipt is required for returns.
Customized products require separate review.

Input tokens: 85
Output tokens: 40
Total tokens: 125
Latency: 410 ms
Stop reason: end_turn
Estimated cost: $0.000008575


Optimized prompt results

Answer: Products can be returned within 30 days.
Customers must provide a valid receipt.
Customized products require separate review.

Input tokens: 60
Output tokens: 40
Total tokens: 100
Latency: 365 ms
Stop reason: end_turn
Estimated cost: $0.000007700


Cost comparison

Input token reduction: 29.41%
Cost difference: $0.000000875
Cost savings: 10.20%


Monthly cost projection

Monthly requests: 100000
Original monthly cost: $0.8575
Optimized monthly cost: $0.7700
Projected monthly savings: $0.0875
```

These values are illustrative examples rather than measured AWS execution results.

Actual generated responses, token consumption, inference latency, and estimated costs will vary.

A negative cost savings percentage indicates that the optimized configuration was more expensive.

Reducing input tokens does not guarantee lower inference costs if the model generates substantially more output tokens.

## Step 7: Compare the Results

The following table summarizes the illustrative results.

| Metric | Original Prompt | Optimized Prompt |
|---|---:|---:|
| Input tokens | 85 | 60 |
| Output tokens | 40 | 40 |
| Total tokens | 125 | 100 |
| Inference latency | 410 ms | 365 ms |
| Estimated inference cost | $0.000008575 | $0.000007700 |
| Policy completeness | 100% | 100% |
| Monthly cost for 100,000 requests | $0.8575 | $0.7700 |

Replace the illustrative values with the actual measured results after executing the application.

The policy completeness values require manual evaluation using the quality criteria provided in Step 8.

### Calculate Input Token Reduction

```text
Input Token Reduction (%) =
((Original Input Tokens - Optimized Input Tokens)
 / Original Input Tokens) × 100
```

Using the illustrative results:

```text
Input Token Reduction =
((85 - 60) / 85) × 100

Input Token Reduction = 29.41%
```

### Calculate Total Token Reduction

```text
Total Token Reduction (%) =
((Original Total Tokens - Optimized Total Tokens)
 / Original Total Tokens) × 100
```

```text
Total Token Reduction =
((125 - 100) / 125) × 100

Total Token Reduction = 20%
```

### Calculate Original Inference Cost

```text
Original Cost =
(85 / 1,000,000) × 0.035
+
(40 / 1,000,000) × 0.140

Original Cost = $0.000008575
```

### Calculate Optimized Inference Cost

```text
Optimized Cost =
(60 / 1,000,000) × 0.035
+
(40 / 1,000,000) × 0.140

Optimized Cost = $0.000007700
```

### Calculate Cost Savings

```text
Cost Savings (%) =
((Original Cost - Optimized Cost)
 / Original Cost) × 100
```

```text
Cost Savings =
((0.000008575 - 0.000007700)
 / 0.000008575) × 100

Cost Savings = 10.20%
```

The reduction in total token consumption is greater than the inference cost reduction because output tokens have a higher price than input tokens and their consumption remains unchanged.

### Calculate Monthly Cost Savings

Assume the application processes 100,000 requests per month.

```text
Monthly Cost =
Average Cost per Request × Monthly Requests
```

Original monthly cost:

```text
Original Monthly Cost =
0.000008575 × 100,000

Original Monthly Cost = $0.8575
```

Optimized monthly cost:

```text
Optimized Monthly Cost =
0.000007700 × 100,000

Optimized Monthly Cost = $0.7700
```

Monthly savings:

```text
Monthly Savings =
0.8575 - 0.7700

Monthly Savings = $0.0875
```

Although the absolute savings are small for this short, low-cost inference example, prompt optimization can produce substantial cumulative savings for larger contexts, more expensive models, and high-volume workloads.

## Step 8: Evaluate Response Quality

Cost reduction must not compromise the correctness, completeness, or usefulness of generated responses.

Compare both generated summaries using the following evaluation criteria.

| Evaluation Criterion | Original Prompt | Optimized Prompt |
|---|---|---|
| Preserves the 30-day return period | Pass/Fail | Pass/Fail |
| Preserves receipt requirement | Pass/Fail | Pass/Fail |
| Preserves customized product restriction | Pass/Fail | Pass/Fail |
| Contains exactly three sentences | Pass/Fail | Pass/Fail |
| Avoids unsupported information | Pass/Fail | Pass/Fail |
| Response is complete and readable | Pass/Fail | Pass/Fail |

Calculate policy completeness using the following formula:

```text
Policy Completeness (%) =
(Correctly Preserved Requirements
 / Total Required Policy Requirements) × 100
```

For a response that correctly preserves all three policy requirements:

```text
Policy Completeness =
(3 / 3) × 100

Policy Completeness = 100%
```

Review factual correctness separately.

A response that includes all required information but introduces unsupported facts should not automatically pass the quality evaluation.

Also verify that the generation stop reason does not indicate truncation caused by the maximum token limit.

A successful optimization reduces resource consumption without degrading required response quality.

Repeat the experiment using representative documents, different document lengths, and multiple invocations.

Compare average token consumption, estimated costs, latency, and quality across the evaluation dataset.

A single comparison is insufficient for making production optimization decisions.

## Step 9: Estimate Application-Level Response Caching Savings

Application-level response caching stores previously generated responses that can be reused when subsequent requests are sufficiently equivalent and authorized.

Assume the following workload.

| Metric | Value |
|---|---:|
| Monthly requests | 100,000 |
| Valid response cache hit rate | 30% |
| Average optimized inference cost | $0.000007700 |

### Calculate Avoided Inference Requests

```text
Avoided Requests =
Monthly Requests × Cache Hit Rate
```

```text
Avoided Requests =
100,000 × 0.30

Avoided Requests = 30,000
```

### Calculate Remaining Inference Requests

```text
Remaining Inference Requests =
100,000 - 30,000

Remaining Inference Requests = 70,000
```

### Calculate Gross Inference Savings

```text
Gross Savings =
Avoided Requests × Average Inference Cost
```

```text
Gross Savings =
30,000 × 0.000007700

Gross Savings = $0.2310
```

### Calculate Remaining Inference Cost

```text
Remaining Inference Cost =
70,000 × 0.000007700

Remaining Inference Cost = $0.5390
```

### Compare Monthly Workload Costs

The following table summarizes the projected costs.

| Workload Configuration | Monthly Inference Requests | Estimated Monthly Inference Cost |
|---|---:|---:|
| Original prompt without caching | 100,000 | $0.8575 |
| Optimized prompt without caching | 100,000 | $0.7700 |
| Optimized prompt with 30% response cache hit rate | 70,000 | $0.5390 |

### Calculate Combined Gross Savings

```text
Combined Gross Savings =
Original Monthly Cost - Optimized Cached Cost
```

```text
Combined Gross Savings =
0.8575 - 0.5390

Combined Gross Savings = $0.3185
```

The actual net savings depend on the cost of the caching system.

```text
Net Caching Savings =
Gross Inference Savings - Additional Caching Costs
```

Additional caching costs may include:

- Cache storage.
- Lookup operations.
- Query embeddings for semantic caching.
- Networking.
- Cache invalidation.
- Monitoring and maintenance.

A dedicated caching service may cost more than the inference savings produced by a small workload using an inexpensive model.

### Additional Enterprise Cost Example

For a larger workload with an average inference cost of $0.002 per request:

```text
Gross Monthly Savings =
100,000 × 0.30 × 0.002

Gross Monthly Savings = $60
```

This separate example demonstrates how caching savings increase for more expensive inference workloads.

The cache hit rate is hypothetical. This lab does not provision a cache or measure an actual production cache hit rate.

## Step 10: Distinguish Response Caching and Prompt Caching

Application-level response caching and Amazon Bedrock prompt caching are different optimization techniques.

| Characteristic | Response Caching | Prompt Caching |
|---|---|---|
| Cached content | Previously generated answer | Reusable input prompt content |
| Model invocation on cache hit | Can be avoided | Generally still required |
| Output generation | Previously generated response reused | New output can be generated |
| Main cost reduction | Avoided inference requests | Reduced processing or pricing of reusable input tokens |
| Implementation | Application-managed | Model and service feature |
| Key considerations | Authorization, freshness, and invalidation | Model support, cache pricing, and cache checkpoint requirements |

This lab calculates potential application-level response caching savings.

Amazon Bedrock prompt caching is model-dependent and may require minimum token counts, supported cache checkpoints, and model-specific cache pricing.

The short prompts used in this lab are not designed to demonstrate prompt caching.

For production applications, ensure cached responses respect:

- User authorization.
- Tenant isolation.
- Knowledge base versions.
- Model and prompt versions.
- Guardrail policies.
- Data freshness.
- Response expiration and invalidation requirements.

An application should validate that a cached response remains authorized and appropriate before returning it to the requester.

## Step 11: Monitor Inference Usage and Costs

Using an authorized administrative or monitoring identity, review Amazon Bedrock usage through Amazon CloudWatch.

Navigate to:

```text
Amazon CloudWatch → Metrics → All metrics → AWS/Bedrock
```

Review the applicable model metrics.

| Metric | Purpose |
|---|---|
| Invocations | Number of accepted model inference requests |
| InputTokenCount | Non-cached input token consumption |
| OutputTokenCount | Output tokens generated |
| InvocationLatency | Model invocation latency |
| InvocationThrottles | Throttled inference requests |
| CacheReadInputTokenCount | Input tokens retrieved from prompt cache |
| CacheWriteInputTokenCount | Input tokens written to prompt cache |

Cache-related metrics may be zero or unavailable when prompt caching is not used.

Review Amazon Bedrock costs using AWS Cost Explorer or the AWS Billing and Cost Management console.

CloudWatch metrics and billing information may not be available immediately after executing the experiment.

Estimated inference costs calculated from token usage may differ from actual billed amounts because of:

- Discounts and credits.
- Model-specific pricing.
- Prompt cache read and write charges.
- Additional service charges.
- Pricing changes.

## Production Enhancements

A production generative AI application may incorporate the following cost optimization techniques.

| Optimization Technique | Purpose |
|---|---|
| Prompt optimization | Remove redundant instructions |
| Model selection | Choose a model that satisfies workload quality requirements at an appropriate cost |
| Intelligent model routing | Direct requests to models according to complexity |
| Output token limits | Prevent unnecessarily long responses |
| Context optimization | Reduce irrelevant retrieved information |
| Application-level response caching | Avoid repeated inference requests |
| Prompt caching | Reuse supported prompt content |
| Batch inference | Reduce costs for supported asynchronous workloads |
| Usage monitoring | Detect abnormal token consumption |
| Budget alerts | Identify unexpected spending |
| Automated evaluation | Prevent quality degradation |
| Tenant-level cost tracking | Attribute consumption to individual tenants |

Cost optimization should be evaluated together with response quality, security, latency, scalability, and reliability.

## Troubleshooting

| Error or Issue | Recommended Action |
|---|---|
| AccessDeniedException | Verify IAM policy attachment, default policy version, and resource ARNs |
| CountTokens not supported | Use a supported model for token estimation or execute the Nova Micro comparison with --skip-count |
| AttributeError involving count_tokens or converse | Upgrade Boto3 in the active Python environment |
| ValidationException | Verify model identifier, Region, API support, and request format |
| NoCredentialsError | Configure the genai-lab profile and verify source credentials |
| ExpiredTokenException | Refresh temporary credentials or complete MFA authentication |
| ThrottlingException | Reduce request frequency and implement bounded retries |
| Cost savings are negative | Compare output token consumption and validate prompt equivalence |
| Unexpectedly high estimated cost | Verify pricing units and current model pricing |
| Cached tokens require separate pricing | Evaluate cache-read and cache-write prices separately |
| Response quality decreases | Revise the optimized prompt to preserve required instructions |
| CloudWatch metrics unavailable | Allow time for metric publication and verify monitoring permissions |

## Evaluate the Lab Results

The lab is successful when:

- The selected foundation model successfully processes both prompt configurations.
- Pre-inference token estimates are obtained where CountTokens is supported.
- Actual input, output, and total token consumption are displayed.
- Inference latency is recorded.
- Estimated inference costs are calculated correctly.
- The optimized prompt is evaluated against the same quality requirements as the original prompt.
- Potential monthly savings are calculated.
- Application-level caching savings are estimated correctly.
- Cost and quality trade-offs are understood.

An optimized prompt should be adopted only after representative evaluation demonstrates that it meets the required quality, performance, safety, and cost objectives.

## Cleanup

This lab uses Amazon Bedrock managed on-demand inference and does not create dedicated model endpoints, caching clusters, vector databases, or other persistent infrastructure.

After completing the exercise:

1. Review AWS inference charges.
2. Remove temporary IAM permissions created exclusively for this lab.
3. Detach GenAILabCostOptimizationPolicy from GenAILabRole if it is no longer required.
4. Delete the temporary customer-managed policy if it is not used by another exercise.
5. Preserve shared permissions required by other exercises.
6. Remove unnecessary experimental files containing sensitive information.

Continue monitoring AWS spending against the established sandbox budget.

## AWS Documentation

- [Amazon Bedrock Pricing](https://aws.amazon.com/bedrock/pricing/)
- [Amazon Bedrock CountTokens](https://docs.aws.amazon.com/bedrock/latest/userguide/count-tokens.html)
- [CountTokens API Reference](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_CountTokens.html)
- [Amazon Bedrock Converse API](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_Converse.html)
- [Amazon Bedrock Prompt Caching](https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-caching.html)
- [Amazon Bedrock CloudWatch Metrics](https://docs.aws.amazon.com/bedrock/latest/userguide/monitoring-runtime-metrics.html)
- [Effective Cost Optimization Strategies for Amazon Bedrock](https://aws.amazon.com/blogs/machine-learning/effective-cost-optimization-strategies-for-amazon-bedrock/)
- [AWS Cost Explorer](https://aws.amazon.com/aws-cost-management/aws-cost-explorer/)

## Important Note

AWS service features, model availability, API support, IAM requirements, and pricing may change over time.

The code examples are intended for educational purposes. AI-assisted code may require adjustments to accommodate changes in AWS services and individual sandbox environments.

All sample token counts, latency measurements, cost comparisons, and cache hit rates presented in this lab are illustrative unless explicitly identified as measured results.

Always review the current AWS documentation and pricing before executing the lab.

Copyright © 2026 KnoDAX. All rights reserved.
