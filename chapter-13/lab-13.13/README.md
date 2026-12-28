# Lab 13.13: Deploying a Pre-Trained Model (Optional)

**Book:** Mastering AWS Certified Generative AI Developer – Professional (AIP-C01)  
**Author:** SK Singh  
**Publisher:** KnoDAX

## Overview

This hands-on lab demonstrates how to deploy a pre-trained Flan-T5 Small model using Amazon SageMaker JumpStart, invoke the deployed model through the SageMaker Runtime API, evaluate inference responses, and monitor endpoint performance.

Learners explore the workflow for deploying and operating a dedicated real-time inference endpoint rather than consuming a foundation model through a fully managed on-demand inference API.

## Learning Objectives

By completing this lab, you will learn how to:

- Discover pre-trained models using Amazon SageMaker JumpStart.
- Review model capabilities and deployment requirements.
- Deploy a model to a real-time inference endpoint.
- Configure resource-specific IAM permissions.
- Invoke a SageMaker endpoint using the AWS SDK for Python.
- Evaluate generated responses across different task types.
- Measure client-observed inference latency.
- Monitor endpoint performance using Amazon CloudWatch.
- Remove deployed resources to prevent unnecessary hosting charges.

## Prerequisites

- An active AWS sandbox account configured using the instructions in the book.
- AWS CLI v2.
- Python 3.10 or later.
- An updated Boto3 library.
- A configured `genai-lab` AWS CLI profile.
- Access to the `GenAILabRole` IAM role.
- An authorized administrative identity for SageMaker resource provisioning.
- Access to Amazon SageMaker Studio and JumpStart.
- A supported inference instance with sufficient service quota.
- An approved budget for real-time endpoint hosting.

**Estimated completion time:** 25–40 minutes, excluding initial SageMaker Studio configuration and service quota requests.

All AWS resources and service requests in this exercise use the US East (N. Virginia) Region (`us-east-1`).

## Important Cost Warning

This is an optional hands-on lab.

Real-time SageMaker endpoints incur hosting charges while provisioned, even when no inference requests are submitted.

This exercise may exceed the monthly $1.00 sandbox budget established earlier in the book.

Before deploying any resources:

- Review current SageMaker AI pricing.
- Verify available endpoint instance quotas.
- Confirm the expected hosting duration.
- Obtain appropriate budget approval.
- Prepare the inference application before deploying the endpoint.
- Delete the endpoint immediately after completing the exercise.

AWS Budgets notifications do not automatically stop endpoint hosting charges.

Skip this exercise if the available budget, service quotas, or required administrative permissions are insufficient.

## Lab Environment

| Component | Configuration |
|---|---|
| Model Deployment Service | Amazon SageMaker AI |
| Model Catalog | SageMaker JumpStart |
| Pre-Trained Model | Google Flan-T5 Small |
| Model ID | huggingface-text2text-flan-t5-small |
| Model Category | Text-to-text generation |
| Deployment Type | Real-time inference |
| Endpoint Name | flan-t5-demo |
| Instance Count | 1 |
| Instance Type | Smallest supported and approved instance |
| Inference API | SageMaker Runtime InvokeEndpoint |
| AWS Region | us-east-1 |
| Programming Language | Python |
| SDK | Boto3 |
| Observability | Amazon CloudWatch |
| IAM Lab Role | GenAILabRole |
| Additional IAM Policy | GenAILabSageMakerPolicy |
| AWS CLI Profile | genai-lab |

## Lab Architecture

```mermaid
flowchart TD
    A[Amazon SageMaker Studio]
    B[SageMaker JumpStart Model Catalog]
    C[Flan-T5 Small]
    D[Model Artifacts and Serving Container]
    E[SageMaker Model]
    F[Endpoint Configuration]
    G[Real-Time Inference Endpoint]
    H[Python Application]
    I[SageMaker Runtime API]
    J[Generated Response]
    K[Amazon CloudWatch]
    L[SageMaker Execution Role]
    M[GenAILabRole]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    H --> I
    I --> G
    G --> J
    J --> H
    G -.-> K
    L -.-> E
    M -.-> I
```

