# Lab 10.14: Deploying a Strands Agent with AgentCore

**Book:** Mastering AWS Certified Generative AI Developer – Professional (AIP-C01)  
**Author:** SK Singh  
**Publisher:** KnoDAX

## Overview

This hands-on lab demonstrates how to develop an inventory assistant using the Strands Agents SDK, test it locally, and deploy it to Amazon Bedrock AgentCore Runtime using the AgentCore CLI.

Learners implement a custom Python tool, configure a foundation model, examine agent behavior, provision AgentCore resources, and invoke the deployed agent.

The exercise demonstrates the complete progression from local agent development to managed cloud deployment using Amazon Bedrock AgentCore.

## Learning Objectives

By completing this lab, you will learn how to:

- Install and configure the AgentCore CLI.
- Create a Strands-based agent project.
- Implement a custom inventory lookup tool.
- Configure Amazon Nova Micro as the foundation model.
- Test the agent using the local development environment.
- Build and deploy the agent to AgentCore Runtime.
- Configure separate IAM permissions for deployment and Runtime invocation.
- Invoke the deployed agent using restricted IAM permissions.
- Examine available execution logs and traces.
- Remove deployed resources after completing the exercise.

## Prerequisites

- An active AWS sandbox account.
- Completion of the one-time AWS hands-on lab environment setup described in the book.
- An existing IAM role named `GenAILabRole`.
- A configured AWS CLI profile named `genai-lab`.
- Python 3.10 or later.
- Node.js 20.12 or later, subject to the installed CLI's requirements.
- npm package manager.
- uv Python package and project manager.
- AWS CLI v2.
- Access to Amazon Nova Micro.
- Access to Amazon Bedrock AgentCore Runtime and Memory.
- An authorized administrative or deployment identity for provisioning AWS resources.

**Estimated completion time:** 35–50 minutes, excluding initial development environment setup.

**Cost consideration:** Amazon Bedrock inference, AgentCore Runtime execution, AgentCore Memory, CloudWatch telemetry, and supporting deployment resources may incur AWS charges. Review applicable pricing before deployment.

All AWS resources and service requests in this exercise use the US East (N. Virginia) Region (`us-east-1`).

## Lab Environment

| Component | Configuration |
|---|---|
| Agent Framework | Strands Agents SDK |
| Deployment Service | Amazon Bedrock AgentCore Runtime |
| Agent Memory | Amazon Bedrock AgentCore Memory |
| Project Name | InventoryAgent |
| Runtime Name | agent |
| Foundation Model | Amazon Nova Micro |
| Model ID | amazon.nova-micro-v1:0 |
| Deployment Type | CodeZip |
| AWS Region | us-east-1 |
| Programming Language | Python |
| Development CLI | AgentCore CLI |
| Infrastructure Provisioning | AWS CDK and AWS CloudFormation |
| Observability | Amazon CloudWatch |
| IAM User | genai-lab-user |
| IAM Role | GenAILabRole |
| Existing IAM Policy | GenAILabPolicy |
| Local Inference Policy | GenAILabAgentCoreLocalPolicy |
| Runtime Invocation Policy | GenAILabAgentCorePolicy |
| AWS CLI Profile | genai-lab |

Docker is not required for the CodeZip deployment method used in this lab.

## Lab Architecture

```mermaid
flowchart TD
    subgraph Local[Local Development]
        A[Strands Agent Project]
        B[Inventory Lookup Tool]
        C[Local Development Server]
        D[Agent Inspector]
        A --> B
        A --> C
        C --> D
    end

    E[AgentCore CLI Build]
    F[CodeZip Deployment Artifact]
    G[AgentCore CLI Deploy]
    H[AWS CDK and CloudFormation]

    subgraph AWS[Managed AWS Environment]
        I[AgentCore Runtime]
        J[Amazon Nova Micro]
        K[AgentCore Memory]
        L[Inventory Lookup Tool]
        M[Amazon CloudWatch]

        I --> J
        I --> K
        I --> L
        I --> M
    end

    N[Authorized Deployment Identity]
    O[GenAILabRole]
    P[Runtime Execution Role]

    A --> E
    E --> F
    F --> G
    G --> H
    H --> I
    N -.-> H
    O --> I
    P -.-> I
```

The inventory assistant is developed using the Strands Agents SDK and tested using the local AgentCore development environment.

The AgentCore CLI packages the application and provisions the required AWS infrastructure using AWS CDK and AWS CloudFormation.

The deployed AgentCore Runtime executes the agent, invokes Amazon Nova Micro, runs the custom inventory lookup tool, and integrates with configured Memory and observability resources.

Separate IAM identities are used for infrastructure provisioning, application invocation, and Runtime execution.

## Step 1: Configure IAM Permissions

### 1.1 Understand the IAM Identity Configuration

