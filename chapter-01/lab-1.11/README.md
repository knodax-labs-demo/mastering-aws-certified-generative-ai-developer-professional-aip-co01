# Lab 1.11: Invoking Your First Foundation Model

**Book:** Mastering AWS Certified Generative AI Developer – Professional (AIP-C01)  
**Author:** SK Singh  
**Publisher:** KnoDAX

## Overview

This hands-on lab demonstrates how to invoke a foundation model using Amazon Bedrock and the AWS SDK for Python (Boto3). Learners submit a text prompt to Amazon Nova Micro, generate a response, and examine token consumption and inference metrics.

## Learning Objectives

By completing this lab, you will learn how to:

- Authenticate securely using AWS IAM roles and temporary credentials.
- Identify and access a foundation model through Amazon Bedrock.
- Invoke Amazon Nova Micro using the Converse API.
- Configure inference parameters.
- Interpret input, output, and total token consumption.
- Examine inference latency and generation stop reasons.
- Troubleshoot common authentication and authorization errors.

## Prerequisites

- An active AWS sandbox account.
- Python 3.10 or later.
- AWS CLI v2.
- Completion of the one-time AWS hands-on lab environment setup described in the book, or an equivalent authorized AWS authentication configuration.
- Appropriate IAM permissions.
- Internet connectivity to AWS service endpoints.
- Access to Amazon Nova Micro in the US East (N. Virginia) Region.

**Estimated completion time:** 15–20 minutes, excluding initial AWS account and credential setup.

**Cost consideration:** Model invocations may incur AWS charges. Limit unnecessary inference requests.

## Lab Environment

| Component | Configuration |
|---|---|
| AWS Service | Amazon Bedrock |
| Foundation Model | Amazon Nova Micro |
| Model ID | amazon.nova-micro-v1:0 |
| AWS Region | us-east-1 |
| API | Converse API |
| Programming Language | Python |
| SDK | Boto3 |
| IAM Role | GenAILabRole |
| IAM Policy | GenAILabPolicy |
| AWS CLI Profile | genai-lab |

## Lab Architecture

```mermaid
flowchart LR
    A[Python Application] --> B[Boto3 SDK]
    C[MFA-Protected IAM Role] --> B
    B -->|Authenticated Converse Request| D[Amazon Bedrock Runtime]
    E[IAM Authorization] -.-> D
    D --> F[Amazon Nova Micro]
    F -->|Generated Text| D
    D -->|Response and Inference Metrics| B
    B --> A
```

The Python application uses Boto3 and the configured AWS credential provider to authenticate and submit an inference request to Amazon Bedrock Runtime.

AWS evaluates the permissions associated with the authenticated identity before authorizing the request. Amazon Nova Micro processes the prompt and returns generated text, token usage, inference latency, and the generation stop reason.

## Step 1: Select a Foundation Model

Sign in to the AWS Management Console using the configured lab identity and switch to `GenAILabRole`, if applicable.

1. Open the Amazon Bedrock console.
2. Select the US East (N. Virginia) Region (`us-east-1`).
3. Navigate to the Model catalog.
4. Locate Amazon Nova Micro.

The model identifier used throughout this lab is:

```text
amazon.nova-micro-v1:0
```

Amazon Nova Micro is a text-generation foundation model that supports the Converse API.

Model access is subject to applicable AWS account permissions, regional availability, and model-specific requirements.

Use `us-east-1` throughout this exercise to maintain a consistent lab environment and avoid unnecessary cross-Region inference configurations.

## Step 2: Verify IAM Permissions

The application requires permission to discover and invoke the selected foundation model.

If you have completed the one-time AWS hands-on lab environment setup described in the book, verify that the required permissions are included in `GenAILabPolicy`.

Using an authorized administrative identity:

1. Open the IAM console.
2. Navigate to Policies.
3. Search for and select `GenAILabPolicy`.
4. Select the Entities attached tab.
5. Verify that `GenAILabRole` appears as an attached entity of type Role.
6. Select the Policy versions tab.
7. Verify that the intended policy version is marked as Default.

The following IAM policy provides the permissions required for this exercise. Readers using an alternative IAM configuration should ask their AWS administrator to grant equivalent permissions.

Replace `123456789012` with your AWS account ID.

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

This policy authorizes foundation model discovery and non-streaming inference against Amazon Nova Micro and the account's default Bedrock project.

**Important:** Creating an IAM policy does not automatically grant permissions to an IAM role. The policy must be attached to the role.

Successful role assumption alone does not guarantee authorization to invoke Amazon Bedrock models.

Do not replace an existing shared lab policy with this example. An authorized administrator should add any missing permissions while preserving permissions required by other labs.

Additional permissions may be required when using inference profiles, streaming operations, or other Amazon Bedrock capabilities. Organizational service control policies and permissions boundaries may also restrict model access.