Amazon SageMaker Studio provides access to the JumpStart model catalog, which contains pre-trained models and associated deployment configurations.

The selected model is deployed using a serving container, a SageMaker model resource, and an endpoint configuration.

The Python application invokes the deployed real-time inference endpoint using the SageMaker Runtime API.

Amazon CloudWatch provides available operational metrics related to endpoint invocations, inference latency, resource utilization, and execution errors.

## Step 1: Configure IAM Permissions

### 1.1 Create the Lab IAM Policy

Using an authorized administrative identity:

1. Open the IAM console.
2. Navigate to Policies.
3. Select Create policy.
4. Open the JSON editor.
5. Enter the following IAM policy.

Replace `123456789012` with your AWS account ID.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowDescribeLabEndpoint",
      "Effect": "Allow",
      "Action": "sagemaker:DescribeEndpoint",
      "Resource": "arn:aws:sagemaker:us-east-1:123456789012:endpoint/flan-t5-demo"
    },
    {
      "Sid": "AllowInvokeLabEndpoint",
      "Effect": "Allow",
      "Action": "sagemaker:InvokeEndpoint",
      "Resource": "arn:aws:sagemaker:us-east-1:123456789012:endpoint/flan-t5-demo"
    }
  ]
}
```

6. Enter the following policy name:

```text
GenAILabSageMakerPolicy
```

7. Create the policy.
8. Attach the policy to the existing `GenAILabRole`.

The policy allows the learner to describe and invoke the designated SageMaker inference endpoint without granting general administrative permissions.

### 1.2 Verify the Policy Attachment

1. Open IAM and Policies.
2. Select `GenAILabSageMakerPolicy`.
3. Open the Entities attached tab.
4. Verify that `GenAILabRole` is listed.
5. Open the Policy versions tab.
6. Verify that the intended policy version is marked as Default.

Alternatively, navigate to IAM, Roles, GenAILabRole, and Permissions.

Confirm that `GenAILabSageMakerPolicy` appears in the attached permissions policies.

Creating an IAM policy without attaching it to the appropriate role does not grant permissions.

Allow sufficient time for IAM changes to propagate before testing.

### 1.3 Understand IAM Responsibilities

| Identity | Responsibility |
|---|---|
| Authorized Administrative Identity | Configure Studio, deploy and delete endpoints, and manage IAM resources |
| GenAILabRole | Describe and invoke the designated inference endpoint |
| SageMaker Execution Role | Allow SageMaker AI to access required model artifacts, serving containers, and supporting AWS resources |

The SageMaker execution role must trust the SageMaker service and have the permissions necessary for the selected deployment configuration.

The administrative identity must have permission to pass the designated execution role to SageMaker.

Do not attach administrative permissions directly to the lab IAM user or grant unnecessary SageMaker permissions to the lab role.

## Step 2: Prepare the Local Environment

### 2.1 Verify the Development Environment

Execute:

```bash
python3 --version
aws --version
```

On Windows, use `python` instead of `python3` if required.

### 2.2 Prepare the Python Environment

Activate the Python virtual environment created during an earlier lab or create a new environment.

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

### 2.3 Configure the Active AWS Profile

On macOS or Linux:

```bash
export AWS_PROFILE=genai-lab
```

On Windows PowerShell:

```powershell
$env:AWS_PROFILE = "genai-lab"
```

Verify the configured AWS identity:

```bash
aws sts get-caller-identity --profile genai-lab
```

The returned ARN should resemble:

```text
arn:aws:sts::123456789012:assumed-role/GenAILabRole/botocore-session-XXXXXXXX
```

Enter the MFA code when prompted.

Boto3 may request another MFA code when establishing a new role session.

Use temporary AWS credentials or an approved credential provider. Do not embed AWS credentials in application files or commit them to GitHub.

### 2.4 Create the SageMaker Inference Application

Prepare the local Python application before deploying the endpoint to minimize unnecessary hosting time.

Create a Python file named:

```text
invoke_sagemaker.py
```

Add the following Python code:

```python
import argparse
import json
import time

