# Lab 12.12: Building a Streaming Generative AI API

**Book:** Mastering AWS Certified Generative AI Developer – Professional (AIP-C01)  
**Author:** SK Singh  
**Publisher:** KnoDAX

## Overview

This hands-on lab demonstrates how to build an authenticated streaming generative AI API using Amazon Bedrock ConverseStream, AWS Lambda, Amazon API Gateway REST APIs, and Server-Sent Events (SSE).

The application forwards user prompts to Amazon Nova Micro and streams generated text incrementally to an authenticated client.

The exercise demonstrates response streaming, secure API integration, input validation, incremental response processing, and operational monitoring.

## Learning Objectives

By completing this lab, you will learn how to:

- Configure IAM permissions for streaming model inference.
- Implement a response streaming-enabled AWS Lambda function.
- Invoke Amazon Nova Micro using the ConverseStream API.
- Convert model response events into Server-Sent Events.
- Configure API Gateway with Lambda proxy response streaming.
- Protect an API using AWS IAM authentication.
- Invoke the API using a SigV4-signed Python client.
- Process incremental streaming responses.
- Detect model failures and incomplete response streams.
- Evaluate invalid requests and authorization failures.
- Review operational metrics and remove temporary AWS resources.

## Prerequisites

- An active AWS sandbox account.
- Completion of the one-time AWS hands-on lab environment setup described in the book.
- An existing IAM role named `GenAILabRole`.
- A configured AWS CLI profile named `genai-lab`.
- Python 3.10 or later.
- Node.js 24 and npm.
- AWS CLI v2.
- Access to Amazon Nova Micro.
- Access to AWS Lambda and Amazon API Gateway REST APIs.
- An authorized administrative identity for resource provisioning and IAM configuration.

**Estimated completion time:** 30–45 minutes.

**Cost consideration:** Amazon Bedrock inference, Lambda execution, API Gateway requests, response streaming, and CloudWatch Logs may incur AWS charges.

All AWS resources and service requests in this exercise use the US East (N. Virginia) Region (`us-east-1`).

## Lab Environment

| Component | Configuration |
|---|---|
| Foundation Model Service | Amazon Bedrock |
| Foundation Model | Amazon Nova Micro |
| Model ID | amazon.nova-micro-v1:0 |
| Model Inference API | ConverseStream |
| Compute Service | AWS Lambda |
| Lambda Function | StreamingGenerativeAI |
| Lambda Runtime | Node.js 24.x |
| API Service | Amazon API Gateway |
| API Name | GenerativeAIStreamingAPI |
| API Type | REST API |
| Deployment Stage | dev |
| Resource Path | /generate |
| HTTP Method | POST |
| Authorization | AWS IAM |
| Response Transfer Mode | Stream |
| Streaming Format | Server-Sent Events |
| Client Authentication | AWS Signature Version 4 |
| AWS Region | us-east-1 |
| Server Programming Language | JavaScript |
| Client Programming Language | Python |
| IAM User | genai-lab-user |
| IAM Lab Role | GenAILabRole |
| Additional IAM Policy | GenAILabStreamingAPIPolicy |
| Lambda Execution Role | StreamingGenerativeAIExecutionRole |
| AWS CLI Profile | genai-lab |

## Lab Architecture

```mermaid
flowchart TD
    A[Python Streaming Client]
    B[SigV4-Signed HTTP POST Request]
    C[Amazon API Gateway REST API]
    D[IAM Authorization]
    E[StreamingGenerativeAI Lambda Function]
    F[Prompt Validation]
    G[Amazon Bedrock ConverseStream]
    H[Amazon Nova Micro]
    I[Incremental Model Response Events]
    J[SSE Event Formatting]
    K[Streaming HTTP Response]
    L[Amazon CloudWatch]

    A --> B
    B --> C
    D -.-> C
    C --> E
    E --> F
    F -->|Valid Prompt| G
    G --> H
    H --> I
    I --> J
    J --> K
    K --> C
    C --> A
    E -.-> L
    C -.-> L
```

The Python client submits a SigV4-signed HTTP POST request to an IAM-protected API Gateway REST API.

API Gateway authenticates and authorizes the request before invoking the streaming-enabled Lambda function.

The Lambda function validates the prompt, invokes Amazon Nova Micro using the ConverseStream API, and transforms incremental model response events into SSE messages.

API Gateway forwards the streamed response to the client, allowing generated text to be displayed before the entire response has completed.

## Step 1: Prepare the Environment

### 1.1 Verify Development Tools

Open a terminal and execute:

```bash
python3 --version
node --version
npm --version
aws --version
```

On Windows, use `python` instead of `python3` if required.

Multiline commands using backslashes in this lab use Bash-style line continuation. Windows PowerShell users should use the appropriate continuation syntax or execute commands on a single line.

### 1.2 Configure the Active AWS Profile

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

### 1.3 Verify Streaming Model Support

Verify that Amazon Nova Micro supports streaming responses:

