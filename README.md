# Mastering AWS Certified Generative AI Developer – Professional (AIP-C01)

## Hands-On Labs and Practical Implementation Guide

This repository accompanies the book:

**Mastering AWS Certified Generative AI Developer – Professional (AIP-C01)**

**A Comprehensive Guide to Amazon Bedrock, RAG, Agentic AI, and AI Security**

Author: SK Singh  
Publisher: KnoDAX

## Overview

This repository provides practical, step-by-step hands-on labs designed to reinforce the concepts, architectures, design patterns, and implementation techniques presented throughout the book.

The labs cover foundation model inference, document processing, semantic search, Retrieval-Augmented Generation (RAG), prompt engineering, AI agents, Model Context Protocol (MCP), application deployment, security, cost optimization, performance benchmarking, monitoring, evaluation, and troubleshooting.

Each lab demonstrates how AWS services can be combined to build reliable, secure, cost-effective, and production-oriented generative AI applications.

The exercises are designed primarily for learners preparing for the AWS Certified Generative AI Developer – Professional (AIP-C01) certification examination and technology professionals seeking practical experience with generative AI applications on AWS.

## What You Will Learn

By completing the recommended hands-on labs, you will gain practical experience with:

- Amazon Bedrock foundation models.
- Foundation model selection and comparison.
- Document processing and sensitive information detection.
- Embedding generation and semantic search.
- Amazon S3 Vectors.
- Amazon Bedrock Knowledge Bases.
- Retrieval-Augmented Generation (RAG).
- Prompt engineering and structured response validation.
- Amazon Bedrock Prompt Management and Flows.
- Amazon Bedrock Agents.
- Strands Agents and Amazon Bedrock AgentCore.
- Model Context Protocol (MCP).
- Streaming generative AI applications.
- Foundation model deployment.
- Infrastructure as code and CI/CD.
- Amazon Bedrock Guardrails.
- Multi-tenant application security.
- Generative AI cost optimization.
- Inference performance benchmarking.
- Application monitoring and observability.
- Model-as-a-judge evaluation.
- RAG and agent evaluation pipelines.
- Automated quality gates.
- Application troubleshooting and regression testing.

## Repository Structure

```text
mastering-aws-certified-generative-ai-developer-professional-aip-co01/
├── README.md
├── LICENSE
├── setup/
│   └── README.md
├── chapter-01/
│   └── lab-1.11/
├── chapter-03/
│   └── lab-3.14/
├── chapter-04/
│   └── lab-4.14/
├── chapter-05/
│   └── lab-5.14/
├── chapter-06/
│   └── lab-6.16/
├── chapter-07/
│   └── lab-7.14/
├── chapter-08/
│   └── lab-8.10/
├── chapter-09/
│   └── lab-9.15/
├── chapter-10/
│   └── lab-10.14/
├── chapter-11/
│   └── lab-11.14/
├── chapter-12/
│   └── lab-12.12/
├── chapter-13/
│   └── lab-13.13/
├── chapter-15/
│   └── lab-15.11/
├── chapter-16/
│   └── lab-16.16/
├── chapter-17/
│   └── lab-17.17/
├── chapter-20/
│   └── lab-20.14/
├── chapter-21/
│   └── lab-21.14/
├── chapter-22/
│   └── lab-22.14/
├── chapter-23/
│   └── lab-23.14/
├── chapter-24/
│   └── lab-24.12/
└── chapter-25/
    └── lab-25.14/
```

Each hands-on lab directory contains a README.md file providing the implementation instructions and, where applicable, the source code, IAM policies, configuration examples, evaluation datasets, expected outputs, troubleshooting guidance, and resource cleanup procedures.

Chapters without a dedicated hands-on lab are not represented by separate lab directories.

## Important: Are the Hands-On Labs Mandatory?

No.

All hands-on labs in this repository are optional learning exercises. They are not mandatory requirements for taking the AWS Certified Generative AI Developer – Professional (AIP-C01) examination.

However, practical experience is strongly recommended because it helps learners understand how AWS services work together and how architectural decisions affect security, reliability, performance, and cost.

Learners with limited time, restricted AWS access, or strict budget constraints can:

- Complete the recommended foundational labs.
- Review advanced hands-on labs without provisioning AWS resources.
- Study the supplied architectures and implementation code.
- Execute local calculations and mocked tests where applicable.
- Review illustrative outputs and troubleshooting scenarios.
- Defer cost-sensitive infrastructure deployment exercises.

Do not create AWS resources simply to complete every exercise in this repository.

## Before You Begin

Complete the one-time AWS hands-on lab environment setup before executing any live AWS exercise.

### [Setting Up the AWS Hands-On Lab Environment](setup/README.md)

The setup guide explains how to:

1. Configure a dedicated AWS sandbox account.
2. Create a restricted IAM user.
3. Enable multi-factor authentication.
4. Create a dedicated IAM role.
5. Configure least-privilege IAM permissions.
6. Configure AWS CLI and Boto3 access.
7. Verify the authenticated AWS identity.
8. Configure AWS budget alerts.
9. Follow security and cost management guidelines.

The same lab identity and AWS CLI profile are reused throughout the book.

## Prerequisites

Depending on the selected exercises, learners may require:

- An active AWS sandbox account.
- An authorized administrative identity for initial resource provisioning.
- Python 3.10 or later.
- AWS CLI v2.
- An updated Boto3 library.
- Basic Python programming knowledge.
- Familiarity with AWS IAM, Amazon S3, and AWS Lambda.
- Access to Amazon Bedrock and the foundation models used in individual labs.
- Sufficient service quotas for the selected AWS services.

Most labs use the US East (N. Virginia) Region, `us-east-1`.

Follow the Region requirements specified in each lab because AWS service capabilities and model availability may differ by Region.

## Common AWS Lab Configuration

| Component | Configuration |
|---|---|
| AWS environment | Dedicated sandbox account |
| IAM user | genai-lab-user |
| IAM role | GenAILabRole |
| Starter IAM policy | GenAILabPolicy |
| AWS CLI source profile | genai-lab-user |
| AWS CLI role profile | genai-lab |
| Default AWS Region | us-east-1 |
| Maximum role session duration | 1 hour |
| Multi-factor authentication | Enabled |
| Suggested monthly budget alert threshold | $1.00 |

Additional IAM policies required by individual labs should be created and attached only when needed.

## Lab Cost Classification

The following classifications describe the relative cost exposure of the default lab configurations.

| Cost Classification | Description |
|---|---|
| Very Low | Small, controlled inference workloads or simple API requests |
| Low | Limited inference, document processing, retrieval, or serverless service usage |
| Moderate | Multiple AWS services, persistent storage, evaluation jobs, or repeated model requests |
| High | Dedicated hosted infrastructure capable of accumulating charges even when idle |

These classifications are intended for planning purposes.

They do not represent guaranteed dollar amounts, AWS Free Tier eligibility, or maximum possible charges.

Actual charges depend on current AWS pricing, Region, model selection, request volume, token consumption, storage usage, infrastructure configuration, resource lifetime, and applicable account credits.

## Lab Execution Recommendations

| Recommendation | Meaning |
|---|---|
| Strongly Recommended | Foundational practical experience; prioritize when the sandbox budget permits |
| Recommended | Valuable practical exercise that can be performed using a small, controlled workload |
| Optional | Can be reviewed without executing the live AWS implementation |
| Cost-Sensitive Optional | Execute only after reviewing costs and approving the required expenditure |

Even strongly recommended labs are optional for certification preparation.

# Hands-On Lab Index

## Part I: Generative AI Foundations and Application Development

| Lab | Hands-On Exercise | Primary AWS Services | Relative Cost | Recommendation |
|---|---|---|---|---|
| [1.11](chapter-01/lab-1.11/) | Invoking Your First Foundation Model | Amazon Bedrock, Nova Micro, Boto3 | Very Low | Strongly Recommended |
| [3.14](chapter-03/lab-3.14/) | Comparing Foundation Models | Amazon Bedrock, Nova Micro, Nova Lite | Very Low | Strongly Recommended |
| [4.14](chapter-04/lab-4.14/) | Building a Document Processing Pipeline | Amazon S3, Textract, Comprehend | Low | Recommended |
| [5.14](chapter-05/lab-5.14/) | Building a Semantic Search Application | Amazon Bedrock, Titan Embeddings V2, S3 Vectors | Low | Strongly Recommended |
| [6.16](chapter-06/lab-6.16/) | Building an Enterprise RAG Application | Amazon Bedrock Knowledge Bases, S3, S3 Vectors, Nova | Low | Strongly Recommended |
| [7.14](chapter-07/lab-7.14/) | Building Production-Ready Prompts | Amazon Bedrock, Nova, Boto3 | Very Low | Strongly Recommended |
| [8.10](chapter-08/lab-8.10/) | Building a Multi-Step Prompt Flow | Amazon Bedrock Prompt Management, Bedrock Flows | Low | Recommended |

### Lab 1.11: Invoking Your First Foundation Model

Learn how to authenticate to AWS and invoke Amazon Nova Micro using the AWS SDK for Python.

Key learning areas:

- AWS authentication.
- IAM permissions.
- Amazon Bedrock inference.
- Foundation model identifiers.
- Boto3 and the Converse API.
- Model response handling.

Cost consideration: A small number of on-demand model invocations. Keep the prompt and maximum output token limit small.

Recommendation: Strongly recommended as the first live AWS exercise.

### Lab 3.14: Comparing Foundation Models

Compare Amazon Nova Micro and Amazon Nova Lite using consistent prompts and evaluation criteria.