import boto3
from botocore.exceptions import BotoCoreError, ClientError

REGION = "us-east-1"
PROFILE = "genai-lab"
ENDPOINT = "flan-t5-demo"

parser = argparse.ArgumentParser()

parser.add_argument(
    "--prompt",
    default=(
        "Summarize: Amazon Bedrock is a managed "
        "service for building generative AI "
        "applications using foundation models."
    )
)

parser.add_argument(
    "--schema",
    choices=["text_inputs", "inputs"],
    default="text_inputs"
)

args = parser.parse_args()

try:
    session = boto3.Session(
        profile_name=PROFILE,
        region_name=REGION
    )

    runtime = session.client("sagemaker-runtime")

    if args.schema == "text_inputs":
        payload = {
            "text_inputs": args.prompt,
            "max_length": 50,
            "num_return_sequences": 1,
            "do_sample": False
        }
    else:
        payload = {
            "inputs": args.prompt,
            "parameters": {
                "max_new_tokens": 50,
                "do_sample": False
            }
        }

    start = time.perf_counter()

    response = runtime.invoke_endpoint(
        EndpointName=ENDPOINT,
        ContentType="application/json",
        Accept="application/json",
        Body=json.dumps(payload).encode("utf-8")
    )

    body = response["Body"].read().decode("utf-8")

    latency_ms = (
        time.perf_counter() - start
    ) * 1000

    print("Endpoint:", ENDPOINT)
    print("Prompt:", args.prompt)
    print("Response:")

    try:
        result = json.loads(body)
        print(json.dumps(result, indent=2))
    except json.JSONDecodeError:
        print(body)

    print(f"Client latency: {latency_ms:.2f} ms")

except (ClientError, BotoCoreError) as error:
    print("AWS error:", error)
    raise SystemExit(1)
