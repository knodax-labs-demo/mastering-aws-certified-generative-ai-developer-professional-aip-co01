# Lab 11.14: Building an AWS-Hosted MCP Server

**Book:** Mastering AWS Certified Generative AI Developer – Professional (AIP-C01)  
**Author:** SK Singh  
**Publisher:** KnoDAX

## Overview

This hands-on lab demonstrates how to create an authenticated Model Context Protocol (MCP) endpoint using Amazon Bedrock AgentCore Gateway and AWS Lambda.

Learners expose an inventory lookup function as an MCP tool, configure IAM-based authentication, discover available tools, invoke tools through JSON-RPC requests, and verify authorization controls.

The exercise demonstrates how existing enterprise functions can be exposed as discoverable and securely accessible MCP tools without requiring a custom MCP server implementation or a dedicated foundation model inference endpoint.

## Learning Objectives

By completing this lab, you will learn how to:

- Create an AWS Lambda function implementing inventory lookup.
- Define an MCP-compatible tool schema.
- Configure Amazon Bedrock AgentCore Gateway.
- Register an AWS Lambda function as a Gateway target.
- Configure IAM-based authentication and authorization.
- Discover available tools using the MCP tools/list method.
- Execute tools using the MCP tools/call method.
- Understand authenticated JSON-RPC communication.
- Evaluate successful and unsuccessful tool requests.
- Verify authentication and authorization enforcement.
- Examine available CloudWatch monitoring information.
- Remove temporary AWS resources.

## Prerequisites

- An active AWS sandbox account.
- Completion of the one-time AWS hands-on lab environment setup described in the book.
- An existing IAM role named `GenAILabRole`.
- A configured AWS CLI profile named `genai-lab`.
- Python 3.10 or later.
- Node.js 20.12 or later, subject to the installed CLI's requirements.
- npm package manager.
- AWS CLI v2.
- AgentCore CLI v1.
- Access to Amazon Bedrock AgentCore Gateway and AWS Lambda.
- An authorized administrative or deployment identity for resource provisioning.
- curl for testing unsigned HTTP requests.

**Estimated completion time:** 25–40 minutes.

**Cost consideration:** AgentCore Gateway requests, AWS Lambda execution, CloudWatch monitoring, and supporting deployment resources may incur AWS charges.

Use fictional inventory information throughout the exercise.

All AWS resources and service requests in this exercise use the US East (N. Virginia) Region (`us-east-1`).

## Lab Environment

| Component | Configuration |
|---|---|
| MCP Hosting Service | Amazon Bedrock AgentCore Gateway |
| Tool Execution | AWS Lambda |
| AgentCore Project | MCPInventoryServer |
| Gateway Name | InventoryGateway |
| Gateway Protocol | MCP |
| Inbound Authorization | AWS_IAM |
| Gateway Target | InventoryTools |
| Lambda Function | MCPInventoryLookup |
| MCP Tool | check_inventory |
| Communication Format | JSON-RPC 2.0 |
| Request Authentication | AWS Signature Version 4 |
| AWS Region | us-east-1 |
| Programming Language | Python |
| Development CLI | AgentCore CLI |
| Observability | Amazon CloudWatch |
| IAM User | genai-lab-user |
| IAM Role | GenAILabRole |
| Additional IAM Policy | GenAILabMCPPolicy |
| AWS CLI Profile | genai-lab |

This exercise does not require an AgentCore Runtime, AgentCore Memory resource, or foundation model.

## Lab Architecture

```mermaid
flowchart TD
    A[MCP Client]
    B[JSON-RPC Request]
    C[AWS SigV4 Authentication]
    D[Amazon Bedrock AgentCore Gateway]
    E[IAM Inbound Authorization]
    F[MCP Tool Schema]
    G[InventoryTools Gateway Target]
    H[Gateway Service Execution Role]
    I[AWS Lambda - MCPInventoryLookup]
    J[Fictional Inventory Dataset]
    K[JSON-RPC Tool Result]
    L[Amazon CloudWatch]

    A --> B
    B --> C
    C --> D
    E -.-> D
    F -.-> D
    D --> G
    H -.-> G
    G --> I
    I --> J
    J --> I
    I --> D
    D --> K
    K --> A
    D -.-> L
    I -.-> L
```

The MCP client submits authenticated JSON-RPC requests to Amazon Bedrock AgentCore Gateway using AWS Signature Version 4.