```bash
aws bedrock get-foundation-model \
    --model-identifier amazon.nova-micro-v1:0 \
    --region us-east-1 \
    --profile genai-lab \
    --query modelDetails.responseStreamingSupported
```

The expected result is:

```text
true
```

This operation verifies the model's reported streaming capability and model discovery permissions.

### 1.4 Prepare the Python Environment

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

Install the Python packages required by the API testing application:

```bash
python -m pip install --upgrade boto3 requests
```

Verify the installation:

```bash
python -c "import boto3, requests; print('Dependencies installed successfully')"
```

Use an authorized administrative identity to create the Lambda execution role, Lambda function, and API Gateway resources.

The learner's `GenAILabRole` will be used to invoke the deployed API.

Do not grant unrestricted administrative permissions to the learner's IAM user or role.

## Step 2: Configure the Lambda Execution Role

### 2.1 Create the IAM Execution Role

The Lambda function requires permission to invoke Amazon Bedrock streaming inference and write application logs.

Using an authorized administrative identity:

1. Open the IAM console.
2. Navigate to Roles.
3. Select Create role.
4. Select AWS service as the trusted entity type.
5. Select Lambda as the service or use case.
6. Attach the AWS-managed `AWSLambdaBasicExecutionRole` policy.
7. Enter the following role name:

```text
StreamingGenerativeAIExecutionRole
```

8. Create the role.

The `AWSLambdaBasicExecutionRole` policy allows the Lambda function to publish application logs to Amazon CloudWatch Logs.

### 2.2 Configure Bedrock Streaming Permissions

Navigate to the permissions section of the newly created role and create an inline policy.

Replace `123456789012` with your AWS account ID.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowNovaMicroStreamingInference",
      "Effect": "Allow",
      "Action": "bedrock:InvokeModelWithResponseStream",
      "Resource": [
        "arn:aws:bedrock:us-east-1::foundation-model/amazon.nova-micro-v1:0",
        "arn:aws:bedrock:us-east-1:123456789012:project/default"
      ]
    }
  ]
}
```

Name the inline policy:

```text
AllowNovaMicroStreamingInference
```

Save the policy.

Verify that both policies appear under the role's permissions:

- AWSLambdaBasicExecutionRole
- AllowNovaMicroStreamingInference

Verify that the role's trust relationship allows the `lambda.amazonaws.com` service principal to assume the role.

This exercise uses direct in-Region model inference rather than cross-Region inference profiles.

If a different model or inference profile is used, the execution role must authorize the corresponding inference resources and applicable Bedrock project.

### 2.3 Understand the Authorization Layers

| IAM Component | Purpose |
|---|---|
| GenAILabRole | Allows the learner to invoke the deployed API |
| API Gateway Integration Permission | Allows API Gateway to invoke Lambda |
| StreamingGenerativeAIExecutionRole | Allows Lambda to invoke Bedrock streaming inference and write logs |

The learner does not require direct streaming model invocation permissions for this architecture because the Lambda execution role performs model inference.

This separation follows the principle of least privilege and allows callers to consume an authenticated generative AI API without receiving direct access to its underlying model inference operation.

## Step 3: Create the Streaming Lambda Application

### 3.1 Initialize the Node.js Project

Create a local project directory:

```bash
mkdir streaming-generative-ai
cd streaming-generative-ai
```

Initialize the Node.js project:

```bash
npm init -y
```

Install the AWS SDK for JavaScript Bedrock Runtime client:

```bash
npm install --save-exact @aws-sdk/client-bedrock-runtime
```

The deployment package includes the installed SDK dependency, avoiding reliance on the SDK version bundled with the Lambda runtime.

### 3.2 Create the Streaming Function

Create a file named:

```text
index.mjs
```

Add the following JavaScript code:

```javascript
import {
    BedrockRuntimeClient,
    ConverseStreamCommand
} from "@aws-sdk/client-bedrock-runtime";

import { Readable } from "node:stream";
import { pipeline } from "node:stream/promises";

const client = new BedrockRuntimeClient({
    region: "us-east-1"
});

function sse(eventName, data) {
    return `event: ${eventName}\n` +
           `data: ${JSON.stringify(data)}\n\n`;
}