```

Verify the Python syntax without invoking the endpoint:

```bash
python -m py_compile invoke_sagemaker.py
```

### Understanding the Application

The application performs the following operations:

1. Obtains temporary AWS credentials through the existing lab role.
2. Creates a SageMaker Runtime client.
3. Constructs the model inference request.
4. Invokes the designated endpoint.
5. Reads the complete inference response.
6. Displays the generated response.
7. Measures client-observed request latency.

### Command-Line Options

| Option | Purpose |
|---|---|
| --prompt | Supplies a custom model inference prompt |
| --schema text_inputs | Uses text_inputs with top-level generation parameters |
| --schema inputs | Uses inputs with nested generation parameters |

Different model-serving containers may support different request schemas.

The application provides both request formats so that learners can select the schema supported by the deployed serving container.

Do not invoke the application until the SageMaker endpoint reaches the InService state.

## Step 3: Select the Pre-Trained Model

### 3.1 Access SageMaker JumpStart

Using an authorized administrative identity:

1. Open the Amazon SageMaker AI console.
2. Select the US East (N. Virginia) Region (`us-east-1`).
3. Open SageMaker Studio using an existing authorized Studio environment.
4. Navigate to SageMaker JumpStart.
5. Search for Flan-T5 Small.
6. Verify the following model identifier:

```text
huggingface-text2text-flan-t5-small
```

### 3.2 Review the Model Configuration

| Property | Value |
|---|---|
| Model | Google Flan-T5 Small |
| Model Identifier | huggingface-text2text-flan-t5-small |
| Model Category | Text-to-text generation |
| License | Apache 2.0 |
| Deployment Platform | Amazon SageMaker AI |
| Deployment Type | Real-time inference |
| AWS Region | US East (N. Virginia) |

Flan-T5 is an instruction-tuned text-to-text model capable of performing tasks such as:

- Text summarization.
- Sentiment classification.
- Translation.
- Question answering.
- Other instruction-based text generation tasks.

Review the model license, deployment requirements, supported instance types, sample inference requests, and regional availability.

Available JumpStart models, serving containers, and supported instance types may change over time.

If SageMaker Studio has not already been configured, an authorized administrator must complete the required onboarding.

Avoid creating unnecessary notebook applications or compute resources.

If the selected model is unavailable in the intended Region or does not meet the available budget, skip the optional exercise rather than deploying an unapproved alternative.

## Step 4: Configure and Deploy the Endpoint

### 4.1 Review Service Quotas and Hosting Costs

Before deploying the model, review the SageMaker AI service quotas and current inference instance pricing.

Verify that:

- The selected instance type is supported by the model.
- The AWS account has sufficient real-time endpoint instance quota.
- The selected instance type is available in the Region.
- The anticipated hosting cost is within the approved budget.
- The local inference application is ready.
- An authorized identity is available to perform cleanup.

### 4.2 Configure the Endpoint

The following configuration can be used for this exercise:

| Setting | Value |
|---|---|
| Endpoint Name | flan-t5-demo |
| Model | Flan-T5 Small |
| Deployment Type | Real-time inference |
| Instance Count | 1 |
| Instance Type | ml.g5.2xlarge, only if supported, available, and within the approved budget |
| Execution Role | Authorized SageMaker execution role |
| AWS Region | us-east-1 |

Select the smallest supported and approved instance type available for the model.

The `ml.g5.2xlarge` instance is provided as an example configuration rather than a required instance type.

Use a standard single-model endpoint configuration for this exercise.

If the deployment uses inference components instead, additional invocation parameters may be required.

Do not enable autoscaling, additional production variants, or other optional resources for this demonstration.

### 4.3 Estimate Endpoint Hosting Costs

The estimated endpoint compute charge can be calculated as follows:

```text
Estimated Endpoint Compute Charge =
    Hourly Instance Price
    × Billable Hosting Hours
    × Instance Count
```

For example, using a hypothetical instance price of $1.50 per hour and one hour of billable hosting for a single instance:

```text
Estimated Compute Charge =
    $1.50 × 1 × 1

Estimated Compute Charge = $1.50
```

This price is illustrative and does not represent the current price of any specific SageMaker inference instance.

Additional storage, networking, and monitoring charges may apply.

Use the current SageMaker AI pricing for the selected instance type and AWS Region.

Proceed with deployment only after confirming that the cost is acceptable.

### 4.4 Deploy the Endpoint

Select Deploy and wait until the endpoint status becomes InService.

The model deployment process creates the required SageMaker model resource, endpoint configuration, and real-time inference endpoint.

Deployment may take several minutes.

### 4.5 Verify Endpoint Availability

Verify the endpoint using the lab identity:

```bash
aws sagemaker describe-endpoint \
    --endpoint-name flan-t5-demo \
    --region us-east-1 \
    --profile genai-lab \
    --query EndpointStatus \
    --output text
