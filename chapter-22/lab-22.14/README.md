# 22.14 Hands-On Lab: Building a Generative AI Monitoring Dashboard

Companion lab for the book *Mastering AWS Certified Generative AI Developer – Professional (AIP-C01)* by SK Singh, published by KnoDAX.

## Lab Overview

This lab demonstrates how to monitor an Amazon Bedrock-powered application using AWS Lambda, structured JSON logs, Amazon CloudWatch custom metrics, CloudWatch Logs Insights, operational dashboards, and monitoring alarms.

Learners instrument a generative AI application to monitor inference latency, token consumption, request volume, and application failures.

The lab also demonstrates how to configure and test CloudWatch alarms without exposing sensitive application content.

## Lab Objectives

By completing this lab, you will learn to:

1. Instrument a generative AI application.
2. Generate structured application logs.
3. Measure application inference latency.
4. Monitor input and output token consumption.
5. Publish custom CloudWatch metrics.
6. Calculate application failure rates.
7. Analyze application logs using CloudWatch Logs Insights.
8. Create operational monitoring dashboards.
9. Configure and test CloudWatch alarms.
10. Protect sensitive application information during monitoring.

**Estimated completion time:** 25–40 minutes.

## Prerequisites

- An active AWS sandbox account configured using the introductory section of the book.
- AWS CLI v2.
- A configured `genai-lab` AWS CLI profile.
- Access to the `GenAILabRole` IAM role.
- An authorized administrative identity for infrastructure and monitoring configuration.
- Access to Amazon Nova Micro in Amazon Bedrock.
- Access to AWS Lambda and Amazon CloudWatch.
- Basic familiarity with Python and JSON.

## Lab Environment

Use the US East (N. Virginia) Region (`us-east-1`) throughout this exercise.

| Resource | Name or Configuration |
|---|---|
| Lambda function | GenAIMonitoringDemo |
| Lambda execution role | GenAIMonitoringLambdaRole |
| Lambda permissions policy | GenAIMonitoringRuntimePolicy |
| Lab permissions policy | GenAILabMonitoringPolicy |
| Foundation model | amazon.nova-micro-v1:0 |
| CloudWatch namespace | GenAI/Application |
| Metric dimension | FunctionName |
| CloudWatch dashboard | GenAIApplicationDashboard |
| CloudWatch alarm | GenAIHighFailureAlarm |
| AWS CLI profile | genai-lab |

> **Cost Warning:** Amazon Bedrock inference, Lambda invocations, CloudWatch custom metrics, dashboards, alarms, log storage, SNS notifications, and Logs Insights queries may incur AWS charges.

Review applicable pricing, available free usage allocations, and the remaining sandbox budget before creating monitoring resources.

Use only nonsensitive test information throughout this exercise.

## Lab Architecture

```mermaid
flowchart TD
    A[Application Test Requests] --> B[AWS Lambda]
    B --> C[Request Validation]
    C -->|Valid Request| D[Amazon Bedrock Nova Micro]
    C -->|Invalid Request| E[Application Failure]
    D --> F[Inference Latency and Token Usage]
    F --> G[Structured JSON Logs]
    E --> G
    F --> H[CloudWatch Custom Metrics]
    E --> H
    G --> I[CloudWatch Logs]
    I --> J[CloudWatch Logs Insights]
    H --> K[CloudWatch Dashboard]
    D --> L[Native Bedrock Metrics]
    B --> M[Native Lambda Metrics]
    L --> K
    M --> K
    H --> N[CloudWatch Alarm]
    N --> O[Optional Amazon SNS Notification]
    J --> P[Operational Analysis]
    K --> P
```

The Lambda application invokes Amazon Bedrock, measures inference latency, extracts token usage, and publishes custom metrics.

Structured JSON application logs are analyzed using CloudWatch Logs Insights.

A CloudWatch dashboard combines application-level metrics with native Bedrock and Lambda metrics, while a CloudWatch alarm detects controlled application failures.

## Files to Create

| File | Purpose |
|---|---|
| lambda_function.py | Instrumented generative AI application |
| test-event.json | Valid application test request |
| invalid-event.json | Controlled application failure test |
| response.json | Successful Lambda invocation output |
| invalid-response.json | Failed Lambda invocation output |

## Step 1: Configure Lab IAM Permissions

Using an authorized administrative identity, navigate to IAM → Policies → Create policy.

Create a customer-managed policy named:

```text
GenAILabMonitoringPolicy
```

