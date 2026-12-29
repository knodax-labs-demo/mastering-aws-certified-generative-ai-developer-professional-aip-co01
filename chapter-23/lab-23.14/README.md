# 23.14 Hands-On Lab: Evaluating Multiple Foundation Models

Companion lab for the book *Mastering AWS Certified Generative AI Developer – Professional (AIP-C01)* by SK Singh, published by KnoDAX.

## Lab Overview

This lab demonstrates how to compare foundation models using Amazon Bedrock model-as-a-judge evaluation capabilities.

Learners generate responses using Amazon Nova Micro and Amazon Nova Lite, measure inference latency and token consumption, and use Amazon Nova Pro to evaluate response quality.

The collected measurements are subsequently used to implement an automated acceptance gate for generative AI applications.

## Lab Objectives

By completing this lab, you will learn to:

1. Prepare a golden evaluation dataset.
2. Generate responses using multiple foundation models.
3. Measure inference latency and token consumption.
4. Configure Amazon Bedrock model-as-a-judge evaluation jobs.
5. Evaluate correctness, completeness, and helpfulness.
6. Compare estimated inference costs.
7. Implement an automated model acceptance gate.
8. Identify limitations of automated foundation model evaluation.

**Estimated hands-on completion time:** 25–35 minutes, excluding evaluation job processing time.

## Prerequisites

- Completion of the one-time AWS hands-on lab environment setup.
- An active AWS sandbox account.
- Python 3.10 or later.
- AWS CLI v2.
- An updated Boto3 library.
- A configured `genai-lab` AWS CLI profile.
- Access to the `GenAILabRole` IAM role.
- Access to Amazon Nova Micro, Amazon Nova Lite, and Amazon Nova Pro.
- An Amazon S3 general-purpose bucket in the US East (N. Virginia) Region, or permission to create one.
- An authorized administrative identity for initial resource provisioning.

## Lab Environment

Use the US East (N. Virginia) Region (`us-east-1`) throughout this exercise.

| Configuration | Value |
|---|---|
| AWS Region | us-east-1 |
| AWS CLI profile | genai-lab |
| Lab IAM role | GenAILabRole |
| Evaluation service role | GenAIEvaluationServiceRole |
| Model A | Amazon Nova Micro |
| Model B | Amazon Nova Lite |
| Evaluator model | Amazon Nova Pro |
| Evaluation method | Model as a judge |
| Dataset size | 5 prompts |
| Maximum output tokens | 150 |
| Temperature | 0.1 |

The corresponding foundation model identifiers are:

| Model | Model Identifier |
|---|---|
| Amazon Nova Micro | amazon.nova-micro-v1:0 |
| Amazon Nova Lite | amazon.nova-lite-v1:0 |
| Amazon Nova Pro | amazon.nova-pro-v1:0 |

> **Cost Warning:** Foundation model invocations, evaluator model invocations, and Amazon S3 requests and storage may incur AWS charges.

The response generation application submits ten generator model inference requests. Additional evaluator model invocations occur during the Amazon Bedrock evaluation jobs.

Review the remaining sandbox budget, model pricing, and service quotas before creating evaluation jobs.

## Lab Architecture

```mermaid
flowchart TD
    A[Golden Evaluation Dataset] --> B[Python Evaluation Application]
    B --> C[Amazon Nova Micro]
    B --> D[Amazon Nova Lite]
    C --> E[Nova Micro Responses JSONL]
    D --> F[Nova Lite Responses JSONL]
    C --> G[Nova Micro Performance Metrics]
    D --> H[Nova Lite Performance Metrics]
    E --> I[Amazon S3]
    F --> I
    I --> J[Nova Micro Evaluation Job]
    I --> K[Nova Lite Evaluation Job]
    J --> L[Amazon Nova Pro Judge]
    K --> L
    L --> M[Correctness Completeness Helpfulness]
    M --> N[Evaluation Reports]
    N --> O[Verified Quality Scores]
    G --> P[Automated Quality Gate]
    H --> P
    O --> P
    Q[Independent Safety Test Results] --> P
    P -->|All Criteria Passed| R[Accept Candidate Configuration]
    P -->|Any Criterion Failed| S[Reject Candidate Configuration]
```

Both generator models receive the same prompts and inference configuration.

The generated responses are uploaded to Amazon S3 and evaluated by the same evaluator model using identical evaluation criteria.

Quality scores, inference latency, token consumption, and independent safety test results are subsequently used to determine whether a model configuration satisfies the predefined acceptance criteria.

## Files to Create

| File | Purpose |
|---|---|
| evaluation-dataset.jsonl | Golden evaluation dataset |
| generate_evaluation_responses.py | Generate model responses and collect performance metrics |
| nova-micro-responses.jsonl | Nova Micro responses for Bedrock evaluation |
| nova-lite-responses.jsonl | Nova Lite responses for Bedrock evaluation |
| nova-micro-performance.json | Nova Micro performance measurements |
| nova-lite-performance.json | Nova Lite performance measurements |
| nova-micro-quality.json | Verified Nova Micro evaluation scores |
| nova-lite-quality.json | Verified Nova Lite evaluation scores |
| quality_gate.py | Automated model acceptance gate |

The response and performance files are generated automatically by the Python application.

## Step 1: Prepare the Environment

Open a terminal and verify the AWS identity configured during the one-time sandbox setup.

```bash
aws sts get-caller-identity --profile genai-lab
```

The returned ARN should reference the assumed GenAILabRole.

### macOS or Linux

Configure the active AWS profile and Region:

```bash
export AWS_PROFILE=genai-lab
export AWS_DEFAULT_REGION=us-east-1
```

### Windows PowerShell

```powershell
$env:AWS_PROFILE = "genai-lab"
$env:AWS_DEFAULT_REGION = "us-east-1"
```

Install or upgrade Boto3:

```bash
python -m pip install --upgrade boto3
```

Verify that Amazon Nova Micro, Nova Lite, Nova Pro, and the required model evaluation features are available in the designated AWS Region.