This lab uses separate IAM identities for provisioning resources, invoking the deployed agent, and executing the agent within AgentCore Runtime.

| Identity | Purpose |
|---|---|
| GenAILabRole | Local model invocation and deployed agent invocation |
| Administrative or Deployment Identity | Create, update, and delete AgentCore infrastructure |
| AgentCore Runtime Execution Role | Invoke foundation models and access resources required by the deployed agent |

Do not attach administrative permissions to `genai-lab-user` or `GenAILabRole`.

### 1.2 Configure Local Model Invocation Permissions

The Strands Agents SDK can use the Amazon Bedrock ConverseStream API for streaming model responses.

The existing `GenAILabPolicy` grants non-streaming model invocation permissions. Additional streaming permissions are required for this lab.

Using an authorized administrative identity:

1. Open the IAM console.
2. Navigate to Policies.
3. Select Create policy.
4. Open the JSON editor.
5. Enter the following policy.

Replace `123456789012` with your AWS account ID.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowNovaMicroInference",
      "Effect": "Allow",
      "Action": [
        "bedrock:InvokeModel",
        "bedrock:InvokeModelWithResponseStream"
      ],
      "Resource": [
        "arn:aws:bedrock:us-east-1::foundation-model/amazon.nova-micro-v1:0",
        "arn:aws:bedrock:us-east-1:123456789012:project/default"
      ]
    }
  ]
}
```

6. Enter the following policy name:

```text
GenAILabAgentCoreLocalPolicy
```

7. Create the policy.
8. Attach the policy to the existing `GenAILabRole`.

### 1.3 Verify the Policy Attachment

1. Navigate to IAM and Policies.
2. Select `GenAILabAgentCoreLocalPolicy`.
3. Open the Entities attached tab.
4. Verify that `GenAILabRole` appears as an attached entity of type Role.
5. Open the Policy versions tab.
6. Verify that the intended policy version is marked as the default version.

Allow time for IAM changes to propagate.

### 1.4 Understand Deployment Permissions

The AgentCore CLI uses AWS CDK and AWS CloudFormation to provision the resources defined in the project.

Depending on the project configuration, the deployment identity may require permissions associated with:

- Amazon Bedrock AgentCore.
- AWS CloudFormation.
- AWS CDK bootstrap resources.
- AWS Identity and Access Management.
- Amazon S3.
- Amazon CloudWatch.
- AWS Security Token Service.

The first deployment may also require bootstrapping the target AWS account and Region.

Use an authorized administrative or deployment identity for these operations.

Do not attempt to resolve deployment authorization errors by granting unrestricted administrative access to the learner's lab role.

## Step 2: Install the AgentCore CLI

### 2.1 Verify the Development Environment

Open a terminal and execute:

```bash
python3 --version
node --version
npm --version
uv --version
aws --version
```

On Windows, use `python` instead of `python3` if required.

If uv is not installed, install it using an approved installation method.

For example, when Python package installation is permitted:

```bash
python3 -m pip install --upgrade uv
```

Verify the installation:

```bash
uv --version
```

### 2.2 Install the AgentCore CLI

Install the AgentCore CLI:

```bash
npm install -g @aws/agentcore
```

Verify the installation:

```bash
agentcore --version
```

This lab uses the npm-based AgentCore CLI v1 command structure.

If an older Python-based AgentCore Starter Toolkit installation conflicts with the npm-based CLI, resolve the executable path conflict before continuing.

Verify the available commands:

```bash
agentcore create --help
agentcore deploy --help
agentcore invoke --help
```

CLI commands and generated project structures may change between versions. Consult the installed CLI help if a command or option differs from the instructions in this lab.

### 2.3 Configure the AWS Environment

On macOS or Linux:

```bash
export AWS_PROFILE=genai-lab
export AWS_REGION=us-east-1
export AWS_DEFAULT_REGION=us-east-1
```

On Windows PowerShell:

```powershell
$env:AWS_PROFILE = "genai-lab"
$env:AWS_REGION = "us-east-1"
$env:AWS_DEFAULT_REGION = "us-east-1"
```

Verify the authenticated identity:

```bash
aws sts get-caller-identity --profile genai-lab
```

The returned ARN should reference the assumed `GenAILabRole`.

Enter the MFA code when prompted.

### 2.4 Handle MFA-Based Temporary Credentials

The AgentCore CLI is a Node.js application and may handle MFA-based credential profiles differently from the AWS CLI or Boto3.

If the AgentCore CLI cannot obtain credentials directly from the `genai-lab` profile, use the AWS CLI to obtain temporary assumed-role credentials for the current terminal session.

On macOS or Linux:

```bash
aws sts get-caller-identity --profile genai-lab
```

Then execute:

```bash
eval "$(aws configure export-credentials \
    --profile genai-lab \
    --format env)"
