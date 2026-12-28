# Lab 3.14: Comparing Foundation Models

**Book:** Mastering AWS Certified Generative AI Developer – Professional (AIP-C01)  
**Author:** SK Singh  
**Publisher:** KnoDAX

## Overview

This hands-on lab compares Amazon Nova Micro and Amazon Nova Lite using identical text classification prompts. Learners evaluate classification accuracy, inference latency, token consumption, and estimated inference costs to understand the trade-offs involved in foundation model selection.

## Learning Objectives

By completing this lab, you will learn how to:

- Invoke multiple foundation models using Amazon Bedrock.
- Evaluate foundation models using identical prompts and inference parameters.
- Calculate classification accuracy.
- Measure and compare average inference latency.
- Analyze input, output, and total token consumption.
- Estimate model inference costs.
- Understand the trade-offs between model capabilities, performance, and cost.

## Prerequisites

- An active AWS sandbox account.
- Python 3.10 or later.
- AWS CLI v2.
- Completion of the one-time AWS hands-on lab environment setup described in the book.
- Completion of Lab 1.11: Invoking Your First Foundation Model, or an equivalent environment configuration.
- Boto3 library.
- Appropriate IAM permissions to invoke both foundation models.
- Internet connectivity to AWS service endpoints.
- Access to Amazon Nova Micro and Amazon Nova Lite in the US East (N. Virginia) Region.

**Estimated completion time:** 15–20 minutes.

**Cost consideration:** Model invocations may incur AWS charges. The application performs three inference requests per model, for a total of six inference requests per successful execution, excluding any retries.

## Lab Environment

| Component | Configuration |
|---|---|
| AWS Service | Amazon Bedrock |
| Foundation Model 1 | Amazon Nova Micro |
| Foundation Model 2 | Amazon Nova Lite |
| Nova Micro Model ID | amazon.nova-micro-v1:0 |
| Nova Lite Model ID | amazon.nova-lite-v1:0 |
| AWS Region | us-east-1 |
| API | Converse API |
| Programming Language | Python |
| SDK | Boto3 |
| IAM Role | GenAILabRole |
| IAM Policy | GenAILabPolicy |
| AWS CLI Profile | genai-lab |
| Evaluation Task | Sentiment Classification |

## Lab Architecture

```mermaid
flowchart TD
    A[Python Model Comparison Application]
    B[Identical Classification Prompts]
    C[Amazon Bedrock Runtime]
    D[Amazon Nova Micro]
    E[Amazon Nova Lite]
    F[Evaluation and Comparison]
    G[Classification Accuracy]
    H[Average Inference Latency]
    I[Token Consumption]
    J[Estimated Inference Costs]

    B --> A
    A --> C
    C --> D
    C --> E
    D --> F
    E --> F
    F --> G
    F --> H
    F --> I
    F --> J
```

The Python application submits identical classification prompts to Amazon Nova Micro and Amazon Nova Lite through Amazon Bedrock Runtime.

The application compares the generated classifications against predefined expected labels and collects inference latency and token consumption metrics. These metrics provide a consistent basis for comparing the selected foundation models and subsequently estimating inference costs.

## Step 1: Prepare the Environment and Configure IAM Permissions

The one-time AWS lab environment setup grants permissions to invoke Amazon Nova Micro. This exercise also requires permission to invoke Amazon Nova Lite.

### 1.1 Update the Lab IAM Permissions Policy

Using an authorized administrative identity:

1. Sign in to the AWS Management Console.
2. Open the IAM console.
3. Navigate to Policies.
4. Search for and select `GenAILabPolicy`.
5. Select Edit and open the JSON editor.
6. Update the policy to include both Amazon Nova Micro and Amazon Nova Lite.

The following JSON represents the updated starter policy, including the permissions required for this exercise.

Replace `123456789012` with your AWS account ID.