The Gateway authenticates the caller, evaluates authorization, discovers the requested tool, and invokes the associated AWS Lambda function using its service execution role.

The Lambda function retrieves inventory information from a fictional dataset and returns a structured result.

AgentCore Gateway converts the tool result into an appropriate MCP response for the client.

## Step 1: Prepare the Environment

### 1.1 Verify Development Tools

Open a terminal and verify the required development tools:

```bash
python3 --version
node --version
npm --version
aws --version
agentcore --version
```

On Windows, use `python` instead of `python3` if required.

If the AgentCore CLI is not already installed, execute:

```bash
npm install -g @aws/agentcore
```

Verify the installation:

```bash
agentcore --version
```

This lab uses the npm-based AgentCore CLI v1 command structure.

If an older Python-based AgentCore Starter Toolkit installation conflicts with the npm-based CLI, resolve the executable path conflict before continuing.

Verify the available commands if necessary:

```bash
agentcore create --help
agentcore add gateway --help
agentcore add gateway-target --help
agentcore invoke --help
```

CLI options and generated project configurations may change between versions. Consult the installed CLI help when necessary.

Multiline commands using backslashes in this lab use Bash-style line continuation. Windows PowerShell users should use PowerShell-compatible continuation syntax or execute the commands on a single line.

### 1.2 Configure the AWS CLI Profile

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

Use a separate terminal or administrative AWS CLI profile for infrastructure provisioning.

The restricted learner role is used for Gateway inspection, tool discovery, and tool invocation. The authorized deployment identity creates and removes Gateway infrastructure.

Do not grant unrestricted administrative permissions to the learner's IAM user or role.

## Step 2: Create the Lambda Function

### 2.1 Configure the Lambda Function

Sign in to the AWS Management Console using an authorized administrative identity in the dedicated sandbox account.

1. Open the AWS Lambda console.
2. Select the US East (N. Virginia) Region.
3. Select Create function.
4. Select Author from scratch.
5. Configure the following settings.

| Setting | Value |
|---|---|
| Function Name | MCPInventoryLookup |
| Runtime | Python 3.12 |
| Architecture | x86_64 |
| Execution Role | Create a new role with basic Lambda permissions |
| Memory | 128 MB |
| Timeout | 10 seconds |
| Handler | lambda_function.lambda_handler |

6. Create the Lambda function.
7. Open the code editor.
8. Replace the default code in `lambda_function.py` with the following implementation.

```python
import re

INVENTORY = {
    "P100": 25,
    "P200": 12,
    "P300": 0
}


def lambda_handler(event, context):

    product_id = (
        event.get("productId")
        if isinstance(event, dict)
        else None
    )

    if not isinstance(product_id, str):
        return {
            "error": "Product ID required"
        }

    if not re.fullmatch(
        r"P[0-9]{3}", product_id
    ):
        return {
            "error": "Invalid product ID"
        }

    if product_id not in INVENTORY:
        return {
            "error": "Product not found"
        }

    return {
        "productId": product_id,
        "availableUnits": INVENTORY[product_id]
    }
```

Select Deploy to save the function.

The function validates the input, retrieves the available inventory quantity, and returns a structured result.

Unlike the function-based Agents Classic action group used in Chapter 9, an AgentCore Gateway Lambda target receives tool arguments directly as fields in the Lambda event object.

### 2.2 Understand the Sample Inventory Dataset

| Product Identifier | Available Quantity |
|---|---:|
| P100 | 25 |
| P200 | 12 |
| P300 | 0 |

The inventory information is stored in a fictional in-memory dataset.

A production implementation could retrieve inventory information from Amazon DynamoDB, an authorized enterprise service, or another approved system of record.

### 2.3 Test the Lambda Function

In the Lambda console, create a test event named:

```text
InventoryLookupTest
```

Enter the following JSON:

```json
{
  "productId": "P100"
}
```

Execute the test.

The expected response is:

```json
{
  "productId": "P100",
  "availableUnits": 25
}
```

Test an unknown product:

```json
{
  "productId": "P999"
}
```

The expected response is:

```json
{
  "error": "Product not found"
}
```

Test an invalid product identifier:

```json
{
  "productId": "INVALID"
}
```

The expected response is:

```json
{
  "error": "Invalid product ID"
}
```

Test a missing product identifier:

```json
{}
```

The expected response is:

```json
{
  "error": "Product ID required"
}
```