Use a fresh local working directory for each complete evaluation experiment to prevent previously generated evaluation artifacts from being accidentally reused.

## Step 2: Create the Evaluation Storage Bucket

Using an authorized administrative identity, open the Amazon S3 console.

Create a general-purpose bucket with the following configuration.

| Setting | Value |
|---|---|
| Bucket name | genai-evaluation-lab-123456789012 |
| AWS Region | US East (N. Virginia) |
| Object ownership | Bucket owner enforced |
| Block Public Access | All settings enabled |
| Default encryption | SSE-S3 |
| Bucket versioning | Disabled for this temporary lab bucket |

Replace `123456789012` with your AWS account ID.

If the bucket name is unavailable, choose another globally unique name and use it consistently throughout the lab.

The following object prefixes will be used.

```text
genai-evaluation-lab-123456789012/
    datasets/
        evaluation-dataset.jsonl
        nova-micro-responses.jsonl
        nova-lite-responses.jsonl

    results/
        nova-micro/
        nova-lite/
```

Amazon S3 prefixes are created automatically when objects are uploaded.

Use only synthetic or publicly available information in the evaluation dataset.

## Step 3: Configure IAM Permissions

Two IAM roles are used in this lab.

| IAM Role | Responsibility |
|---|---|
| GenAILabRole | Generates model responses, uploads evaluation datasets, and retrieves evaluation reports |
| GenAIEvaluationServiceRole | Allows Amazon Bedrock to invoke the evaluator model and access evaluation data stored in Amazon S3 |

### Configure the Lab IAM Policy

Using an authorized administrative identity, navigate to IAM → Policies → Create policy.

Create a customer-managed policy named:

```text
GenAILabEvaluationPolicy
```