If additional permissions have been configured for earlier labs, retain those permissions and add the Amazon Nova Lite foundation model ARN to the existing inference permissions.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowModelDiscovery",
      "Effect": "Allow",
      "Action": [
        "bedrock:ListFoundationModels",
        "bedrock:GetFoundationModel"
      ],
      "Resource": "*"
    },
    {
      "Sid": "AllowNovaModelInference",
      "Effect": "Allow",
      "Action": "bedrock:InvokeModel",
      "Resource": [
        "arn:aws:bedrock:us-east-1::foundation-model/amazon.nova-micro-v1:0",
        "arn:aws:bedrock:us-east-1::foundation-model/amazon.nova-lite-v1:0",
        "arn:aws:bedrock:us-east-1:123456789012:project/default"
      ]
    }
  ]
}
```

Complete the following activities:

1. Save the updated policy.
2. Select the Entities attached tab and verify that `GenAILabRole` appears as an attached entity of type Role.
3. Select the Policy versions tab and verify that the updated policy version is marked as Default.
4. Allow a short time for IAM changes to propagate.

The updated policy permits model discovery and non-streaming inference against both selected foundation models and the account's default Bedrock project.

**Important:** Do not remove permissions required by other hands-on labs when updating the shared IAM policy.

### 1.2 Configure the Active AWS Profile

Open a terminal or command prompt.

On macOS or Linux:

```bash
export AWS_PROFILE=genai-lab
```

On Windows PowerShell:

```powershell
$env:AWS_PROFILE = "genai-lab"
```

Verify the configured lab identity:

```bash
aws sts get-caller-identity --profile genai-lab
```

Enter the MFA code when prompted.

Verify that the returned ARN references the assumed `GenAILabRole`.

Readers using AWS IAM Identity Center or another approved credential provider may substitute their authorized profile for `genai-lab` throughout this exercise.

### 1.3 Verify Foundation Model Availability

Execute the following commands to retrieve metadata for both foundation models.

Amazon Nova Micro:

```bash
aws bedrock get-foundation-model --model-identifier amazon.nova-micro-v1:0 --region us-east-1 --profile genai-lab
```

Amazon Nova Lite:

```bash
aws bedrock get-foundation-model --model-identifier amazon.nova-lite-v1:0 --region us-east-1 --profile genai-lab
```

Both commands should return model metadata without errors.

These operations verify model discovery permissions and do not perform model inference or independently verify inference authorization.

### 1.4 Prepare the Python Environment

If you created a Python virtual environment during an earlier lab, activate that environment. Otherwise, create a new virtual environment.

On macOS or Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

On Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Install or upgrade Boto3:

```bash
python -m pip install --upgrade boto3
```

Verify the installation:

```bash
python -c "import boto3; print(boto3.__version__)"
```

Use temporary AWS credentials or an approved credential provider. Do not embed AWS credentials in the application or commit them to GitHub.

## Step 2: Create the Comparison Application

Create a Python file named:

```text
compare_models.py
```

Add the following Python code:

```python
import boto3
from botocore.exceptions import BotoCoreError, ClientError

models = [
    "amazon.nova-micro-v1:0",
    "amazon.nova-lite-v1:0"
]

tests = [
    ("The service is excellent.", "POSITIVE"),
    ("The product arrived broken.", "NEGATIVE"),
    ("I am happy with my order.", "POSITIVE")
]

try:
    client = boto3.client(
        "bedrock-runtime",
        region_name="us-east-1"
    )

    for model in models:
        correct = 0
        input_tokens = 0
        output_tokens = 0
        total_tokens = 0
        latency_ms = 0

        print("\nModel:", model)

        for text, expected in tests:
            prompt = (
                f"Classify '{text}' as POSITIVE or "
                "NEGATIVE. Return only the label."
            )

            response = client.converse(
                modelId=model,
                messages=[
                    {
                        "role": "user",
                        "content": [
                            {"text": prompt}
                        ]
                    }
                ],
                inferenceConfig={
                    "maxTokens": 32,
                    "temperature": 0.1
                }
            )

            result = "".join(
                block["text"]
                for block in
                response["output"]["message"]["content"]
                if "text" in block
            ).strip().upper()

            correct += int(result == expected)

            usage = response["usage"]
            input_tokens += usage["inputTokens"]
            output_tokens += usage["outputTokens"]
            total_tokens += usage["totalTokens"]

            latency_ms += response["metrics"]["latencyMs"]

            print(f"Text: {text}")
            print(f"Expected: {expected}")
            print(f"Predicted: {result}")

        accuracy = correct / len(tests)
        average_latency = latency_ms / len(tests)

        print("\nComparison metrics:")
        print("Correct classifications:", correct)
        print("Total classifications:", len(tests))
        print(f"Accuracy: {accuracy:.2%}")
        print(f"Average latency: {average_latency:.2f} ms")
        print("Input tokens:", input_tokens)
        print("Output tokens:", output_tokens)
        print("Total tokens:", total_tokens)

