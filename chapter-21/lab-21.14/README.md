# 21.14 Hands-On Lab: Benchmarking a Generative AI Application

Companion lab for the book *Mastering AWS Certified Generative AI Developer – Professional (AIP-C01)* by SK Singh, published by KnoDAX.

## Lab Overview

This lab demonstrates how to benchmark Amazon Bedrock inference under different concurrency levels.

Learners measure time to first streamed text, end-to-end latency, latency percentiles, token consumption, request throughput, and invocation failures.

The experiment also demonstrates how concurrency, prompt length, model selection, and output token limits influence generative AI application performance.

## Lab Objectives

By completing this lab, you will learn to:

1. Invoke a foundation model using the Amazon Bedrock ConverseStream API.
2. Measure client-observed end-to-end latency.
3. Measure time to first streamed text as an approximation of Time to First Token (TTFT).
4. Calculate P50 and P95 latency percentiles.
5. Evaluate concurrency and aggregate throughput.
6. Measure input and output token consumption.
7. Identify invocation failures and throttling.
8. Evaluate performance optimization techniques.

**Estimated completion time:** 20–30 minutes.

## Prerequisites

- An active AWS sandbox account configured using the introductory section of the book.
- AWS CLI v2.
- Python 3.10 or later.
- An updated Boto3 library.
- A configured `genai-lab` AWS CLI profile.
- Access to the `GenAILabRole` IAM role.
- Access to Amazon Nova Micro in Amazon Bedrock.
- Sufficient service quotas for the selected concurrency levels.

## Lab Environment

Use the US East (N. Virginia) Region (`us-east-1`) throughout this exercise.

| Setting | Value |
|---|---|
| Foundation model | Amazon Nova Micro |
| Model identifier | amazon.nova-micro-v1:0 |
| Inference API | ConverseStream |
| Inference type | Standard on-demand |
| Concurrent workers | 1, 3, and 5 |
| Requests per concurrency level | 15 |
| Warm-up requests | 1 |
| Maximum output tokens | 150 |
| Temperature | 0.1 |
| Automatic inference retries | Disabled |
| AWS CLI profile | genai-lab |

> **Cost Warning:** The complete benchmark submits a maximum of 46 application inference requests, including the warm-up request.

With a maximum output length of 150 tokens per request, the configured upper limit for one complete benchmark execution is:

```text
Maximum Generated Output Tokens =
46 × 150

Maximum Generated Output Tokens = 6,900
```

This excludes input token consumption.

The preliminary benchmark submits up to 16 requests. Running both the preliminary and complete benchmarks results in up to 62 requests. Additional optimization experiments incur additional inference usage.

Review the available sandbox budget and service quotas before executing the benchmark.

Do not perform uncontrolled load testing.

## Lab Architecture

```mermaid
flowchart TD
    A[Python Benchmarking Application] --> B[ThreadPoolExecutor]
    B --> C[Concurrency Level 1]
    B --> D[Concurrency Level 3]
    B --> E[Concurrency Level 5]
    C --> F[Boto3 Bedrock Runtime Client]
    D --> F
    E --> F
    F --> G[Amazon Nova Micro ConverseStream]
    G --> H[Streaming Response Events]
    H --> I[Time to First Streamed Text]
    H --> J[End-to-End Latency]
    H --> K[Token Usage]
    H --> L[Invocation Failures and Stop Reasons]
    I --> M[Benchmark Results]
    J --> M
    K --> M
    L --> M
    G --> N[Amazon CloudWatch Metrics]
    N --> O[Performance Analysis]
    M --> O
    O --> P[Performance Optimization Decision]
```

The Python application submits bounded concurrent inference requests using the AWS SDK.

Streaming response events are processed to measure latency, time to first streamed text, token consumption, and invocation outcomes.

The measured results are compared with Amazon CloudWatch metrics to evaluate application performance.

## Files to Create

| File | Purpose |
|---|---|
| benchmark.py | Concurrent streaming inference, latency measurement, throughput calculations, token usage tracking, and failure reporting |

## Step 1: Configure IAM Permissions

Using an authorized administrative identity, navigate to IAM → Policies → Create policy.