Key learning areas:

- Foundation model selection.
- Response quality comparison.
- Inference latency.
- Token consumption.
- Estimated inference costs.

Cost consideration: Multiple model invocations are required, but the supplied dataset and output limits keep the workload small.

Recommendation: Strongly recommended.

### Lab 4.14: Building a Document Processing Pipeline

Implement a document processing workflow using Amazon S3, Amazon Textract, and Amazon Comprehend.

Key learning areas:

- Document ingestion.
- Text extraction.
- Personally identifiable information detection.
- Document classification and quarantine.
- Secure document processing.

Cost consideration: Textract processing, Comprehend requests, and Amazon S3 usage may incur charges. Use only the small synthetic documents supplied by the lab.

Recommendation: Recommended.

### Lab 5.14: Building a Semantic Search Application

Generate text embeddings and implement semantic similarity search using Amazon S3 Vectors.

Key learning areas:

- Embedding generation.
- Vector indexing.
- Cosine similarity and distance.
- Top-K search.
- Metadata filtering.

Cost consideration: Embedding generation, vector insertion, vector storage, and vector queries may incur charges.

Delete the dedicated vector index and vector bucket after completing the lab.

Recommendation: Strongly recommended.

### Lab 6.16: Building an Enterprise RAG Application

Create an enterprise knowledge base and generate responses grounded in retrieved documents.

Key learning areas:

- Document ingestion and chunking.
- Knowledge base configuration.
- Vector storage.
- Semantic retrieval.
- Grounded response generation.
- Source references.

Cost consideration: Document embeddings, vector storage, retrieval, and model inference may incur charges.

Use Amazon S3 Vectors as instructed rather than provisioning a more expensive vector storage solution.

Recommendation: Strongly recommended.

### Lab 7.14: Building Production-Ready Prompts

Develop controlled prompts and validate structured foundation model responses.

Key learning areas:

- Prompt engineering.
- System instructions.
- Structured JSON output.
- Response validation.
- Prompt testing and quality assessment.

Cost consideration: Small, controlled foundation model requests. Avoid repeated unnecessary prompt experiments.

Recommendation: Strongly recommended.

### Lab 8.10: Building a Multi-Step Prompt Flow

Create and execute a multi-step generative AI workflow using Amazon Bedrock Prompt Management and Flows.

Key learning areas:

- Reusable prompt templates.
- Prompt versioning.
- Multi-step orchestration.
- Flow configuration.
- Workflow testing.

Cost consideration: A single flow execution may result in multiple foundation model invocations and other billable service operations.

Keep the number of test executions small.

Recommendation: Recommended.

## Part II: Agentic AI and Application Integration

| Lab | Hands-On Exercise | Primary AWS Services | Relative Cost | Recommendation |
|---|---|---|---|---|
| [9.15](chapter-09/lab-9.15/) | Building a Customer Support Agent | Amazon Bedrock Agents, AWS Lambda | Low to Moderate | Recommended |
| [10.14](chapter-10/lab-10.14/) | Building a Strands Agent with Amazon Bedrock AgentCore | Strands Agents, AgentCore, Amazon Bedrock | Moderate | Cost-Sensitive Optional |
| [11.14](chapter-11/lab-11.14/) | Building an AWS-Hosted MCP Server | AgentCore Gateway, AWS Lambda, MCP | Moderate | Cost-Sensitive Optional |
| [12.12](chapter-12/lab-12.12/) | Building a Streaming Generative AI API | Amazon Bedrock, AWS Lambda, API Gateway | Low to Moderate | Recommended |
| [13.13](chapter-13/lab-13.13/) | Deploying a Pre-Trained Model | Amazon SageMaker AI, JumpStart | High | Cost-Sensitive Optional |
| [15.11](chapter-15/lab-15.11/) | Deploying a Generative AI Application with CI/CD | CloudFormation, CodeBuild, CodePipeline, Lambda, Bedrock | Moderate | Cost-Sensitive Optional |

### Lab 9.15: Building a Customer Support Agent

Create an Amazon Bedrock agent that performs customer support tasks using application tools and Lambda-backed action groups.

Key learning areas:

- Agent configuration.
- Agent instructions.
- Action groups.
- Tool invocation.
- Lambda integration.
- Agent execution testing.

Cost consideration: Agent orchestration, foundation model inference, Lambda invocations, and associated logging may incur charges.

Agent execution may involve multiple model invocations.

Recommendation: Recommended.

### Lab 10.14: Building a Strands Agent with Amazon Bedrock AgentCore

Implement a tool-enabled agent using the Strands Agents SDK and explore managed agent deployment using Amazon Bedrock AgentCore.

Key learning areas:

- Agentic application development.
- Strands Agents.
- Tool integration.
- Managed agent runtime.
- Agent deployment and execution.

Cost consideration: Foundation model inference, AgentCore runtime consumption, deployment artifacts, and supporting AWS services may incur charges.