except (ClientError, BotoCoreError) as error:
    print("AWS error:", error)
    raise SystemExit(1)
```

### Understanding the Application

The application creates an Amazon Bedrock Runtime client and invokes each foundation model using the same classification prompts and inference parameters.

Each generated classification is normalized by removing leading and trailing whitespace and converting the result to uppercase. The normalized result is compared with its expected label.

The application calculates classification accuracy, collects inference latency reported by Amazon Bedrock, and aggregates input, output, and total token consumption.

The application uses Bedrock-reported latency rather than local elapsed time to avoid including interactive authentication delays and other client-side processing overhead in the comparison.

### Test Dataset

| Input Text | Expected Classification |
|---|---|
| The service is excellent. | POSITIVE |
| The product arrived broken. | NEGATIVE |
| I am happy with my order. | POSITIVE |

### Inference Parameters

| Parameter | Value | Purpose |
|---|---:|---|
| maxTokens | 32 | Limits the maximum number of generated tokens |
| temperature | 0.1 | Reduces randomness in classification responses |

Using identical prompts, inference settings, and evaluation criteria provides a consistent basis for comparing the selected foundation models.

## Step 3: Execute and Compare Results

Ensure that the Python virtual environment is active and the AWS_PROFILE environment variable references the authorized lab profile.

Execute the application:

```bash
python compare_models.py
```

Enter the MFA code if prompted.

The application submits three classification prompts to each foundation model and displays the predicted labels and aggregated comparison metrics.

### Sample Output

The following output reflects the results obtained during the author's execution.

```text
Model: amazon.nova-micro-v1:0

Text: The service is excellent.
Expected: POSITIVE
Predicted: POSITIVE

Text: The product arrived broken.
Expected: NEGATIVE
Predicted: NEGATIVE

Text: I am happy with my order.
Expected: POSITIVE
Predicted: POSITIVE

Comparison metrics:
Correct classifications: 3
Total classifications: 3
Accuracy: 100.00%
Average latency: 260.67 ms
Input tokens: 71
Output tokens: 12
Total tokens: 83

Model: amazon.nova-lite-v1:0

Text: The service is excellent.
Expected: POSITIVE
Predicted: POSITIVE

Text: The product arrived broken.
Expected: NEGATIVE
Predicted: NEGATIVE

Text: I am happy with my order.
Expected: POSITIVE
Predicted: POSITIVE

Comparison metrics:
Correct classifications: 3
Total classifications: 3
Accuracy: 100.00%
Average latency: 310.33 ms
Input tokens: 71
Output tokens: 12
Total tokens: 83
```

Actual classification results, token consumption, and latency measurements may vary between executions.

### Model Comparison Results

| Metric | Nova Micro | Nova Lite |
|---|---:|---:|
| Correct Classifications | 3 | 3 |
| Total Classifications | 3 | 3 |
| Accuracy | 100% | 100% |
| Average Latency | 260.67 ms | 310.33 ms |
| Input Tokens | 71 | 71 |
| Output Tokens | 12 | 12 |
| Total Tokens | 83 | 83 |

## Step 4: Calculate and Interpret Evaluation Metrics

### 4.1 Calculate Classification Accuracy

Classification accuracy measures the percentage of predictions that match the expected classifications.

```text
Accuracy (%) = (Correct Classifications / Total Classifications) × 100
```

Both Amazon Nova Micro and Amazon Nova Lite correctly classified all three examples.

For Amazon Nova Micro:

```text
Accuracy = (3 / 3) × 100
         = 100%
```

For Amazon Nova Lite:

```text
Accuracy = (3 / 3) × 100
         = 100%