## Step 3: Configure Credentials and Install the AWS SDK

### 3.1 Verify Python and AWS CLI

Open a terminal or command prompt and execute:

```bash
python3 --version
aws --version
```

On Windows, use `python` instead of `python3` if required.

### 3.2 Verify the Lab IAM Role

Execute the following command to verify the AWS CLI role profile configured during the one-time lab environment setup:

```bash
aws sts get-caller-identity --profile genai-lab
```

Enter the MFA code when prompted.

The command should return the AWS account ID, user ID, and ARN of the authenticated identity.

The ARN should reference the assumed `GenAILabRole`, as shown in the following illustrative response:

```json
{
  "UserId": "EXAMPLE_ROLE_ID:SESSION_NAME",
  "Account": "123456789012",
  "Arn": "arn:aws:sts::123456789012:assumed-role/GenAILabRole/SESSION_NAME"
}
```

### 3.3 Configure the Active AWS Profile

On macOS or Linux:

```bash
export AWS_PROFILE=genai-lab
```

On Windows PowerShell:

```powershell
$env:AWS_PROFILE = "genai-lab"
```

This configuration allows the AWS CLI and Boto3 to use the designated lab profile.

Readers using AWS IAM Identity Center or another approved credential provider may substitute their existing authorized profile for `genai-lab` throughout this lab.

### 3.4 Verify Foundation Model Discovery

Execute the following command:

```bash
aws bedrock get-foundation-model --model-identifier amazon.nova-micro-v1:0 --region us-east-1 --profile genai-lab
```

A successful response returns metadata describing the Amazon Nova Micro foundation model.

This verifies the model identifier and model discovery permissions without performing model inference. It does not independently verify inference permissions.

If an `AccessDeniedException` occurs, verify that `GenAILabPolicy` is attached to `GenAILabRole` and that the intended policy version is active.

### 3.5 Create a Python Virtual Environment

A virtual environment isolates the Python dependencies required for the lab and helps avoid conflicts with system-installed packages.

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

### 3.6 Install Boto3

Install or upgrade Boto3:

```bash
python -m pip install --upgrade boto3
```

Verify the installation:

```bash
python -c "import boto3; print(boto3.__version__)"
```

Use temporary AWS credentials or an approved credential provider rather than embedding credentials in the application.

Do not use AWS root credentials or commit AWS credentials to GitHub.

## Step 4: Invoke the Foundation Model

Create a Python file named:

```text
bedrock_first_inference.py
```

Add the following Python code:

```python
import boto3
from botocore.exceptions import BotoCoreError, ClientError

try:
    client = boto3.client(
        "bedrock-runtime",
        region_name="us-east-1"
    )

    response = client.converse(
        modelId="amazon.nova-micro-v1:0",
        messages=[
            {
                "role": "user",
                "content": [
                    {
                        "text": (
                            "Explain generative AI "
                            "in three sentences."
                        )
                    }
                ]
            }
        ],
        inferenceConfig={
            "maxTokens": 256,
            "temperature": 0.3,
            "topP": 0.9
        }
    )

    for block in response["output"]["message"]["content"]:
        if "text" in block:
            print(block["text"])

    print("Token usage:", response.get("usage"))
    print("Metrics:", response.get("metrics"))
    print("Stop reason:", response.get("stopReason"))

except (ClientError, BotoCoreError) as error:
    print("AWS error:", error)
    raise SystemExit(1)
```

### Understanding the Application

The application creates an Amazon Bedrock Runtime client, invokes Amazon Nova Micro through the Converse API, generates a text response, and displays token usage, inference metrics, and the reason generation stopped.

The Converse API provides a consistent interface for interacting with supported foundation models.

The following inference parameters control the generation process:

| Parameter | Value | Purpose |
|---|---:|---|
| maxTokens | 256 | Maximum number of output tokens |
| temperature | 0.3 | Controls randomness in generated responses |
| topP | 0.9 | Controls nucleus sampling during token selection |

Boto3 uses the configured AWS credential provider to authenticate requests.

When using an MFA-protected role profile, Boto3 may prompt for an MFA code when establishing a new session.

## Step 5: Execute and Evaluate

Ensure that:

- The Python virtual environment is active.
- Boto3 is installed.
- The AWS_PROFILE environment variable references the authorized lab profile.
- The Python application is saved in the current working directory.

Execute the Python application:

```bash
python bedrock_first_inference.py
```

Enter the MFA code if prompted.

### Sample Output

An illustrative output is shown below:

```text
Generative AI is a type of artificial intelligence
that creates new content based on patterns learned
from training data. It can generate text, images,
audio, and other forms of content. Generative AI
supports applications such as virtual assistants,
content creation, and software development.

Token usage: {
    'inputTokens': 12,
    'outputTokens': 52,
    'totalTokens': 64
}

Metrics: {'latencyMs': 620}

Stop reason: end_turn
```