Replace `123456789012` with your AWS account ID.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowMonitoringLabFunction",
      "Effect": "Allow",
      "Action": [
        "lambda:InvokeFunction",
        "lambda:GetFunction"
      ],
      "Resource": "arn:aws:lambda:us-east-1:123456789012:function:GenAIMonitoringDemo"
    }
  ]
}
```

Attach the policy to the existing `GenAILabRole`.

Verify the attachment:

1. Navigate to IAM → Policies.
2. Select GenAILabMonitoringPolicy.
3. Open the Entities attached tab.
4. Verify that GenAILabRole is listed.
5. Open the Policy versions tab.
6. Verify that the intended policy version is marked as Default.
7. Navigate to IAM → Roles → GenAILabRole → Permissions.
8. Confirm that the policy is attached.

Creating an IAM policy without attaching it to the appropriate role does not grant permissions.

Allow sufficient time for IAM changes to propagate.

The policy authorizes the lab identity to inspect and invoke the designated Lambda function.

CloudWatch dashboard and alarm configuration will be performed using an authorized administrative or monitoring identity.

## Step 2: Create the Lambda Execution Role

Using an authorized administrative identity, navigate to IAM → Roles → Create role.

Configure the following settings.

| Setting | Value |
|---|---|
| Trusted entity type | AWS service |
| Service | Lambda |
| Role name | GenAIMonitoringLambdaRole |
| Managed permissions policy | AWSLambdaBasicExecutionRole |

### Configure the Lambda Trust Policy

The role must have the following trust relationship.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "lambda.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

### Configure the Lambda Runtime Permissions Policy

Navigate to IAM → Policies → Create policy.

Create a customer-managed policy named:

```text
GenAIMonitoringRuntimePolicy
```

Replace `123456789012` with your AWS account ID.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowNovaMicroInference",
      "Effect": "Allow",
      "Action": "bedrock:InvokeModel",
      "Resource": [
        "arn:aws:bedrock:us-east-1::foundation-model/amazon.nova-micro-v1:0",
        "arn:aws:bedrock:us-east-1:123456789012:project/default"
      ]
    },
    {
      "Sid": "AllowApplicationMetricPublishing",
      "Effect": "Allow",
      "Action": "cloudwatch:PutMetricData",
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "cloudwatch:namespace": "GenAI/Application"
        }
      }
    }
  ]
}
```

Attach the policy to `GenAIMonitoringLambdaRole`.

Verify the attachment:

1. Open IAM → Policies.
2. Select GenAIMonitoringRuntimePolicy.
3. Open the Entities attached tab.
4. Confirm that GenAIMonitoringLambdaRole is listed.
5. Verify that the correct policy version is Default.
6. Open the role.
7. Confirm that both the runtime policy and AWSLambdaBasicExecutionRole are attached.

The `cloudwatch:namespace` condition restricts metric publishing to the designated monitoring namespace.

The wildcard resource is required because the PutMetricData operation does not support resource-level ARN restrictions.

Do not grant the Lambda function permission to create dashboards, modify alarms, or administer unrelated AWS resources.

## Step 3: Create the Monitoring Lambda Function

Using an authorized administrative identity, open the AWS Lambda console.

Create a function using the following configuration.

| Setting | Value |
|---|---|
| Function name | GenAIMonitoringDemo |
| Runtime | Python 3.12 |
| Architecture | x86_64 |
| Execution role | GenAIMonitoringLambdaRole |
| Memory | 256 MB |
| Timeout | 60 seconds |
| Logging format | Text |
| Function URL | Disabled |
| VPC configuration | None |

Configure the following environment variable.

| Environment Variable | Value |
|---|---|
| MODEL_ID | amazon.nova-micro-v1:0 |

The application produces JSON-formatted application log records using Python's `print` function.

CloudWatch Logs Insights can discover fields within these JSON log records.

Create or replace the contents of `lambda_function.py`.