export const handler = awslambda.streamifyResponse(
    async (event, responseStream) => {

        let prompt;

        try {
            const body = event.isBase64Encoded
                ? Buffer.from(
                    event.body || "",
                    "base64"
                ).toString("utf8")
                : event.body || "{}";

            prompt = JSON.parse(body).prompt;

            if (
                typeof prompt !== "string" ||
                !prompt.trim() ||
                prompt.length > 10000
            ) {
                throw new Error("Invalid prompt");
            }

        } catch {
            const output =
                awslambda.HttpResponseStream.from(
                    responseStream,
                    {
                        statusCode: 400,
                        headers: {
                            "Content-Type":
                                "application/json"
                        }
                    }
                );

            await pipeline(
                Readable.from([
                    JSON.stringify({
                        error: "Invalid prompt"
                    })
                ]),
                output
            );

            return;
        }

        const output =
            awslambda.HttpResponseStream.from(
                responseStream,
                {
                    statusCode: 200,
                    headers: {
                        "Content-Type":
                            "text/event-stream; charset=utf-8",
                        "Cache-Control": "no-cache"
                    }
                }
            );

        async function* generate() {

            try {
                const response = await client.send(
                    new ConverseStreamCommand({
                        modelId: process.env.MODEL_ID,
                        messages: [
                            {
                                role: "user",
                                content: [
                                    { text: prompt }
                                ]
                            }
                        ],
                        inferenceConfig: {
                            maxTokens: 256,
                            temperature: 0.3
                        }
                    })
                );

                let stopReason;

                for await (
                    const event of response.stream
                ) {

                    if (
                        Object.keys(event).some(
                            key => key.endsWith(
                                "Exception"
                            )
                        )
                    ) {
                        throw new Error(
                            "Model stream interrupted"
                        );
                    }

                    const text =
                        event.contentBlockDelta
                             ?.delta?.text;

                    if (text) {
                        yield sse("token", { text });
                    }

                    if (event.messageStop) {
                        stopReason =
                            event.messageStop.stopReason;
                    }

                    if (event.metadata) {
                        console.log(
                            JSON.stringify({
                                usage:
                                    event.metadata.usage,
                                metrics:
                                    event.metadata.metrics
                            })
                        );
                    }
                }

                if (!stopReason) {
                    throw new Error(
                        "Incomplete model response"
                    );
                }

                yield sse("done", {
                    stopReason
                });

            } catch (error) {
                console.error(
                    "Generation failed:",
                    error.name,
                    error.message
                );

                yield sse("error", {
                    message: "Generation failed"
                });
            }
        }

        await pipeline(
            Readable.from(generate()),
            output
        );
    }
);
```

### 3.3 Understand the Streaming Application

The Lambda function performs the following operations:

1. Parses the incoming API request.
2. Validates the prompt type, content, and maximum length.
3. Initializes an SSE response.
4. Invokes Amazon Bedrock using ConverseStream.
5. Converts generated text deltas into SSE messages.
6. Records available token usage and inference metrics.
7. Emits a completion event when model generation ends.
8. Emits an error event when model generation fails or the stream is incomplete.

The `awslambda` object is supplied by the supported AWS Lambda Node.js runtime.

The application uses `awslambda.streamifyResponse` to implement a response streaming-enabled Lambda handler.

The `pipeline` function transfers generated response data to the Lambda response stream and manages stream completion.

### 3.4 Understand Input and Inference Configuration

| Parameter | Value | Purpose |
|---|---|---|
| Maximum Prompt Length | 10,000 | Application-defined input character limit |
| maxTokens | 256 | Maximum generated output tokens |
| temperature | 0.3 | Controls generation randomness |
| Model ID | Environment variable | Allows model configuration independently of code |
| Response Format | SSE | Delivers incremental text and status events |

The prompt length limit is an application-defined restriction implemented using JavaScript's string length. It is not an AWS model token limit.

The number of input tokens depends on the model's tokenization behavior and does not necessarily equal the number of characters.

### 3.5 Understand Server-Sent Event Types

The application defines three SSE event types.

| SSE Event | Purpose |
|---|---|
| token | Delivers an incremental text fragment |
| done | Indicates model generation has ended and includes the stop reason |
| error | Reports a model or streaming failure |

An illustrative text event is:

```text
event: token
data: {"text":"Amazon Bedrock"}

```

An illustrative completion event is:

```text
event: done
data: {"stopReason":"end_turn"}

```

An illustrative error event is:

```text
event: error
data: {"message":"Generation failed"}

```

Each SSE event is terminated by a blank line.

Although the application names incremental text events `token`, an individual event may contain part of a token, one token, or multiple tokens.

A `done` event with a stop reason such as `max_tokens` indicates that generation ended because the configured output limit was reached. It does not necessarily mean that the response is semantically complete.

Once streaming has begun with HTTP status 200, subsequent model errors are communicated through SSE error events rather than by changing the HTTP status code.

### 3.6 Package the Application

Verify the JavaScript syntax:

```bash
node --check index.mjs
```

Create the Lambda deployment package:

```bash
python3 -m zipfile -c streaming-api.zip \
    index.mjs \
    package.json \
    package-lock.json \
    node_modules