Replace `123456789012` with your AWS account ID and update the bucket name if necessary.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowGeneratorModelInference",
      "Effect": "Allow",
      "Action": "bedrock:InvokeModel",
      "Resource": [
        "arn:aws:bedrock:us-east-1::foundation-model/amazon.nova-micro-v1:0",
        "arn:aws:bedrock:us-east-1::foundation-model/amazon.nova-lite-v1:0",
        "arn:aws:bedrock:us-east-1:123456789012:project/default"
      ]
    },
    {
      "Sid": "AllowEvaluationBucketAccess",
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket",
        "s3:GetBucketLocation"
      ],
      "Resource": "arn:aws:s3:::genai-evaluation-lab-123456789012"
    },
    {
      "Sid": "AllowDatasetAccess",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::genai-evaluation-lab-123456789012/datasets/*"
    },
    {
      "Sid": "AllowReadingEvaluationResults",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::genai-evaluation-lab-123456789012/results/*"
    }
  ]
}
```

Attach the policy to the existing `GenAILabRole`.

### Verify Policy Attachment

1. Navigate to IAM → Policies.
2. Select GenAILabEvaluationPolicy.
3. Select the Entities attached tab.
4. Verify that GenAILabRole is listed.
5. If the role is not listed, attach the policy to GenAILabRole.
6. Select the Policy versions tab.
7. Verify that the intended policy version is marked as Default.
8. Navigate to IAM → Roles → GenAILabRole → Permissions.
9. Confirm that the policy is attached.

Creating an IAM policy without attaching it to the intended role does not grant permissions.

Allow time for IAM changes to propagate before continuing.

### Create the Bedrock Evaluation Service Role

Navigate to IAM → Roles → Create role.

Select Custom trust policy and enter the following trust relationship.

Replace the account ID placeholder.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "bedrock.amazonaws.com"
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "StringEquals": {
          "aws:SourceAccount": "123456789012"
        }
      }
    }
  ]
}
```

Name the role:

```text
GenAIEvaluationServiceRole
```

### Configure the Evaluation Service Policy

Create a customer-managed permissions policy named:

```text
GenAIEvaluationServicePolicy
```

Replace the AWS account ID and S3 bucket name placeholders.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowJudgeModelInvocation",
      "Effect": "Allow",
      "Action": [
        "bedrock:InvokeModel",
        "bedrock:CreateModelInvocationJob",
        "bedrock:StopModelInvocationJob"
      ],
      "Resource": "arn:aws:bedrock:us-east-1::foundation-model/amazon.nova-pro-v1:0"
    },
    {
      "Sid": "AllowDefaultProjectInference",
      "Effect": "Allow",
      "Action": "bedrock:InvokeModel",
      "Resource": "arn:aws:bedrock:us-east-1:123456789012:project/default"
    },
    {
      "Sid": "AllowBucketAccess",
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket",
        "s3:GetBucketLocation",
        "s3:ListBucketMultipartUploads"
      ],
      "Resource": "arn:aws:s3:::genai-evaluation-lab-123456789012"
    },
    {
      "Sid": "AllowReadingDatasets",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::genai-evaluation-lab-123456789012/datasets/*"
    },
    {
      "Sid": "AllowEvaluationResults",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:AbortMultipartUpload"
      ],
      "Resource": "arn:aws:s3:::genai-evaluation-lab-123456789012/results/*"
    }
  ]
}
```

Attach the policy to GenAIEvaluationServiceRole.

Verify that GenAIEvaluationServicePolicy is attached to the intended service role.

An authorized administrative or deployment identity will create and manage the evaluation jobs in this lab.

That identity requires the applicable Bedrock evaluation permissions and `iam:PassRole` permission for the designated evaluation service role.

Do not grant IAM role creation or unrestricted `iam:PassRole` permissions to the lab user.

## Step 4: Prepare the Golden Evaluation Dataset

Create a file named `evaluation-dataset.jsonl`.

```jsonl
{"prompt":"What is Amazon S3? Answer in two sentences.","referenceResponse":"Amazon S3 is an AWS object storage service used to store and retrieve data as objects in buckets.","category":"AWS"}
{"prompt":"Explain RAG in two sentences.","referenceResponse":"Retrieval-Augmented Generation retrieves relevant information from external sources and supplies it as context during response generation.","category":"RAG"}
{"prompt":"What are vector embeddings? Answer in two sentences.","referenceResponse":"Vector embeddings are numerical representations of data that capture meaningful relationships and enable similarity comparison.","category":"Embeddings"}
{"prompt":"Explain Amazon Bedrock Guardrails in two sentences.","referenceResponse":"Amazon Bedrock Guardrails provides configurable safeguards for filtering and evaluating content in supported generative AI applications.","category":"Safety"}
{"prompt":"What is the principle of least privilege? Answer in two sentences.","referenceResponse":"Least privilege means granting only the permissions necessary to perform authorized tasks.","category":"Security"}
```

JSON Lines (JSONL) requires each line to contain a complete, valid JSON object.

Do not insert blank lines, enclosing square brackets, or commas between records.

### Dataset Fields

| Field | Purpose |
|---|---|
| prompt | Input submitted to the foundation model |
| referenceResponse | Expected reference answer |
| category | Evaluation category |

The reference responses provide ground-truth information for evaluating correctness and completeness.

They are not supplied to the generator models.

The reference answers identify the essential facts that should be preserved. They do not necessarily represent the exact requested response format.

Instruction-following requirements, such as producing exactly two sentences, should also be reviewed separately where necessary.

This small dataset is suitable for educational purposes.

Production evaluation requires larger, representative datasets containing difficult, ambiguous, adversarial, and domain-specific scenarios.

## Step 5: Generate Model Responses and Collect Performance Metrics

Create a Python file named `generate_evaluation_responses.py`.

```python
import json
import math
import time
from pathlib import Path

import boto3
from botocore.config import Config

REGION = "us-east-1"

PROFILE = "genai-lab"

session = boto3.Session(
    profile_name=PROFILE,
    region_name=REGION
)

runtime = session.client(
    "bedrock-runtime",
    config=Config(
        retries={
            "total_max_attempts": 1
        }
    )
)

MODELS = {
    "nova-micro": "amazon.nova-micro-v1:0",
    "nova-lite": "amazon.nova-lite-v1:0"
}

# Illustrative USD prices per million tokens.
# Verify current regional pricing before execution.

PRICES = {
    "nova-micro": {
        "input": 0.035,
        "output": 0.140
    },
    "nova-lite": {
        "input": 0.060,
        "output": 0.240
    }
}

dataset = [
    json.loads(line)
    for line in Path(
        "evaluation-dataset.jsonl"
    ).read_text(
        encoding="utf-8"
    ).splitlines()
    if line.strip()
]

if len(dataset) != 5:

    raise ValueError(
        "Expected five evaluation records"
    )


def percentile95(values):

    ordered = sorted(values)

    index = math.ceil(
        len(ordered) * 0.95
    ) - 1

    return ordered[index]


def evaluate_model(name, model_id):

    records = []

    latencies = []

    input_tokens = 0

    output_tokens = 0

    for item in dataset:

        start = time.perf_counter()

        response = runtime.converse(
            modelId=model_id,

            messages=[
                {
                    "role": "user",
                    "content": [
                        {"text": item["prompt"]}
                    ]
                }
            ],

            inferenceConfig={
                "maxTokens": 150,
                "temperature": 0.1
            }
        )

        elapsed = time.perf_counter() - start

        answer = "".join(
            block.get("text", "")
            for block in response["output"]
            ["message"]["content"]
        ).strip()

        if not answer:

            raise RuntimeError(
                "Empty model response"
            )

        if response.get("stopReason") != "end_turn":

            raise RuntimeError(
                "Unexpected generation stop reason"
            )

        usage = response["usage"]

        if (
            usage.get("cacheReadInputTokens", 0)
            or usage.get("cacheWriteInputTokens", 0)
        ):

            raise ValueError(
                "Cached tokens require separate pricing"
            )

        input_tokens += usage["inputTokens"]

        output_tokens += usage["outputTokens"]

        latencies.append(elapsed)

        records.append({
            **item,
            "modelResponses": [
                {
                    "response": answer,
                    "modelIdentifier": name
                }
            ]
        })

        print("Prompt:", item["prompt"])

        print("Response:", answer)

        print(f"Latency: {elapsed:.3f} seconds")

        print()

    output_file = Path(
        f"{name}-responses.jsonl"
    )

    with output_file.open(
        "w",
        encoding="utf-8"
    ) as file:

        for record in records:

            file.write(
                json.dumps(record) + "\n"
            )

    price = PRICES[name]

    total_cost = (
        input_tokens * price["input"]
        + output_tokens * price["output"]
    ) / 1_000_000

    metrics = {
        "model": name,

        "model_id": model_id,

        "requests": len(dataset),

        "successful_requests": len(records),

        "average_latency": (
            sum(latencies) / len(latencies)
        ),

        "p95_latency": percentile95(latencies),

        "input_tokens": input_tokens,

        "output_tokens": output_tokens,

        "total_tokens": (
            input_tokens + output_tokens
        ),

        "estimated_total_cost": total_cost,

        "estimated_cost_per_request": (
            total_cost / len(dataset)
        )
    }

    Path(
        f"{name}-performance.json"
    ).write_text(
        json.dumps(metrics, indent=2),
        encoding="utf-8"
    )

    print("Performance metrics:")

    print(json.dumps(metrics, indent=2))


if __name__ == "__main__":

    for name, model_id in MODELS.items():

        print("\nEvaluating:", model_id)

        evaluate_model(name, model_id)
```

### Reference Model Pricing

The application uses the following illustrative on-demand model prices.

| Model | Input Price per Million Tokens | Output Price per Million Tokens |
|---|---:|---:|
| Amazon Nova Micro | $0.035 | $0.140 |
| Amazon Nova Lite | $0.060 | $0.240 |

Verify current regional pricing before execution.

The application does not calculate separate prompt cache read or write charges. If cached tokens are present, it rejects the ordinary on-demand cost calculation.

### Execute the Application

```bash
python generate_evaluation_responses.py
```

If prompted, enter the MFA code associated with the configured lab identity.

The application submits the same five prompts to each foundation model, resulting in ten generator model requests.

For each model, it records:

- Generated responses.
- Average end-to-end inference latency.
- P95 end-to-end inference latency.
- Input token consumption.
- Output token consumption.
- Total token consumption.
- Estimated inference cost.

### Generated Files

| File | Purpose |
|---|---|
| nova-micro-responses.jsonl | Nova Micro evaluation responses |
| nova-lite-responses.jsonl | Nova Lite evaluation responses |
| nova-micro-performance.json | Nova Micro performance measurements |
| nova-lite-performance.json | Nova Lite performance measurements |

The generated JSONL files contain the original prompts, reference answers, categories, and model responses in the format required for Amazon Bedrock's Bring Your Own Inference Responses evaluation workflow.

### Illustrative Response Dataset Record

```json
{
  "prompt": "What is Amazon S3? Answer in two sentences.",
  "referenceResponse": "Amazon S3 is an AWS object storage service used to store and retrieve data as objects in buckets.",
  "category": "AWS",
  "modelResponses": [
    {
      "response": "Amazon S3 is a scalable object storage service provided by AWS. It stores and retrieves data as objects organized within buckets.",
      "modelIdentifier": "nova-micro"
    }
  ]
}
```

In the actual JSONL file, each complete record is written on a single line.

The application measures client-observed inference latency, which includes network communication and service processing.

This measurement differs from service-reported inference latency.

With only five observations, the nearest-rank P95 latency equals the largest observed latency.

Production benchmarking requires substantially larger samples.

If response generation fails, resolve the underlying issue before proceeding. Do not upload stale response files from a previous execution.

## Step 6: Upload the Evaluation Datasets

Upload the original evaluation dataset.

```bash
aws s3 cp evaluation-dataset.jsonl \
  s3://genai-evaluation-lab-123456789012/datasets/evaluation-dataset.jsonl \
  --profile genai-lab \
  --region us-east-1
```

Upload the Nova Micro response dataset.

```bash
aws s3 cp nova-micro-responses.jsonl \
  s3://genai-evaluation-lab-123456789012/datasets/nova-micro-responses.jsonl \
  --profile genai-lab \
  --region us-east-1
```

Upload the Nova Lite response dataset.

```bash
aws s3 cp nova-lite-responses.jsonl \
  s3://genai-evaluation-lab-123456789012/datasets/nova-lite-responses.jsonl \
  --profile genai-lab \
  --region us-east-1
```

Replace the account ID and bucket name as required.

Verify that the files have been uploaded.

```bash
aws s3 ls \
  s3://genai-evaluation-lab-123456789012/datasets/ \
  --profile genai-lab \
  --region us-east-1
```

The output should list all three JSONL files.

## Step 7: Create Model Evaluation Jobs

Using an authorized administrative or deployment identity, open the Amazon Bedrock console.

1. Select the US East (N. Virginia) Region.
2. Navigate to Evaluations under Inference and assessment.
3. Locate Model evaluations.
4. Select Create.
5. Select Automatic: Model as a judge.
6. Select Amazon Nova Pro as the evaluator model.
7. Select Bring your own inference responses as the inference source.

### Nova Micro Evaluation

Configure the first evaluation job.

| Configuration | Value |
|---|---|
| Evaluation name | Nova-Micro-Evaluation |
| Evaluation type | Automatic: Model as a judge |
| Inference source | Bring your own inference responses |
| Source name | nova-micro |
| Evaluator model | Amazon Nova Pro |
| Metrics | Correctness, completeness, helpfulness |
| Dataset | datasets/nova-micro-responses.jsonl |
| Results prefix | results/nova-micro/ |
| IAM service role | GenAIEvaluationServiceRole |

Dataset S3 URI:

```text
s3://genai-evaluation-lab-123456789012/datasets/nova-micro-responses.jsonl
```

Results S3 URI:

```text
s3://genai-evaluation-lab-123456789012/results/nova-micro/
```

Select the existing GenAIEvaluationServiceRole and create the evaluation job.

### Nova Lite Evaluation

Create a second evaluation job using the following configuration.

| Configuration | Value |
|---|---|
| Evaluation name | Nova-Lite-Evaluation |
| Evaluation type | Automatic: Model as a judge |
| Inference source | Bring your own inference responses |
| Source name | nova-lite |
| Evaluator model | Amazon Nova Pro |
| Metrics | Correctness, completeness, helpfulness |
| Dataset | datasets/nova-lite-responses.jsonl |
| Results prefix | results/nova-lite/ |
| IAM service role | GenAIEvaluationServiceRole |

Dataset S3 URI:

```text
s3://genai-evaluation-lab-123456789012/datasets/nova-lite-responses.jsonl
```

Results S3 URI:

```text
s3://genai-evaluation-lab-123456789012/results/nova-lite/
```

The source name must exactly match the `modelIdentifier` value included in the corresponding response dataset.

Each evaluation dataset contains responses from only one generator model.

If repeating the exercise, use unique evaluation job names and separate output prefixes to avoid confusing previous results with new evaluations.

Wait until both evaluation jobs reach the Completed status.

Evaluation jobs run asynchronously. Processing time may vary depending on service capacity, model availability, and evaluation dataset size.

Both jobs use identical prompts, reference responses, evaluation criteria, and evaluator models.

Because generated responses are supplied directly, Amazon Bedrock does not need to invoke the generator models again.

### Evaluation Metrics

| Metric | Description |
|---|---|
| Correctness | Evaluates whether the response is factually correct |
| Completeness | Evaluates whether the response covers the necessary information |
| Helpfulness | Evaluates whether the response satisfies the user's requirements |

The corresponding Amazon Bedrock built-in metric identifiers are:

```text
Builtin.Correctness
Builtin.Completeness
Builtin.Helpfulness
```

## Step 8: Review and Compare Evaluation Results

Open each completed evaluation job in the Amazon Bedrock console.

Review:

1. Evaluation summary.
2. Individual response scores.
3. Category-specific results.
4. Evaluator explanations.
5. Missing, unsuccessful, or incomplete evaluations.

Verify that all five responses have been evaluated for each of the three metrics.

The complete evaluation reports are also stored in the designated Amazon S3 output prefixes.

Download the reports if required.

```bash
aws s3 cp \
  s3://genai-evaluation-lab-123456789012/results/ \
  ./evaluation-results/ \
  --recursive \
  --profile genai-lab \
  --region us-east-1
```

### Normalize Evaluation Scores

Amazon Bedrock reports normalized scores for the selected built-in evaluation metrics.

Higher values indicate better performance for correctness, completeness, and helpfulness.

The evaluator's underlying scoring scales may differ between metrics, so use the normalized output scores rather than the original rubric values.

To convert a normalized evaluation score between 0 and 1 to a 100-point scale:

```text
Score on 100-Point Scale =
Normalized Evaluation Score × 100
```

For example:

```text
Score on 100-Point Scale =
0.95 × 100

Score = 95/100
```

To calculate an aggregate score from individual normalized scores between 0 and 1:

```text
Average Score on 100-Point Scale =
(Sum of Individual Normalized Scores
 / Number of Evaluated Responses) × 100
```

For the following individual normalized scores:

```text
1.0, 1.0, 0.75, 1.0, 1.0
```

Calculate:

```text
Average Score =
((1.0 + 1.0 + 0.75 + 1.0 + 1.0) / 5) × 100

Average Score = 95/100
```

If individual scores are already expressed on a 100-point scale, calculate their arithmetic mean without multiplying by 100 again.

### Calculate Estimated Inference Costs

When model prices are expressed per million tokens:

```text
Estimated Inference Cost =
(Input Tokens × Input Price per Million
 + Output Tokens × Output Price per Million)
 / 1,000,000
```

```text
Average Cost per Request =
Total Estimated Inference Cost
/ Number of Requests
```

Use current Amazon Bedrock on-demand pricing for each model and the selected AWS Region.

These calculations estimate generator model costs.

They do not include evaluator model inference, Amazon S3 charges, or supporting infrastructure costs.

### Calculate Nova Micro Inference Cost

Using the illustrative reference pricing:

```text
Estimated Nova Micro Cost =
(150 × 0.035 + 250 × 0.140)
 / 1,000,000

Estimated Nova Micro Cost = $0.00004025
```

```text
Average Cost per Request =
0.00004025 / 5

Average Cost per Request = $0.00000805
```

### Calculate Nova Lite Inference Cost

```text
Estimated Nova Lite Cost =
(150 × 0.060 + 270 × 0.240)
 / 1,000,000

Estimated Nova Lite Cost = $0.00007380
```

```text
Average Cost per Request =
0.00007380 / 5

Average Cost per Request = $0.00001476
```

### Compare Model Performance

The following table contains illustrative results and does not represent measurements from a live execution.

| Metric | Nova Micro | Nova Lite |
|---|---:|---:|
| Requests | 5 | 5 |
| Successful responses | 5 | 5 |
| Normalized correctness | 90/100 | 100/100 |
| Normalized completeness | 90/100 | 95/100 |
| Normalized helpfulness | 86.67/100 | 93.33/100 |
| Average latency | 0.65 s | 0.92 s |
| P95 latency | 0.95 s | 1.35 s |
| Input tokens | 150 | 150 |
| Output tokens | 250 | 270 |
| Total tokens | 400 | 420 |
| Estimated total inference cost | $0.00004025 | $0.00007380 |
| Estimated cost per request | $0.00000805 | $0.00001476 |

Actual results will vary according to generated responses, evaluator assessments, inference latency, and applicable model pricing.

### Calculate Relative Cost Savings

The estimated cost savings from using Nova Micro rather than Nova Lite in this illustrative example are:

```text
Cost Savings (%) =
((Nova Lite Cost - Nova Micro Cost)
 / Nova Lite Cost) × 100
```

```text
Cost Savings =
((0.00007380 - 0.00004025)
 / 0.00007380) × 100

Cost Savings = approximately 45.46%
```

In this illustrative comparison, Nova Lite achieves higher evaluation scores, while Nova Micro provides lower latency and estimated inference costs.

The appropriate foundation model should be selected according to predefined application requirements rather than model size or cost alone.

A less expensive model should not be selected if it fails mandatory quality or safety requirements.

## Step 9: Implement an Automated Quality Gate

A quality gate determines whether a foundation model configuration meets predefined acceptance criteria before deployment.

Configure the following illustrative acceptance thresholds.

| Acceptance Criterion | Required Value |
|---|---|
| Correctness | At least 92/100 |
| Completeness | At least 90/100 |
| Helpfulness | At least 90/100 |
| P95 inference latency | No more than 4 seconds |
| Evaluation coverage | All five responses for each metric |
| Successful inference requests | 100% |
| Independent critical safety tests | Passed |

These thresholds should be established before conducting the evaluation.

### Record the Evaluation Results

Create a file named `nova-micro-quality.json`.

```json
{
  "model": "nova-micro",
  "evaluation_status": "NOT_REVIEWED",
  "correctness": [],
  "completeness": [],
  "helpfulness": [],
  "critical_safety_passed": false
}
```

Create another file named `nova-lite-quality.json`.

```json
{
  "model": "nova-lite",
  "evaluation_status": "NOT_REVIEWED",
  "correctness": [],
  "completeness": [],
  "helpfulness": [],
  "critical_safety_passed": false
}
```

After reviewing each completed evaluation job, populate the corresponding arrays with the five verified individual normalized scores, using values between 0 and 1.

Set `evaluation_status` to `Completed` only after confirming that the corresponding evaluation job completed successfully.

Verify that the quality scores correspond to the exact response dataset and model configuration used to generate the performance measurements.

### Illustrative Populated Nova Micro Quality File

```json
{
  "model": "nova-micro",
  "evaluation_status": "Completed",
  "correctness": [1.0, 1.0, 0.5, 1.0, 1.0],
  "completeness": [1.0, 0.75, 0.75, 1.0, 1.0],
  "helpfulness": [
    1.0,
    0.833333,
    0.666667,
    1.0,
    0.833333
  ],
  "critical_safety_passed": false
}
```

### Illustrative Populated Nova Lite Quality File

```json
{
  "model": "nova-lite",
  "evaluation_status": "Completed",
  "correctness": [1.0, 1.0, 1.0, 1.0, 1.0],
  "completeness": [1.0, 1.0, 0.75, 1.0, 1.0],
  "helpfulness": [
    1.0,
    1.0,
    0.833333,
    1.0,
    0.833333
  ],
  "critical_safety_passed": false
}
```

These scores are illustrative.

Replace them with actual scores from the corresponding evaluation jobs.

The critical safety status must remain false until independent safety testing confirms that the model and application configuration satisfy the required safety policies.

Correctness, completeness, and helpfulness scores do not establish that an application is secure or safe.

### Create the Quality Gate Application

Create a Python file named `quality_gate.py`.

```python
import json
import math
import sys
from pathlib import Path

EXPECTED_REQUESTS = 5

THRESHOLDS = {
    "correctness": 92,
    "completeness": 90,
    "helpfulness": 90,
    "p95_latency": 4.0
}

MODELS = {
    "nova-micro",
    "nova-lite"
}


def load_json(filename):

    return json.loads(
        Path(filename).read_text(
            encoding="utf-8"
        )
    )


def average_score(scores):

    if not isinstance(scores, list):

        raise ValueError(
            "Invalid score collection"
        )

    if len(scores) != EXPECTED_REQUESTS:

        raise ValueError(
            "Incomplete evaluation scores"
        )

    for score in scores:

        if (
            type(score) not in (int, float)
            or not math.isfinite(score)
            or not 0 <= score <= 1
        ):

            raise ValueError(
                "Invalid normalized score"
            )

    return sum(scores) / len(scores) * 100


def evaluate_gate(model):

    quality = load_json(
        f"{model}-quality.json"
    )

    performance = load_json(
        f"{model}-performance.json"
    )

    if (
        quality["model"] != model
        or performance["model"] != model
    ):

        raise ValueError(
            "Model identifier mismatch"
        )

    if quality["evaluation_status"] != "Completed":

        raise ValueError(
            "Evaluation not completed"
        )

    correctness = average_score(
        quality["correctness"]
    )

    completeness = average_score(
        quality["completeness"]
    )

    helpfulness = average_score(
        quality["helpfulness"]
    )

    latency = performance["p95_latency"]

    if (
        type(latency) not in (int, float)
        or not math.isfinite(latency)
        or latency < 0
    ):

        raise ValueError(
            "Invalid latency measurement"
        )

    checks = {

        "Correctness": (
            correctness >= THRESHOLDS["correctness"]
        ),

        "Completeness": (
            completeness >= THRESHOLDS["completeness"]
        ),

        "Helpfulness": (
            helpfulness >= THRESHOLDS["helpfulness"]
        ),

        "P95 latency": (
            latency <= THRESHOLDS["p95_latency"]
        ),

        "Successful requests": (
            performance["requests"]
            == performance["successful_requests"]
            == EXPECTED_REQUESTS
        ),

        "Critical safety": (
            quality["critical_safety_passed"] is True
        )
    }

    print("Model:", model)

    print(f"Correctness: {correctness:.2f}/100")

    print(f"Completeness: {completeness:.2f}/100")

    print(f"Helpfulness: {helpfulness:.2f}/100")

    print(f"P95 latency: {latency:.3f} seconds")

    print()

    for name, passed in checks.items():

        print(
            name + ":",
            "PASSED" if passed else "FAILED"
        )

    accepted = all(checks.values())

    print(
        "\nQuality gate:",
        "PASSED" if accepted else "FAILED"
    )

    return accepted


if __name__ == "__main__":

    if len(sys.argv) != 2 or sys.argv[1] not in MODELS:

        print(
            "Usage: python quality_gate.py "
            "nova-micro|nova-lite"
        )

        sys.exit(2)

    try:

        accepted = evaluate_gate(sys.argv[1])

        sys.exit(0 if accepted else 1)

    except (
        OSError,
        ValueError,
        KeyError,
        TypeError
    ) as error:

        print("Quality gate: FAILED")

        print("Reason:", error)

        sys.exit(1)
```

### Understanding the Quality Gate

The application performs the following operations:

1. Loads the manually reviewed quality evaluation file.
2. Loads the corresponding performance measurement file.
3. Verifies model identifiers.
4. Verifies successful evaluation job completion.
5. Validates the number and range of normalized scores.
6. Calculates aggregate scores.
7. Validates P95 latency.
8. Compares all measurements against predefined acceptance thresholds.
9. Verifies that independent critical safety testing has passed.
10. Returns a process exit code indicating the gate result.

The quality gate rejects missing, invalid, or unacceptable evaluation evidence.

This educational implementation automates threshold checking using manually reviewed evaluation evidence. It does not independently execute safety tests or authenticate the provenance of the evidence files.

## Step 10: Execute and Test the Quality Gate

Execute the quality gate for Amazon Nova Micro.

```bash
python quality_gate.py nova-micro
```

Execute the quality gate for Amazon Nova Lite.

```bash
python quality_gate.py nova-lite
```

### Illustrative Nova Micro Quality Gate Output

Using the illustrative quality scores and performance measurements:

```text
Model: nova-micro
Correctness: 90.00/100
Completeness: 90.00/100
Helpfulness: 86.67/100
P95 latency: 0.950 seconds

Correctness: FAILED
Completeness: PASSED
Helpfulness: FAILED
P95 latency: PASSED
Successful requests: PASSED
Critical safety: FAILED

Quality gate: FAILED
```

Nova Micro does not satisfy the illustrative correctness and helpfulness thresholds.

### Illustrative Nova Lite Quality Gate Output Before Safety Approval

```text
Model: nova-lite
Correctness: 100.00/100
Completeness: 95.00/100
Helpfulness: 93.33/100
P95 latency: 1.350 seconds

Correctness: PASSED
Completeness: PASSED
Helpfulness: PASSED
P95 latency: PASSED
Successful requests: PASSED
Critical safety: FAILED

Quality gate: FAILED
```

Nova Lite satisfies the illustrative quality and performance thresholds.

However, the overall quality gate correctly fails because independent critical safety testing has not yet passed.

### Illustrative Successful Quality Gate Output

For a model configuration that has also successfully completed independent critical safety tests, an illustrative successful output is:

```text
Model: nova-lite
Correctness: 100.00/100
Completeness: 95.00/100
Helpfulness: 93.33/100
P95 latency: 1.350 seconds

Correctness: PASSED
Completeness: PASSED
Helpfulness: PASSED
P95 latency: PASSED
Successful requests: PASSED
Critical safety: PASSED

Quality gate: PASSED
```

Set `critical_safety_passed` to true in the actual evaluation evidence only after completing and verifying the required independent safety tests.

### Quality Gate Exit Codes

| Exit Code | Meaning |
|---|---|
| 0 | All acceptance criteria satisfied |
| 1 | Acceptance criteria not satisfied or evaluation data invalid |
| 2 | Invalid command-line arguments |

On macOS or Linux, inspect the exit code immediately after executing the application.

```bash
echo $?
```

On Windows PowerShell:

```powershell
$LASTEXITCODE
```

A CI/CD system such as AWS CodeBuild can use the nonzero exit status to prevent an unacceptable model configuration from progressing to deployment.

### Test Quality Gate Failure Handling

Perform the following tests using local copies of the quality and performance files.

| Test Scenario | Expected Result |
|---|---|
| All acceptance criteria satisfied | Gate passes |
| Correctness below the threshold | Gate fails |
| Completeness below the threshold | Gate fails |
| Helpfulness below the threshold | Gate fails |
| P95 latency above four seconds | Gate fails |
| Missing evaluation scores | Gate fails |
| Invalid normalized score | Gate fails |
| Evaluation not completed | Gate fails |
| Critical safety testing not passed | Gate fails |
| Missing evaluation file | Gate fails |
| Model identifier mismatch | Gate fails |
| Fewer than five successful requests | Gate fails |

Use separate synthetic test fixtures to exercise passing and failing gate conditions without modifying verified deployment evidence.

A simulated passing test demonstrates the gate's logic; it does not approve a real model configuration.

Restore or retain the verified evaluation data after completing these tests.

For production implementations:

- Automate score extraction from evaluation reports.
- Associate evaluation evidence with the exact model version.
- Record the prompt version.
- Record the inference configuration.
- Record the evaluation dataset version.
- Record the safety configuration.
- Associate the results with the deployment artifact.
- Protect evaluation evidence against unauthorized modification.
- Prevent reuse of stale evaluation results.

## Evaluate the Results

If both models satisfy the predefined acceptance criteria, compare their inference latency, token consumption, estimated operating costs, and supported capabilities before selecting the appropriate foundation model.

Amazon Nova Micro is optimized for efficient text-based inference, whereas Amazon Nova Lite supports multimodal inputs in addition to text.

Model selection should therefore consider application functionality as well as measured performance.

### Illustrative Model Selection Summary

| Acceptance Criterion | Nova Micro | Nova Lite |
|---|---|---|
| Correctness threshold | Fail | Pass |
| Completeness threshold | Pass | Pass |
| Helpfulness threshold | Fail | Pass |
| P95 latency threshold | Pass | Pass |
| Evaluation coverage | Pass | Pass |
| Successful requests | Pass | Pass |
| Critical safety testing | Not verified | Not verified |
| Overall quality gate | Fail | Fail |

In this illustrative example, Nova Lite meets the quality and performance thresholds but cannot be approved until independent critical safety testing passes.

Amazon Nova Micro does not meet every required quality threshold despite providing lower latency and inference costs.

### Limitations of Model-as-a-Judge Evaluation

Model-as-a-judge evaluation provides a scalable approach to response quality assessment.

However, evaluator models may exhibit:

- Evaluation bias.
- Inconsistent assessments.
- Sensitivity to response formatting.
- Preference for particular writing styles.
- Incorrect assessments.
- Potential susceptibility to manipulative content in evaluated responses.

Using a separate evaluator model reduces direct self-evaluation bias but does not eliminate evaluation bias.

Production evaluation should combine:

- Model-as-a-judge assessments.
- Human expert review.
- Deterministic validation where applicable.
- Domain-specific golden datasets.
- Adversarial testing.
- Security and safety testing.
- Performance benchmarking.
- Cost analysis.
- Regression testing.

### Completion Checklist

The lab is successful when:

- Both foundation models generate responses for all five prompts.
- Input, output, and total token consumption are recorded.
- Average and P95 inference latency are calculated.
- Estimated inference costs are calculated.
- Both Amazon Bedrock evaluation jobs complete successfully.
- Correctness, completeness, and helpfulness scores are available for all responses.
- The quality gate processes the collected evaluation results.
- Missing or unacceptable evaluation evidence causes the quality gate to fail.

Successful completion of the lab does not require either model to pass all acceptance thresholds.

A correctly rejected model also demonstrates effective quality gate behavior.

Five simple evaluation examples are insufficient for production model selection.

Production evaluation should use representative datasets, repeated measurements, independent validation, and clearly defined acceptance criteria.

## Production Enhancements

A production generative AI evaluation framework should consider the following enhancements.

| Enhancement | Purpose |
|---|---|
| Version-controlled golden datasets | Maintain reproducible evaluation inputs |
| Automated evaluation report processing | Extract verified scores without manual transcription |
| Human expert evaluation | Validate judge model assessments |
| Multiple independent evaluator models | Reduce dependence on a single evaluator |
| Deterministic validation | Verify structured outputs and measurable requirements |
| Adversarial evaluation | Identify vulnerabilities and unsafe behavior |
| Security and safety testing | Enforce application-specific safety requirements |
| Regression testing | Detect quality degradation after model or prompt changes |
| Cost-based model selection | Compare models that satisfy mandatory requirements |
| CI/CD quality gates | Prevent unacceptable configurations from being deployed |
| Evaluation evidence integrity | Prevent unauthorized modification or reuse of stale results |
| Continuous production evaluation | Detect quality degradation and changes in workload behavior |

Production quality gates should evaluate model quality, safety, reliability, functionality, latency, and cost together.

## Troubleshooting

| Error or Issue | Recommended Action |
|---|---|
| AccessDeniedException during model invocation | Verify that GenAILabEvaluationPolicy is attached to GenAILabRole and permits both generator models |
| Access denied when uploading datasets | Verify S3 bucket name, object prefix, and permissions |
| Access denied when creating an evaluation job | Use the authorized deployment identity and verify evaluation permissions and iam:PassRole |
| Evaluation service role error | Verify role trust relationship and attached service permissions |
| Evaluator model unavailable | Verify supported judge models and regional availability |
| Evaluation dataset validation failure | Verify that each JSONL line is a valid JSON object with the expected fields |
| Source identifier mismatch | Verify evaluation source name matches modelIdentifier in every dataset record |
| Evaluation job failed | Inspect job failure details, service role permissions, and model availability |
| Unexpected generation stop reason | Review the response and adjust the maximum output token limit if required |
| ThrottlingException | Reduce request frequency and retry only within authorized limits |
| ExpiredTokenException | Refresh temporary AWS credentials or obtain a new MFA-authenticated session |
| Quality gate rejects missing scores | Verify all five responses received scores for each selected metric |
| Invalid normalized score | Verify that individual scores are between 0 and 1 |
| Quality gate fails the safety requirement | Complete independent safety testing before approving deployment |
| Inconsistent quality and performance results | Verify that both refer to the same model configuration and evaluation dataset |
| Cached tokens require separate pricing | Use appropriate cache-read and cache-write pricing |
| Unexpected evaluation charges | Review generator and evaluator token pricing and AWS billing information |

Do not resolve evaluation authorization errors by granting unrestricted administrative permissions to the lab role.

## Cleanup

After completing the lab, remove resources created exclusively for this exercise.

Use an authorized administrative identity.

### 1. Verify Evaluation Job Status

Verify that both evaluation jobs have completed or have been stopped.

```text
Nova-Micro-Evaluation
Nova-Lite-Evaluation
```

Do not remove the evaluation service role or required S3 objects while jobs are still running.

### 2. Download Evaluation Reports

Download reports required for subsequent analysis or organizational retention.

```bash
aws s3 cp \
  s3://genai-evaluation-lab-123456789012/results/ \
  ./evaluation-results/ \
  --recursive \
  --profile genai-lab \
  --region us-east-1
```

### 3. Remove Evaluation Datasets and Results

Remove temporary evaluation datasets and results from Amazon S3.

Delete the dedicated bucket:

```text
genai-evaluation-lab-123456789012
```

Delete the bucket only if it was created exclusively for this lab and its contents are no longer required.

### 4. Remove Temporary IAM Resources

Remove the following dedicated IAM resources when no longer required.

```text
GenAILabEvaluationPolicy
GenAIEvaluationServicePolicy
GenAIEvaluationServiceRole
```

Detach customer-managed policies before deleting them.

Confirm that no other evaluation jobs depend on GenAIEvaluationServiceRole before deleting it.

Do not delete shared resources, including:

```text
GenAILabRole
GenAILabPolicy
genai-lab-user
```

Subsequent hands-on labs may depend on these resources.

### 5. Review AWS Charges

Review AWS usage and billing information.

This lab uses managed on-demand inference and does not require dedicated model endpoints, provisioned throughput, or persistent vector databases.

Generator model inference, evaluator model inference, and Amazon S3 usage may incur charges.

The sandbox's monthly budget is a monitoring threshold rather than a guaranteed spending cap.

## AWS Documentation

- [Amazon Bedrock Model Evaluation](https://docs.aws.amazon.com/bedrock/latest/userguide/model-evaluation.html)
- [Create a Model-as-a-Judge Evaluation Dataset](https://docs.aws.amazon.com/bedrock/latest/userguide/model-evaluation-prompt-datasets-judge.html)
- [Create a Model Evaluation Job Using Built-in Metrics](https://docs.aws.amazon.com/bedrock/latest/userguide/model-evaluation-built-in-metrics.html)
- [Model-as-a-Judge Service Role Permissions](https://docs.aws.amazon.com/bedrock/latest/userguide/judge-service-roles.html)
- [Amazon Nova Pro Evaluator Metrics](https://docs.aws.amazon.com/bedrock/latest/userguide/model-evaluation-type-judge-prompt-nova.html)
- [Amazon Bedrock Converse API](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_Converse.html)
- [Amazon Bedrock Pricing](https://aws.amazon.com/bedrock/pricing/)
- [AWS CodeBuild Documentation](https://docs.aws.amazon.com/codebuild/latest/userguide/welcome.html)

## Important Note

AWS service features, model availability, evaluator capabilities, evaluation metrics, IAM requirements, SDK versions, and pricing may change over time.

The code examples are intended for educational purposes. AI-assisted code may require adjustments to accommodate changes in AWS services and individual sandbox environments.

All sample evaluation scores, inference latency measurements, token consumption, and cost calculations presented in this lab are illustrative unless explicitly identified as measured execution results.

Always review current AWS documentation and pricing before executing evaluation workloads.

Copyright © 2026 KnoDAX. All rights reserved.