### 2.4 Record the Lambda Function ARN

Record the Lambda function ARN.

The ARN has the following format:

```text
arn:aws:lambda:us-east-1:123456789012:function:MCPInventoryLookup
```

Replace `123456789012` with your AWS account ID.

The function does not require a public Lambda Function URL. AgentCore Gateway invokes the function through authorized AWS service access.

## Step 3: Create the AgentCore Project

### 3.1 Configure the Deployment Identity

Open a separate terminal authenticated using an authorized administrative or deployment identity in the dedicated AWS sandbox account.

Verify the identity:

```bash
aws sts get-caller-identity
```

Confirm that the account ID matches the intended sandbox account.

Configure the AWS Region.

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

Do not reuse exported learner credentials in the administrative deployment terminal.

### 3.2 Create an Empty AgentCore Project

Create an empty AgentCore project:

```bash
agentcore create --name MCPInventoryServer --template empty
```

Navigate to the project directory:

```bash
cd MCPInventoryServer
```

The empty project contains the project and deployment configuration required to provision AgentCore resources.

This exercise does not require:

- A Strands agent.
- AgentCore Runtime.
- AgentCore Memory.
- A foundation model.

The dedicated project prevents the creation of unnecessary resources and simplifies cleanup.

## Step 4: Define the MCP Tool Schema

### 4.1 Create the Tool Schema File

In the root of the `MCPInventoryServer` project directory, create a file named:

```text
tools.json
```

Enter the following tool definition:

```json
[
  {
    "name": "check_inventory",
    "description": "Retrieve the available inventory quantity for a product.",
    "inputSchema": {
      "type": "object",
      "properties": {
        "productId": {
          "type": "string",
          "description": "Product identifier, such as P100"
        }
      },
      "required": [
        "productId"
      ]
    }
  }
]
```

Verify that the file contains valid JSON:

```bash
python3 -m json.tool tools.json
```

### 4.2 Understand the Tool Schema

| Property | Purpose |
|---|---|
| name | Identifies the MCP tool |
| description | Explains the purpose of the tool |
| inputSchema | Defines the expected tool arguments |
| productId | Identifies the product to retrieve |
| required | Specifies mandatory input fields |

The tool schema enables MCP clients to discover the function and construct valid invocation requests.

The Lambda function performs additional validation of the product identifier format and product existence.

Tool schema validation alone does not replace application-side validation.

## Step 5: Create and Configure AgentCore Gateway

### 5.1 Create an IAM-Protected MCP Gateway

From the `MCPInventoryServer` project directory, add an IAM-protected MCP Gateway:

```bash
agentcore add gateway \
    --name InventoryGateway \
    --protocol-type MCP \
    --authorizer-type AWS_IAM
```

The Gateway exposes an MCP endpoint protected by AWS IAM authentication.

### 5.2 Register the Lambda Function as a Gateway Target

Replace `YOUR_LAMBDA_ARN` with the Lambda ARN recorded in Step 2.

Execute:

```bash
agentcore add gateway-target \
    --gateway InventoryGateway \
    --target-configuration '{
      "name": "InventoryTools",
      "targetType": "lambdaFunctionArn",
      "lambdaFunctionArn": {
        "lambdaArn": "YOUR_LAMBDA_ARN",
        "toolSchemaFile": "tools.json"
      }
    }'
```

The tool schema file path is relative to the AgentCore project directory.

The resulting configuration includes the following components:

| Setting | Value |
|---|---|
| Gateway Name | InventoryGateway |
| Protocol | MCP |
| Inbound Authorization | AWS_IAM |
| Target Name | InventoryTools |
| Target Type | AWS Lambda function |
| Target Function | MCPInventoryLookup |
| Tool Schema File | tools.json |
| Tool Name | check_inventory |

### 5.3 Understand Gateway Authorization

The Gateway uses separate authorization mechanisms for incoming client requests and outgoing Lambda function invocations.

| Authorization Layer | Purpose |
|---|---|
| Inbound Authorization | Authenticates the MCP client and verifies its permission to invoke the Gateway |
| Outbound Authorization | Authorizes the Gateway service role to invoke the Lambda function |
| Application Validation | Validates product identifiers and other tool arguments |

The MCP client does not need direct permission to invoke the Lambda function when accessing it through the Gateway service role.

This separation allows applications to consume approved tools without requiring direct access to every underlying AWS resource.