```

Both models achieved identical classification accuracy on the selected dataset.

### 4.2 Calculate Average Inference Latency

Average inference latency represents the average latency reported by Amazon Bedrock across the inference requests.

```text
Average Latency = Total Reported Inference Latency / Number of Requests
```

Based on the measured execution results:

Amazon Nova Micro:

```text
Average Latency = 782 / 3
                ≈ 260.67 ms
```

Amazon Nova Lite:

```text
Average Latency = 931 / 3
                ≈ 310.33 ms
```

The difference in average inference latency is:

```text
Latency Difference = 310.33 - 260.67
                   = 49.66 ms
```

The percentage reduction in average inference latency when using Nova Micro instead of Nova Lite is:

```text
Latency Reduction (%) = ((310.33 - 260.67) / 310.33) × 100
                      ≈ 16.00%
```

Amazon Nova Micro demonstrated approximately 16% lower average inference latency during this particular exercise.

However, latency measurements may vary depending on service load, request characteristics, model configuration, and other runtime conditions.

### 4.3 Analyze Token Consumption

Both models consumed:

```text
Input Tokens  = 71
Output Tokens = 12
Total Tokens  = 71 + 12
              = 83
```

The identical token consumption indicates that both models processed and generated the same total number of reported tokens during this exercise.

However, identical token consumption does not necessarily imply identical inference costs.

### 4.4 Estimate Inference Costs

Foundation models may have different input and output token prices. Total token consumption alone is therefore insufficient for calculating and comparing inference costs.

When pricing is expressed per 1,000 tokens, use the following formula:

```text
Estimated Cost =
    (Input Tokens / 1,000) × Input Price
    +
    (Output Tokens / 1,000) × Output Price
```

In this exercise, both models consumed 71 input tokens and 12 output tokens.

The estimated cost for each model is therefore:

```text
Estimated Cost =
    (71 / 1,000) × Input Price
    +
    (12 / 1,000) × Output Price
```

Calculate the estimated inference cost separately for Amazon Nova Micro and Amazon Nova Lite using their respective prices.

If the applicable pricing is expressed per one million tokens, use the following formula instead:

```text
Estimated Cost =
    (Input Tokens / 1,000,000) × Input Price
    +
    (Output Tokens / 1,000,000) × Output Price