```

Expected output:

```text
InService
```

If an endpoint with a different name is created, update the IAM policy, Python application, and verification commands to match the actual endpoint name.

Do not invoke the endpoint until its status becomes InService.

### 4.6 Record Deployment Resources

Record the following resource identifiers for subsequent cleanup.

| Resource | Value |
|---|---|
| Endpoint Name | flan-t5-demo |
| Endpoint Configuration Name | Copy from deployment details |
| SageMaker Model Name | Copy from deployment details |
| Inference Instance Type | Actual deployed instance type |
| Instance Count | 1 |
| AWS Region | us-east-1 |
| SageMaker Execution Role | Role associated with the deployment |

Recording these identifiers before invoking the endpoint helps simplify resource cleanup.

## Step 5: Invoke the Endpoint

### 5.1 Identify the Supported Request Format

Review the sample inference request associated with the deployed JumpStart model.

Different serving container versions may support different JSON request formats.

| Serving Request Format | Application Argument |
|---|---|
| text_inputs with top-level generation parameters | --schema text_inputs |
| inputs with nested generation parameters | --schema inputs |

Use only the request format supported by the deployed serving container.

### 5.2 Invoke Using the text_inputs Format

For a deployment using the `text_inputs` request format, execute:

```bash
python invoke_sagemaker.py --schema text_inputs
```

The application constructs a request similar to:

```json
{
  "text_inputs": "Summarize: Amazon Bedrock is a managed service for building generative AI applications using foundation models.",
  "max_length": 50,
  "num_return_sequences": 1,
  "do_sample": false
}
```

### 5.3 Invoke Using the inputs Format

For a deployment using the `inputs` request format, execute:

```bash
python invoke_sagemaker.py --schema inputs
```

The application constructs a request similar to:

```json
{
  "inputs": "Summarize: Amazon Bedrock is a managed service for building generative AI applications using foundation models.",
  "parameters": {
    "max_new_tokens": 50,
    "do_sample": false
  }
}
```

The supported generation parameters depend on the selected model-serving container.

### 5.4 Examine the Inference Response

An illustrative response using the `text_inputs` format is shown below:

```text
Endpoint: flan-t5-demo

Prompt: Summarize: Amazon Bedrock is a managed
service for building generative AI applications
using foundation models.

Response:
{
  "generated_texts": [
    "Amazon Bedrock helps build generative AI applications."
  ]
}

Client latency: 185.42 ms
```

Some serving containers may return responses in a different structure, such as:

```json
[
  {
    "generated_text": "Amazon Bedrock helps build generative AI applications."
  }
]
```

The generated wording, response structure, and latency measurements will vary depending on:

- Model version.
- Serving container.
- Inference instance configuration.
- Request characteristics.
- Endpoint workload.
- Network conditions.

The displayed latency is illustrative and is not a guaranteed performance benchmark.

## Step 6: Test and Evaluate the Model

Test the deployed model using different instruction-based task types.

The following commands use the default `text_inputs` request format.

Append `--schema inputs` if required by the deployed serving container.

### Test 1: Summarization

Execute:

```bash
python invoke_sagemaker.py \
    --prompt "Summarize: Employees must use strong passwords and multifactor authentication to protect enterprise accounts."
```

Expected behavior:

```text
Employees must use strong passwords and multifactor authentication.
```

The generated response should preserve the main information from the source text.

### Test 2: Sentiment Classification

Execute:

```bash
python invoke_sagemaker.py \
    --prompt "Classify the sentiment as positive or negative: The customer service was excellent."
```

Expected behavior:

```text
Positive
```

The generated response should correctly classify the sentiment expressed in the input.

### Test 3: Translation

Execute:

```bash
python invoke_sagemaker.py \
    --prompt "Translate English to French: Good morning."
```

Expected behavior:

```text
Bonjour.
```

The generated translation should preserve the meaning of the original input.

### Test 4: Question Answering

Execute:

```bash
python invoke_sagemaker.py \
    --prompt "Answer the question: What is the capital of France?"
```

Expected behavior:

```text
Paris
```

The generated response should correctly answer the supplied question.

### Compare the Results

| Task | Expected Behavior |
|---|---|
| Summarization | Return a concise summary preserving the main information |
| Sentiment Classification | Return a positive sentiment classification |
| Translation | Return an appropriate French translation |
| Question Answering | Return Paris |
| Latency Measurement | Display client-observed inference request latency |

Evaluate the responses for:

- Accuracy.
- Relevance.
- Completeness.
- Instruction adherence.
- Response consistency.
- Inference latency.

Flan-T5 Small is a relatively compact model.

It may produce incorrect or incomplete responses, particularly for complex tasks.

Successful deployment does not guarantee that the model meets production quality requirements.

The expected responses are evaluation targets rather than guaranteed generated outputs.

## Step 7: Evaluate Inference Latency

The Python application measures client-observed latency using the following calculation:

```text
Client Latency (ms) =
    (Request Completion Time − Request Start Time)
    × 1,000