```python
import os
import json
import time
import boto3

from botocore.exceptions import ClientError

bedrock = boto3.client("bedrock-runtime")

cw = boto3.client("cloudwatch")

MODEL_ID = os.environ["MODEL_ID"]

FUNCTION_NAME = os.environ.get(
    "AWS_LAMBDA_FUNCTION_NAME",
    "GenAIMonitoringDemo"
)

NAMESPACE = "GenAI/Application"


def publish_metrics(metrics):

    try:

        cw.put_metric_data(
            Namespace=NAMESPACE,
            MetricData=[
                {
                    "MetricName": name,
                    "Value": value,
                    "Unit": unit,

                    "Dimensions": [
                        {
                            "Name": "FunctionName",
                            "Value": FUNCTION_NAME
                        }
                    ]
                }

                for name, value, unit in metrics
            ]
        )

    except Exception as error:

        print(json.dumps({
            "event": "metric_delivery_error",
            "error_type": type(error).__name__
        }))


def lambda_handler(event, context):

    record = {
        "event": "inference_request",
        "model_id": MODEL_ID,
        "request_id": context.aws_request_id
    }

    metrics = [
        ("Requests", 1, "Count")
    ]

    try:

        if not isinstance(event, dict):

            raise ValueError("Invalid request")

        prompt = event.get("prompt")

        if (
            not isinstance(prompt, str)
            or not prompt.strip()
            or len(prompt) > 4000
        ):

            raise ValueError("Invalid prompt")

        start = time.perf_counter()

        response = bedrock.converse(
            modelId=MODEL_ID,

            messages=[
                {
                    "role": "user",
                    "content": [
                        {"text": prompt}
                    ]
                }
            ],

            inferenceConfig={
                "maxTokens": 200,
                "temperature": 0.2
            }
        )

        latency = (
            time.perf_counter() - start
        ) * 1000

        usage = response["usage"]

        stop_reason = response["stopReason"]

        answer = "".join(
            block.get("text", "")
            for block in response[
                "output"
            ]["message"]["content"]
        )

        if (
            not answer.strip()
            or stop_reason not in {
                "end_turn",
                "stop_sequence",
                "max_tokens"
            }
        ):

            raise RuntimeError(
                "Incomplete or filtered response"
            )

        record.update({
            "status": "SUCCESS",
            "latency_ms": latency,
            "input_tokens": usage["inputTokens"],
            "output_tokens": usage["outputTokens"],
            "stop_reason": stop_reason
        })

        metrics.extend([
            ("FailedRequests", 0, "Count"),

            (
                "ApplicationLatency",
                latency,
                "Milliseconds"
            ),

            (
                "InputTokens",
                record["input_tokens"],
                "Count"
            ),

            (
                "OutputTokens",
                record["output_tokens"],
                "Count"
            )
        ])

    except Exception as error:

        record.update({
            "status": "ERROR",
            "error_type": type(error).__name__
        })

        if isinstance(error, ClientError):

            record["error_code"] = (
                error.response.get("Error", {})
                .get("Code", "ClientError")
            )

        metrics.append(
            ("FailedRequests", 1, "Count")
        )

    print(json.dumps(record))

    publish_metrics(metrics)

    if record["status"] == "ERROR":

        raise RuntimeError(
            "Application request failed."
        )

    return record
```

Configure the function handler:

```text
lambda_function.lambda_handler
```

Deploy the function.

If the bundled Lambda runtime SDK does not support a required API, package a compatible updated version of Boto3 and Botocore with the application.

### Understanding the Application

The function performs the following operations:

1. Validates the submitted prompt.
2. Invokes Amazon Nova Micro.
3. Measures client-observed inference latency.
4. Extracts actual input and output token consumption.
5. Records generation stopping conditions.
6. Generates structured JSON log records.
7. Publishes CloudWatch custom metrics.
8. Records application failures.
9. Separately identifies monitoring delivery failures.

The function does not log the original prompt, generated response, credentials, or other sensitive application content.

The measured `ApplicationLatency` represents the elapsed time around the Bedrock Converse API call, including SDK and network overhead. It excludes subsequent response validation, logging, and metric publishing.

A response ending with `max_tokens` is counted as a completed inference, although its content may be truncated.

The function returns monitoring information rather than generated text because the primary purpose of this exercise is application observability.

The application uses a separate `metric_delivery_error` log event to identify custom metric publishing failures without automatically classifying the underlying inference request as failed.

## Step 4: Generate Successful Test Requests

Verify the configured AWS identity:

```bash
aws sts get-caller-identity --profile genai-lab
```

The returned ARN should reference the assumed GenAILabRole.

Create a local file named `test-event.json`.

```json
{
  "prompt": "Explain the benefits of Amazon Bedrock."
}
```

Invoke the Lambda function.

```bash
aws lambda invoke \
  --function-name GenAIMonitoringDemo \
  --cli-binary-format raw-in-base64-out \
  --payload file://test-event.json \
  --region us-east-1 \
  --profile genai-lab \
  response.json
```

### Illustrative Invocation Metadata

```json
{
  "StatusCode": 200,
  "ExecutedVersion": "$LATEST"
}
```

View the response file.

### macOS or Linux

```bash
cat response.json
```

### Windows PowerShell

```powershell
Get-Content response.json
```

### Illustrative Application Output

```json
{
  "event": "inference_request",
  "model_id": "amazon.nova-micro-v1:0",
  "request_id": "example-request-id",
  "status": "SUCCESS",
  "latency_ms": 485.32,
  "input_tokens": 15,
  "output_tokens": 96,
  "stop_reason": "end_turn"
}
```

Actual token consumption, request identifiers, and latency values will vary.

Repeat the test using the following nonsensitive prompts.

```text
Explain retrieval-augmented generation.

Describe the purpose of foundation models.

Explain the difference between embeddings and tokens.

Summarize the benefits of serverless applications.
```