Where supported by the lab, complete the local agent implementation first and defer managed deployment if the budget is limited.

Recommendation: Cost-sensitive optional.

### Lab 11.14: Building an AWS-Hosted MCP Server

Implement an AWS-hosted Model Context Protocol integration using Amazon Bedrock AgentCore Gateway and Lambda-backed tools.

Key learning areas:

- Model Context Protocol.
- Tool discovery.
- Tool execution.
- AgentCore Gateway.
- AWS Lambda integration.
- Secure tool authorization.

Cost consideration: Gateway operations, Lambda invocations, authentication components, model inference where used, and supporting services may incur charges.

Review the current AgentCore pricing before creating resources.

Recommendation: Cost-sensitive optional.

### Lab 12.12: Building a Streaming Generative AI API

Build a generative AI application that returns streamed model responses through an API.

Key learning areas:

- Amazon Bedrock streaming inference.
- ConverseStream.
- Streaming application architecture.
- API integration.
- Response handling.
- Application monitoring.

Cost consideration: Amazon Bedrock streaming inference, API Gateway, Lambda execution, and CloudWatch logging may incur charges.

Do not leave publicly accessible or unprotected test APIs running.

Recommendation: Recommended.

### Lab 13.13: Deploying a Pre-Trained Model

Deploy a pre-trained model using Amazon SageMaker AI and SageMaker JumpStart.

Key learning areas:

- Pre-trained model selection.
- Model deployment.
- Real-time inference endpoints.
- SageMaker Runtime.
- Endpoint monitoring.

IMPORTANT COST WARNING:

A dedicated SageMaker real-time inference endpoint may continue to incur hosting charges even when no inference requests are being submitted.

This exercise may exceed the suggested $1.00 monthly sandbox budget.

Before executing this lab:

- Review the selected instance type and hourly hosting price.
- Estimate the expected endpoint lifetime.
- Confirm that the additional expenditure is acceptable.
- Check available service quotas.
- Prepare the cleanup procedure before deployment.
- Delete the endpoint immediately after testing.
- Remove other dedicated model and deployment resources when no longer required.

If you have a strict budget, review the deployment instructions without creating the endpoint.

Recommendation: Cost-sensitive optional. Skip live deployment unless you have explicitly approved the additional cost.

### Lab 15.11: Deploying a Generative AI Application with CI/CD

Automate generative AI application deployment using AWS infrastructure and CI/CD services.

Key learning areas:

- Infrastructure as code.
- AWS CloudFormation.
- AWS CodeBuild.
- AWS CodePipeline.
- Source repository integration.
- Lambda application deployment.
- Automated deployment verification.

Cost consideration: Build execution, pipeline execution, Amazon S3 artifact storage, application inference, and deployed resources may incur charges.

Disable unnecessary pipeline triggers and delete temporary pipelines, build projects, stacks, artifact buckets, and dedicated resources after testing.

Recommendation: Cost-sensitive optional.

## Part III: Generative AI Safety and Security

| Lab | Hands-On Exercise | Primary AWS Services | Relative Cost | Recommendation |
|---|---|---|---|---|
| [16.16](chapter-16/lab-16.16/) | Implementing Amazon Bedrock Guardrails | Amazon Bedrock Guardrails, Nova Micro | Low | Strongly Recommended |
| [17.17](chapter-17/lab-17.17/) | Securing a Production RAG Application | Cognito, API Gateway, Lambda, DynamoDB, Bedrock, S3 Vectors | Moderate | Cost-Sensitive Optional |

### Lab 16.16: Implementing Amazon Bedrock Guardrails

Configure and evaluate Amazon Bedrock Guardrails for an enterprise customer support application.

Key learning areas:

- Content moderation.
- Prompt attack detection.
- Sensitive information filtering.
- Denied topics.
- Custom regular expression filters.
- Contextual grounding.
- Guardrail versioning.
- Guardrail integration with model inference.

Cost consideration: Guardrail evaluations and foundation model invocations may incur separate charges.

Limit test requests and do not assume that guardrail evaluations are included in model inference pricing.

Recommendation: Strongly recommended.

### Lab 17.17: Securing a Production RAG Application

Implement security controls for a multi-tenant RAG application.

Key learning areas:

- Cognito authentication.
- JWT authorization.
- Trusted tenant mappings.
- Metadata-based retrieval restrictions.
- Document ownership verification.
- Least-privilege IAM.
- Guardrail integration.
- Cross-tenant isolation.
- Secure failure handling.

Cost consideration: This exercise combines several AWS services and may incur charges for document ingestion, vector storage, inference, guardrail evaluation, authentication, API requests, database operations, and logging.

Use the serverless and S3 Vectors architecture specified in the lab.

Do not provision additional NAT gateways, OpenSearch Serverless collections, or interface VPC endpoints unless their costs have been approved.