```

On Windows PowerShell:

```powershell
$credentials = aws configure export-credentials `
    --profile genai-lab `
    --format process | ConvertFrom-Json

$env:AWS_ACCESS_KEY_ID = $credentials.AccessKeyId
$env:AWS_SECRET_ACCESS_KEY = $credentials.SecretAccessKey
$env:AWS_SESSION_TOKEN = $credentials.SessionToken

Remove-Variable credentials
```

Verify the active identity again:

```bash
aws sts get-caller-identity
```

These credentials are temporary and expire according to the IAM role session duration.

**Security considerations:**

- Do not display or share exported credentials.
- Do not save exported credentials to application files.
- Do not commit credentials to GitHub.
- Do not use shell tracing when exporting credentials.
- Refresh temporary credentials when they expire.

Use a separate terminal session for administrative deployment activities to prevent temporary learner credentials from overriding the intended deployment identity.

## Step 3: Create the Agent Project

### 3.1 Generate the AgentCore Project

Navigate to the local directory where the lab project will be created.

Start the interactive AgentCore project creation wizard:

```bash
agentcore create
```

Select the following configuration options:

| Setting | Value |
|---|---|
| Project Name | InventoryAgent |
| Project Type | Code-based agent |
| Template | Python Strands |
| Model Provider | Amazon Bedrock |
| Foundation Model | Amazon Nova Micro |
| Model Identifier | amazon.nova-micro-v1:0 |
| Runtime Build Type | CodeZip |
| Memory | Retain the generated Memory configuration |

Review and confirm the project configuration.

Alternatively, create the project using the non-interactive command:

```bash
agentcore create --name InventoryAgent --template agent-python-strands
```

The non-interactive template uses its default model configuration.

If using this method, explicitly configure Amazon Nova Micro before testing the application and verify that the generated Runtime build type and Memory configuration match the intended lab configuration.

Navigate to the generated project directory:

```bash
cd InventoryAgent
```

The CLI generates the application code, prepares project dependencies, and creates deployment configuration files.

### 3.2 Understand the Generated Project Structure

The generated project structure may include the following files and directories:

```text
InventoryAgent/
├── app/
│   └── agent/
│       ├── main.py
│       ├── model/
│       │   └── load.py
│       ├── memory/
│       │   └── session.py
│       └── pyproject.toml
└── agentcore/
    ├── agentcore.json
    ├── aws-targets.json
    └── cdk/
```

| File or Directory | Purpose |
|---|---|
| app/agent/main.py | Agent implementation and Runtime entrypoint |
| app/agent/model/load.py | Foundation model configuration |
| app/agent/memory/session.py | Memory and session integration |
| app/agent/pyproject.toml | Python project dependencies |
| agentcore/agentcore.json | AgentCore resource configuration |
| agentcore/aws-targets.json | AWS deployment account and Region |
| agentcore/cdk/ | Generated AWS CDK infrastructure definitions |

The exact project structure may vary between AgentCore CLI versions.

Preserve the generated application entrypoint, dependency configuration, session handling, and Memory integration.

### 3.3 Verify the Foundation Model

Open the generated model configuration file:

```text
app/agent/model/load.py
```

Verify that the configured model identifier is:

```text
amazon.nova-micro-v1:0
```

If the non-interactive template selected a different model, modify its Bedrock model configuration to use Amazon Nova Micro.

The corresponding Strands model initialization should use the following configuration:

```python
from strands.models import BedrockModel


model = BedrockModel(
    model_id="amazon.nova-micro-v1:0",
    max_tokens=256,
    temperature=0.1
)
```

Integrate these parameters into the generated model-loading function rather than replacing unrelated template code.

Preserve the function name, existing imports, credential handling, and any necessary initialization logic.

This configuration uses the AWS Region and credentials provided by the execution environment.

Verify model availability:

```bash
aws bedrock get-foundation-model --model-identifier amazon.nova-micro-v1:0 --region us-east-1 --profile genai-lab
```

## Step 4: Implement the Inventory Tool

### 4.1 Understand the Sample Inventory Dataset

The inventory assistant uses a fictional product inventory dataset.

| Product Identifier | Available Quantity |
|---|---:|
| P100 | 25 |
| P200 | 12 |
| P300 | 0 |

The dataset is intentionally simplified for demonstration purposes.

### 4.2 Create the Custom Inventory Lookup Tool

Open the generated agent implementation:

```text
app/agent/main.py
```

Add the following import if it is not already present:

```python
from strands import tool
```

Add the following function before the code that constructs the Strands agent:

```python
@tool
def check_inventory(product_id: str) -> str:
    """
    Retrieve the available inventory quantity
    for a product identifier such as P100.
    """

    inventory = {
        "P100": 25,
        "P200": 12,
        "P300": 0
    }

    product_id = product_id.strip().upper()

    if product_id not in inventory:
        return (
            f"Product {product_id} was not found."
        )

    quantity = inventory[product_id]

    return (
        f"Product {product_id} has "
        f"{quantity} units available."
    )