The generated response, token counts, and latency measurements will vary between invocations.

### Understanding the Response

| Response Field | Description |
|---|---|
| inputTokens | Number of input tokens processed by the model |
| outputTokens | Number of tokens generated by the model |
| totalTokens | Total number of input and output tokens |
| latencyMs | Inference latency reported by Amazon Bedrock, measured in milliseconds |
| stopReason | Reason the model stopped generating its response |

The `end_turn` stop reason indicates that the model completed its response naturally.

The reported inference latency is not necessarily equivalent to the total end-to-end application response time, which may also include network communication and application processing.

## Step 6: Experiment with Inference Parameters

Experiment with different temperature and maximum token settings.

Change one inference parameter at a time and compare the results against the original configuration.

| Experiment | maxTokens | temperature | topP |
|---|---:|---:|---:|
| Baseline | 256 | 0.3 | 0.9 |
| Lower Temperature | 256 | 0.1 | 0.9 |
| Higher Temperature | 256 | 0.7 | 0.9 |
| Shorter Response | 64 | 0.3 | 0.9 |
| Lower Top-P | 256 | 0.3 | 0.5 |

Compare the following characteristics:

- Response quality.
- Response length.
- Response consistency.
- Input token consumption.
- Output token consumption.
- Inference latency.
- Generation stop reason.

Different parameter values may influence the generated output, but they do not guarantee specific results.

Keep the number of invocations limited to minimize AWS charges.

## Success Criteria

The lab is successful when:

- [ ] The application executes without errors.
- [ ] Amazon Nova Micro returns a generated text response.
- [ ] Input, output, and total token counts are displayed.
- [ ] Inference latency metrics are returned.
- [ ] The generation stop reason is displayed.
- [ ] The learner understands how inference parameters influence generated responses.

## Troubleshooting

The following table describes common errors that may occur during the exercise.

| Error | Recommended Action |
|---|---|
| AccessDeniedException | Verify the IAM policy attachment, active policy version, and required model and project permissions. |
| AccessDenied during AssumeRole | Verify the identity's role assumption permissions, role trust policy, and MFA configuration. |
| MFA validation failure | Verify the registered MFA device, current authentication code, and authenticator device time synchronization. |
| ValidationException | Verify the model identifier, AWS Region, and inference parameters. |
| ThrottlingException | Reduce request frequency and implement bounded retries with exponential backoff. |
| ServiceUnavailableException | Wait briefly and retry the request. |
| ProfileNotFound | Verify that the genai-lab profile exists in the AWS CLI configuration. |
| NoCredentialsError | Configure valid AWS credentials using an approved credential provider. |
| ExpiredTokenException | Refresh temporary credentials or sign in again. |
| ModuleNotFoundError | Install Boto3 in the Python environment executing the script. |
| AttributeError involving converse | Upgrade Boto3. |
| EndpointConnectionError | Verify network connectivity and AWS Region configuration. |

If an IAM permission error persists after updating a policy, allow a short time for IAM changes to propagate.

Verify the policy attachment through the Entities attached tab and confirm that the intended policy version is marked as Default before retrying the application.

## Cleanup

This lab uses managed on-demand inference and does not create a dedicated model endpoint, persistent vector database, or other dedicated inference infrastructure.

Complete the following cleanup activities:

1. Review AWS inference charges.
2. Retain the shared GenAILabRole and GenAILabPolicy for subsequent exercises.
3. Remove only additional temporary IAM permissions created exclusively for this exercise when they are no longer required.
4. Deactivate the Python virtual environment.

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

After completing this lab, learners should be able to securely invoke a foundation model using Amazon Bedrock, configure inference parameters, process generated responses, and interpret inference metrics.

These capabilities provide the foundation for developing more advanced generative AI applications, including retrieval-augmented generation systems, AI agents, conversational applications, and production inference workflows.


## AWS Documentation

- [Amazon Bedrock User Guide](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html)
- [Amazon Nova Micro](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-nova-micro.html)
- [Inference Using the Converse API](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html)
- [Amazon Bedrock Model Access](https://docs.aws.amazon.com/bedrock/latest/userguide/model-access.html)
- [Amazon Bedrock Pricing](https://aws.amazon.com/bedrock/pricing/)
- [Boto3 Documentation](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html)

## Copyright

Copyright © 2026 KnoDAX. All rights reserved.

This hands-on lab is companion educational material for the book **Mastering AWS Certified Generative AI Developer – Professional (AIP-C01)** by SK Singh.

AWS services, interfaces, model availability, and pricing may change over time. Readers should consult the official AWS documentation for the latest information.

This publication is independent and is not affiliated with or endorsed by Amazon Web Services.