```

Although both models consumed the same number of tokens, their estimated inference costs may differ because of model-specific pricing.

Use the applicable Amazon Bedrock on-demand input and output token prices for each model and the selected AWS Region.

Refer to the official Amazon Bedrock pricing page for current pricing:

https://aws.amazon.com/bedrock/pricing/

## Step 5: Evaluate the Results

Both Amazon Nova Micro and Amazon Nova Lite achieved 100% classification accuracy in this exercise.

Each model consumed 71 input tokens and 12 output tokens, resulting in a total of 83 tokens per model.

Amazon Nova Micro recorded an average inference latency of 260.67 ms, compared with 310.33 ms for Amazon Nova Lite. Although both models demonstrated identical accuracy and token consumption, Amazon Nova Micro exhibited lower average inference latency during this test.

Amazon Nova Micro is a text-only model optimized for low latency and cost, whereas Amazon Nova Lite supports multimodal inputs.

If both models meet the required quality criteria, compare their inference latency, token consumption, estimated costs, and supported capabilities before selecting the appropriate foundation model.

### Model Selection Considerations

| Evaluation Dimension | Consideration |
|---|---|
| Accuracy | Does the model meet the application quality requirements? |
| Latency | Can the model meet the required response time? |
| Token Consumption | How efficiently does the model process input and generate output? |
| Inference Cost | What is the estimated cost at the expected workload volume? |
| Modality | Does the application require text-only or multimodal inputs? |
| Reliability | Does the model produce consistent results across repeated requests? |
| Scalability | Can the model support the expected production workload? |

The appropriate foundation model is not necessarily the largest or most expensive model. It is the model that satisfies the application's quality, performance, capability, security, and cost requirements.

## Step 6: Extend the Experiment

Expand the test dataset to include:

- Additional positive and negative sentiment examples.
- Ambiguous classification examples.
- Sarcasm and context-dependent sentiment.
- Text summarization tasks.
- Information extraction tasks.
- Longer input documents.

Define appropriate evaluation criteria for each task type.

For example:

| Task | Evaluation Criteria |
|---|---|
| Classification | Accuracy, precision, recall, and F1-score |
| Summarization | Factual consistency, relevance, and completeness |
| Information Extraction | Field-level accuracy and completeness |
| Question Answering | Correctness, relevance, and factual grounding |

Repeat inference requests and compare latency distributions rather than relying exclusively on average latency from a small number of requests.

The results of this exercise demonstrate a basic foundation model evaluation methodology rather than a definitive performance benchmark.

Three simple classification examples are insufficient for production model selection. Production evaluation should use representative datasets, repeated measurements, realistic workloads, and clearly defined quality, performance, and cost requirements.

## Success Criteria

The lab is successful when:

- [ ] Both foundation models are invoked without errors.
- [ ] Each model returns a classification response for all three prompts.
- [ ] Classification accuracy is calculated for both models.
- [ ] Average inference latency is displayed.
- [ ] Input, output, and total token consumption are displayed.
- [ ] The collected metrics can be used to estimate and compare inference costs.
- [ ] The learner understands the trade-offs involved in foundation model selection.

## Troubleshooting

| Error | Recommended Action |
|---|---|
| AccessDeniedException for Nova Lite | Verify that the Amazon Nova Lite foundation model ARN is included in GenAILabPolicy. |
| AccessDeniedException for both models | Verify that GenAILabPolicy is attached to GenAILabRole, the intended policy version is active, and model and project permissions are granted. |
| ProfileNotFound | Verify the genai-lab profile in the AWS CLI configuration file. |
| MFA validation failure | Verify the registered MFA device, current authentication code, and device time synchronization. |
| ValidationException | Verify model identifiers, AWS Region, and inference parameters. |
| ThrottlingException | Reduce request frequency and retry using bounded exponential backoff. |
| ExpiredTokenException | Refresh temporary credentials or sign in again. |
| ModuleNotFoundError | Install Boto3 in the active Python environment. |
| AttributeError involving converse | Upgrade Boto3. |
| EndpointConnectionError | Verify network connectivity and AWS Region configuration. |

If IAM permissions have recently been updated, allow a short time for the changes to propagate before retrying the application.

## Cleanup

This lab uses managed on-demand inference and does not create dedicated model endpoints or other persistent infrastructure.

Complete the following cleanup activities:

1. Review AWS inference charges.
2. Retain the shared GenAILabRole and GenAILabPolicy for subsequent exercises.
3. Remove additional IAM permissions only when they are no longer required.
4. Deactivate the Python virtual environment.

Execute:

```bash
deactivate
```

Optionally, remove the active AWS profile environment variable.

On macOS or Linux:

```bash
unset AWS_PROFILE
```

On Windows PowerShell:

```powershell
Remove-Item Env:AWS_PROFILE
```

## Expected Learning Outcome

After completing this lab, learners should be able to compare multiple foundation models using consistent evaluation criteria and interpret classification accuracy, inference latency, token consumption, and estimated costs.

These capabilities provide a foundation for selecting appropriate models for production generative AI applications based on measurable application requirements rather than model size alone.

## AWS Documentation

- [Amazon Bedrock User Guide](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html)
- [Amazon Nova Micro](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-nova-micro.html)
- [Amazon Nova Lite](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-nova-lite.html)
- [Inference Using the Converse API](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html)
- [Amazon Bedrock Model Access](https://docs.aws.amazon.com/bedrock/latest/userguide/model-access.html)
- [Amazon Bedrock Pricing](https://aws.amazon.com/bedrock/pricing/)
- [Boto3 Documentation](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html)

## Copyright

Copyright © 2026 KnoDAX. All rights reserved.

This hands-on lab is companion educational material for the book **Mastering AWS Certified Generative AI Developer – Professional (AIP-C01)** by SK Singh.

AWS services, interfaces, model availability, and pricing may change over time. Readers should consult the official AWS documentation for the latest information.

This publication is independent and is not affiliated with or endorsed by Amazon Web Services.