```

For example:

```text
Request Start Time      = 10.000 seconds
Request Completion Time = 10.185 seconds

Client Latency =
    (10.185 − 10.000) × 1,000

Client Latency = 185 ms
```

The measured value can include:

- Client-side SDK processing.
- Initial credential resolution or refresh, if required during invocation.
- Network communication.
- SageMaker inference processing.
- Response transfer.
- Client-side response reading.

To compare repeated requests, calculate average latency:

```text
Average Latency =
    Total Client-Observed Request Latency
    / Number of Requests
```

For illustrative measurements of 180 ms, 190 ms, and 200 ms:

```text
Average Latency =
    (180 + 190 + 200) / 3

Average Latency = 190 ms
```

Production evaluation should use representative workloads and report latency distributions, such as p50, p95, and p99, rather than relying exclusively on a small number of average measurements.

Keep the number of requests and the endpoint hosting duration limited to the approved budget.

## Step 8: Monitor Endpoint Performance

Using an authorized administrative or monitoring identity:

1. Open the Amazon SageMaker AI console.
2. Navigate to Inference and Endpoints.
3. Select `flan-t5-demo`.
4. Review the available monitoring information.
5. Examine the associated Amazon CloudWatch metrics.

### Endpoint Monitoring Metrics

| Metric | Purpose |
|---|---|
| Invocations | Number of inference requests |
| ModelLatency | Time spent processing requests for inference |
| OverheadLatency | Additional SageMaker inference processing overhead |
| Invocation4XXErrors | Client-side invocation errors |
| Invocation5XXErrors | Server-side invocation errors |
| CPUUtilization | Host CPU utilization |
| GPUUtilization | GPU utilization, where applicable |
| MemoryUtilization | Host memory utilization |

CloudWatch metrics may take time to become available.

The availability of specific resource utilization metrics depends on the deployed instance and monitoring configuration.

The client latency displayed by the Python application includes network communication, SDK processing, and server-side request processing.

It is therefore different from the SageMaker `ModelLatency` metric.

Review latency units carefully when comparing CloudWatch metrics with the application's millisecond measurements.

Do not leave an endpoint running unnecessarily while waiting for monitoring metrics. Historical metrics may remain available after endpoint deletion, subject to CloudWatch retention behavior.

## Step 9: Understand SageMaker Deployment Trade-Offs

Compare dedicated SageMaker endpoint hosting with Amazon Bedrock on-demand model inference.

| Characteristic | SageMaker Real-Time Endpoint | Bedrock On-Demand Inference |
|---|---|---|
| Model Selection | Supported pre-trained or custom models | Supported Bedrock foundation models |
| Hosting Infrastructure | Provisioned endpoint instances | Managed service infrastructure |
| Cost Model | Generally based on provisioned hosting and related resources | Generally based on model-specific input and output usage |
| Idle Hosting Charges | Apply while the endpoint remains provisioned | No customer-managed dedicated endpoint for standard on-demand inference |
| Deployment Configuration | Model, container, endpoint, and instance configuration | Model identifier and inference request configuration |
| Resource Management | Endpoint lifecycle management required | Managed model access |
| Operational Monitoring | Endpoint and resource-level metrics | Model inference and service metrics |

The appropriate inference architecture depends on model availability, customization requirements, workload characteristics, latency requirements, security considerations, and cost.

A dedicated endpoint may provide greater hosting and serving configuration control, but it also requires explicit resource lifecycle management.

## Success Criteria

The lab is successful when:

- [ ] The selected pre-trained model is deployed successfully.
- [ ] The endpoint reaches the InService state.
- [ ] The lab identity can invoke the designated endpoint without authorization errors.
- [ ] The endpoint returns a generated response.
- [ ] Client-observed inference latency is displayed.
- [ ] Model responses are evaluated across multiple task types.
- [ ] Available endpoint monitoring metrics are reviewed.
- [ ] The endpoint and associated lab-specific resources are successfully removed.

## Troubleshooting

| Error or Issue | Recommended Action |
|---|---|
| AccessDeniedException | Verify that GenAILabSageMakerPolicy is attached to GenAILabRole and that its default version contains the required permissions. |
| ResourceLimitExceeded | Verify SageMaker endpoint instance quotas for the selected instance type and Region. |
| Insufficient Capacity | Review supported instance types and regional capacity. Do not select a more expensive instance without budget approval. |
| ValidationException | Verify the endpoint name, Region, endpoint status, and request parameters. |
| ModelError | Verify the serving container's expected JSON payload and review CloudWatch logs. |
| Endpoint Not InService | Wait for deployment to complete or investigate the reported failure reason. |
| NoCredentialsError | Verify the AWS CLI profile and configured credentials. |
| ExpiredTokenException | Refresh the assumed-role credentials. |
| ModuleNotFoundError | Install Boto3 in the active Python environment. |
| Unexpected Model Output | Review the prompt, inference parameters, and model capabilities. |
| Missing CloudWatch Metrics | Allow time for metric publication and verify monitoring permissions. |
| Model Unavailable in JumpStart | Verify regional availability and model catalog changes. |
| Unexpected Hosting Charges | Verify whether the endpoint or other provisioned resources remain active. |

If deployment fails, inspect the reported failure reason and remove any partially created lab resources.

Do not repeatedly deploy resources or select larger instances without reviewing the associated costs.

## Production Enhancements

This exercise demonstrates a simplified real-time model deployment on Amazon SageMaker AI.

A production implementation may include:

1. Representative model evaluation datasets.
2. Model versioning and controlled deployment.
3. SageMaker Model Registry.
4. Appropriate inference instance selection.
5. Endpoint autoscaling based on workload requirements.
6. Secure model artifact storage and encryption.
7. Network isolation and private connectivity.
8. Load testing and latency distribution analysis.
9. Continuous monitoring using Amazon CloudWatch.
10. Monitoring for model quality and operational errors.
11. Application-side input and output validation.
12. Automated rollback and deployment recovery.
13. Infrastructure as code.
14. Cost attribution and budget monitoring.
15. Evaluation of alternative inference deployment options where supported.

Production model deployment decisions should consider model quality, operational requirements, supported instance types, workload utilization, and total cost of ownership.

## Cleanup

**Important:** Real-time inference endpoints must be deleted immediately after completing this exercise.

Perform cleanup even if the model deployment, inference testing, or monitoring does not complete successfully.

### Option 1: Clean Up Using the AWS Management Console

Using an authorized administrative identity:

1. Open the Amazon SageMaker AI console.
2. Navigate to Inference and Endpoints.
3. Select `flan-t5-demo`.
4. Record the associated endpoint configuration and model names.
5. Delete the endpoint.
6. Wait until endpoint deletion completes.
7. Delete the associated endpoint configuration.
8. Delete the associated SageMaker model resource.
9. Remove temporary model artifacts and other resources created exclusively for this lab.
10. Detach `GenAILabSageMakerPolicy` from `GenAILabRole` if it is no longer required.
11. Delete the lab-specific IAM policy if it is no longer used.

### Option 2: Clean Up Using the AWS CLI

Use an authorized administrative AWS CLI profile.

Before proceeding, verify the administrative identity:

```bash
aws sts get-caller-identity \
    --profile YOUR-ADMIN-PROFILE