```

The resulting deployment package is:

```text
streaming-api.zip
```

Verify the archive contents:

```bash
python3 -m zipfile -l streaming-api.zip
```

The deployment package must contain the following components at the root of the ZIP archive:

```text
index.mjs
package.json
package-lock.json
node_modules/
```

Do not package AWS credentials, local virtual environments, or unrelated files.

## Step 4: Create the Streaming Lambda Function

### 4.1 Configure the Lambda Function

Using an authorized administrative identity:

1. Open the AWS Lambda console.
2. Select the US East (N. Virginia) Region.
3. Select Create function.
4. Select Author from scratch.
5. Configure the following settings.

| Setting | Value |
|---|---|
| Function Name | StreamingGenerativeAI |
| Runtime | Node.js 24.x |
| Architecture | x86_64 |
| Execution Role | Use an existing role |
| Role Name | StreamingGenerativeAIExecutionRole |
| Handler | index.handler |
| Memory | 256 MB |
| Timeout | 60 seconds |

6. Create the function.
7. Open the Code section.
8. Select Upload from and choose .zip file.
9. Upload `streaming-api.zip`.
10. Save the deployment package.

Verify the handler configuration:

```text
index.handler
```

### 4.2 Configure the Environment Variable

Navigate to Configuration and Environment variables.

Add the following variable:

| Key | Value |
|---|---|
| MODEL_ID | amazon.nova-micro-v1:0 |

Save the configuration.

Verify that the Lambda function uses `StreamingGenerativeAIExecutionRole` rather than the learner's `GenAILabRole`.

The function does not require a public Lambda Function URL because API Gateway provides the authenticated API endpoint.

## Step 5: Configure API Gateway

### 5.1 Create the REST API

Using an authorized administrative identity:

1. Open the Amazon API Gateway console.
2. Select the US East (N. Virginia) Region.
3. Select Create API.
4. Choose REST API.
5. Select the option to create a new API.
6. Enter the following API name:

```text
GenerativeAIStreamingAPI
```

7. Select Regional as the endpoint type.
8. Create the API.

**Important:** Do not select HTTP API or WebSocket API for this exercise.

The lab uses a REST API with Lambda proxy response streaming.

### 5.2 Create the API Resource

Within the API resources configuration:

1. Select Create resource.
2. Enter the following resource name:

```text
generate
```

3. Create the resource.

The resulting resource path is:

```text
/generate
```

### 5.3 Configure the POST Method

Select the `/generate` resource and create a method using the following configuration.

| Setting | Value |
|---|---|
| HTTP Method | POST |
| Integration Type | Lambda |
| Lambda Proxy Integration | Enabled |
| Response Transfer Mode | Stream |
| Lambda Function | StreamingGenerativeAI |
| Integration Timeout | 60,000 milliseconds, or another supported timeout adequate for the function |
| API Key Required | No |

Save the integration configuration.

API Gateway uses the Lambda InvokeWithResponseStream operation for the streaming integration.

The integration timeout must accommodate the expected generation duration and comply with applicable API Gateway configuration limits.

### 5.4 Configure IAM Authorization

Select the POST method associated with `/generate`.

1. Open the Method request tab.
2. Edit the method request settings.
3. Set Authorization to `AWS_IAM`.
4. Save the configuration.

Verify the following settings before deployment:

| Configuration | Expected Value |
|---|---|
| API Type | REST |
| Resource | /generate |
| Method | POST |
| Integration | Lambda proxy |
| Response Transfer Mode | Stream |
| Authorization | AWS_IAM |

**Important:** If the response transfer mode remains set to Buffered, API Gateway will not deliver model responses incrementally as intended.

### 5.5 Deploy the API

1. Select Deploy API.
2. Create a new deployment stage named:

```text
dev
```

3. Deploy the API.

Record the API ID and invocation URL.

The invocation URL has the following format:

```text
https://YOUR_API_ID.execute-api.us-east-1.amazonaws.com/dev/generate
```

Replace `YOUR_API_ID` with the actual API identifier.

Changes to the API integration or method authorization generally require redeploying the API to the intended stage.

### 5.6 Verify API Gateway Lambda Invocation Permissions

API Gateway requires permission to invoke the Lambda function.

When the integration is configured through the console, the required Lambda resource-based permission is normally created automatically.

Open the Lambda function and navigate to Configuration, Permissions, and Resource-based policy statements.

Verify that the policy permits:

| Property | Expected Value |
|---|---|
| Principal | apigateway.amazonaws.com |
| Action | lambda:InvokeFunction |
| Source ARN | Appropriate API Gateway execution ARN |

If the permission is missing, use an authorized administrative identity to execute the following command.

Replace `123456789012` and `YOUR_API_ID` with their actual values.

```bash
aws lambda add-permission \
    --function-name StreamingGenerativeAI \
    --statement-id AllowStreamingAPIGateway \
    --action lambda:InvokeFunction \
    --principal apigateway.amazonaws.com \
    --source-arn "arn:aws:execute-api:us-east-1:123456789012:YOUR_API_ID/dev/POST/generate" \
    --region us-east-1
```

Execute this command only if an appropriate resource-based permission does not already exist.

The `lambda:InvokeFunction` permission also authorizes the Lambda InvokeWithResponseStream operation.

## Step 6: Create the API Invocation IAM Policy

### 6.1 Create a Restricted API Invocation Policy

Using an authorized administrative identity:

1. Open the IAM console.
2. Navigate to Policies.
3. Select Create policy.
4. Open the JSON editor.
5. Enter the following policy.

Replace `123456789012` and `YOUR_API_ID` with their actual values.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowStreamingAPIInvocation",
      "Effect": "Allow",
      "Action": "execute-api:Invoke",
      "Resource": "arn:aws:execute-api:us-east-1:123456789012:YOUR_API_ID/dev/POST/generate"
    }
  ]
}
```