Execute each prompt by modifying `test-event.json` and invoking the Lambda function again.

This produces five successful test requests when all invocations complete normally.

The function can alternatively be tested through the Lambda console using an authorized identity.

## Step 5: Verify CloudWatch Logs

Using an authorized administrative or monitoring identity, open the Amazon CloudWatch console.

1. Select the US East (N. Virginia) Region.
2. Navigate to Logs → Log groups.
3. Select the following log group:

```text
/aws/lambda/GenAIMonitoringDemo
```

4. Open the latest log stream.
5. Locate the structured application log entries.

### Illustrative Log Record

```json
{
  "event": "inference_request",
  "request_id": "example-request-id",
  "model_id": "amazon.nova-micro-v1:0",
  "status": "SUCCESS",
  "latency_ms": 485.32,
  "input_tokens": 15,
  "output_tokens": 96,
  "stop_reason": "end_turn"
}
```

Configure a short log retention period, such as one day, for this temporary exercise.

Production log retention policies should reflect operational, security, regulatory, and organizational requirements.

Verify that raw prompts and generated responses are not present in the application log records.

Avoid enabling full model invocation logging solely for this exercise because it can capture sensitive request and response content.

## Step 6: Analyze Application Logs

Navigate to CloudWatch → Logs Insights.

Select the following log group:

```text
/aws/lambda/GenAIMonitoringDemo
```

Select a time range covering the test executions.

### Query 1: Analyze Successful Inference Requests

Execute:

```sql
fields @timestamp, status, latency_ms,
       input_tokens, output_tokens
| filter event = "inference_request"
| filter status = "SUCCESS"
| stats count(*) as successful_requests,
        avg(latency_ms) as avg_latency,
        pct(latency_ms, 95) as p95_latency,
        sum(input_tokens) as input_tokens,
        sum(output_tokens) as output_tokens
```

Illustrative results:

| Metric | Example Value |
|---|---:|
| Successful requests | 5 |
| Average latency | 485.20 ms |
| P95 latency | 620.40 ms |
| Input tokens | 85 |
| Output tokens | 420 |

Actual results depend on the submitted prompts and measured inference behavior.

### Query 2: Analyze Application Failures

Execute:

```sql
fields @timestamp, error_type,
       coalesce(error_code, "NotApplicable") as failure_code
| filter event = "inference_request"
| filter status = "ERROR"
| stats count(*) as failures
        by error_type, failure_code
| sort failures desc
```

The `coalesce` function provides a default value when an application error does not contain an AWS service error code.

Before the controlled failure test, this query may return no results.

### Query 3: Calculate Application Failure Rate

Execute:

```sql
filter event = "inference_request"
| stats count(*) as total_requests,
        sum(strcontains(status, "ERROR"))
        as failed_requests
| fields total_requests,
         failed_requests,
         100.0 * failed_requests / total_requests
         as failure_rate_pct
```

This query calculates the percentage of logged application requests that failed.

Run the query after at least one application request has been logged.

### Query 4: Analyze Latency Over Time

Execute:

```sql
filter event = "inference_request"
| filter status = "SUCCESS"
| stats avg(latency_ms) as avg_latency,
        pct(latency_ms, 95) as p95_latency
        by bin(5m)
```

The query groups latency measurements into five-minute intervals.

Use the visualization option in Logs Insights to display latency trends where appropriate.

### Query 5: Identify Metric Delivery Failures

Execute:

```sql
fields @timestamp, error_type
| filter event = "metric_delivery_error"
| stats count(*) as delivery_failures
        by error_type
```

This query identifies cases in which the application could not publish CloudWatch custom metrics.

A metric delivery failure does not necessarily indicate a failed foundation model invocation.

## Step 7: Verify Custom CloudWatch Metrics

Navigate to CloudWatch → Metrics → All metrics.

Locate the custom namespace:

```text
GenAI/Application
```

Select the `FunctionName` dimension and locate:

```text
GenAIMonitoringDemo
```

The following custom metrics should be available.

| Metric | Unit | Description |
|---|---|---|
| Requests | Count | Total handled application requests |
| FailedRequests | Count | Application requests resulting in errors |
| ApplicationLatency | Milliseconds | Client-observed latency for successful inference requests |
| InputTokens | Count | Input tokens reported for successful requests |
| OutputTokens | Count | Output tokens reported for successful requests |

Successful requests publish a failure count of zero.

Failed requests publish a failure count of one.

The application publishes individual latency values rather than pre-aggregated averages, allowing CloudWatch to calculate percentile statistics.

Custom metrics may take several minutes to become available or appear in the metrics selection interface.

The `FunctionName` dimension isolates this application's metrics from other applications publishing to the same namespace.