## Step 6: Build and Deploy the Gateway

### 6.1 Verify the Deployment Configuration

Review the project configuration in:

```text
agentcore/agentcore.json
```

If a deployment target already exists, verify its AWS account and Region in:

```text
agentcore/aws-targets.json
```

Confirm that the project targets the dedicated sandbox account and `us-east-1`.

Do not deploy this lab into a production account.

### 6.2 Review Observability Configuration

The AgentCore CLI may enable CloudWatch Transaction Search.

This account-level observability configuration should be approved by the administrator.

If this configuration is not approved, disable its automatic enablement before deployment:

```bash
agentcore config transactionSearch false
```

Detailed trace-search functionality may be limited when Transaction Search is not enabled.

### 6.3 Build the Gateway Project

Build and validate the project:

```bash
agentcore build
```

Resolve any configuration or build errors before proceeding.

### 6.4 Deploy the Gateway

Deploy the Gateway:

```bash
agentcore deploy
```

Review any resource creation or deployment prompts before confirming.

The AgentCore CLI uses AWS CDK and AWS CloudFormation to provision the configured resources.

Depending on the project configuration, the deployment may create:

- AgentCore Gateway.
- Lambda Gateway target configuration.
- Gateway service execution role.
- Supporting AWS CDK and CloudFormation resources.
- Logging and observability configuration.

### 6.5 Verify Deployment Status

Execute:

```bash
agentcore status
```

Retrieve structured deployment information:

```bash
agentcore status --json
```

Record the following values:

| Component | Expected Configuration |
|---|---|
| Gateway Name | InventoryGateway |
| Gateway ID | Generated by AgentCore |
| Gateway ARN | Generated by AgentCore |
| Gateway URL | Generated by AgentCore |
| Gateway Target | InventoryTools |
| Target Function | MCPInventoryLookup |
| Protocol | MCP |
| Authorization Type | AWS_IAM |
| Deployment Status | Successfully deployed |

The Gateway ARN has the following format:

```text
arn:aws:bedrock-agentcore:us-east-1:123456789012:gateway/YOUR_GATEWAY_ID
```

The Gateway endpoint has the following general format:

```text
https://YOUR_GATEWAY_ID.gateway.bedrock-agentcore.us-east-1.amazonaws.com/mcp
```

Use the actual generated Gateway ARN and endpoint URL rather than the illustrative placeholders.

### 6.6 Verify the Gateway Service Execution Role

Using an authorized administrative identity, inspect the IAM service execution role associated with `InventoryGateway`.

Verify that it grants permission to invoke `MCPInventoryLookup`.

If the generated execution role does not provide the required permission, an authorized administrator can configure the following policy.

Replace `123456789012` with your AWS account ID.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowInventoryLambdaInvocation",
      "Effect": "Allow",
      "Action": "lambda:InvokeFunction",
      "Resource": "arn:aws:lambda:us-east-1:123456789012:function:MCPInventoryLookup"
    }
  ]
}
```

This policy must apply to the Gateway service execution role, not the Lambda execution role or `GenAILabRole`.

Where the role is managed by AWS CDK, maintain its permissions through the appropriate infrastructure configuration to avoid configuration drift.

The Gateway and Lambda function are created in the same AWS account for this exercise.

A separate Lambda resource-based permission is generally not required when the same-account Gateway service role already has the necessary identity-based permissions.

Cross-account Lambda targets require additional resource-based authorization.

## Step 7: Configure MCP Client IAM Permissions

### 7.1 Create a Restricted Gateway Invocation Policy

After the Gateway has been deployed, create a restricted IAM policy that allows the existing `GenAILabRole` to inspect and invoke the Gateway.

Using an authorized administrative identity:

1. Open the IAM console.
2. Navigate to Policies.
3. Select Create policy.
4. Open the JSON editor.
5. Enter the following policy.

Replace `123456789012` and `YOUR_GATEWAY_ID` with the actual account ID and Gateway identifier.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowInventoryGatewayInspection",
      "Effect": "Allow",
      "Action": "bedrock-agentcore:GetGateway",
      "Resource": "arn:aws:bedrock-agentcore:us-east-1:123456789012:gateway/YOUR_GATEWAY_ID"
    },
    {
      "Sid": "AllowInventoryGatewayInvocation",
      "Effect": "Allow",
      "Action": "bedrock-agentcore:InvokeGateway",
      "Resource": "arn:aws:bedrock-agentcore:us-east-1:123456789012:gateway/YOUR_GATEWAY_ID"
    }
  ]
}
```