6. Enter the following policy name:

```text
GenAILabStreamingAPIPolicy
```

7. Create the policy.
8. Attach the policy to the existing `GenAILabRole`.

The policy authorizes the designated POST method on the dev stage.

### 6.2 Verify the Policy Attachment

1. Navigate to IAM and Policies.
2. Select `GenAILabStreamingAPIPolicy`.
3. Open the Entities attached tab.
4. Verify that `GenAILabRole` appears as an attached entity of type Role.
5. Open the Policy versions tab.
6. Verify that the intended policy version is marked as the default version.

Alternatively, navigate to IAM, Roles, GenAILabRole, and Permissions.

Confirm that `GenAILabStreamingAPIPolicy` appears in the list of attached permissions policies.

Allow time for IAM changes to propagate.

Retain policies required by other labs.

## Step 7: Create the Streaming API Client

Because the API uses IAM authentication, clients must sign requests using AWS Signature Version 4.

The following Python application obtains temporary AWS credentials from the existing `genai-lab` profile, signs the HTTP request, and reads the SSE response incrementally.

Create a Python file named:

```text
streaming_api_client.py
```

Replace `YOUR_API_ID` with the actual API identifier.

Add the following Python code:

```python
import argparse
import json

import boto3
import requests

from botocore.auth import SigV4Auth
from botocore.awsrequest import AWSRequest
from botocore.exceptions import BotoCoreError

REGION = "us-east-1"

API_URL = (
    "https://YOUR_API_ID.execute-api."
    "us-east-1.amazonaws.com/dev/generate"
)

parser = argparse.ArgumentParser()

parser.add_argument(
    "--prompt",
    default="Explain Amazon Bedrock in simple terms."
)

parser.add_argument(
    "--oversized",
    action="store_true"
)

parser.add_argument(
    "--unsigned",
    action="store_true"
)

args = parser.parse_args()

prompt = (
    "A" * 10001
    if args.oversized
    else args.prompt
)

body = json.dumps({
    "prompt": prompt
}).encode("utf-8")

headers = {
    "Content-Type": "application/json",
    "Accept": "text/event-stream"
}

try:

    if not args.unsigned:

        session = boto3.Session(
            profile_name="genai-lab"
        )

        credentials = (
            session.get_credentials()
                   .get_frozen_credentials()
        )

        request = AWSRequest(
            method="POST",
            url=API_URL,
            data=body,
            headers=headers
        )

        SigV4Auth(
            credentials,
            "execute-api",
            REGION
        ).add_auth(request)

        headers = dict(request.headers)

    with requests.post(
        API_URL,
        data=body,
        headers=headers,
        stream=True,
        timeout=(10, 90),
        allow_redirects=False
    ) as response:

        print(
            "HTTP status:",
            response.status_code,
            flush=True
        )

        if response.status_code != 200:
            print(response.text)
            raise SystemExit(1)

        response.encoding = "utf-8"

        event_type = None
        completed = False
        failed = False

        for line in response.iter_lines(
            chunk_size=1,
            decode_unicode=True
        ):

            print(line, flush=True)

            if line.startswith("event:"):
                event_type = line[6:].strip()

            elif line == "":

                if event_type == "done":
                    completed = True

                elif event_type == "error":
                    failed = True

                event_type = None

        if failed or not completed:
            raise RuntimeError(
                "Generation failed or stream was incomplete."
            )

except (
    BotoCoreError,
    requests.RequestException,
    RuntimeError
) as error:

    print("Execution error:", error)
    raise SystemExit(1)
```

### Understanding the Python Client

The Python client performs the following operations:

1. Obtains temporary credentials using the `genai-lab` profile.
2. Constructs the HTTP request body.
3. Signs the request for the `execute-api` AWS service.
4. Submits the authenticated HTTP POST request.
5. Reads the response incrementally.
6. Displays the HTTP status and SSE messages.
7. Detects HTTP errors, SSE errors, and incomplete responses.

The application does not embed permanent AWS credentials.

Using a streaming HTTP client is important because a client that buffers the complete HTTP response can obscure the benefits of server-side streaming.

The `stream=True` configuration enables incremental response processing, while `chunk_size=1` is used in this demonstration to minimize client-side read buffering.

Production applications should use an appropriate streaming parser and buffering strategy rather than necessarily reading one byte at a time.

### Client Command-Line Options

| Option | Purpose |
|---|---|
| --prompt | Supplies a custom generation prompt |
| --oversized | Generates a prompt containing 10,001 characters |
| --unsigned | Sends a request without SigV4 authentication |

The unsigned option is provided exclusively for testing authentication enforcement against the dedicated lab API.

## Step 8: Execute the Streaming Application