Create a customer-managed policy named:

```text
GenAILabBenchmarkPolicy
```

Replace `123456789012` with your AWS account ID.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowModelDiscovery",
      "Effect": "Allow",
      "Action": "bedrock:GetFoundationModel",
      "Resource": "arn:aws:bedrock:us-east-1::foundation-model/amazon.nova-micro-v1:0"
    },
    {
      "Sid": "AllowNovaMicroStreaming",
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

Attach the policy to the existing `GenAILabRole`.

Verify the attachment:

1. Navigate to IAM → Policies.
2. Select GenAILabBenchmarkPolicy.
3. Open the Entities attached tab.
4. Verify that GenAILabRole is listed.
5. Open the Policy versions tab.
6. Confirm that the intended policy version is marked as Default.
7. Navigate to IAM → Roles → GenAILabRole → Permissions.
8. Verify that the policy is attached.

Creating an IAM policy without attaching it to the appropriate role does not grant permissions.

Allow sufficient time for IAM changes to propagate.

The `bedrock:InvokeModelWithResponseStream` permission authorizes streaming inference through both the InvokeModelWithResponseStream and ConverseStream APIs.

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

### Verify Model Streaming Support

Verify that Amazon Nova Micro supports response streaming.

```bash
aws bedrock get-foundation-model \
  --model-identifier amazon.nova-micro-v1:0 \
  --region us-east-1 \
  --profile genai-lab \
  --query "modelDetails.responseStreamingSupported"
```

Expected output:

```text
true
```

Enter the MFA code when prompted.

Boto3 may request another MFA code when establishing a new role session.

The AWS CLI does not directly support executing Amazon Bedrock streaming inference operations. The benchmark therefore uses the AWS SDK for Python.

## Step 3: Create the Benchmarking Application

Create a Python file named `benchmark.py`.

```python
import argparse
import math
import time

from collections import Counter
from statistics import mean

from concurrent.futures import ThreadPoolExecutor

import boto3

from botocore.config import Config
from botocore.exceptions import BotoCoreError, ClientError

REGION = "us-east-1"

PROFILE = "genai-lab"

MODEL_ID = "amazon.nova-micro-v1:0"

PROMPT = (
    "Explain retrieval-augmented generation "
    "in no more than 80 words."
)

CONCURRENCY_LEVELS = [1, 3, 5]

COMPLETED_STOP_REASONS = {
    "end_turn",
    "stop_sequence",
    "max_tokens"
}


def percentile(values, p):

    ordered = sorted(values)

    index = math.ceil(
        len(ordered) * p / 100
    ) - 1

    return ordered[index]


def read_stream(stream, start):

    first_text = None

    parts = []

    usage = None

    stop_reason = None

    for event in stream:

        for key in event:

            if key.lower().endswith("exception"):

                raise RuntimeError(key)

        text = event.get(
            "contentBlockDelta", {}
        ).get(
            "delta", {}
        ).get("text", "")

        if text:

            if first_text is None:

                first_text = time.perf_counter()

            parts.append(text)

        if "messageStop" in event:

            stop_reason = event[
                "messageStop"
            ].get("stopReason")

        if "metadata" in event:

            usage = event["metadata"].get("usage")

    if (
        first_text is None
        or stop_reason is None
        or usage is None
        or not {
            "inputTokens",
            "outputTokens",
            "totalTokens"
        }.issubset(usage)
    ):

        raise RuntimeError("IncompleteStream")

    if stop_reason not in COMPLETED_STOP_REASONS:

        raise RuntimeError(
            "StopReason:" + stop_reason
        )

    return {
        "ok": True,
        "latency_ms": (
            time.perf_counter() - start
        ) * 1000,
        "ttft_ms": (
            first_text - start
        ) * 1000,
        "usage": usage,
        "stop_reason": stop_reason,
        "answer": "".join(parts)
    }


def invoke_model(client, max_tokens):

    start = time.perf_counter()

    stream = None

    try:

        response = client.converse_stream(
            modelId=MODEL_ID,

            messages=[
                {
                    "role": "user",
                    "content": [
                        {"text": PROMPT}
                    ]
                }
            ],

            inferenceConfig={
                "maxTokens": max_tokens,
                "temperature": 0.1
            }
        )

        stream = response["stream"]

        return read_stream(stream, start)

    except ClientError as error:

        return {
            "ok": False,
            "error": error.response.get(
                "Error", {}
            ).get("Code", "ClientError")
        }

    except BotoCoreError as error:

        return {
            "ok": False,
            "error": type(error).__name__
        }

    except RuntimeError as error:

        return {
            "ok": False,
            "error": str(error)
        }

    finally:

        if stream is not None:

            stream.close()


def benchmark(client, concurrency,
              requests, max_tokens):

    start = time.perf_counter()

    with ThreadPoolExecutor(
        max_workers=concurrency
    ) as executor:

        results = list(
            executor.map(
                lambda _: invoke_model(
                    client, max_tokens
                ),
                range(requests)
            )
        )

    duration = time.perf_counter() - start

    successful = [
        result for result in results
        if result["ok"]
    ]

    failed = [
        result for result in results
        if not result["ok"]
    ]

    failure_rate = (
        len(failed) / requests
    ) * 100

    print("\nConcurrency:", concurrency)

    print("Requests:", requests)

    print("Successful:", len(successful))

    print("Failed:", len(failed))

    print(f"Failure rate: {failure_rate:.2f}%")

    print(f"Batch duration: {duration:.2f} s")

    if failed:

        print(
            "Failure types:",
            dict(Counter(
                item["error"]
                for item in failed
            ))
        )

    if not successful:

        print("No successful responses.")

        return len(failed)

    latencies = [
        result["latency_ms"]
        for result in successful
    ]

    ttft_values = [
        result["ttft_ms"]
        for result in successful
    ]

    input_tokens = sum(
        result["usage"]["inputTokens"]
        for result in successful
    )

    output_tokens = sum(
        result["usage"]["outputTokens"]
        for result in successful
    )

    total_tokens = sum(
        result["usage"]["totalTokens"]
        for result in successful
    )

    stop_reasons = Counter(
        result["stop_reason"]
        for result in successful
    )

    print(
        f"Average latency: "
        f"{mean(latencies):.2f} ms"
    )

    print(
        f"P50 latency: "
        f"{percentile(latencies, 50):.2f} ms"
    )

    print(
        f"P95 latency: "
        f"{percentile(latencies, 95):.2f} ms"
    )

    print(
        f"Average TTFT: "
        f"{mean(ttft_values):.2f} ms"
    )

    print(
        f"P95 TTFT: "
        f"{percentile(ttft_values, 95):.2f} ms"
    )

    print(
        f"Requests/second: "
        f"{len(successful) / duration:.2f}"
    )

    print(
        f"Output tokens/second: "
        f"{output_tokens / duration:.2f}"
    )

    print("Input tokens:", input_tokens)

    print("Output tokens:", output_tokens)

    print("Total tokens:", total_tokens)

    print(
        "Stop reasons:",
        dict(stop_reasons)
    )

    print(
        "Truncated responses:",
        stop_reasons.get("max_tokens", 0)
    )

    print(
        "Sample response:",
        successful[0]["answer"]
    )

    return len(failed)


def main():

    parser = argparse.ArgumentParser()

    parser.add_argument(
        "--requests",
        type=int,
        choices=[5, 10, 15],
        default=15
    )

    parser.add_argument(
        "--max-tokens",
        type=int,
        choices=[75, 100, 150],
        default=150
    )

    args = parser.parse_args()

    session = boto3.Session(
        profile_name=PROFILE,
        region_name=REGION
    )

    client = session.client(
        "bedrock-runtime",

        config=Config(
            max_pool_connections=10,
            connect_timeout=10,
            read_timeout=60,
            retries={
                "mode": "standard",
                "total_max_attempts": 1
            }
        )
    )

    print("Model:", MODEL_ID)

    print("Requests per level:", args.requests)

    print("Maximum output tokens:", args.max_tokens)

    print("\nExecuting warm-up request")

    warmup = invoke_model(
        client,
        args.max_tokens
    )

    if not warmup["ok"]:

        print(
            "Warm-up failed:",
            warmup["error"]
        )

        raise SystemExit(1)

    print("Warm-up successful")

    for concurrency in CONCURRENCY_LEVELS:

        failures = benchmark(
            client,
            concurrency,
            args.requests,
            args.max_tokens
        )

        if failures:

            print(
                "Benchmark stopped before increasing "
                "concurrency. Review invocation failures."
            )

            raise SystemExit(1)


if __name__ == "__main__":

    main()
```

### Understanding the Application

The application creates one Boto3 client before starting concurrent worker threads.

The HTTP connection pool is sized to accommodate the maximum configured concurrency.

The application limits connection and socket read timeouts and disables automatic inference retries.

These settings help expose invocation failures that might otherwise be hidden by SDK retries.

The supported command-line arguments are:

| Argument | Supported Values | Default |
|---|---|---|
| --requests | 5, 10, 15 | 15 |
| --max-tokens | 75, 100, 150 | 150 |

Concurrency levels are deliberately limited to 1, 3, and 5.

The benchmark completes the current batch and stops before increasing concurrency if any invocation failures are detected.

The socket read timeout is not a strict overall request deadline. Production applications may require additional deadline and cancellation mechanisms.

## Step 4: Understand the Benchmarking Measurements

The application records the following metrics.

| Metric | Description |
|---|---|
| End-to-end latency | Time from issuing an inference request until the response stream is consumed |
| TTFT | Time from initiating the request until the first nonempty text chunk is received |
| P50 latency | 50th-percentile latency using the nearest-rank method |
| P95 latency | 95th-percentile latency using the nearest-rank method |
| Request throughput | Successful requests completed per second |
| Output token throughput | Output tokens returned by successful requests per second |
| Failure rate | Percentage of submitted requests that failed |
| Truncated responses | Responses ending because the maximum output token limit was reached |
| Token consumption | Input, output, and total tokens reported for successful requests |

The client-observed TTFT measurement approximates the user-visible time to first token.

Streamed text chunks may contain multiple tokens.

End-to-end application latency includes network communication, SDK processing, streaming, and other request overhead.

Individual request latency starts when the worker begins the inference operation. It excludes time spent waiting in the executor's task queue.

Aggregate throughput uses the complete execution duration of the benchmark batch.

A response with a `max_tokens` stop reason is counted as a completed inference but is separately identified as potentially truncated.

A completed inference is not necessarily a complete or correct application response.

Incomplete streams, filtered responses, and unexpected stopping conditions are recorded as failures.

## Step 5: Execute a Preliminary Benchmark

Before executing the complete benchmark, perform a smaller test:

```bash
python3 benchmark.py --requests 5
```

The preliminary test submits a maximum of 16 inference requests, including one warm-up request.

| Concurrency | Requests |
|---|---:|
| 1 | 5 |
| 3 | 5 |
| 5 | 5 |
| Warm-up | 1 |
| Total | 16 |

Verify that:

- The initial warm-up request succeeds.
- Streaming responses contain generated text.
- Token usage metadata is returned.
- Inference latency and TTFT are displayed.
- No authorization errors occur.
- No unexpected throttling occurs.

The preliminary benchmark is intended to verify application functionality rather than establish statistically reliable performance estimates.

## Step 6: Execute the Complete Benchmark

Execute the application:

```bash
python3 benchmark.py
```

The application performs one warm-up request followed by benchmark batches at concurrency levels 1, 3, and 5.

The warm-up request is excluded from measured benchmark results but may still incur inference charges.

### Illustrative Output

The following example shows the results for concurrency level 1.

```text
Model: amazon.nova-micro-v1:0
Requests per level: 15
Maximum output tokens: 150

Executing warm-up request
Warm-up successful

Concurrency: 1
Requests: 15
Successful: 15
Failed: 0
Failure rate: 0.00%
Batch duration: 18.00 s

Average latency: 1185.00 ms
P50 latency: 1200.00 ms
P95 latency: 1450.00 ms
Average TTFT: 250.00 ms
P95 TTFT: 340.00 ms

Requests/second: 0.83
Output tokens/second: 83.33

Input tokens: 375
Output tokens: 1500
Total tokens: 1875

Stop reasons: {'end_turn': 15}
Truncated responses: 0

Sample response: Retrieval-augmented generation
combines information retrieval with language model
generation to produce responses grounded in
external source information.
```

Similar results are displayed for the other concurrency levels.

If a batch experiences invocation failures, the benchmark reports the failures and stops before increasing concurrency further.

Actual results will vary depending on:

- Foundation model behavior.
- Network conditions.
- Service load.
- Output length.
- Available service quotas.
- Application execution environment.

## Step 7: Compare Performance Results

Record the measured results in a comparison table.

The following table contains illustrative benchmark results.

| Metric | Concurrency 1 | Concurrency 3 | Concurrency 5 |
|---|---:|---:|---:|
| Total requests | 15 | 15 | 15 |
| Successful requests | 15 | 15 | 15 |
| Failed requests | 0 | 0 | 0 |
| Failure rate | 0% | 0% | 0% |
| Batch duration | 18.00 s | 8.00 s | 6.00 s |
| Average latency | 1,185 ms | 1,450 ms | 1,850 ms |
| P50 latency | 1,200 ms | 1,450 ms | 1,850 ms |
| P95 latency | 1,450 ms | 1,850 ms | 2,300 ms |
| Average TTFT | 250 ms | 320 ms | 400 ms |
| P95 TTFT | 340 ms | 440 ms | 560 ms |
| Requests per second | 0.83 | 1.88 | 2.50 |
| Output tokens per second | 83.33 | 181.25 | 245.00 |
| Input tokens | 375 | 375 | 375 |
| Output tokens | 1,500 | 1,450 | 1,470 |
| Total tokens | 1,875 | 1,825 | 1,845 |
| Truncated responses | 0 | 0 | 0 |

These values are illustrative examples, not measured execution results.

Replace them with actual benchmark measurements.

Increasing concurrency can improve aggregate throughput while increasing individual request latency.

The appropriate concurrency level depends on application latency requirements, available quotas, acceptable error rates, response quality, and cost constraints.

## Step 8: Calculate Benchmarking Metrics

### Calculate Average Latency

```text
Average Latency =
Sum of Successful Request Latencies
/ Number of Successful Requests
```

For 15 successful requests with a combined latency of 17,775 milliseconds:

```text
Average Latency =
17,775 / 15

Average Latency = 1,185 ms
```

### Calculate Average TTFT

```text
Average TTFT =
Sum of Successful Request TTFT Measurements
/ Number of Successful Requests
```

For 15 successful requests with a combined TTFT of 3,750 milliseconds:

```text
Average TTFT =
3,750 / 15

Average TTFT = 250 ms
```

### Calculate P50 Latency

The application uses the nearest-rank percentile method.

```text
P50 Rank =
Ceiling(0.50 × Number of Measurements)
```

For 15 successful requests:

```text
P50 Rank =
Ceiling(0.50 × 15)

P50 Rank =
Ceiling(7.5)

P50 Rank = 8
```

The P50 value is the eighth measurement in the sorted latency measurements.

### Calculate P95 Latency

```text
P95 Rank =
Ceiling(0.95 × Number of Measurements)
```

For 15 successful requests:

```text
P95 Rank =
Ceiling(0.95 × 15)

P95 Rank =
Ceiling(14.25)

P95 Rank = 15
```

The P95 value is the fifteenth measurement in the sorted latency measurements.

With 15 measurements, the nearest-rank P95 equals the maximum observed latency.

Production performance testing should use substantially larger samples, repeated measurements, and representative workloads.

### Calculate Request Throughput

```text
Request Throughput =
Successful Requests
/ Benchmark Duration in Seconds
```

For concurrency level 1:

```text
Request Throughput =
15 / 18

Request Throughput = 0.83 requests/second
```

For concurrency level 5:

```text
Request Throughput =
15 / 6

Request Throughput = 2.50 requests/second
```

### Calculate Output Token Throughput

```text
Output Token Throughput =
Total Successful Output Tokens
/ Benchmark Duration in Seconds
```

For concurrency level 5:

```text
Output Token Throughput =
1,470 / 6

Output Token Throughput = 245 tokens/second
```

This measurement represents aggregate application throughput across concurrent requests rather than the generation speed of a single model response.

Token consumption associated with failed or incomplete requests may not be available to the application.

Such consumption may still contribute to total AWS charges.

### Calculate Failure Rate

```text
Failure Rate (%) =
(Failed Requests / Total Submitted Requests) × 100
```

For two failed requests out of 15:

```text
Failure Rate =
(2 / 15) × 100

Failure Rate = 13.33%
```

### Calculate Throughput Improvement

```text
Throughput Improvement (%) =
((New Throughput - Baseline Throughput)
 / Baseline Throughput) × 100
```

Using the unrounded throughput measurements:

```text
Throughput Improvement =
((2.50 - (15 / 18)) / (15 / 18)) × 100

Throughput Improvement = 200%
```

Concurrency level 5 provides three times the aggregate request throughput of concurrency level 1 in this illustrative example.

### Calculate P95 Latency Increase

```text
P95 Latency Increase (%) =
((New P95 Latency - Baseline P95 Latency)
 / Baseline P95 Latency) × 100
```

Using the illustrative measurements:

```text
P95 Latency Increase =
((2,300 - 1,450) / 1,450) × 100

P95 Latency Increase = 58.62%
```

Although throughput improves by 200%, P95 latency increases by approximately 58.62%.

This demonstrates why throughput improvements must be evaluated together with individual request latency.

## Step 9: Monitor Amazon CloudWatch Metrics

Using an authorized administrative or monitoring identity, open the Amazon CloudWatch console.

1. Navigate to Metrics → All metrics.
2. Locate the Amazon Bedrock namespace.
3. Select the appropriate model identifier and metric dimensions.
4. Choose the time period corresponding to benchmark execution.

The metrics are available under the following namespace:

```text
AWS/Bedrock
```

Review the following metrics.

| Metric | Purpose |
|---|---|
| Invocations | Number of accepted model inference requests |
| InvocationLatency | Service-reported inference latency |
| TimeToFirstToken | Streaming time to first token |
| InputTokenCount | Input token consumption |
| OutputTokenCount | Output token consumption |
| InvocationThrottles | Throttled invocation requests |
| InvocationClientErrors | Client-side invocation errors |
| InvocationServerErrors | Server-side invocation errors |

CloudWatch metrics may take time to become available.

CloudWatch service metrics and client-observed benchmark measurements are not necessarily identical because they represent different measurement boundaries.

CloudWatch may also aggregate other invocations of the same model during the selected monitoring period.

Use the recorded benchmark execution time to correlate application measurements with service metrics.

## Step 10: Evaluate Performance Optimization Techniques

Introduce one optimization at a time to determine its effect on application performance.

Do not execute unnecessary benchmark repetitions. Review the additional inference usage, budget, and service quotas before each experiment.

### Optimization 1: Reduce Maximum Output Tokens

Execute the benchmark using a smaller output token limit:

```bash
python3 benchmark.py --max-tokens 75
```

For a smaller exploratory comparison:

```bash
python3 benchmark.py --requests 5 --max-tokens 75
```

The application continues to use the same foundation model, prompt, and concurrency levels.

Compare:

- Average latency.
- P95 latency.
- Output token consumption.
- Request throughput.
- Truncated responses.
- Response completeness and factual correctness.

A smaller output token limit may reduce generation latency but can also cause incomplete responses.

Use the same request count when comparing baseline and optimized configurations.

### Optimization 2: Optimize Prompt Length

Modify the `PROMPT` variable to eliminate unnecessary instructions while preserving the task and required response quality.

Compare the following prompts.

Original expanded prompt:

```python
PROMPT = (
    "Please provide a concise explanation of "
    "retrieval-augmented generation in no more "
    "than 80 words, avoiding irrelevant details."
)
```

Optimized prompt:

```python
PROMPT = (
    "Explain retrieval-augmented generation "
    "in no more than 80 words."
)
```

Use the expanded prompt as a new baseline.

Execute the benchmark again using the shorter prompt with the same inference parameters and request count.

Compare:

- Input token consumption.
- Time to first streamed text.
- Average latency.
- P95 latency.
- Response quality.

### Optimization 3: Compare Foundation Models

Amazon Nova Micro is already a compact model optimized for low-cost text generation.

For additional evaluation, compare it with Amazon Nova Lite or another authorized model supporting streaming inference.

For Amazon Nova Lite, the model identifier is:

```python
MODEL_ID = "amazon.nova-lite-v1:0"
```

Before modifying the application:

1. Verify regional model availability.
2. Verify that the selected model supports streaming inference.
3. Obtain the required resource-specific IAM permissions.
4. Review model pricing.
5. Review applicable service quotas.

Keep the prompt, maximum output tokens, temperature, request count, and concurrency configuration consistent across the model comparison.

### Optimization 4: Evaluate Supported Latency-Optimized Inference

Amazon Bedrock supports latency-optimized inference for selected foundation models and inference profiles.

For an eligible configuration, the inference request may include:

```python
performanceConfig={
    "latency": "optimized"
}
```

Amazon Nova Micro is not listed among the models supporting this latency-optimized inference feature in the referenced AWS documentation.

Do not enable this setting for the default Nova Micro configuration used in this lab.

For an alternative supported model, review:

- Regional availability.
- Inference profile requirements.
- IAM permissions.
- Applicable service quotas.
- Latency-optimized pricing.
- Actual performance configuration returned by the service.

If a request falls back to standard inference, do not treat the result as a latency-optimized measurement.

Refer to the current AWS documentation because model support may change.

### Optimization 5: Adjust Concurrency

Evaluate concurrency levels within approved service quotas and organizational limits.

Consider the following trade-offs.

| Concurrency Level | Potential Benefit | Potential Limitation |
|---|---|---|
| Low | Lower contention and predictable latency | Lower aggregate throughput |
| Moderate | Balance between responsiveness and throughput | Increased resource utilization |
| High | Higher potential aggregate throughput | Increased latency, throttling, and failure risk |

The optimal concurrency level is the highest useful concurrency that satisfies application performance, reliability, quality, and cost requirements.

It is not necessarily the maximum supported concurrency.

## Step 11: Evaluate Benchmark Results

The lab is successful when:

- Amazon Nova Micro returns streamed inference responses.
- Complete response latency and time to first streamed text are measured.
- P50 and P95 latency percentiles are calculated.
- Request throughput and output token throughput are displayed.
- Input, output, and total token consumption are recorded.
- Failed requests and stopping conditions are identified.
- Different concurrency levels are evaluated safely.
- Response quality and completeness are reviewed.
- Performance optimization opportunities are identified.

Evaluate the results against application requirements.

| Evaluation Area | Consideration |
|---|---|
| Responsiveness | Does TTFT meet user experience requirements? |
| Latency | Does P95 latency satisfy the application latency objective? |
| Throughput | Can the application process the expected workload? |
| Reliability | Is the invocation failure rate acceptable? |
| Quality | Are generated responses accurate and complete? |
| Cost | Does resource consumption satisfy budget requirements? |
| Scalability | Can throughput increase without unacceptable performance degradation? |

Avoid selecting a configuration based on throughput alone.

The small sample size used in this exercise provides educational observations rather than statistically reliable production performance estimates.

Production benchmarks should include:

- Longer test durations.
- Representative traffic distributions.
- Realistic input and output sizes.
- Repeated measurements.
- Controlled test environments.
- Queueing and end-user latency measurements.
- Explicit application performance objectives.

## Production Enhancements

A production generative AI application may incorporate the following performance optimization techniques.

| Enhancement | Purpose |
|---|---|
| Connection pooling | Reduce connection management overhead |
| Streaming inference | Improve perceived responsiveness |
| Prompt optimization | Reduce unnecessary input processing |
| Output token limits | Reduce unnecessary generation time |
| Intelligent model routing | Select models according to workload requirements |
| Response caching | Avoid repeated inference requests |
| Supported prompt caching | Reuse eligible prompt content |
| Concurrency control | Balance throughput and latency |
| Request queueing | Manage traffic bursts |
| Rate limiting | Reduce quota exhaustion and throttling |
| Bounded retries | Improve resilience to temporary failures |
| Exponential backoff and jitter | Reduce retry storms |
| Circuit breaking | Prevent repeated calls to degraded dependencies |
| Performance monitoring | Detect latency and throughput degradation |
| Automated quality evaluation | Prevent performance optimizations from reducing response quality |

Performance optimization should be evaluated together with application reliability, security, accuracy, and cost requirements.

## Troubleshooting

| Error or Issue | Recommended Action |
|---|---|
| AccessDeniedException | Verify streaming IAM permissions, default project permissions, and policy attachments |
| AttributeError involving converse_stream | Upgrade Boto3 |
| ValidationException | Verify model identifier, Region, streaming support, and inference parameters |
| ThrottlingException | Reduce concurrency and request frequency |
| ServiceUnavailableException | Wait briefly and retry the benchmark at an approved concurrency level |
| ModelStreamErrorException | Review service availability and streaming failure conditions |
| EndpointConnectionError | Verify network connectivity and Region configuration |
| ReadTimeoutError | Review response duration, network conditions, and timeout configuration |
| IncompleteStream | Verify that text, stopping information, and token usage metadata are returned |
| NoCredentialsError | Verify the configured AWS CLI profile |
| ExpiredTokenException | Refresh temporary credentials or complete MFA authentication again |
| High TTFT | Evaluate prompt size, network conditions, and service load |
| High P95 latency | Review concurrency, output length, service quotas, and contention |
| High truncation rate | Increase the output token limit within approved cost constraints |
| Unexpectedly low throughput | Review connection pooling, concurrency, output length, and invocation failures |
| CloudWatch metrics unavailable | Allow time for metric publication and verify monitoring permissions |

Automatic retries are disabled to expose individual invocation failures during benchmarking.

Production applications should use appropriate bounded retries, exponential backoff, jitter, timeout policies, and circuit-breaking mechanisms where applicable.

## Cleanup

This lab uses Amazon Bedrock managed on-demand inference and does not create persistent model endpoints or dedicated compute infrastructure.

After completing the exercise:

1. Stop any running benchmark applications.
2. Review generated token consumption.
3. Review Amazon Bedrock inference charges.
4. Remove temporary IAM permissions created exclusively for the benchmark.
5. Detach GenAILabBenchmarkPolicy from GenAILabRole if it is no longer required.
6. Delete the temporary customer-managed policy if it is not required by other exercises.
7. Remove temporary CloudWatch dashboards or alarms created specifically for this exercise.
8. Preserve shared IAM permissions and monitoring resources required by other applications.

Continue monitoring AWS spending against the established sandbox budget.

## AWS Documentation

- [Amazon Bedrock ConverseStream API](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_ConverseStream.html)
- [Amazon Bedrock InvokeModelWithResponseStream API](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_InvokeModelWithResponseStream.html)
- [Amazon Bedrock GetFoundationModel API](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_GetFoundationModel.html)
- [Amazon Bedrock Runtime CloudWatch Metrics](https://docs.aws.amazon.com/bedrock/latest/userguide/monitoring-runtime-metrics.html)
- [Amazon Bedrock Latency-Optimized Inference](https://docs.aws.amazon.com/bedrock/latest/userguide/latency-optimized-inference.html)
- [Amazon Bedrock Service Quotas](https://docs.aws.amazon.com/bedrock/latest/userguide/quotas.html)
- [Amazon Bedrock Pricing](https://aws.amazon.com/bedrock/pricing/)
- [Boto3 Configuration Reference](https://boto3.amazonaws.com/v1/documentation/api/latest/guide/configuration.html)

## Important Note

AWS service features, model availability, API support, IAM requirements, performance characteristics, and pricing may change over time.

The code examples are intended for educational purposes. AI-assisted code may require adjustments to accommodate changes in AWS services and individual sandbox environments.

All sample latency measurements, token counts, throughput values, and performance comparisons in this lab are illustrative unless explicitly identified as measured execution results.

Always review current AWS documentation, service quotas, and pricing before executing benchmark workloads.

Copyright © 2026 KnoDAX. All rights reserved.