6. Enter the following policy name:

```text
GenAILabMCPPolicy
```

7. Create the policy.
8. Attach the policy to the existing `GenAILabRole`.

### 7.2 Verify the Policy Attachment

1. Navigate to IAM and Policies.
2. Select `GenAILabMCPPolicy`.
3. Open the Entities attached tab.
4. Verify that `GenAILabRole` appears as an attached entity of type Role.
5. Open the Policy versions tab.
6. Verify that the intended policy version is marked as the default version.

Alternatively, navigate to IAM, Roles, GenAILabRole, and Permissions.

Confirm that `GenAILabMCPPolicy` appears in the attached permissions policies.

Allow time for IAM changes to propagate.

### 7.3 Verify Gateway Access

Return to the learner's terminal configured with the `genai-lab` profile.

Verify the active identity:

```bash
aws sts get-caller-identity --profile genai-lab
```

Replace `YOUR_GATEWAY_ID` with the actual Gateway identifier.

Execute:

```bash
aws bedrock-agentcore-control get-gateway --gateway-identifier YOUR_GATEWAY_ID --region us-east-1 --profile genai-lab
```

The command should return the Gateway configuration.

Verify that its protocol is MCP and its authorization type is `AWS_IAM`.

### 7.4 Handle MFA-Based Credentials

If the AgentCore CLI cannot obtain credentials directly from the MFA-enabled `genai-lab` profile, obtain temporary assumed-role credentials using the AWS CLI.

On macOS or Linux:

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

Verify the authenticated identity again:

```bash
aws sts get-caller-identity
```

The returned ARN should reference `GenAILabRole`.

**Security considerations:**

- Do not display or share temporary credentials.
- Do not persist credentials in application files.
- Do not commit credentials to GitHub.
- Do not use shell tracing when exporting credentials.
- Refresh credentials when they expire.

## Step 8: Discover Available MCP Tools

### 8.1 Execute the tools/list Request

Use the AgentCore CLI to submit an MCP `tools/list` request to the deployed Gateway.

Replace `YOUR_GATEWAY_ARN` with the complete Gateway ARN recorded in Step 6.

```bash
agentcore invoke \
    --gateway YOUR_GATEWAY_ARN \
    --path /mcp \
    --method POST \
    --content-type application/json \
    --payload '{
      "jsonrpc": "2.0",
      "id": 1,
      "method": "tools/list",
      "params": {}
    }'
```

The AgentCore CLI signs requests using AWS Signature Version 4 (SigV4) when communicating with an IAM-protected Gateway.

Using the complete Gateway ARN avoids relying on project deployment stack discovery permissions.

### 8.2 Examine the Tool Discovery Response

An illustrative response is:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "tools": [
      {
        "name": "InventoryTools___check_inventory",
        "description": "Retrieve the available inventory quantity for a product.",
        "inputSchema": {
          "type": "object",
          "properties": {
            "productId": {
              "type": "string",
              "description": "Product identifier, such as P100"
            }
          },
          "required": [
            "productId"
          ]
        }
      }
    ]
  }
}
```

AgentCore Gateway qualifies exposed tool names using the target name and the original tool name.

The naming convention is:

```text
TargetName___ToolName
```

For this exercise:

```text
InventoryTools___check_inventory
```

Use the exact tool name returned by the discovery request.

### Understanding MCP Tool Discovery

The `tools/list` request demonstrates how an MCP client can discover available capabilities without hardcoding the underlying Lambda implementation.

The tool discovery response identifies:

- Available tool names.
- Tool descriptions.
- Expected input properties.
- Required input arguments.
- Tool input schema definitions.

The AgentCore CLI provides a convenient mechanism for issuing individual MCP requests.

General-purpose MCP clients should implement the initialization, capability negotiation, and session procedures required by their negotiated MCP protocol version and transport.

## Step 9: Invoke the MCP Tool

### 9.1 Execute the tools/call Request

Execute the discovered inventory lookup tool using the MCP `tools/call` method.

```bash
agentcore invoke \
    --gateway YOUR_GATEWAY_ARN \
    --path /mcp \
    --method POST \
    --content-type application/json \
    --payload '{
      "jsonrpc": "2.0",
      "id": 2,
      "method": "tools/call",
      "params": {
        "name": "InventoryTools___check_inventory",
        "arguments": {
          "productId": "P100"
        }
      }
    }'