Do not use the following values as metric dimensions:

- Request identifiers.
- Session identifiers.
- Customer identifiers.
- User identifiers.
- Prompt text.

High-cardinality dimensions can increase monitoring costs and expose sensitive information.

## Step 8: Create the Monitoring Dashboard

Navigate to CloudWatch → Dashboards → Create dashboard.

Enter the dashboard name:

```text
GenAIApplicationDashboard
```

### Add Application Metrics

Create the following widgets.

| Dashboard Panel | Namespace | Metric | Statistic |
|---|---|---|---|
| Total requests | GenAI/Application | Requests | Sum |
| Failed requests | GenAI/Application | FailedRequests | Sum |
| Average latency | GenAI/Application | ApplicationLatency | Average |
| P95 latency | GenAI/Application | ApplicationLatency | p95 |
| Input tokens | GenAI/Application | InputTokens | Sum |
| Output tokens | GenAI/Application | OutputTokens | Sum |

Use the following common configuration.

| Setting | Value |
|---|---|
| AWS Region | us-east-1 |
| FunctionName dimension | GenAIMonitoringDemo |
| Metric period | 5 minutes |
| Dashboard time range | Last 1 hour |

Use number widgets for request and token totals.

For number widgets intended to display totals across the entire dashboard time range, enable the setting that aggregates over the selected time range. Otherwise, the number may represent only the most recent metric period.

Use line widgets for latency measurements over time.

Multiple metrics can be displayed in the same widget.

### Add an Application Failure Rate Panel

Select the Requests and FailedRequests metrics.

Configure both metrics with the Sum statistic and a five-minute period.

Assign the following metric identifiers.

| Metric ID | Metric |
|---|---|
| m1 | Requests |
| m2 | FailedRequests |

Add a metric math expression:

```text
IF(m1 > 0, 100 * m2 / m1, 0)
```

Use the following label:

```text
Application Failure Rate (%)
```

The expression calculates the failure rate for each measurement period in which application request data is available.

A zero or empty dashboard period does not establish that the application is healthy.

It may indicate that no requests were processed or that metrics were not successfully delivered.

### Add Native Amazon Bedrock Metrics

Add widgets from the following namespace:

```text
AWS/Bedrock
```

Select the `ModelId` dimension corresponding to:

```text
amazon.nova-micro-v1:0
```

Configure the following metrics.

| Metric | Statistic | Purpose |
|---|---|---|
| Invocations | Sum | Model request volume |
| InvocationLatency | Average | Service-reported inference latency |
| InvocationThrottles | Sum | Throttled model invocations |
| InvocationClientErrors | Sum | Client-side invocation errors |
| InvocationServerErrors | Sum | Server-side invocation errors |
| InputTokenCount | Sum | Model input token consumption |
| OutputTokenCount | Sum | Model output token consumption |

Native Bedrock metrics may include requests from other applications using the same foundation model in the same account and Region.

They are not automatically isolated to GenAIMonitoringDemo.

### Add Native Lambda Metrics

Add the following metrics from the AWS/Lambda namespace using the FunctionName dimension.

| Metric | Statistic |
|---|---|
| Invocations | Sum |
| Errors | Sum |
| Duration | Average |
| Throttles | Sum |

The Lambda Duration metric includes additional function execution activities, such as request validation, logging, and CloudWatch metric publishing.

It is therefore different from the custom ApplicationLatency metric.

### Recommended Dashboard Layout

| Dashboard Section | Widgets |
|---|---|
| Application overview | Total requests, failed requests, failure rate |
| Inference performance | Average latency and P95 latency |
| Token consumption | Input tokens and output tokens |
| Bedrock monitoring | Invocation count, latency, throttling, client and server errors |
| Lambda monitoring | Invocations, errors, duration, throttles |

Save the dashboard.

## Step 9: Configure a CloudWatch Alarm

Navigate to CloudWatch → Alarms → All alarms → Create alarm.

Select the following custom metric.

| Setting | Value |
|---|---|
| Namespace | GenAI/Application |
| Metric | FailedRequests |
| Dimension name | FunctionName |
| Dimension value | GenAIMonitoringDemo |

Configure the alarm.

| Setting | Value |
|---|---|
| Alarm name | GenAIHighFailureAlarm |
| Statistic | Sum |
| Period | 5 minutes |
| Threshold type | Static |
| Comparison operator | Greater than or equal to |
| Threshold | 3 |
| Evaluation periods | 1 |
| Datapoints to alarm | 1 out of 1 |
| Missing data treatment | Treat missing data as not breaching |
| Notification | Optional Amazon SNS notification |

This configuration creates an alarm when the sum of failed requests reaches or exceeds three during the evaluated five-minute period.

### Alternative: Create the Alarm Using AWS CLI