Recommendation: Cost-sensitive optional. Review the security architecture and application code even if live deployment is deferred.

## Part IV: Cost, Performance, and Operational Excellence

| Lab | Hands-On Exercise | Primary AWS Services | Relative Cost | Recommendation |
|---|---|---|---|---|
| [20.14](chapter-20/lab-20.14/) | Optimizing a Generative AI Application's Cost | Amazon Bedrock, Nova Micro | Very Low to Low | Strongly Recommended |
| [21.14](chapter-21/lab-21.14/) | Benchmarking a Generative AI Application | Amazon Bedrock, ConverseStream, CloudWatch | Low | Recommended |
| [22.14](chapter-22/lab-22.14/) | Building a Generative AI Monitoring Dashboard | AWS Lambda, Amazon Bedrock, CloudWatch | Low to Moderate | Optional |

### Lab 20.14: Optimizing a Generative AI Application's Cost

Measure token consumption and evaluate techniques for reducing generative AI application operating costs.

Key learning areas:

- Input and output token measurement.
- Inference cost calculations.
- Prompt optimization.
- Response caching considerations.
- Model response quality.
- Cost-performance trade-offs.

Cost consideration: Small model invocations are used to compare different prompt configurations.

Use current AWS pricing when calculating inference costs.

Cost calculations and caching savings analysis can also be studied without executing live inference.

Recommendation: Strongly recommended.

### Lab 21.14: Benchmarking a Generative AI Application

Benchmark Amazon Bedrock inference performance under controlled concurrency levels.

Key learning areas:

- Streaming inference.
- Time to first streamed text.
- End-to-end latency.
- P50 and P95 latency.
- Request throughput.
- Output token throughput.
- Invocation failures and throttling.

Cost consideration: The complete default benchmark submits up to 46 inference requests, including one warm-up request.

The preliminary benchmark submits up to 16 inference requests.

Additional optimization experiments submit additional requests.

Start with the preliminary benchmark when the budget is limited. Do not perform uncontrolled load testing.

Recommendation: Recommended. The complete benchmark and additional optimization experiments are optional.

### Lab 22.14: Building a Generative AI Monitoring Dashboard

Implement operational monitoring for a generative AI application using AWS Lambda and Amazon CloudWatch.

Key learning areas:

- Structured application logging.
- CloudWatch Logs Insights.
- Application metrics.
- Native AWS service metrics.
- Token consumption monitoring.
- Inference latency.
- Failure rates.
- Dashboards and alarms.

Cost consideration: CloudWatch custom metrics, log ingestion, log storage, Logs Insights queries, dashboards, alarms, and application invocations may incur charges.

Some monitoring resources may continue to incur charges after the application stops receiving requests.

Delete temporary dashboards, alarms, and unnecessary log groups after completing the exercise.

Recommendation: Optional. Review the dashboard configuration and monitoring examples without provisioning persistent monitoring resources if necessary.

## Part V: Evaluation and Troubleshooting

| Lab | Hands-On Exercise | Primary AWS Services | Relative Cost | Recommendation |
|---|---|---|---|---|
| [23.14](chapter-23/lab-23.14/) | Evaluating Multiple Foundation Models | Amazon Bedrock Evaluations, Nova Micro, Nova Lite, Nova Pro, S3 | Moderate | Cost-Sensitive Optional |
| [24.12](chapter-24/lab-24.12/) | Building a RAG and Agent Evaluation Pipeline | Bedrock Knowledge Bases, Bedrock Evaluations, S3 Vectors, Nova | Moderate | Cost-Sensitive Optional |
| [25.14](chapter-25/lab-25.14/) | Diagnosing and Repairing a Generative AI Application | Amazon Bedrock, Knowledge Bases, S3 Vectors, Boto3 | Low | Recommended |

### Lab 23.14: Evaluating Multiple Foundation Models

Compare foundation models using Amazon Bedrock model-as-a-judge evaluation.

Key learning areas:

- Golden evaluation datasets.
- Model response generation.
- Inference latency.
- Token consumption.
- Estimated inference costs.
- Correctness, completeness, and helpfulness.
- Automated model acceptance gates.

Cost consideration: Both generator models and the evaluator model may incur inference charges.

Managed evaluation jobs may involve multiple evaluator requests per dataset record.

Use the supplied small evaluation dataset and avoid repeatedly submitting identical evaluation jobs.

The local quality gate can be studied and tested using clearly identified synthetic test fixtures without creating managed evaluation jobs.

Recommendation: Cost-sensitive optional.

### Lab 24.12: Building a RAG and Agent Evaluation Pipeline

Evaluate retrieval quality, generated responses, citations, and agent behavior.

Key learning areas:

- Retrieval precision and recall.
- Context relevance and coverage.
- Response correctness and completeness.
- Faithfulness.
- Citation quality.
- Agent tool selection.
- Task completion.
- Critical safety testing.
- Automated deployment quality gates.