```

Confirm that the account ID corresponds to the intended sandbox account.

Replace `YOUR-ADMIN-PROFILE` with the appropriate administrative profile.

Delete the endpoint:

```bash
aws sagemaker delete-endpoint \
    --endpoint-name flan-t5-demo \
    --region us-east-1 \
    --profile YOUR-ADMIN-PROFILE
```

Wait for endpoint deletion to complete:

```bash
aws sagemaker wait endpoint-deleted \
    --endpoint-name flan-t5-demo \
    --region us-east-1 \
    --profile YOUR-ADMIN-PROFILE
```

Delete the associated endpoint configuration:

```bash
aws sagemaker delete-endpoint-config \
    --endpoint-config-name YOUR-ENDPOINT-CONFIG \
    --region us-east-1 \
    --profile YOUR-ADMIN-PROFILE
```

Delete the associated SageMaker model resource:

```bash
aws sagemaker delete-model \
    --model-name YOUR-MODEL-NAME \
    --region us-east-1 \
    --profile YOUR-ADMIN-PROFILE
```

Replace `YOUR-ENDPOINT-CONFIG` and `YOUR-MODEL-NAME` with the actual resource names recorded earlier.

Delete only resources created exclusively for this exercise.

If administrative CLI access is unavailable, perform these cleanup operations through the AWS Management Console.

### Review Remaining Resources

Deleting an endpoint does not automatically remove all associated SageMaker model resources, endpoint configurations, or stored model artifacts.

Review any temporary resources created for the exercise, including:

- SageMaker Studio applications.
- Amazon S3 objects and model artifacts.
- CloudWatch log groups.
- Dedicated IAM policies.
- Dedicated SageMaker execution roles.
- Other supporting deployment resources.

Remove them only if they are no longer required.

Preserve the SageMaker execution role until endpoint cleanup has completed.

Do not delete shared execution roles, Studio domains, or resources used by other labs.

### Verify Cleanup and Review AWS Billing

Open the SageMaker AI console and confirm that the lab endpoint has been removed.

Review AWS billing to verify that no unnecessary hosting resources remain.

Billing information may not reflect resource deletion immediately.

Deactivate the Python virtual environment:

```bash
deactivate
```

**Final Cost Warning:** Closing SageMaker Studio, terminating the Python application, stopping inference requests, or deleting local files does not delete a deployed real-time endpoint or stop its hosting charges.

The endpoint must be explicitly deleted.

## Expected Learning Outcome

After completing this optional lab, learners should be able to select a pre-trained model using SageMaker JumpStart, deploy a real-time inference endpoint, configure resource-specific IAM permissions, invoke the endpoint programmatically, and evaluate generated responses.

Learners should also understand the operational responsibilities associated with dedicated model hosting, including monitoring, resource utilization, endpoint lifecycle management, and hosting costs.

These capabilities provide a foundation for deploying and operating pre-trained and customized machine learning models using Amazon SageMaker AI.

## AWS Documentation and References

- [Amazon SageMaker AI Developer Guide](https://docs.aws.amazon.com/sagemaker/latest/dg/whatis.html)
- [SageMaker JumpStart](https://docs.aws.amazon.com/sagemaker/latest/dg/studio-jumpstart.html)
- [SageMaker Real-Time Inference](https://docs.aws.amazon.com/sagemaker/latest/dg/realtime-endpoints.html)
- [SageMaker Runtime InvokeEndpoint API](https://docs.aws.amazon.com/sagemaker/latest/APIReference/API_runtime_InvokeEndpoint.html)
- [Amazon SageMaker AI Pricing](https://aws.amazon.com/sagemaker/ai/pricing/)
- [Amazon CloudWatch Pricing](https://aws.amazon.com/cloudwatch/pricing/)
- [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)
- [Boto3 Documentation](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html)
- [Google Flan-T5 Small Model Card](https://huggingface.co/google/flan-t5-small)

## Copyright

Copyright © 2026 KnoDAX. All rights reserved.

This hands-on lab is companion educational material for the book **Mastering AWS Certified Generative AI Developer – Professional (AIP-C01)** by SK Singh.

AWS services, interfaces, model availability, supported instance types, service quotas, and pricing may change over time. Readers should consult official AWS documentation for the latest information.

This publication is independent and is not affiliated with or endorsed by Amazon Web Services.