The alarm can alternatively be created using the AWS CLI and an authorized administrative profile.

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name GenAIHighFailureAlarm \
  --alarm-description "Three or more application failures" \
  --namespace GenAI/Application \
  --metric-name FailedRequests \
  --dimensions Name=FunctionName,Value=GenAIMonitoringDemo \
  --statistic Sum \
  --period 300 \
  --evaluation-periods 1 \
  --datapoints-to-alarm 1 \
  --threshold 3 \
  --comparison-operator GreaterThanOrEqualToThreshold \
  --treat-missing-data notBreaching \
  --region us-east-1 \
  --profile YOUR-ADMIN-PROFILE
```

Replace `YOUR-ADMIN-PROFILE` with an authorized administrative profile.

Do not execute this command using genai-lab unless the lab role has been explicitly authorized to manage CloudWatch alarms.

### Optional SNS Notification

To receive notifications:

1. Open the Amazon SNS console.
2. Create a dedicated SNS standard topic.
3. Add an email subscription.
4. Confirm the subscription using the received confirmation message.
5. Open the CloudWatch alarm.
6. Configure the SNS topic as the alarm notification action.

Use your own approved notification email address.

Production alarm thresholds should consider application traffic volume, historical behavior, service-level objectives, and operational requirements.

## Step 10: Test Application Failure Monitoring

Create a file named `invalid-event.json`.

```json
{
  "prompt": ""
}
```

Invoke the Lambda function three times in quick succession so that the failures fall within the same evaluated five-minute metric period.

```bash
aws lambda invoke \
  --function-name GenAIMonitoringDemo \
  --cli-binary-format raw-in-base64-out \
  --payload file://invalid-event.json \
  --region us-east-1 \
  --profile genai-lab \
  invalid-response.json
```

Repeat the command two additional times.

### Illustrative Invocation Metadata

```json
{
  "StatusCode": 200,
  "FunctionError": "Unhandled",
  "ExecutedVersion": "$LATEST"
}
```

### Illustrative Response File

```json
{
  "errorMessage": "Application request failed.",
  "errorType": "RuntimeError"
}
```

Additional Lambda execution error information may be included.

A synchronous Lambda invocation can return HTTP status code 200 even when the function raises an execution error.

The `FunctionError` field identifies the failed execution.

Review the application logs.

### Illustrative Failure Log

```json
{
  "event": "inference_request",
  "model_id": "amazon.nova-micro-v1:0",
  "request_id": "example-request-id",
  "status": "ERROR",
  "error_type": "ValueError"
}
```

The invalid requests are rejected before invoking Amazon Bedrock.

Therefore, the controlled failure tests do not incur additional foundation model inference charges, although Lambda and monitoring charges may apply.

Verify that:

- The custom Requests metric increases by three.
- The custom FailedRequests metric increases by three.
- The native Lambda Errors metric records the execution failures.
- No corresponding Amazon Bedrock inference requests are generated by the invalid inputs.
- The failure log query identifies the validation errors.

## Step 11: Verify Alarm Behavior

Open the CloudWatch alarm:

```text
GenAIHighFailureAlarm
```

Allow sufficient time for metric publication and alarm evaluation.

The alarm should transition to the ALARM state when the three failures are included in the evaluated five-minute period.

If the failures are distributed across different metric periods, the configured sum may not reach the threshold.

### CloudWatch Alarm States

| Alarm State | Meaning |
|---|---|
| OK | The metric does not meet the configured alarm threshold |
| ALARM | The metric meets or exceeds the configured alarm threshold |
| INSUFFICIENT_DATA | CloudWatch does not have sufficient information to evaluate the alarm |

If an SNS notification action was configured, verify that the corresponding notification is received.

After the alarm test, submit another valid application request.

The new successful request publishes a failure count of zero.

However, the alarm may remain in the ALARM state until the previous failure observations are no longer included in its evaluation.

Verify that the alarm eventually returns to OK after its evaluated data no longer satisfies the configured failure threshold.

Missing-data treatment affects alarm behavior when no metrics are published.

Treating missing data as not breaching is suitable for this intermittent demonstration workload but may be inappropriate for production monitoring of continuously operating services.

Production applications may require separate monitoring to detect missing metrics or unexpected inactivity.

## Step 12: Evaluate Monitoring Results

The following table summarizes illustrative results for the initial five successful requests and three controlled failures.

The additional successful recovery request from Step 11 is excluded from this comparison.

| Metric | Illustrative Result |
|---|---:|
| Total application requests | 8 |
| Successful requests | 5 |
| Failed requests | 3 |
| Failure rate | 37.50% |
| Average successful inference latency | 485.20 ms |
| P95 successful inference latency | 620.40 ms |
| Input tokens | 85 |
| Output tokens | 420 |
| Total tokens | 505 |
| Bedrock inference requests generated by the initial tests | 5 |
| Expected alarm state during the failure test | ALARM |

These values are illustrative and should be replaced with the actual measured results.

Use a monitoring time range that covers the intended test requests when comparing the results.

### Calculate Application Failure Rate

```text
Failure Rate (%) =
(Failed Requests / Total Requests) × 100
```

Using the illustrative results:

```text
Failure Rate =
(3 / 8) × 100