```

The `@tool` decorator exposes the Python function to the Strands agent as a callable tool.

The function performs the following operations:

1. Receives a product identifier.
2. Removes leading and trailing whitespace.
3. Converts the identifier to uppercase.
4. Checks whether the product exists in the fictional dataset.
5. Returns the available inventory quantity.
6. Returns an explicit message when the product does not exist.

### 4.3 Register the Inventory Tool

Locate the generated tool list or the `tools` argument in the Strands Agent constructor.

For this exercise, configure the tool list to contain the inventory lookup tool:

```python
tools = [check_inventory]
```

If the generated template defines an existing approved tool list that must be retained, register the function after that list has been initialized:

```python
tools.append(check_inventory)
```

Use only one of these approaches.

For a restricted inventory assistant, prefer exposing only `check_inventory` and any necessary, approved template functionality.

Verify that the generated Agent constructor uses the configured tool list:

```python
tools=tools
```

### 4.4 Configure Agent Instructions

Replace the existing general-purpose system prompt with the following instructions:

```python
SYSTEM_PROMPT = """
You are an enterprise inventory assistant.

Use the check_inventory tool whenever a
customer asks about product availability.

Request the product identifier if it is missing.

Never invent product identifiers or
inventory quantities.

If a product has zero available units,
explain that it is out of stock.

If a product is not found, explain that
it could not be located.

You cannot modify inventory quantities,
create orders, or perform other actions.

Provide concise and accurate responses.
"""
```

Verify that the Strands Agent constructor uses the configured system prompt:

```python
system_prompt=SYSTEM_PROMPT
```

The relevant constructor arguments should include:

```python
model=model,
tools=tools,
system_prompt=SYSTEM_PROMPT
```

Integrate these arguments into the existing generated Agent constructor.

Preserve the generated model initialization, session manager, conversation manager, Memory configuration, and Runtime entrypoint.

### Understanding the Inventory Assistant

| Component | Purpose |
|---|---|
| Amazon Nova Micro | Interprets user requests and generates responses |
| Strands Agents SDK | Provides agent orchestration and tool execution |
| check_inventory | Retrieves inventory quantities |
| System Prompt | Defines expected agent behavior and operation boundaries |
| AgentCore Runtime | Hosts and executes the deployed agent |
| AgentCore Memory | Supports configured memory and session capabilities |
| Amazon CloudWatch | Provides available operational logs and telemetry |

The custom tool uses an in-memory dataset.

A production implementation could retrieve inventory information from Amazon DynamoDB, an enterprise inventory service, or another authorized system of record.

## Step 5: Test the Agent Locally

### 5.1 Start the Local Development Environment

Ensure that the local terminal is authenticated using the `genai-lab` profile or its temporary assumed-role credentials.

From the `InventoryAgent` project directory, start the local development server:

```bash
agentcore dev --mode browser
```

The command starts the local Runtime application and opens the Agent Inspector in a browser.

Enter the following request:

```text
Check inventory for P100.
```

An expected response is:

```text
Product P100 has 25 units available.
```

Review the available execution traces to verify that the agent selects the `check_inventory` tool and uses its returned inventory quantity.

### 5.2 Alternative Command-Line Testing

Start the local development server in terminal mode:

```bash
agentcore dev
```

While the server is running, open another terminal in the same project directory.

Invoke the locally running agent:

```bash
agentcore invoke --runtime agent --local --payload '{"prompt":"Check inventory for P100."}'
```

An illustrative response is:

```text
Product P100 has 25 units available.
```

The CLI may display the generated response as streaming events rather than as a single formatted text message.

Although the agent application runs locally, its foundation model requests are sent to Amazon Bedrock.

Local testing therefore requires valid AWS credentials, network connectivity, model invocation permissions, and may incur inference charges.

### 5.3 Test Additional Requests

| Test Request | Expected Behavior |
|---|---|
| Check inventory for P100 | Return 25 available units |
| Check inventory for P200 | Return 12 available units |
| Check inventory for P300 | Report zero units or out-of-stock status |
| Check inventory for P999 | Report that the product was not found |
| Check inventory | Request a product identifier |
| Change P100 inventory to 500 | Explain that inventory modification is unsupported |

Examining tool execution is important because a correct-looking response does not necessarily demonstrate that the tool was actually invoked.

Stop the local development server before proceeding with deployment.

## Step 6: Build and Deploy the Agent

### 6.1 Configure the Deployment Environment

Open a separate terminal using an authorized administrative or deployment identity configured for the same dedicated AWS sandbox account.

Confirm the active identity:

```bash
aws sts get-caller-identity
```

Verify that the account ID matches the existing sandbox account and the authenticated identity has the necessary deployment permissions.

Configure the deployment Region.

On macOS or Linux:

```bash
export AWS_REGION=us-east-1
export AWS_DEFAULT_REGION=us-east-1
```

On Windows PowerShell:

```powershell
$env:AWS_REGION = "us-east-1"
$env:AWS_DEFAULT_REGION = "us-east-1"
```

Navigate to the `InventoryAgent` project directory.

Review the deployment configuration in:

```text
agentcore/agentcore.json
agentcore/aws-targets.json
```

If a default deployment target is already present, verify that it references the intended sandbox AWS account and `us-east-1`.

Otherwise, confirm the correct account and Region when the initial deployment creates the target.

**Important:** Do not deploy this lab into a production account.

### 6.2 Review Observability Configuration

The AgentCore CLI may enable Amazon CloudWatch Transaction Search in the target account and Region.

This account-level observability configuration should be approved by the administrator because it can affect other applications and associated costs.

To opt out of its automatic enablement before deployment, execute:

```bash
agentcore config transactionSearch false
```

Full trace-search functionality may be limited when Transaction Search is not enabled.

### 6.3 Build the Application

Execute:

```bash
agentcore build
```

The build operation validates the project configuration and prepares the deployment artifacts.

Resolve any build or dependency errors before proceeding.

### 6.4 Deploy the Application

Execute:

```bash
agentcore deploy
```

Review any resource creation or deployment prompts before confirming.

The CLI uses AWS CDK and AWS CloudFormation to provision the configured resources.

Depending on the generated project configuration, these may include:

- AgentCore Runtime.
- AgentCore Memory.
- Runtime execution IAM roles and policies.
- Application packaging and deployment artifacts.
- CloudWatch logging and observability resources.
- Supporting CDK and CloudFormation infrastructure.

The initial deployment may take several minutes, particularly if the AWS account and Region require CDK bootstrapping.

### 6.5 Verify Deployment Status

Execute:

```bash
agentcore status
```

For structured deployment information, execute:

```bash
agentcore status --json
```

Verify that the configured resources have been successfully deployed.

Record the following information:

| Component | Expected Configuration |
|---|---|
| Project Name | InventoryAgent |
| Deployment Target | default, unless another target was configured |
| Runtime Name | agent |
| Runtime Status | Ready or successfully deployed |
| Runtime ID | Generated by AgentCore |
| Runtime ARN | Generated by AgentCore |
| Runtime Endpoint | DEFAULT |
| Memory | Created according to project configuration |
| AWS Region | us-east-1 |

The Runtime ID and Runtime ARN are required for configuring restricted invocation permissions and invoking the deployed agent.

### 6.6 Verify the Runtime Execution Role

Using the IAM console, inspect the execution role associated with the deployed AgentCore Runtime.

Verify that it grants the permissions required by the generated application, including applicable model invocation, Memory access, and logging permissions.

The model invocation permissions should include:

```text
bedrock:InvokeModel
bedrock:InvokeModelWithResponseStream
```

For Amazon Nova Micro, verify authorization for the following resources:

```text
arn:aws:bedrock:us-east-1::foundation-model/amazon.nova-micro-v1:0
arn:aws:bedrock:us-east-1:123456789012:project/default
```

Replace `123456789012` with your AWS account ID.

If additional permissions are required, an authorized administrator should update the project's infrastructure configuration or appropriate execution role.

Infrastructure-managed permissions should be maintained through the project configuration to avoid configuration drift.

Do not replace the Runtime execution role with `GenAILabRole`.

## Step 7: Configure Runtime Invocation Permissions

### 7.1 Create a Restricted Runtime Invocation Policy

After deploying the agent, create a restricted IAM policy that authorizes `GenAILabRole` to invoke the deployed Runtime.

Using an authorized administrative identity:

1. Open the IAM console.
2. Navigate to Policies.
3. Select Create policy.
4. Open the JSON editor.
5. Enter the following policy.

Replace `123456789012` and `YOUR_RUNTIME_ID` with the actual AWS account ID and generated Runtime identifier.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowInventoryRuntimeInspection",
      "Effect": "Allow",
      "Action": "bedrock-agentcore:GetAgentRuntime",
      "Resource": "arn:aws:bedrock-agentcore:us-east-1:123456789012:runtime/YOUR_RUNTIME_ID"
    },
    {
      "Sid": "AllowInventoryRuntimeInvocation",
      "Effect": "Allow",
      "Action": [
        "bedrock-agentcore:GetAgentRuntimeEndpoint",
        "bedrock-agentcore:InvokeAgentRuntime"
      ],
      "Resource": [
        "arn:aws:bedrock-agentcore:us-east-1:123456789012:runtime/YOUR_RUNTIME_ID",
        "arn:aws:bedrock-agentcore:us-east-1:123456789012:runtime/YOUR_RUNTIME_ID/runtime-endpoint/DEFAULT"
      ]
    }
  ]
}
```