```

Replace `YOUR_GATEWAY_ARN` with the actual Gateway ARN.

If the discovered tool name differs, use the exact name returned by the `tools/list` request.

### 9.2 Examine the Tool Execution Result

The expected business result is:

```json
{
  "productId": "P100",
  "availableUnits": 25
}
```

The actual response contains the MCP and JSON-RPC response envelope.

Depending on the Gateway implementation and protocol version, the business result may appear as serialized JSON within an MCP content block.

### Understanding MCP Tool Invocation

The invocation follows this sequence:

1. The MCP client submits a signed JSON-RPC request.
2. AgentCore Gateway authenticates the caller.
3. IAM evaluates the caller's Gateway invocation permissions.
4. The Gateway resolves the requested tool.
5. The Gateway uses its service execution role to invoke Lambda.
6. Lambda validates the product identifier.
7. Lambda retrieves the inventory quantity.
8. The Gateway returns the tool result to the MCP client.

No foundation model invocation occurs during this request.

This demonstrates that MCP tool discovery and execution can operate independently of foundation model inference.

## Step 10: Test and Evaluate

### Test 1: Retrieve Available Inventory

Repeat the `tools/call` request using the following payload:

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "InventoryTools___check_inventory",
    "arguments": {
      "productId": "P200"
    }
  }
}
```

Expected business result:

```json
{
  "productId": "P200",
  "availableUnits": 12
}
```

### Test 2: Retrieve an Out-of-Stock Product

Use the following tool arguments:

```json
{
  "productId": "P300"
}
```

Expected business result:

```json
{
  "productId": "P300",
  "availableUnits": 0
}
```

A quantity of zero represents an existing product that is currently out of stock.

### Test 3: Retrieve an Unknown Product

Use the following tool arguments:

```json
{
  "productId": "P999"
}
```

Expected business result:

```json
{
  "error": "Product not found"
}
```

### Test 4: Submit an Invalid Product Identifier

Use the following tool arguments:

```json
{
  "productId": "INVALID"
}
```

Expected business result:

```json
{
  "error": "Invalid product ID"
}
```

### Test 5: Submit Missing Tool Arguments

Submit the following payload:

```json
{
  "jsonrpc": "2.0",
  "id": 7,
  "method": "tools/call",
  "params": {
    "name": "InventoryTools___check_inventory",
    "arguments": {}
  }
}
```

The request should fail input validation at the Gateway or be rejected by the Lambda function.

If the request reaches Lambda, the function should return:

```json
{
  "error": "Product ID required"
}
```

### Test 6: Verify Authentication Enforcement

Obtain the actual Gateway endpoint URL from the deployment configuration.

Using a terminal with curl installed, submit an unsigned HTTP request to your own lab's IAM-protected Gateway.

Replace `YOUR_GATEWAY_URL` with the actual Gateway URL, including its `/mcp` path.

```bash
curl -i -X POST \
    "YOUR_GATEWAY_URL" \
    -H "Content-Type: application/json" \
    -H "Accept: application/json, text/event-stream" \
    -d '{
      "jsonrpc": "2.0",
      "id": 99,
      "method": "tools/list"
    }'
```

On Windows PowerShell, use `curl.exe` if needed.

This request intentionally omits AWS SigV4 authentication.

The expected behavior is an authentication or authorization failure, commonly an HTTP 401 or 403 response.

The unauthenticated request should not disclose the available inventory tools.

Do not disable IAM authentication to resolve authorization errors.

### Test 7: Verify Authorization Enforcement

An additional authorization test can be performed using an approved authenticated IAM identity that does not have `bedrock-agentcore:InvokeGateway` permission for the selected Gateway.

Attempt the same `tools/list` operation using that identity.

Expected behavior:

```text
Access denied
```

This demonstrates the distinction between authentication and authorization.

Authentication verifies the caller's identity, whereas authorization determines whether that identity is permitted to perform the requested operation.

Do not modify existing organizational permissions merely to create a negative test scenario.

## Step 11: Evaluate the Results

Compare the observed behavior with the expected outcomes.