Ensure that the sandbox credentials remain valid and the Python virtual environment is active.

Execute:

```bash
python streaming_api_client.py
```

Enter the MFA code if requested.

### Sample Output

An illustrative output is:

```text
HTTP status: 200

event: token
data: {"text":"Amazon Bedrock"}

event: token
data: {"text":" is a managed AWS service"}

event: token
data: {"text":" that helps developers build generative AI applications."}

event: done
data: {"stopReason":"end_turn"}
```

The generated text, number of events, response boundaries, and completion time will vary between requests.

The client should display text incrementally as the SSE events arrive.

The final `done` event indicates that the model stream ended and the stop reason was received.

### Understand the End-to-End Streaming Workflow

The application implements the following processing sequence:

1. The Python client signs an HTTP POST request.
2. API Gateway authenticates the client using IAM.
3. API Gateway invokes the streaming-enabled Lambda function.
4. Lambda validates the incoming prompt.
5. Lambda invokes Amazon Bedrock ConverseStream.
6. Amazon Bedrock returns incremental model response events.
7. Lambda converts the events into SSE messages.
8. API Gateway forwards the streamed response.
9. The client displays text incrementally.
10. The client verifies receipt of the completion event.

### Buffered and Streaming Responses

| Characteristic | Buffered Response | Streaming Response |
|---|---|---|
| Response Delivery | After the complete response is available | Incrementally as data becomes available |
| Perceived Responsiveness | May require waiting for complete generation | Can display generated text before completion |
| Client Processing | Processes a complete response | Processes incremental events |
| Error Handling | Usually uses final HTTP status and response body | May require application-level error events |
| Completion Detection | Complete HTTP response | Explicit completion event and stream termination |

Response streaming can improve perceived responsiveness but does not necessarily reduce the total model generation time.

## Step 9: Test API Behavior

### Test 1: Valid Prompt

Execute:

```bash
python streaming_api_client.py \
    --prompt "Explain retrieval-augmented generation."
```

Expected behavior:

- HTTP status 200.
- Incremental SSE text events.
- Final SSE done event.
- No SSE error event.

### Test 2: Empty Prompt

Execute:

```bash
python streaming_api_client.py --prompt ""
```

Expected response:

```text
HTTP status: 400
{"error":"Invalid prompt"}
```

An empty prompt is rejected before invoking the foundation model.

The client exits with a nonzero status because the HTTP request did not succeed. This is the expected behavior for this test.

### Test 3: Whitespace-Only Prompt

Execute:

```bash
python streaming_api_client.py --prompt "   "
```

Expected response:

```text
HTTP status: 400
{"error":"Invalid prompt"}
```

The application rejects prompts that contain only whitespace.

### Test 4: Oversized Prompt

Execute:

```bash
python streaming_api_client.py --oversized
```

Expected response:

```text
HTTP status: 400
{"error":"Invalid prompt"}
```

The test submits a prompt containing 10,001 characters, exceeding the application-defined input limit.

The request should be rejected before invoking the foundation model.

### Test 5: Unauthenticated Request

Execute:

```bash
python streaming_api_client.py --unsigned
```

The application submits the request without SigV4 authentication.

Expected behavior:

```text
HTTP status: 403
```

The exact authorization error message may vary.

The request should be rejected by API Gateway without invoking the Lambda function or generating a model response.

### Test 6: Unauthorized IAM Identity

An additional authorization test can be performed using an approved IAM identity that does not have `execute-api:Invoke` permission for the designated API method.

Use that identity's credentials to sign a request to the lab API.

The provided Python client explicitly uses the `genai-lab` profile. To perform this test, change its `profile_name` argument to the authorized test profile and restore the original configuration afterward.

Expected behavior:

```text
HTTP status: 403
```

Do not alter shared organizational permissions solely to create a negative test scenario.

This test demonstrates the distinction between an authenticated identity and an identity authorized to invoke the API.

### Test 7: Model Inference Failure

This optional test should be performed only on the dedicated demonstration Lambda function.

Using an authorized administrative identity:

1. Record the current `MODEL_ID` environment variable.
2. Temporarily configure an invalid, nonexistent model identifier.
3. Execute the client with a valid prompt.
4. Verify that the application reports an SSE error event.
5. Restore `MODEL_ID` to `amazon.nova-micro-v1:0`.
6. Wait for the Lambda configuration update to complete.
7. Execute the valid prompt test again.

An illustrative model failure response is:

```text
HTTP status: 200

event: error
data: {"message":"Generation failed"}
```

The HTTP status remains 200 because the Lambda function has already initialized the streaming response.

The SSE error event communicates the subsequent model failure.

The client reports an execution error and exits with a nonzero status.

Restore the original model configuration immediately after completing the test.

## Step 10: Evaluate the Results

Compare the observed behavior with the expected outcomes.