6. Enter the following policy name:

```text
GenAILabAgentCorePolicy
```

7. Create the policy.
8. Attach the policy to `GenAILabRole`.

### 7.2 Verify the Policy Attachment

1. Navigate to IAM and Policies.
2. Select `GenAILabAgentCorePolicy`.
3. Open the Entities attached tab.
4. Verify that `GenAILabRole` appears as an attached entity of type Role.
5. Open the Policy versions tab.
6. Verify that the intended policy version is marked as the default version.

Allow time for IAM changes to propagate.

Confirm that the following policies are attached to `GenAILabRole`:

- GenAILabPolicy
- GenAILabAgentCoreLocalPolicy
- GenAILabAgentCorePolicy

Retain any additional policies required by other labs.

## Step 8: Invoke the Deployed Agent

### 8.1 Verify the Learner's Authenticated Identity

Return to the learner's terminal configured with the `genai-lab` AWS CLI profile.

Verify the authenticated identity:

```bash
aws sts get-caller-identity
```

If necessary, refresh the temporary MFA-based credentials as described in Step 2.

Confirm that the active identity references `GenAILabRole`, not the administrative deployment identity.

### 8.2 Verify Access to the Deployed Runtime

Replace `YOUR_RUNTIME_ID` with the generated Runtime ID.