Cost consideration: Document ingestion, vector storage, retrieval requests, generator inference, agent inference, and managed evaluator inference may incur charges.

The complete implementation uses two managed RAG evaluation jobs.

Learners with limited budgets can study the evaluation workflow and test the local quality gate with synthetic fixtures instead of submitting live evaluation jobs.

Recommendation: Cost-sensitive optional.

### Lab 25.14: Diagnosing and Repairing a Generative AI Application

Investigate common inference, retrieval, and generated response failures.

Key learning areas:

- Invalid inference parameters.
- Generation stop reasons.
- Output truncation.
- Metadata-based retrieval troubleshooting.
- Missing-context handling.
- Structured response validation.
- Semantic validation.
- Controlled failure handling.
- Regression testing.

Cost consideration: The complete test suite attempts up to five live foundation model requests and two knowledge base retrieval requests.

The mocked failure tests do not invoke AWS services.

Learners can execute the mocked failure test group independently using:

```bash
python troubleshoot.py failure
```

Recommendation: Recommended. The mocked failure tests are especially useful for learners with no remaining AWS budget.

# Recommended Learning Paths

## Path 1: Minimal-Cost Certification Preparation

Prioritize the following foundational exercises.

| Sequence | Lab | Focus |
|---|---|---|
| 1 | 1.11 | Foundation model invocation |
| 2 | 3.14 | Foundation model comparison |
| 3 | 5.14 | Embeddings and semantic search |
| 4 | 6.16 | Retrieval-Augmented Generation |
| 5 | 7.14 | Prompt engineering |
| 6 | 16.16 | Amazon Bedrock Guardrails |
| 7 | 20.14 | Cost optimization |

These seven labs provide practical exposure to important generative AI concepts while avoiding dedicated model hosting infrastructure.

However, completing these labs within a specific dollar amount is not guaranteed.

Review the remaining budget before each exercise.

If the available budget is extremely limited, prioritize Labs 1.11, 3.14, and 7.14, which primarily use small, controlled inference requests.

## Path 2: Application Development and Agentic AI

After completing the foundational labs, consider:

- Lab 4.14: Document processing.
- Lab 8.10: Multi-step prompt workflows.
- Lab 9.15: Customer support agents.
- Lab 10.14: Strands Agents and AgentCore.
- Lab 11.14: MCP integration.
- Lab 12.12: Streaming APIs.

Managed agent deployments and gateways should be provisioned only after reviewing their associated costs.

## Path 3: Security and Production Readiness

Consider the following exercises:

- Lab 15.11: CI/CD deployment.
- Lab 17.17: Multi-tenant RAG security.
- Lab 21.14: Performance benchmarking.
- Lab 22.14: Monitoring and observability.
- Lab 23.14: Foundation model evaluation.
- Lab 24.12: RAG and agent evaluation.
- Lab 25.14: Troubleshooting and regression testing.

These exercises combine multiple production-oriented architectural and operational practices.

They should be completed selectively according to budget, AWS access, available time, and learning objectives.

## Path 4: No Live AWS Deployment

Learners who cannot incur AWS charges can still use this repository to develop conceptual and implementation knowledge.

Recommended activities include:

- Review every lab architecture.
- Study the supplied Python source code.
- Review IAM policies and role trust relationships.
- Analyze sample input and output token measurements.
- Calculate retrieval precision and recall manually.
- Calculate latency percentiles and throughput.
- Review cost estimation formulas.
- Test local JSON validation.
- Execute local mocked failure tests.
- Test quality gate logic using clearly identified synthetic fixtures.
- Study cleanup and troubleshooting procedures.

Do not submit live AWS requests or provision cloud resources when following this path.

# Understanding AWS Lab Costs

Generative AI application costs can arise from multiple independent components.

| Cost Component | Typical Cost Driver |
|---|---|
| Foundation model inference | Input and output tokens or other model-specific pricing units |
| Embedding generation | Document and query processing |
| Vector storage | Stored vectors, vector writes, and queries |
| Document processing | Pages, characters, or processing requests |
| Guardrails | Evaluated content and configured safeguard policies |
| Model evaluation | Generator and evaluator model consumption |
| Agent runtime | Agent execution resources and tool operations |
| API Gateway | API requests and applicable data transfer |
| AWS Lambda | Invocations and execution duration |
| DynamoDB | Read/write operations and storage |
| Amazon S3 | Storage and requests |
| CloudWatch | Log ingestion, storage, queries, custom metrics, dashboards, and alarms |
| CI/CD | Build and pipeline execution, artifacts, and deployed resources |
| SageMaker endpoints | Provisioned hosting infrastructure and endpoint lifetime |

Always consult current AWS pricing rather than assuming that a service or request is free.

## Estimate Foundation Model Inference Costs