| Test Scenario | Expected Result |
|---|---|
| Valid Prompt | HTTP 200 and incremental SSE text |
| Empty Prompt | HTTP 400 |
| Whitespace-Only Prompt | HTTP 400 |
| Oversized Prompt | HTTP 400 |
| Unauthenticated Request | Access denied |
| Unauthorized IAM Identity | Access denied |
| Model Inference Failure | SSE error event |
| Interrupted Model Stream Detected by Application | SSE error event, if the connection remains open |
| Transport Connection Failure | Client reports failure or incomplete stream |
| Successful Model Completion | SSE done event |

### Understand Streaming Error Handling

| Error Stage | Error Reporting Mechanism |
|---|---|
| Authentication Failure | API Gateway HTTP error response |
| Authorization Failure | API Gateway HTTP error response |
| Invalid Prompt | HTTP 400 response |
| Lambda Integration Failure | API Gateway HTTP error response |
| Model Failure After Streaming Begins | SSE error event, when delivery remains possible |
| Interrupted Connection | Client-side transport exception or incomplete stream detection |
| Successful Model Completion | SSE done event |

A successful HTTP 200 response does not necessarily indicate that model generation completed successfully.

Clients must inspect streamed events and verify that the response ends with an appropriate completion event.

### Evaluate Streaming Performance

Important streaming performance measurements include:

| Metric | Description |
|---|---|
| Time to First Response | Time from request submission until the first response data arrives |
| Time to First Text Fragment | Time from request submission until the first generated text fragment arrives |
| Total Response Time | Time required to receive the complete response |
| Input Tokens | Number of input tokens processed by the foundation model |
| Output Tokens | Number of output tokens generated |
| Completion Rate | Percentage of requests that complete successfully |
| Error Rate | Percentage of requests that fail |
| Cost per Request | Estimated service and model inference cost associated with each request |

A conceptual completion rate formula is:

```text
Completion Rate (%) =
    (Successfully Completed Requests
    / Total Requests) × 100
```

A conceptual error rate formula is:

```text
Error Rate (%) =
    (Failed Requests / Total Requests) × 100
```

Define the request population consistently when comparing these metrics. For example, intentionally invalid requests used in negative testing should not be confused with unexpected production failures.

The provided application demonstrates streaming behavior and records available model usage and latency information. Additional instrumentation is required to measure time to first text fragment and end-to-end streaming latency precisely.

## Step 11: Review Operational Metrics

Using an authorized identity with the appropriate monitoring permissions, open the Amazon CloudWatch console.

Review the Lambda log group:

```text
/aws/lambda/StreamingGenerativeAI
```

Examine available operational information, including:

- Lambda invocation count.
- Lambda duration.
- Lambda execution errors.
- Input and output token consumption recorded in application logs.
- Bedrock-reported inference latency.
- API Gateway request count.
- API Gateway latency.
- HTTP client and server errors.
- Available streaming performance metrics.

The application records available token usage and inference metrics through structured application log messages.

These application log values are not automatically equivalent to custom CloudWatch metrics. Production implementations may use metric filters, embedded metric format, or other monitoring integrations.

Lambda function execution duration is not equivalent to time to first token.

Production streaming applications should separately measure time to first response, total generation latency, completion rates, and cost per request.

## Success Criteria

The lab is successful when:

- [ ] The Lambda function successfully invokes Amazon Bedrock ConverseStream.
- [ ] API Gateway forwards the response using streaming transfer mode.
- [ ] The Python client authenticates using GenAILabRole.
- [ ] Incremental text is displayed as the response arrives.
- [ ] Invalid prompts are rejected before model invocation.
- [ ] Unauthenticated requests are rejected.
- [ ] Model failures are reported appropriately.
- [ ] Successful responses include a completion event.
- [ ] Incomplete or interrupted responses are detected.
- [ ] Available token usage and inference metrics are recorded.

## Troubleshooting

| Error or Issue | Recommended Action |
|---|---|
| AccessDeniedException during Model Inference | Verify the Lambda execution role, model ARN, and project permissions. |
| API Returns HTTP 403 | Verify GenAILabStreamingAPIPolicy, its attachment, API URL, stage, HTTP method, and SigV4 authentication. |
| API Returns HTTP 500 | Verify API Gateway integration configuration and Lambda invocation permissions. |
| API Returns HTTP 502 | Verify the Lambda handler, dependency package, and streaming response format. |
| API Returns HTTP 504 | Verify Lambda and API Gateway integration timeouts. |
| Entire Response Arrives at Once | Verify that API Gateway response transfer mode is Stream and the client uses streaming reads. |
| Cannot Find Module | Verify that the AWS SDK dependency is included in the ZIP file. |
| ConverseStreamCommand Unavailable | Upgrade the packaged AWS SDK for JavaScript and rebuild the deployment package. |
| Invalid Model Identifier | Verify the MODEL_ID environment variable. |
| ExpiredTokenException | Refresh AWS credentials or authenticate again. |
| SSE Error Event | Review Lambda execution logs and Bedrock inference permissions. |
| Stream Ends Without a Done Event | Treat the response as incomplete and inspect logs and timeout configuration. |
| Missing CloudWatch Logs | Verify AWSLambdaBasicExecutionRole permissions. |
| Changes Not Reflected in the API | Redeploy API Gateway configuration changes to the dev stage. |
| Incorrect Lambda Handler | Verify that index.mjs is at the ZIP root and the handler is index.handler. |
| ModuleNotFoundError in Python | Install Boto3 and requests in the active Python environment. |