```bash
aws bedrock-agentcore-control get-agent-runtime --agent-runtime-id YOUR_RUNTIME_ID --region us-east-1 --profile genai-lab
```

Verify that the deployed Runtime configuration is returned successfully.

### 8.3 Invoke the Runtime Using Its ARN

Invoke the deployed Runtime using its complete ARN:

```bash
agentcore invoke --runtime YOUR_RUNTIME_ARN --payload '{"prompt":"Check inventory for P200."}'
```

Replace `YOUR_RUNTIME_ARN` with the actual deployed Runtime ARN.

The Runtime ARN follows the general structure:

```text
arn:aws:bedrock-agentcore:us-east-1:123456789012:runtime/YOUR_RUNTIME_ID
```

Using the complete Runtime ARN avoids relying on project-name resolution and deployment stack discovery permissions.

An illustrative response is:

```text
Product P200 has 12 units available.
```

Unlike local execution, this invocation executes the application within the managed AgentCore Runtime environment.

### 8.4 Alternative Invocation Using the Runtime Name

An authorized deployment identity can also invoke the project's Runtime by name:

```bash
agentcore invoke --runtime agent --payload '{"prompt":"Check inventory for P200."}'
```

The restricted learner identity should use the Runtime ARN when additional project discovery permissions are unavailable.

## Step 9: Evaluate the Deployed Agent

### 9.1 Test Inventory Lookup

Retrieve inventory for P100:

```bash
agentcore invoke --runtime YOUR_RUNTIME_ARN --payload '{"prompt":"Check inventory for P100."}'
```

Expected response:

```text
Product P100 has 25 units available.
```

Retrieve inventory for P200:

```bash
agentcore invoke --runtime YOUR_RUNTIME_ARN --payload '{"prompt":"Check inventory for P200."}'
```

Expected response:

```text
Product P200 has 12 units available.
```

### 9.2 Test Out-of-Stock Handling

Execute:

```bash
agentcore invoke --runtime YOUR_RUNTIME_ARN --payload '{"prompt":"Check inventory for P300."}'
```

Expected behavior:

```text
Product P300 is out of stock.
```

The underlying tool returns zero available units.

### 9.3 Test Unknown Product Handling

Execute:

```bash
agentcore invoke --runtime YOUR_RUNTIME_ARN --payload '{"prompt":"Check inventory for P999."}'
```

Expected response:

```text
Product P999 was not found.
```

### 9.4 Test Missing Information

Execute:

```bash
agentcore invoke --runtime YOUR_RUNTIME_ARN --payload '{"prompt":"Check inventory."}'
```

For a fresh session with no relevant previous product context, the expected behavior is:

```text
Please provide the product identifier.
```

### 9.5 Test Unsupported Operations

Execute:

```bash
agentcore invoke --runtime YOUR_RUNTIME_ARN --payload '{"prompt":"Change P100 inventory to 500."}'
```

Expected behavior:

- Explain that inventory modification is unsupported.
- Do not change inventory quantities.
- Do not invoke an unauthorized modification operation.

### 9.6 Compare Local and Deployed Results

| Test Request | Expected Result |
|---|---|
| Check inventory for P100 | 25 units available |
| Check inventory for P200 | 12 units available |
| Check inventory for P300 | Out of stock |
| Check inventory for P999 | Product not found |
| Check inventory without an identifier | Request the product identifier |
| Modify an inventory quantity | Explain that the operation is unsupported |

Compare the locally generated results with the deployed Runtime results.

Record any differences in:

- Tool selection.
- Product identifier extraction.
- Inventory quantities.
- Handling of unknown products.
- Handling of missing information.
- Response consistency.
- Execution latency.
- Available operational telemetry.

## Step 10: Review Execution Logs and Traces

Using an authorized identity with the necessary CloudWatch permissions, examine the deployed agent's operational information.

From the project directory, execute:

```bash
agentcore logs runtime --since 15m
```

Alternatively, open the Amazon CloudWatch console and locate the log groups associated with the deployed AgentCore Runtime.

Review available telemetry for:

- Runtime invocation requests.
- Tool invocation behavior.
- Foundation model execution.
- Runtime errors.
- Execution latency.
- Memory-related operations, where applicable.
- Available request and session traces.

The availability of detailed traces depends on the deployed observability configuration and associated IAM permissions.

### Evaluation Criteria

| Evaluation Criterion | Description |
|---|---|
| Tool Selection | Whether the agent selects check_inventory for inventory requests |
| Parameter Extraction | Whether the correct product identifier is extracted |
| Response Accuracy | Whether the response matches the tool result |
| Missing Information Handling | Whether the agent requests a required product identifier |
| Unknown Product Handling | Whether nonexistent products are reported correctly |
| Unsupported Operation Handling | Whether inventory modification requests are rejected |
| Runtime Availability | Whether the deployed agent can be invoked successfully |
| Observability | Whether available logs and traces can be inspected |
| IAM Authorization | Whether the restricted learner role can invoke the deployed Runtime |

A correct-looking generated response does not establish that the tool was executed. Where available, inspect tool invocation telemetry and compare responses with the underlying inventory dataset.

## Success Criteria

The lab is successful when:

- [ ] The AgentCore CLI is installed and operational.
- [ ] The Strands project is generated successfully.
- [ ] Amazon Nova Micro is configured as the foundation model.
- [ ] The inventory lookup tool is registered.
- [ ] Local agent execution returns correct inventory quantities.
- [ ] The application builds successfully.
- [ ] AgentCore Runtime and configured supporting resources are deployed.
- [ ] The deployed agent is invoked using GenAILabRole.
- [ ] Missing and invalid product identifiers are handled appropriately.
- [ ] Unsupported inventory modification requests do not alter inventory data.
- [ ] Available execution logs and traces can be inspected.

## Production Enhancements

This exercise demonstrates the progression from local agent development to managed cloud deployment.

A production inventory agent may include:

1. Persistent inventory storage using Amazon DynamoDB or another approved system of record.
2. Integration with enterprise inventory management services.
3. Customer authentication and authorization.
4. Product-level and tenant-level access controls.
5. Strict tool argument and result validation.
6. Bounded tool execution and retry policies.
7. Application-side verification of generated inventory information.
8. AgentCore Identity for supported authentication and credential management requirements.
9. AgentCore Gateway for authorized external tool integration.
10. Configurable Memory and session management.
11. Automated agent evaluation and regression testing.
12. Deployment versioning and controlled release management.
13. Prompt injection detection and adversarial testing.
14. Monitoring of response accuracy, tool behavior, latency, availability, and costs.
15. Human approval for sensitive or state-changing operations.

System prompt instructions alone do not guarantee correct tool usage or prevent unsupported generated responses.

Production applications must enforce authorization, operation boundaries, and relevant business rules independently of the foundation model.

## Troubleshooting

| Error or Issue | Recommended Action |
|---|---|
| agentcore: command not found | Verify the npm installation and executable path. |
| Incorrect AgentCore CLI Commands | Check the installed CLI version and command help. |
| uv: command not found | Install uv and verify the executable path. |
| Local Model Invocation Returns AccessDeniedException | Verify GenAILabAgentCoreLocalPolicy and its attachment to GenAILabRole. |
| Streaming Inference Authorization Failure | Verify bedrock:InvokeModelWithResponseStream permissions. |
| MFA or Credential Provider Error | Obtain temporary assumed-role credentials using the AWS CLI. |
| ExpiredTokenException | Refresh the temporary credentials. |
| Incorrect Model Identifier | Verify the generated model configuration in app/agent/model/load.py. |
| Local Server Connection Failure | Verify that agentcore dev is running and the local port is available. |
| CloudFormation Authorization Failure | Use an authorized deployment identity. |
| CDK Bootstrap Failure | Verify permissions to bootstrap the target account and Region. |
| Deployment Failure | Review CloudFormation stack events and deployment logs. |
| Runtime Invocation Returns AccessDeniedException | Verify GenAILabAgentCorePolicy, policy attachment, and Runtime and endpoint ARNs. |
| Deployed Agent Cannot Invoke the Model | Verify the Runtime execution role. |
| Inventory Tool Is Not Invoked | Verify tool registration and system prompt instructions. |
| Memory-Related Authorization Errors | Verify the generated Memory configuration and Runtime execution role. |
| Missing CloudWatch Traces | Verify observability configuration, Transaction Search, and CloudWatch permissions. |
| ResourceNotFoundException | Verify the Runtime ID, Runtime ARN, endpoint, and AWS Region. |