When model prices are expressed per million tokens, use:

```text
Input Cost =
(Input Tokens × Input Price per Million Tokens) / 1,000,000

Output Cost =
(Output Tokens × Output Price per Million Tokens) / 1,000,000

Total Estimated Inference Cost =
Input Cost + Output Cost
```

Illustrative example:

```text
Input tokens = 10,000
Output tokens = 2,000

Assumed input price = $0.05 per million tokens
Assumed output price = $0.20 per million tokens

Input Cost = 10,000 × 0.05 / 1,000,000
           = $0.0005

Output Cost = 2,000 × 0.20 / 1,000,000
            = $0.0004

Total Estimated Inference Cost = $0.0009
```

These prices are hypothetical arithmetic examples rather than a current Amazon Bedrock pricing quotation.

Actual application costs may also include retrieval, storage, evaluation, guardrails, and supporting services.

## Estimate Dedicated Infrastructure Costs

For infrastructure billed by provisioned hosting time:

```text
Estimated Hosting Cost =
Number of Hosted Instances
× Hourly Price per Instance
× Hosting Duration in Hours
```

Illustrative example:

```text
Number of instances = 1
Assumed hourly price = $1.00
Hosting duration = 30 minutes

Estimated Hosting Cost = 1 × $1.00 × 0.5
                       = $0.50
```

This example demonstrates the calculation only. It is not a current SageMaker endpoint price.

Dedicated infrastructure may continue accumulating charges while idle.

# AWS Budget and Cost Management

The recommended initial sandbox budget alert threshold is $1.00 per month.

Configure the following actual-spending alerts:

| Budget Threshold | Amount | Recommended Action |
|---|---:|---|
| 25% | $0.25 | Review initial AWS usage |
| 50% | $0.50 | Review cumulative spending |
| 75% | $0.75 | Stop initiating new labs and review existing resources |
| 100% | $1.00 | Budget threshold reached; suspend additional experimentation |

IMPORTANT:

AWS Budgets is not a guaranteed hard spending cap.

Billing information and budget notifications may be delayed. Existing resources may continue to incur charges after a notification is received.

Budget Actions, where configured, can restrict selected future operations but do not automatically eliminate all ongoing charges.

The suggested $1.00 budget is intended to encourage controlled experimentation rather than guarantee that every lab can be completed for less than $1.00.

Some exercises may require a separately approved budget.

## AWS Cost-Sensitive Resources

Exercise particular caution before provisioning:

- SageMaker real-time inference endpoints.
- SageMaker training infrastructure.
- Amazon Bedrock provisioned throughput.
- Model customization jobs.
- Dedicated AgentCore deployments and supporting resources.
- OpenSearch Serverless collections.
- Provisioned vector database clusters.
- NAT gateways.
- Interface VPC endpoints.
- Persistent compute instances.
- High-volume CloudWatch custom metrics.
- Large or repeated model evaluation jobs.

Do not provision additional infrastructure that is not required by the selected lab.

# Cost Management Checklist

Before starting each lab:

- [ ] Review the lab cost considerations.
- [ ] Verify current AWS service pricing.
- [ ] Review the remaining sandbox budget.
- [ ] Check the required AWS service quotas.
- [ ] Verify the selected AWS Region.
- [ ] Identify resources that may continue incurring charges.
- [ ] Review the cleanup instructions before provisioning resources.
- [ ] Obtain approval for cost-sensitive infrastructure.

During execution:

- [ ] Use small synthetic datasets.
- [ ] Limit foundation model requests.
- [ ] Limit maximum output tokens.
- [ ] Avoid unnecessary retries and repeated evaluation jobs.
- [ ] Avoid uncontrolled concurrency and load testing.
- [ ] Use on-demand and serverless configurations where appropriate.
- [ ] Monitor application resource consumption.

After completing each lab:

- [ ] Stop running application processes.
- [ ] Delete dedicated model inference endpoints.
- [ ] Delete temporary knowledge bases and associated vector resources.
- [ ] Delete dedicated API, Lambda, Cognito, and DynamoDB resources.
- [ ] Remove unnecessary evaluation datasets and reports.
- [ ] Delete temporary monitoring dashboards, alarms, and logs.
- [ ] Remove unused application deployment resources.
- [ ] Detach temporary IAM permissions.
- [ ] Review AWS Billing and Cost Management.
- [ ] Verify that no unnecessary resources remain active.

Delete only resources created exclusively for the completed exercise.

# Security Guidelines

Apply the following security practices throughout all labs:

- Use a dedicated AWS sandbox account.
- Avoid using production AWS accounts.
- Do not use AWS root credentials for lab execution.
- Enable multi-factor authentication.
- Use temporary credentials through an assumed IAM role.
- Apply least-privilege IAM permissions.
- Never embed AWS credentials in source code.
- Never commit access keys, secret keys, passwords, or access tokens to GitHub.
- Do not upload confidential, regulated, or production data.
- Use fictional or publicly available evaluation datasets.
- Keep Amazon S3 Block Public Access enabled.
- Validate model-generated responses before using them in downstream applications.
- Validate agent tools and their parameters independently.
- Do not bypass authorization controls or guardrails to resolve application failures.
- Remove temporary permissions and resources after completing each exercise.

# Troubleshooting the Shared Lab Environment

| Error or Issue | Recommended Action |
|---|---|
| ProfileNotFound | Verify that the genai-lab AWS CLI profile exists |
| NoCredentialsError | Verify the configured source credentials or approved credential provider |
| AccessDeniedException | Verify IAM role assumption, required permissions, and policy attachments |
| MFA authentication failure | Verify the registered MFA device ARN and current authentication code |
| ExpiredTokenException | Refresh temporary credentials or obtain a new MFA-authenticated session |
| Model unavailable | Verify regional availability and account-level model access |
| ModuleNotFoundError | Install required Python packages in the active Python environment |
| ThrottlingException | Reduce request frequency and concurrency |
| ResourceNotFoundException | Verify resource identifiers, AWS account, and Region |
| Unexpected AWS charges | Review active resources and AWS Billing and Cost Management |

Refer to the individual lab README files for application-specific troubleshooting.

# Expected Results and Lab Validation

The lab instructions contain illustrative responses, performance measurements, token counts, evaluation scores, and estimated costs.

These values are provided to demonstrate expected application behavior and calculation techniques.

Actual results may vary because of:

- Foundation model behavior.
- Model versions.
- AWS service updates.
- Network conditions.
- Regional service availability.
- AWS account quotas.
- Retrieval configurations.
- Evaluator assessments.
- Current AWS pricing.

Illustrative results should not be interpreted as guaranteed execution results.

Learners should verify their own measurements and investigate unexpected behavior.

Successful execution of a hands-on lab does not establish that an application is production-ready or satisfies all enterprise security, reliability, and compliance requirements.

# AWS Documentation and Pricing

- AWS Certified Generative AI Developer – Professional:  
  https://aws.amazon.com/certification/certified-generative-ai-developer-professional/

- Amazon Bedrock Documentation:  
  https://docs.aws.amazon.com/bedrock/

- Amazon Bedrock Pricing:  
  https://aws.amazon.com/bedrock/pricing/

- Amazon Bedrock AgentCore Pricing:  
  https://aws.amazon.com/bedrock/agentcore/pricing/

- Amazon SageMaker AI Pricing:  
  https://aws.amazon.com/sagemaker-ai/pricing/

- Amazon S3 Pricing:  
  https://aws.amazon.com/s3/pricing/

- Amazon Textract Pricing:  
  https://aws.amazon.com/textract/pricing/

- Amazon Comprehend Pricing:  
  https://aws.amazon.com/comprehend/pricing/

- Amazon CloudWatch Pricing:  
  https://aws.amazon.com/cloudwatch/pricing/

- AWS Pricing Calculator:  
  https://calculator.aws/

- AWS Budgets:  
  https://aws.amazon.com/aws-cost-management/aws-budgets/

- AWS IAM Security Best Practices:  
  https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html

- Boto3 Documentation:  
  https://boto3.amazonaws.com/v1/documentation/api/latest/index.html

# About KnoDAX

KnoDAX provides technical books, professional training, certification preparation resources, and practical learning materials focused on artificial intelligence, cloud computing, data engineering, cybersecurity, and modern software architecture.

Our goal is to make complex technology concepts accessible, practical, and relevant to real-world applications.

Website: https://knodax.com

YouTube: https://www.youtube.com/@KnoDAX

# About the Author

SK Singh is the Founder and CEO of KnoDAX, a technology author, instructor, and AI, cloud, and data architecture professional with over 35 years of experience in technology.

His expertise includes generative AI, agentic AI, AWS, machine learning, data engineering, cybersecurity, and modern software architecture.

He holds a Master's degree in Software Engineering from Penn State University, USA.

# License

Refer to the [LICENSE](LICENSE) file in this repository for the applicable terms governing the use of these materials.

# Disclaimer

This repository is provided for educational and certification preparation purposes.

AWS services, certification examination objectives, foundation model availability, pricing, console interfaces, service quotas, and IAM requirements may change.

Always consult current AWS documentation before implementing applications or provisioning resources.

Learners are responsible for their own AWS account usage, security configuration, resource cleanup, and associated charges.

KnoDAX and the author do not guarantee that the hands-on labs will be free of charge or that AWS budget alerts will prevent additional expenditure.

This publication is independent of Amazon Web Services and is not sponsored, endorsed, or affiliated with AWS.

Amazon Web Services, AWS, and associated service names are trademarks of their respective owners.

Copyright © 2026 KnoDAX. All rights reserved.