When troubleshooting authorization, distinguish between:

- Client IAM permissions.
- API Gateway permission to invoke Lambda.
- Lambda execution role permissions.
- Amazon Bedrock model and project permissions.

Permissions granted at one authorization layer do not automatically apply to the other layers.

## Production Enhancements

This exercise demonstrates a simplified streaming generative AI API.

A production implementation may include:

1. Request authentication and authorization appropriate to the client environment.
2. Per-user or per-tenant access controls.
3. API Gateway throttling and request limits.
4. Application-level input validation.
5. Token-based input limits and cost controls.
6. Amazon Bedrock Guardrails.
7. Prompt injection detection and sensitive-data protection.
8. Structured logging and distributed tracing.
9. Correlation identifiers for individual requests.
10. Time-to-first-text and end-to-end latency measurement.
11. Client disconnect and cancellation handling.
12. Appropriate retry policies that prevent duplicate streamed output.
13. Concurrency controls and workload protection.
14. API versioning and controlled deployment.
15. Automated load, integration, and security testing.
16. Monitoring and alerting for generation failures.
17. Cost attribution and AWS Budgets.
18. Secure error handling that avoids exposing internal system details.

Production implementations should distinguish between a model response ending normally and the generated answer satisfying application quality requirements.

A successful completion event does not independently guarantee factual correctness, response completeness, or safety.

## Cleanup

Using an authorized administrative identity, remove resources created exclusively for this exercise.

### Remove API Gateway Resources

1. Open the Amazon API Gateway console.
2. Locate `GenerativeAIStreamingAPI`.
3. Verify that the API is not used by other applications.
4. Delete the REST API and its deployment stages.

### Remove Lambda Resources

1. Open the AWS Lambda console.
2. Locate `StreamingGenerativeAI`.
3. Delete the Lambda function if it is no longer required.
4. Delete the associated CloudWatch log group if its contents are no longer required.

### Remove IAM Resources

1. Open the IAM console.
2. Delete `StreamingGenerativeAIExecutionRole` if it is no longer required.
3. Detach `GenAILabStreamingAPIPolicy` from `GenAILabRole`.
4. Delete `GenAILabStreamingAPIPolicy` if it is no longer required.

Do not delete the shared `GenAILabRole`, `genai-lab-user`, `GenAILabPolicy`, AWS CLI profiles, or permissions required by other labs.

### Remove Local Deployment Artifacts

Optionally, remove unnecessary local deployment artifacts, including:

- streaming-api.zip
- node_modules/
- Temporary testing files

Retain the application source code if it is needed for future reference.

Review AWS usage charges and deactivate the Python virtual environment:

```bash
deactivate
```

This lab uses managed on-demand model inference and does not create a dedicated foundation model inference endpoint.

## Expected Learning Outcome

After completing this lab, learners should be able to develop an authenticated streaming generative AI API using Amazon Bedrock ConverseStream, AWS Lambda, Amazon API Gateway REST APIs, and Server-Sent Events.

Learners should also understand how to configure IAM authorization, process incremental model responses, validate incoming requests, handle streaming errors, and monitor operational performance.

These capabilities provide a foundation for building responsive conversational applications, streaming AI assistants, and production generative AI APIs on AWS.

## AWS Documentation and References

- [Amazon Bedrock User Guide](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html)
- [Amazon Bedrock ConverseStream API](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_ConverseStream.html)
- [Amazon Nova Micro](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-nova-micro.html)
- [AWS Lambda Response Streaming](https://docs.aws.amazon.com/lambda/latest/dg/configuration-response-streaming.html)
- [Amazon API Gateway Developer Guide](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html)
- [AWS Signature Version 4](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_sigv.html)
- [AWS SDK for JavaScript](https://docs.aws.amazon.com/sdk-for-javascript/)
- [Boto3 Documentation](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html)
- [Amazon Bedrock Pricing](https://aws.amazon.com/bedrock/pricing/)
- [AWS Lambda Pricing](https://aws.amazon.com/lambda/pricing/)
- [Amazon API Gateway Pricing](https://aws.amazon.com/api-gateway/pricing/)
- [Amazon CloudWatch Pricing](https://aws.amazon.com/cloudwatch/pricing/)

## Copyright

Copyright © 2026 KnoDAX. All rights reserved.

This hands-on lab is companion educational material for the book **Mastering AWS Certified Generative AI Developer – Professional (AIP-C01)** by SK Singh.

AWS services, interfaces, SDK versions, service quotas, model availability, and pricing may change over time. Readers should consult the official AWS documentation for the latest information.

This publication is independent and is not affiliated with or endorsed by Amazon Web Services.