Failure Rate = 37.50%
```

The comparatively high failure rate in this exercise is intentional because three invalid requests were submitted to demonstrate alarm behavior.

### Calculate Application Success Rate

```text
Success Rate (%) =
(Successful Requests / Total Requests) × 100
```

```text
Success Rate =
(5 / 8) × 100

Success Rate = 62.50%
```

### Calculate Average Input Token Consumption

```text
Average Input Tokens =
Total Input Tokens / Successful Requests
```

```text
Average Input Tokens =
85 / 5

Average Input Tokens = 17
```

### Calculate Average Output Token Consumption

```text
Average Output Tokens =
Total Output Tokens / Successful Requests
```

```text
Average Output Tokens =
420 / 5

Average Output Tokens = 84
```

### Calculate Total Token Consumption

```text
Total Tokens =
Total Input Tokens + Total Output Tokens
```

```text
Total Tokens =
85 + 420

Total Tokens = 505
```

### Calculate Average Total Tokens per Successful Request

```text
Average Total Tokens =
Total Tokens / Successful Requests
```

```text
Average Total Tokens =
505 / 5

Average Total Tokens = 101
```

Application-level token metrics include successful requests for which usage information is available.

Failed or interrupted model invocations may still incur token charges that are not captured in these custom application metrics.

Review native Bedrock metrics and billing information when reconciling total inference consumption.

### Evaluate Application Monitoring

| Evaluation Area | Consideration |
|---|---|
| Availability | Does the application process incoming requests? |
| Reliability | Are request failures identified and monitored? |
| Latency | Do average and P95 latency meet application requirements? |
| Token consumption | Is inference usage within expected limits? |
| Cost | Does consumption satisfy budget objectives? |
| Security | Are sensitive prompts and responses excluded from logs? |
| Operational response | Do alarms detect conditions requiring investigation? |
| Monitoring reliability | Are metric delivery failures detected independently? |

### Completion Checklist

The lab is successful when:

- The Lambda function successfully invokes Amazon Nova Micro.
- Structured JSON application logs appear in CloudWatch Logs.
- Application request counts, token consumption, and latency metrics are published.
- CloudWatch Logs Insights queries return expected results.
- The operational dashboard displays application and AWS service metrics.
- Controlled invalid requests generate application failures.
- The CloudWatch alarm detects the configured failure threshold.
- Application logs do not contain sensitive prompts or generated response content.
- Monitoring resources are successfully removed after testing.

## Troubleshooting

| Error or Issue | Recommended Action |
|---|---|
| Lambda invocation denied | Verify GenAILabMonitoringPolicy is attached to GenAILabRole |
| Bedrock AccessDeniedException | Verify Lambda execution role model and default project permissions |
| Metric delivery failure | Verify cloudwatch:PutMetricData and the namespace condition |
| Custom namespace not visible | Verify metric publishing succeeded and allow time for metric discovery |
| Logs not available | Verify AWSLambdaBasicExecutionRole, logging configuration, and Region |
| Logs Insights returns no results | Verify log group, query time range, and JSON field names |
| Dashboard displays no data | Verify Region, namespace, metric names, dimensions, and time range |
| Dashboard totals appear incorrect | Verify widget statistic, period, and selected dashboard time range |
| Alarm remains INSUFFICIENT_DATA | Verify metric publication, dimensions, and evaluation period |
| Alarm does not activate | Verify three failed requests occur in the evaluated five-minute period |
| Alarm does not immediately return to OK | Allow previous failure data to leave the relevant evaluation period |
| SNS email not received | Verify the subscription is confirmed and configured as an alarm action |
| Metric counts differ from Lambda invocations | Review delivery failures, initialization failures, and function timeouts |
| Unexpected token consumption | Review prompt length, output token limits, and generated response length |
| HTTP status 200 for a failed invocation | Inspect Lambda FunctionError and the response payload |

Do not resolve monitoring authorization errors by attaching unrestricted administrative permissions to the Lambda execution role.

## Production Enhancements

Production generative AI monitoring implementations should consider the following enhancements.

| Enhancement | Purpose |
|---|---|
| CloudWatch Embedded Metric Format | Publish metrics through structured application logs |
| AWS Lambda Powertools | Simplify structured logging, metrics, and operational instrumentation |
| AWS X-Ray or OpenTelemetry | Trace distributed application requests |
| Application correlation identifiers | Associate logs across multiple services |
| SLO-based alarms | Detect service-level objective violations |
| Error-rate alarms | Evaluate failures relative to application traffic |
| Token consumption alarms | Identify unexpected inference usage |
| Cost monitoring | Detect spending anomalies and budget violations |
| Guardrail intervention monitoring | Identify safety policy violations |
| RAG retrieval quality monitoring | Evaluate retrieval relevance and coverage |
| Automated response evaluation | Detect quality degradation and hallucinations |
| Monitoring delivery alarms | Identify observability failures |
| Operational runbooks | Standardize incident response procedures |

Directly publishing custom metrics for every request is appropriate for this small demonstration but can introduce additional API requests and execution overhead at production scale.

Consider metric aggregation, asynchronous delivery, or Embedded Metric Format for high-volume applications.

Also monitor native Lambda errors, timeouts, throttles, and invocation volume.

Application-published metrics cannot reliably capture failures that occur before the handler starts or when execution terminates before metrics are published.

Operational monitoring should evaluate availability, reliability, latency, cost, security, and generated response quality together.

## Cleanup

Using an authorized administrative identity, remove the resources created exclusively for this exercise.

Perform cleanup in the following order.

### 1. Delete the CloudWatch Alarm

Navigate to CloudWatch → Alarms and delete:

```text
GenAIHighFailureAlarm
```

### 2. Delete the CloudWatch Dashboard

Navigate to CloudWatch → Dashboards and delete:

```text
GenAIApplicationDashboard
```

### 3. Delete the Optional SNS Resources

Remove the dedicated SNS subscription and topic if they were created exclusively for this exercise.

Do not delete shared notification topics.

### 4. Delete the Lambda Function

Navigate to AWS Lambda → Functions and delete:

```text
GenAIMonitoringDemo
```

Deleting the Lambda function stops future metric publication from this application.

### 5. Delete the CloudWatch Log Group

Navigate to CloudWatch → Log groups and delete:

```text
/aws/lambda/GenAIMonitoringDemo
```

Delete the log group only after confirming that its contents are no longer needed.

### 6. Remove Temporary IAM Resources

Remove the following dedicated IAM resources:

```text
GenAIMonitoringLambdaRole
GenAIMonitoringRuntimePolicy
GenAILabMonitoringPolicy
```

Detach temporary customer-managed policies before deleting them.

Do not delete GenAILabRole, genai-lab-user, or permissions required by other exercises.

### 7. Review Custom Metric Retention

CloudWatch custom metrics cannot be directly deleted.

Stop publishing unnecessary metrics and allow existing metric data to expire according to CloudWatch retention policies.

Metrics without new data automatically expire after 15 months.

### 8. Review AWS Charges

Review AWS Billing and Cost Management to verify that unnecessary monitoring resources have been removed.

This lab uses on-demand foundation model inference and serverless Lambda execution.

However, dashboards, alarms, log storage, custom metrics, and monitoring queries can incur additional charges.

## AWS Documentation

- [Amazon Bedrock Converse API](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_Converse.html)
- [Amazon Bedrock Runtime Monitoring Metrics](https://docs.aws.amazon.com/bedrock/latest/userguide/monitoring-runtime-metrics.html)
- [AWS Lambda Synchronous Invocation](https://docs.aws.amazon.com/lambda/latest/dg/invocation-sync.html)
- [AWS Lambda CloudWatch Metrics](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics.html)
- [Amazon CloudWatch Custom Metrics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/publishingMetrics.html)
- [Amazon CloudWatch Logs Insights Query Syntax](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/CWL_QuerySyntax.html)
- [Amazon CloudWatch Metric Math](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/using-metric-math.html)
- [Amazon CloudWatch Dashboards](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Dashboards.html)
- [Amazon CloudWatch Alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/AlarmThatSendsEmail.html)
- [Amazon CloudWatch Embedded Metric Format](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Embedded_Metric_Format.html)
- [Amazon CloudWatch Pricing](https://aws.amazon.com/cloudwatch/pricing/)
- [Amazon Bedrock Pricing](https://aws.amazon.com/bedrock/pricing/)

## Important Note

AWS service features, console interfaces, IAM requirements, SDK versions, model availability, monitoring capabilities, and pricing may change over time.

The code examples are intended for educational purposes. AI-assisted code may require adjustments to accommodate changes in AWS services and individual sandbox environments.

All sample latency measurements, token counts, request volumes, and failure rates presented in this lab are illustrative unless explicitly identified as measured execution results.

Always review the current AWS documentation and pricing before deploying resources.

Copyright © 2026 KnoDAX. All rights reserved.