| Test Scenario | Expected Result |
|---|---|
| Tool Discovery | Return InventoryTools___check_inventory |
| Product P100 | 25 units available |
| Product P200 | 12 units available |
| Product P300 | 0 units available |
| Product P999 | Product not found |
| Invalid Identifier | Input validation failure |
| Missing Identifier | Required input validation failure |
| Unauthenticated Client | Request denied |
| Unauthorized IAM Identity | Access denied |
| Authorized IAM Identity | Tool invocation succeeds |

A successful HTTP or JSON-RPC response does not necessarily indicate a successful business operation.

Applications must inspect the returned tool content for application-level errors, such as an unknown product identifier.

### Understanding the Evaluation Layers

| Evaluation Layer | Purpose |
|---|---|
| HTTP Transport | Determines whether the client can communicate with the Gateway |
| JSON-RPC | Determines whether the protocol request can be processed |
| Authentication | Determines whether the client identity can be verified |
| Authorization | Determines whether the client can invoke the Gateway |
| Tool Resolution | Determines whether the requested tool exists |
| Input Validation | Determines whether the request contains acceptable arguments |
| Business Operation | Determines whether inventory information can be retrieved successfully |

These evaluation layers help identify whether failures originate from communication, security, tool configuration, or business logic.

## Step 12: Review CloudWatch Monitoring

Using an authorized identity with appropriate CloudWatch permissions, review the available logs and metrics associated with AgentCore Gateway and the Lambda function.

For Lambda, examine the following log group if it has been created:

```text
/aws/lambda/MCPInventoryLookup
```

Review available monitoring information for:

- Invocation requests.
- Function execution duration.
- Execution errors.
- Access or authorization failures, where recorded.
- Gateway tool execution behavior.
- Request latency.

Gateway-specific telemetry availability depends on the configured observability settings.

Lambda logs generally describe requests that reach the function. Requests rejected by Gateway authentication or authorization may not appear in Lambda logs.

## Success Criteria

The lab is successful when:

- [ ] The Lambda function executes successfully.
- [ ] The MCP tool schema is registered with AgentCore Gateway.
- [ ] The Gateway uses IAM-based authentication.
- [ ] The existing GenAILabRole can invoke the Gateway.
- [ ] The tools/list request discovers the inventory tool.
- [ ] The tools/call request invokes the underlying Lambda function.
- [ ] Inventory quantities are returned correctly.
- [ ] Invalid and missing identifiers are handled appropriately.
- [ ] Unauthenticated requests are rejected.
- [ ] Available execution and monitoring information can be inspected.

## Production Enhancements

This exercise demonstrates a simplified AWS-hosted MCP endpoint exposing a single inventory lookup tool.

A production MCP implementation may include:

1. Integration with enterprise inventory management systems.
2. Additional Lambda-based or API-based MCP tools.
3. Per-tool authorization policies.
4. Customer authentication and tenant isolation.
5. Strict tool input and output validation.
6. Request size and execution limits.
7. Request throttling and bounded retries.
8. Sensitive-data protection and redaction.
9. Audit logging and operational monitoring.
10. Version management for MCP tool schemas.
11. Authentication integrations appropriate to the client environment.
12. Human approval for sensitive or state-changing operations.
13. Automated security and integration testing.
14. Error-handling and recovery workflows.
15. Access restrictions on underlying enterprise systems.

MCP provides a standardized mechanism for discovering and invoking tools, but it does not independently establish whether a tool or its underlying operation is authorized for every user.

Production applications must enforce appropriate security controls throughout the entire tool execution workflow.

## Troubleshooting

| Error or Issue | Recommended Action |
|---|---|
| agentcore: command not found | Verify the npm installation and executable path. |
| Unsupported CLI Option | Verify that the npm-based AgentCore CLI v1 is installed and inspect command help. |
| Gateway Deployment Fails | Review CDK and CloudFormation deployment errors. |
| AccessDeniedException during Deployment | Use an authorized administrative or deployment identity. |
| AccessDeniedException during Gateway Invocation | Verify GenAILabMCPPolicy and its attachment to GenAILabRole. |
| Gateway Cannot Invoke Lambda | Verify lambda:InvokeFunction permissions on the Gateway service execution role. |
| IAM Authentication Failure | Verify AWS credentials and SigV4 request signing. |
| MFA Credential Provider Failure | Export temporary assumed-role credentials using the AWS CLI. |
| ExpiredTokenException | Refresh temporary AWS credentials. |
| ResourceNotFoundException | Verify the Gateway ID, Gateway ARN, Lambda ARN, and AWS Region. |
| Tool Not Found | Execute tools/list and use the exact qualified tool name. |
| Invalid Tool Arguments | Verify the JSON schema and required productId field. |
| Product Not Found | Verify the fictional inventory dataset. |
| Missing Execution Telemetry | Verify observability configuration and CloudWatch permissions. |
| Throttling | Reduce request frequency and implement bounded retries. |