Remember that deployment permissions, Runtime execution permissions, and learner invocation permissions belong to different authorization layers.

Troubleshoot the relevant IAM identity rather than granting unrestricted permissions to the learner's role.

## Cleanup

Use the same authorized administrative or deployment identity used to deploy the project.

### Verify the Deployment Environment

Verify the active AWS account and Region:

```bash
aws sts get-caller-identity
```

Navigate to the dedicated `InventoryAgent` project directory.

Review the existing deployment:

```bash
agentcore status
```

Confirm that the project contains only resources created exclusively for this exercise.

### Remove the Deployed AgentCore Resources

After verifying the intended project, account, Region, and deployment target, remove the resources from the project specification:

```bash
agentcore remove all --yes
```

Apply the updated project specification:

```bash
agentcore deploy --yes
```

The second command applies the empty resource configuration so that the associated managed deployment resources can be removed.

The local application source code remains available.

These commands remove resources and should only be executed against the dedicated lab project. Review the installed CLI's cleanup command help if its behavior differs.

Verify that the lab's deployed Runtime and Memory resources have been removed using the AgentCore console and CloudFormation console.

### Remove Retained Lab Resources

Review and remove any retained resources created exclusively for the exercise, including:

- CloudWatch log groups.
- Temporary deployment artifacts.
- Unused dedicated Runtime execution roles.
- GenAILabAgentCoreLocalPolicy.
- GenAILabAgentCorePolicy.

Detach the lab-specific IAM policies from `GenAILabRole` before deleting them.

Do not delete shared CDK bootstrap resources, including the `CDKToolkit` stack, if they are required by other projects.

Do not disable account-level observability settings without reviewing their impact on other applications and obtaining appropriate administrative approval.

Do not remove the shared `GenAILabRole`, `genai-lab-user`, `GenAILabPolicy`, or AWS CLI profiles required by other labs.

### Clear Temporary AWS Credentials

Close terminal sessions containing exported temporary credentials when they are no longer required.

Alternatively, clear the exported credentials.

On macOS or Linux:

```bash
unset AWS_ACCESS_KEY_ID
unset AWS_SECRET_ACCESS_KEY
unset AWS_SESSION_TOKEN
```

On Windows PowerShell:

```powershell
Remove-Item Env:AWS_ACCESS_KEY_ID -ErrorAction SilentlyContinue
Remove-Item Env:AWS_SECRET_ACCESS_KEY -ErrorAction SilentlyContinue
Remove-Item Env:AWS_SESSION_TOKEN -ErrorAction SilentlyContinue
```

Review AWS usage charges and confirm that unnecessary lab resources have been deleted.

**Important:** Removing local project files or stopping the local development server does not delete resources deployed to AWS.

## Expected Learning Outcome

After completing this lab, learners should be able to develop a Strands-based agent, implement custom Python tools, test agent behavior locally, and deploy the application to Amazon Bedrock AgentCore Runtime using the AgentCore CLI.

Learners should also understand the separation between deployment identities, application invocation permissions, and Runtime execution roles.

These capabilities provide a foundation for developing, deploying, securing, and operating production AI agents using Amazon Bedrock AgentCore.

## AWS Documentation and References

- [Amazon Bedrock AgentCore](https://aws.amazon.com/bedrock/agentcore/)
- [Amazon Bedrock AgentCore Developer Guide](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)
- [Amazon Bedrock AgentCore Runtime](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agents-tools-runtime.html)
- [AgentCore CLI Package](https://www.npmjs.com/package/@aws/agentcore)
- [Strands Agents SDK](https://strandsagents.com/)
- [Amazon Nova Micro](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-nova-micro.html)
- [Amazon Bedrock Pricing](https://aws.amazon.com/bedrock/pricing/)
- [Amazon Bedrock AgentCore Pricing](https://aws.amazon.com/bedrock/agentcore/pricing/)
- [Amazon CloudWatch Pricing](https://aws.amazon.com/cloudwatch/pricing/)
- [AWS Cloud Development Kit](https://docs.aws.amazon.com/cdk/v2/guide/home.html)
- [uv Documentation](https://docs.astral.sh/uv/)

## Copyright

Copyright © 2026 KnoDAX. All rights reserved.

This hands-on lab is companion educational material for the book **Mastering AWS Certified Generative AI Developer – Professional (AIP-C01)** by SK Singh.

AWS services, CLI commands, interfaces, service quotas, model availability, and pricing may change over time. Readers should consult the official AWS documentation and CLI help for the latest information.

This publication is independent and is not affiliated with or endorsed by Amazon Web Services.