When troubleshooting authorization issues, distinguish between the MCP client IAM identity, the Gateway service execution role, and the Lambda execution role.

Permissions granted to one identity or role do not automatically apply to the others.

## Cleanup

Use the same authorized administrative or deployment identity used to deploy the Gateway.

### Verify the Deployment Environment

Verify the authenticated AWS identity:

```bash
aws sts get-caller-identity
```

Navigate to the dedicated `MCPInventoryServer` project directory.

Review the deployed resources:

```bash
agentcore status
```

Confirm that the AWS account, Region, deployment target, and project resources correspond to this lab.

### Remove the Deployed Gateway Resources

Because this project was created exclusively for the lab, remove all resources from its project specification:

```bash
agentcore remove all --yes
```

Apply the updated project configuration:

```bash
agentcore deploy --yes
```

The second command applies the empty project specification so that the associated managed deployment resources can be removed.

Alternatively, remove only the demonstration Gateway:

```bash
agentcore remove gateway --name InventoryGateway
```

Then execute:

```bash
agentcore deploy --yes
```

Use only one cleanup approach.

These commands remove deployed infrastructure. Verify that the intended project is selected before executing them.

Verify that the Gateway and its target configuration have been removed using the AgentCore and AWS CloudFormation consoles.

### Remove the Lambda Function and Remaining Resources

The Lambda function was created separately from the AgentCore project.

Removing the project does not necessarily remove the Lambda function.

Complete the following additional cleanup activities:

1. Delete the `MCPInventoryLookup` Lambda function.
2. Delete its dedicated execution role if it is not used by another function.
3. Delete any retained dedicated Gateway execution roles that are no longer required.
4. Delete unnecessary lab-specific CloudWatch log groups.
5. Detach `GenAILabMCPPolicy` from `GenAILabRole`.
6. Delete `GenAILabMCPPolicy` if it is no longer required.
7. Review AWS usage charges.

Do not delete shared CDK bootstrap infrastructure, shared observability resources, `GenAILabRole`, `genai-lab-user`, or policies required by other labs.

### Clear Temporary AWS Credentials

Close any terminal sessions containing exported temporary credentials.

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

Review AWS charges and verify that resources created exclusively for this exercise have been removed.

Removing the local project directory alone does not delete the deployed AWS infrastructure.

## Expected Learning Outcome

After completing this lab, learners should be able to expose an AWS Lambda function as an MCP tool using Amazon Bedrock AgentCore Gateway, configure IAM-based authentication, discover available tools, and execute authenticated JSON-RPC tool requests.

Learners should also understand the separation between inbound and outbound authorization, Lambda execution, application-side input validation, and operational monitoring.

These capabilities provide a foundation for developing secure MCP integrations that enable AI agents and enterprise applications to discover and consume approved tools and business services.

## AWS Documentation and References

- [Amazon Bedrock AgentCore](https://aws.amazon.com/bedrock/agentcore/)
- [Amazon Bedrock AgentCore Developer Guide](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)
- [Amazon Bedrock AgentCore Gateway](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway.html)
- [AgentCore CLI Package](https://www.npmjs.com/package/@aws/agentcore)
- [AWS Lambda Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)
- [AWS Signature Version 4](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_sigv.html)
- [Amazon Bedrock AgentCore Pricing](https://aws.amazon.com/bedrock/agentcore/pricing/)
- [AWS Lambda Pricing](https://aws.amazon.com/lambda/pricing/)
- [Amazon CloudWatch Pricing](https://aws.amazon.com/cloudwatch/pricing/)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [JSON-RPC 2.0 Specification](https://www.jsonrpc.org/specification)

## Copyright

Copyright © 2026 KnoDAX. All rights reserved.

This hands-on lab is companion educational material for the book **Mastering AWS Certified Generative AI Developer – Professional (AIP-C01)** by SK Singh.

AWS services, CLI commands, interfaces, protocol specifications, service quotas, and pricing may change over time. Readers should consult the official documentation and CLI help for the latest information.

This publication is independent and is not affiliated with or endorsed by Amazon Web Services.
