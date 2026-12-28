# Lab 15.11: Deploying a Generative AI Application with CI/CD

**Book:** Mastering AWS Certified Generative AI Developer – Professional (AIP-C01)  
**Author:** SK Singh  
**Publisher:** KnoDAX

## Overview

This hands-on lab demonstrates how to deploy an Amazon Bedrock-powered AWS Lambda application using AWS CloudFormation, AWS CodeBuild, and AWS CodePipeline.

The pipeline automatically retrieves source files from a GitHub repository, validates infrastructure definitions, and deploys the generative AI application.

Learners also evaluate pipeline failure handling, automated infrastructure updates, application input validation, IAM permissions, and operational monitoring.

## Learning Objectives

By completing this lab, you will learn how to:

- Define a generative AI application using AWS CloudFormation.
- Configure resource-specific IAM permissions and separate service roles.
- Connect a GitHub repository using AWS CodeConnections.
- Automate infrastructure template validation using AWS CodeBuild.
- Configure a continuous integration and continuous delivery pipeline.
- Deploy application infrastructure using AWS CodePipeline.
- Invoke Amazon Bedrock through AWS Lambda.
- Reject invalid infrastructure definitions before deployment.
- Automatically deploy application configuration updates.
- Monitor application execution using Amazon CloudWatch.
- Remove temporary CI/CD and application resources.

## Prerequisites

- An active AWS sandbox account configured using the instructions in the book.
- AWS CLI v2.
- Python 3.10 or later.
- Git installed locally.
- A configured `genai-lab` AWS CLI profile.
- Access to the `GenAILabRole` IAM role.
- An authorized administrative identity for infrastructure provisioning.
- A GitHub account and a dedicated source repository.
- Access to Amazon Nova Micro in Amazon Bedrock.
- Basic familiarity with Python, YAML, Git, and AWS IAM.

**Estimated completion time:** 35–50 minutes, excluding initial GitHub account and AWS sandbox configuration.

**Cost consideration:** CodeBuild execution, CodePipeline, Lambda invocations, Amazon Bedrock inference, S3 storage, and CloudWatch may incur AWS charges.

Review the remaining sandbox budget before proceeding and remove temporary resources after completing the lab.

All AWS resources and service requests in this exercise use the US East (N. Virginia) Region (`us-east-1`).

## Lab Environment

| Component | Configuration |
|---|---|
| Source Repository | GitHub |
| GitHub Repository | generative-ai-cicd |
| Source Branch | main |
| Source Integration | AWS CodeConnections |
| GitHub Connection | genai-github-connection |
| CI/CD Service | AWS CodePipeline |
| Pipeline Name | genai-cicd-pipeline |
| Build Service | AWS CodeBuild |
| Build Project | genai-cicd-build |
| Template Validation | cfn-lint and CloudFormation ValidateTemplate |
| Infrastructure as Code | AWS CloudFormation |
| CloudFormation Stack | genai-cicd-stack |
| Compute Service | AWS Lambda |
| Lambda Function | genai-cicd-inference |
| Lambda Runtime | Python 3.12 |
| Foundation Model | Amazon Nova Micro |
| Model ID | amazon.nova-micro-v1:0 |
| Model Inference API | Converse API |
| Artifact Storage | Amazon S3 |
| Observability | Amazon CloudWatch |
| IAM Lab Role | GenAILabRole |
| Learner IAM Policy | GenAILabCICDPolicy |
| Lambda Execution Role | GenAICICDLambdaRole |
| CloudFormation Execution Role | GenAICICDCloudFormationRole |
| AWS CLI Profile | genai-lab |
| AWS Region | us-east-1 |

## Lab Architecture

```mermaid
flowchart TD
    A[Developer]
    B[GitHub Repository]
    C[AWS CodeConnections]
    D[AWS CodePipeline - Source Stage]
    E[Amazon S3 Artifact Store]
    F[AWS CodeBuild - Build Stage]
    G[CloudFormation Template Validation]
    H{Validation Successful?}
    I[AWS CloudFormation - Deploy Stage]
    J[AWS Lambda Application]
    K[Amazon Bedrock Converse API]
    L[Amazon Nova Micro]
    M[Amazon CloudWatch]
    N[Pipeline Failure - Deployment Prevented]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H -->|Yes| E
    E --> I
    H -->|No| N
    I --> J
    J --> K
    K --> L
    F -.-> M
    J -.-> M
```

Developers commit application and infrastructure changes to a GitHub repository.

AWS CodeConnections integrates GitHub with AWS CodePipeline, which retrieves the source files and stores pipeline artifacts in Amazon S3.

AWS CodeBuild validates the CloudFormation template. If validation succeeds, AWS CodePipeline passes the build artifact to the CloudFormation deployment action.

CloudFormation creates or updates the Lambda application, which invokes Amazon Nova Micro using its dedicated execution role.

If infrastructure validation fails, the pipeline prevents the invalid revision from reaching the deployment stage.

## Step 1: Prepare the Lab Environment

### 1.1 Verify the Development Environment

Execute the following commands:

```bash
python3 --version
aws --version
git --version
```

On Windows, use `python` instead of `python3` if required.

Multiline commands using backslashes in this lab use Bash-style line continuation. Windows PowerShell users should use the appropriate continuation syntax or execute commands on a single line.

### 1.2 Configure the Active AWS Profile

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

The returned ARN should reference the assumed `GenAILabRole`.

Enter the MFA code if prompted.

### 1.3 Understand the Provisioning Requirements

Use an authorized administrative identity to create the IAM roles, GitHub connection, CodeBuild project, CodePipeline pipeline, and supporting infrastructure.

Use the restricted `GenAILabRole` to inspect the deployed resources and invoke the Lambda application.

Do not grant administrative permissions directly to the learner's IAM user or role.

## Step 2: Configure Lab IAM Permissions

### 2.1 Create the Learner IAM Policy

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
      "Sid": "AllowLabFunctionAccess",
      "Effect": "Allow",
      "Action": [
        "lambda:InvokeFunction",
        "lambda:GetFunction"
      ],
      "Resource": "arn:aws:lambda:us-east-1:123456789012:function:genai-cicd-inference"
    },
    {
      "Sid": "AllowLabStackInspection",
      "Effect": "Allow",
      "Action": [
        "cloudformation:DescribeStacks",
        "cloudformation:DescribeStackEvents",
        "cloudformation:ListStackResources"
      ],
      "Resource": "arn:aws:cloudformation:us-east-1:123456789012:stack/genai-cicd-stack/*"
    },
    {
      "Sid": "AllowPipelineInspection",
      "Effect": "Allow",
      "Action": [
        "codepipeline:GetPipeline",
        "codepipeline:GetPipelineState",
        "codepipeline:GetPipelineExecution",
        "codepipeline:ListPipelineExecutions"
      ],
      "Resource": "arn:aws:codepipeline:us-east-1:123456789012:genai-cicd-pipeline"
    }
  ]
}
```

6. Enter the following policy name:

```text
GenAILabCICDPolicy
```

7. Create the policy.
8. Attach the policy to the existing `GenAILabRole`.

### 2.2 Verify the Policy Attachment

1. Navigate to IAM and Policies.
2. Select `GenAILabCICDPolicy`.
3. Open the Entities attached tab.
4. Verify that `GenAILabRole` is listed.
5. Open the Policy versions tab.
6. Confirm that the intended version is marked as Default.

Alternatively, navigate to IAM, Roles, GenAILabRole, and Permissions.

Verify that `GenAILabCICDPolicy` is attached.

Creating an IAM policy without attaching it to the intended role does not grant permissions.

Allow sufficient time for IAM changes to propagate.

The lab role can inspect the designated pipeline and CloudFormation stack and invoke the deployed Lambda function.

Infrastructure provisioning and cleanup remain administrative responsibilities.

## Step 3: Create the Lambda Execution Role

### 3.1 Create the IAM Role

Using an authorized administrative identity:

1. Navigate to IAM and Roles.
2. Select Create role.
3. Configure the following settings.

| Setting | Value |
|---|---|
| Trusted Entity Type | AWS service |
| Service | Lambda |
| Role Name | GenAICICDLambdaRole |
| Managed Permissions Policy | AWSLambdaBasicExecutionRole |

4. Create the role.

The role must have the following trust relationship:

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

### 3.2 Configure Amazon Bedrock Inference Permissions

Add an inline permissions policy named:

```text
BedrockInferencePolicy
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
    }
  ]
}
```

Save the policy.

The Lambda execution role provides permission to invoke Amazon Nova Micro through the Converse API and write execution logs to CloudWatch.

Permissions attached to `GenAILabRole` are not automatically inherited by the Lambda execution role.

## Step 4: Create the CloudFormation Execution Role

### 4.1 Configure the CloudFormation Trust Policy

Navigate to IAM, Roles, and Create role.

Create a role named:

```text
GenAICICDCloudFormationRole
```

Configure the following trust policy using the Custom trust policy option:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "cloudformation.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

### 4.2 Configure Deployment Permissions

Add an inline policy named:

```text
DeployLabLambdaPolicy
```

Replace `123456789012` with your AWS account ID.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ManageLabFunction",
      "Effect": "Allow",
      "Action": [
        "lambda:CreateFunction",
        "lambda:DeleteFunction",
        "lambda:GetFunction",
        "lambda:GetFunctionConfiguration",
        "lambda:UpdateFunctionCode",
        "lambda:UpdateFunctionConfiguration",
        "lambda:ListTags",
        "lambda:TagResource",
        "lambda:UntagResource"
      ],
      "Resource": "arn:aws:lambda:us-east-1:123456789012:function:genai-cicd-inference"
    },
    {
      "Sid": "PassLabLambdaRole",
      "Effect": "Allow",
      "Action": "iam:PassRole",
      "Resource": "arn:aws:iam::123456789012:role/GenAICICDLambdaRole",
      "Condition": {
        "StringEquals": {
          "iam:PassedToService": "lambda.amazonaws.com"
        }
      }
    },
    {
      "Sid": "InspectLabLambdaRole",
      "Effect": "Allow",
      "Action": "iam:GetRole",
      "Resource": "arn:aws:iam::123456789012:role/GenAICICDLambdaRole"
    }
  ]
}
```

This role allows CloudFormation to create, update, and delete the designated Lambda application and pass its existing execution role to Lambda.

The role does not have permission to create or modify IAM roles.

### 4.3 Understand IAM Responsibilities

| IAM Role | Responsibility |
|---|---|
| GenAILabRole | Inspect deployed resources and invoke the application |
| GenAICICDLambdaRole | Invoke Amazon Bedrock and write application logs |
| GenAICICDCloudFormationRole | Deploy and remove the designated Lambda function |
| CodeBuild Service Role | Validate templates, access artifacts, and write build logs |
| CodePipeline Service Role | Orchestrate source retrieval, builds, and deployment |

The CodeBuild and CodePipeline service roles will be configured in subsequent steps.

Separating these responsibilities reduces unnecessary privileges and helps prevent a build-stage identity from directly modifying deployed infrastructure.

## Step 5: Create the Project Repository

Create a dedicated GitHub repository named:

```text
generative-ai-cicd
```

For this lab, create an empty repository without an automatically generated README if you intend to use the Git initialization commands in Step 8.

For an existing repository, clone it and work from its local directory instead.

Create the following two files in the repository root:

```text
generative-ai-cicd/
├── template.yaml
└── buildspec.yml
```

| File | Purpose |
|---|---|
| template.yaml | Defines the application infrastructure and Lambda function |
| buildspec.yml | Defines the automated validation and build artifact configuration |

Use the `main` branch for this exercise.

Do not store AWS credentials, API keys, confidential information, or other secrets in the repository.

Restrict write access to authorized repository contributors because source code changes can trigger application deployments.

Use a dedicated demonstration repository rather than an existing production application repository.

## Step 6: Define the CloudFormation Template

Create a file named:

```text
template.yaml
```

Add the following CloudFormation template:

```yaml
AWSTemplateFormatVersion: '2010-09-09'

Description: Generative AI CI/CD demonstration

Parameters:

  ModelId:
    Type: String
    Default: amazon.nova-micro-v1:0
    AllowedValues:
      - amazon.nova-micro-v1:0

Resources:

  InferenceFunction:
    Type: AWS::Lambda::Function

    Properties:
      FunctionName: genai-cicd-inference
      Runtime: python3.12
      Handler: index.handler
      MemorySize: 256
      Timeout: 60

      Role: !Sub arn:${AWS::Partition}:iam::${AWS::AccountId}:role/GenAICICDLambdaRole

      Environment:
        Variables:
          MODEL_ID: !Ref ModelId

      Code:
        ZipFile: |
          import boto3
          import os

          client = boto3.client("bedrock-runtime")

          def handler(event, context):
              if not isinstance(event, dict):
                  raise ValueError("Invalid request")

              prompt = event.get("prompt", "")

              if not isinstance(prompt, str):
                  raise ValueError("Invalid prompt")

              if not prompt.strip() or len(prompt) > 4000:
                  raise ValueError("Invalid prompt length")

              response = client.converse(
                  modelId=os.environ["MODEL_ID"],
                  messages=[
                      {
                          "role": "user",
                          "content": [{"text": prompt}]
                      }
                  ],
                  inferenceConfig={
                      "maxTokens": 256,
                      "temperature": 0.2
                  }
              )

              answer = "".join(
                  block["text"]
                  for block in response["output"]["message"]["content"]
                  if "text" in block
              )

              return {
                  "answer": answer,
                  "usage": response["usage"],
                  "metrics": response["metrics"],
                  "stopReason": response["stopReason"]
              }

Outputs:

  FunctionName:
    Description: Deployed Lambda function name
    Value: !Ref InferenceFunction

  FunctionArn:
    Description: Deployed Lambda function ARN
    Value: !GetAtt InferenceFunction.Arn

  FoundationModel:
    Description: Configured foundation model
    Value: !Ref ModelId
```

### Understanding the CloudFormation Template

The template creates a Lambda function that:

1. Uses the existing authorized Lambda execution role.
2. Retrieves the foundation model identifier from an environment variable.
3. Validates application input.
4. Invokes Amazon Bedrock using the Converse API.
5. Returns generated text, token consumption, inference metrics, and the generation stop reason.

### Application Configuration

| Parameter | Value |
|---|---|
| Lambda Function Name | genai-cicd-inference |
| Runtime | Python 3.12 |
| Handler | index.handler |
| Memory | 256 MB |
| Initial Timeout | 60 seconds |
| Foundation Model | Amazon Nova Micro |
| Maximum Prompt Length | 4,000 characters |
| Maximum Output Tokens | 256 |
| Temperature | 0.2 |

The foundation model identifier is parameterized but restricted to Amazon Nova Micro for this exercise.

The Lambda Python runtime includes Boto3.

Production deployments should package and manage application dependencies explicitly to ensure version consistency.

This configuration assumes a directly invocable, in-Region foundation model.

Cross-Region inference profiles require different resource identifiers and potentially additional IAM permissions.

### Understanding Infrastructure as Code

AWS CloudFormation allows infrastructure resources to be defined declaratively using a version-controlled template.

This approach supports:

- Consistent deployments.
- Repeatable infrastructure configuration.
- Automated infrastructure updates.
- Change tracking.
- Infrastructure review.
- Controlled resource cleanup.

The inline Lambda code is sufficient for this demonstration.

Production applications should generally maintain application source files, tests, dependency definitions, and deployment artifacts as separate project components.

## Step 7: Define the CodeBuild Specification

Create a file named:

```text
buildspec.yml
```

Add the following build specification:

```yaml
version: 0.2

phases:

  install:
    runtime-versions:
      python: 3.12

    commands:
      - python -m pip install cfn-lint

  build:
    commands:
      - echo "Validating CloudFormation template"
      - cfn-lint template.yaml
      - aws cloudformation validate-template --template-body file://template.yaml
      - echo "Template validation completed successfully"

artifacts:
  files:
    - template.yaml
```

### Understanding the Build Specification

| Build Phase | Purpose |
|---|---|
| install | Configures Python and installs cfn-lint |
| build | Performs local and server-side CloudFormation template validation |
| artifacts | Packages the validated template for the deployment stage |

The build process performs two types of validation:

| Validation Tool | Purpose |
|---|---|
| cfn-lint | Checks CloudFormation resource definitions, properties, and template structure |
| validate-template | Performs server-side CloudFormation template validation |

If a validation command fails, the CodeBuild action fails and the pipeline does not proceed to deployment for that revision.

The validated CloudFormation template is packaged as the build output artifact.

Template validation does not guarantee successful deployment.

IAM permissions, service quotas, resource availability, application dependencies, and runtime behavior must also be verified.

Production pipelines should additionally include dependency version pinning, application unit tests, security scanning, and policy compliance checks.

## Step 8: Commit the Source Files

### 8.1 Initialize the Local Git Repository

From the local project directory, execute:

```bash
git init
git branch -M main
git add template.yaml buildspec.yml
git commit -m "Initial generative AI CI/CD application"
```

If Git requests author information, configure your appropriate Git user name and email.

### 8.2 Connect the GitHub Repository

Connect the local repository to the GitHub repository:

```bash
git remote add origin https://github.com/YOUR-GITHUB-USERNAME/generative-ai-cicd.git
```

Replace `YOUR-GITHUB-USERNAME` with your GitHub username.

Push the source files:

```bash
git push -u origin main
```

Use an approved GitHub authentication method.

If the repository was previously cloned from GitHub, the initialization and remote configuration commands are unnecessary.

For a cloned repository, add the files, commit them, and push the changes to the appropriate branch.

### 8.3 Verify the Repository Contents

Open the GitHub repository and verify that both files are present in the root directory:

```text
template.yaml
buildspec.yml
```

Verify that the files are available on the `main` branch.

## Step 9: Configure the GitHub Connection

Using an authorized administrative identity:

1. Open the AWS CodePipeline console.
2. Select the US East (N. Virginia) Region.
3. Navigate to Settings and Connections.
4. Select Create connection.
5. Select GitHub as the provider.
6. Enter the connection name:

```text
genai-github-connection
```

7. Complete the GitHub authorization process.
8. Install or select the AWS connector application.
9. Authorize access to the dedicated `generative-ai-cicd` repository.
10. Complete the connection configuration.

Verify that the connection status is:

```text
Available
```

Record the connection ARN.

AWS CodeConnections provides managed integration between AWS developer services and external source repositories.

The connection eliminates the need to embed GitHub credentials in the application or build specification.

Restrict the GitHub application installation to the repositories required for the exercise.

## Step 10: Configure AWS CodeBuild

### 10.1 Create the Build Project

Using an authorized administrative identity, open the AWS CodeBuild console and create a build project.

Configure the following settings:

| Setting | Value |
|---|---|
| Project Name | genai-cicd-build |
| Project Type | Default build project |
| Source Provider | AWS CodePipeline |
| Environment Image | Managed image |
| Operating System | Ubuntu |
| Runtime | Standard |
| Image | aws/codebuild/standard:7.0 |
| Environment Type | Linux container |
| Compute | Small, or the smallest supported option |
| Privileged Mode | Disabled |
| Service Role | New service role |
| Build Specification | Use a buildspec file |
| Buildspec Filename | buildspec.yml |
| Artifact Type | AWS CodePipeline |
| CloudWatch Logs | Enabled |
| Build Timeout | 10 minutes |

Use a supported managed image that includes Python 3.12 if the specified image is unavailable.

The build environment requires internet connectivity to install `cfn-lint`.

Leave optional VPC configuration disabled for this exercise.

Create the project.

### 10.2 Configure the CodeBuild Service Role

Navigate to IAM and Roles.

Locate the service role created for the CodeBuild project.

The role must trust the following service principal:

```text
codebuild.amazonaws.com
```

Verify that the automatically generated permissions allow the required S3 artifact access and CloudWatch logging.

Add an inline policy named:

```text
ValidateCloudFormationPolicy
```

Add the following IAM policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowTemplateValidation",
      "Effect": "Allow",
      "Action": "cloudformation:ValidateTemplate",
      "Resource": "*"
    }
  ]
}
```

Save the policy.

The CodeBuild role requires:

- S3 read access to the source artifact.
- S3 write access to the build output artifact.
- CloudWatch Logs permissions.
- CloudFormation template validation permission.

The S3 permissions should be restricted to the artifact bucket and relevant object locations created for this pipeline.

If a customer-managed KMS key is used for artifact encryption, applicable KMS permissions are also required.

Do not grant the CodeBuild role permission to deploy infrastructure or invoke Amazon Bedrock.

The CodeBuild project will receive its source files through CodePipeline.

Do not start a standalone build before the pipeline is configured.

## Step 11: Configure AWS CodePipeline

### 11.1 Create the Pipeline

Using an authorized administrative identity:

1. Open the AWS CodePipeline console.
2. Select Create pipeline.
3. Select the custom pipeline creation option.
4. Configure the following pipeline settings.

| Setting | Value |
|---|---|
| Pipeline Name | genai-cicd-pipeline |
| Pipeline Type | V1 |
| Service Role | New service role |
| Artifact Store | Default location |
| Encryption | Default AWS-managed encryption option |
| AWS Region | us-east-1 |

Use a dedicated artifact bucket where practical.

Review the applicable CodePipeline pricing and available sandbox budget before proceeding.

### 11.2 Configure the Source Stage

| Setting | Value |
|---|---|
| Stage Name | Source |
| Source Provider | GitHub via GitHub App |
| Connection | genai-github-connection |
| Repository | YOUR-GITHUB-USERNAME/generative-ai-cicd |
| Branch | main |
| Change Detection | Enabled |
| Output Artifact Format | CodePipeline default ZIP format |
| Output Artifact | SourceArtifact |

Replace `YOUR-GITHUB-USERNAME` with your GitHub username.

Use the ZIP artifact format rather than the full Git clone option.

### 11.3 Configure the Build Stage

| Setting | Value |
|---|---|
| Stage Name | Build |
| Build Provider | AWS CodeBuild |
| Project Name | genai-cicd-build |
| Input Artifact | SourceArtifact |
| Output Artifact | BuildArtifact |

The build action retrieves the source artifact, validates the CloudFormation template, and produces the build output artifact.

### 11.4 Configure the Deploy Stage

| Setting | Value |
|---|---|
| Stage Name | Deploy |
| Deploy Provider | AWS CloudFormation |
| Action Mode | Create or update a stack |
| Stack Name | genai-cicd-stack |
| Input Artifact | BuildArtifact |
| Template File | BuildArtifact::template.yaml |
| CloudFormation Role | GenAICICDCloudFormationRole |
| IAM Capabilities | Not required |
| AWS Region | us-east-1 |

If the console separates the artifact name from the template filename, select `BuildArtifact` as the artifact and enter `template.yaml` as the filename.

Use the following parameter override if an explicit model configuration is required:

```json
{
  "ModelId": "amazon.nova-micro-v1:0"
}
```

The template also provides this model identifier as its default value.

The `CAPABILITY_IAM` acknowledgment is not required because the application template references an existing IAM role rather than creating or modifying IAM resources.

Review the configuration and create the pipeline.

### 11.5 Understand the Pipeline Stages

| Stage | Responsibility |
|---|---|
| Source | Retrieve the latest GitHub source files |
| Build | Validate the infrastructure template |
| Deploy | Create or update the CloudFormation application stack |

A manual approval stage may optionally be inserted between Build and Deploy.

For this exercise, omit the approval stage to demonstrate fully automated deployment.

Production pipelines should incorporate approval and deployment controls appropriate to the environment and associated business risks.

## Step 12: Verify the CodePipeline Service Role

Navigate to IAM and Roles.

Locate the service role created for `genai-cicd-pipeline`.

The role must trust the following service principal:

```text
codepipeline.amazonaws.com
```

Verify that the role has permissions for:

- Using the authorized GitHub connection.
- Reading and writing pipeline artifacts.
- Starting and monitoring the designated CodeBuild project.
- Creating and updating the designated CloudFormation stack.
- Passing the designated CloudFormation execution role.

The console normally generates service role permissions during pipeline creation.

Review and restrict these permissions to the lab resources where possible.

If the generated role does not contain all required action permissions, add the following supplemental inline policy.

Replace `123456789012` with your AWS account ID and `YOUR-CONNECTION-ARN` with the recorded connection ARN.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowGitHubConnection",
      "Effect": "Allow",
      "Action": [
        "codeconnections:UseConnection",
        "codestar-connections:UseConnection"
      ],
      "Resource": "YOUR-CONNECTION-ARN"
    },
    {
      "Sid": "AllowLabBuild",
      "Effect": "Allow",
      "Action": [
        "codebuild:StartBuild",
        "codebuild:BatchGetBuilds"
      ],
      "Resource": "arn:aws:codebuild:us-east-1:123456789012:project/genai-cicd-build"
    },
    {
      "Sid": "AllowLabStackDeployment",
      "Effect": "Allow",
      "Action": [
        "cloudformation:CreateStack",
        "cloudformation:UpdateStack",
        "cloudformation:DescribeStacks",
        "cloudformation:DescribeStackEvents",
        "cloudformation:DescribeStackResources",
        "cloudformation:GetTemplate"
      ],
      "Resource": "arn:aws:cloudformation:us-east-1:123456789012:stack/genai-cicd-stack/*"
    },
    {
      "Sid": "AllowTemplateValidation",
      "Effect": "Allow",
      "Action": "cloudformation:ValidateTemplate",
      "Resource": "*"
    },
    {
      "Sid": "AllowCloudFormationRole",
      "Effect": "Allow",
      "Action": "iam:PassRole",
      "Resource": "arn:aws:iam::123456789012:role/GenAICICDCloudFormationRole",
      "Condition": {
        "StringEquals": {
          "iam:PassedToService": "cloudformation.amazonaws.com"
        }
      }
    }
  ]
}
```

This supplemental policy does not replace the artifact bucket and encryption permissions generated during pipeline creation.

Verify the service role permissions and retry any failed pipeline execution after correcting authorization issues.

## Step 13: Execute and Verify the Pipeline

### 13.1 Monitor the Initial Pipeline Execution

CodePipeline normally initiates an execution when the pipeline is created.

Use the CodePipeline console to monitor the execution.

If necessary, select Release change to initiate a pipeline execution using the latest source revision.

The following table shows the expected results:

| Stage | Expected Status |
|---|---|
| Source | Succeeded |
| Build | Succeeded |
| Deploy | Succeeded |

Review the CodeBuild logs and verify that template validation completed successfully.

### 13.2 Verify the CloudFormation Stack

Execute the following command using the lab identity:

```bash
aws cloudformation describe-stacks \
    --stack-name genai-cicd-stack \
    --region us-east-1 \
    --profile genai-lab \
    --query "Stacks[0].StackStatus" \
    --output text
```

Expected output for the initial deployment:

```text
CREATE_COMPLETE
```

For subsequent successful stack updates:

```text
UPDATE_COMPLETE
```

### 13.3 Retrieve the Stack Outputs

Execute:

```bash
aws cloudformation describe-stacks \
    --stack-name genai-cicd-stack \
    --region us-east-1 \
    --profile genai-lab \
    --query "Stacks[0].Outputs"
```

Verify that the deployed Lambda function name is:

```text
genai-cicd-inference
```

### 13.4 Verify the Lambda Function

Execute:

```bash
aws lambda get-function \
    --function-name genai-cicd-inference \
    --region us-east-1 \
    --profile genai-lab \
    --query "Configuration.{Name:FunctionName,Runtime:Runtime,State:State}"
```

Illustrative output:

```json
{
  "Name": "genai-cicd-inference",
  "Runtime": "python3.12",
  "State": "Active"
}
```

Do not proceed until the pipeline deployment succeeds and the Lambda function is available.

## Step 14: Test the Deployed Application

### 14.1 Create the Test Event

Create a local file named:

```text
test-event.json
```

Add the following JSON content:

```json
{
  "prompt": "Explain infrastructure as code in three sentences."
}
```

### 14.2 Invoke the Lambda Function

Invoke the deployed Lambda function using the lab identity:

```bash
aws lambda invoke \
    --function-name genai-cicd-inference \
    --cli-binary-format raw-in-base64-out \
    --payload file://test-event.json \
    --region us-east-1 \
    --profile genai-lab \
    response.json
```

Illustrative invocation metadata:

```json
{
  "StatusCode": 200,
  "ExecutedVersion": "$LATEST"
}
```

On macOS or Linux, display the returned application response:

```bash
cat response.json
```

On Windows PowerShell:

```powershell
Get-Content response.json
```

### 14.3 Examine the Application Response

Illustrative output:

```json
{
  "answer": "Infrastructure as code defines and manages computing resources using machine-readable configuration files. It enables consistent and repeatable infrastructure deployments. It also supports version control, automation, and rapid recovery.",
  "usage": {
    "inputTokens": 14,
    "outputTokens": 43,
    "totalTokens": 57
  },
  "metrics": {
    "latencyMs": 480
  },
  "stopReason": "end_turn"
}
```

Generated responses, token consumption, and inference latency will vary between executions.

The application may alternatively be tested through the AWS Lambda console using an authorized identity with the required console permissions.

### Understanding the Response

| Response Field | Description |
|---|---|
| answer | Generated text returned by Amazon Nova Micro |
| inputTokens | Number of input tokens processed |
| outputTokens | Number of generated tokens |
| totalTokens | Total input and output token consumption |
| latencyMs | Inference latency reported by Amazon Bedrock |
| stopReason | Reason the model stopped generating the response |

## Step 15: Test Application Input Validation

### 15.1 Create an Invalid Test Event

Create a file named:

```text
invalid-event.json
```

Add the following content:

```json
{
  "prompt": ""
}
```

### 15.2 Invoke the Lambda Function

Execute:

```bash
aws lambda invoke \
    --function-name genai-cicd-inference \
    --cli-binary-format raw-in-base64-out \
    --payload file://invalid-event.json \
    --region us-east-1 \
    --profile genai-lab \
    invalid-response.json
```

Expected invocation metadata:

```json
{
  "StatusCode": 200,
  "FunctionError": "Unhandled",
  "ExecutedVersion": "$LATEST"
}
```

The response file should contain an error similar to:

```json
{
  "errorMessage": "Invalid prompt length",
  "errorType": "ValueError"
}
```

Additional error details, request identifiers, and stack traces may be included.

A Lambda invocation can return status code 200 even when the function itself raises an execution error.

Check the `FunctionError` field and response payload to determine the execution result.

### 15.3 Test Additional Input Validation Scenarios

| Input | Expected Behavior |
|---|---|
| Valid Prompt | Generated response |
| Empty String | Validation error |
| Whitespace-Only Prompt | Validation error |
| Missing Prompt Field | Validation error |
| Numeric Prompt | Validation error |
| Prompt Exceeding 4,000 Characters | Validation error |

For example, test a numeric prompt:

```json
{
  "prompt": 12345
}
```

Expected error:

```text
Invalid prompt
```

Test a missing prompt field:

```json
{}
```

Expected error:

```text
Invalid prompt length
```

Invalid requests are rejected before invoking Amazon Bedrock.

## Step 16: Test Pipeline Failure Handling

A CI/CD pipeline should prevent invalid infrastructure definitions from reaching the deployment stage.

Perform this experiment only in the dedicated demonstration repository.

### 16.1 Introduce an Invalid Infrastructure Definition

Open `template.yaml` and temporarily replace:

```yaml
Type: AWS::Lambda::Function
```

With:

```yaml
Type: AWS::Lambda::InvalidFunction
```

Commit and push the invalid template:

```bash
git add template.yaml
git commit -m "Test infrastructure validation failure"
git push origin main
```

### 16.2 Monitor the Failed Pipeline Execution

Monitor the new pipeline execution and verify that it corresponds to the commit containing the invalid resource definition.

The following results are expected:

| Stage | Expected Status |
|---|---|
| Source | Succeeded |
| Build | Failed |
| Deploy | Not executed for the failed revision |

Review the CodeBuild logs.

The `cfn-lint` command should identify the unsupported CloudFormation resource type.

### 16.3 Verify the Previously Deployed Application

The previously deployed Lambda function should remain available because the invalid template has not reached the deployment stage.

Invoke the application again using the valid `test-event.json` file:

```bash
aws lambda invoke \
    --function-name genai-cicd-inference \
    --cli-binary-format raw-in-base64-out \
    --payload file://test-event.json \
    --region us-east-1 \
    --profile genai-lab \
    response.json
```

Verify that the previously deployed application continues to return a generated response.

This demonstrates how a CI validation gate can protect deployed infrastructure from invalid source revisions.

### 16.4 Restore the Valid Resource Definition

Restore the valid resource definition:

```yaml
Type: AWS::Lambda::Function
```

Commit and push the correction:

```bash
git add template.yaml
git commit -m "Restore valid CloudFormation template"
git push origin main
```

Verify that the new pipeline execution reaches the deployment stage successfully.

Because the restored template may be identical to the previously deployed template, CloudFormation may report that no infrastructure changes are required.

A no-change result does not indicate that the application is broken.

## Step 17: Test a Successful Application Update

To demonstrate a successful automated infrastructure update, modify the Lambda timeout in `template.yaml`.

Replace:

```yaml
Timeout: 60
```

With:

```yaml
Timeout: 45
```

Commit and push the change:

```bash
git add template.yaml
git commit -m "Update Lambda execution timeout"
git push origin main
```

Wait for the pipeline execution corresponding to this source revision to complete.

Verify the updated function configuration:

```bash
aws lambda get-function \
    --function-name genai-cicd-inference \
    --region us-east-1 \
    --profile genai-lab \
    --query "Configuration.Timeout" \
    --output text
```

Expected output:

```text
45
```

This confirms that a source repository change automatically initiates validation and updates the deployed application.

### Verify the Updated Application

Execute another valid Lambda invocation:

```bash
aws lambda invoke \
    --function-name genai-cicd-inference \
    --cli-binary-format raw-in-base64-out \
    --payload file://test-event.json \
    --region us-east-1 \
    --profile genai-lab \
    response.json
```

Verify that the updated function continues to generate a valid response.

## Step 18: Monitor and Evaluate the Application

### 18.1 Review CloudWatch Logs

Using an authorized administrative or monitoring identity, open Amazon CloudWatch and review the available log groups.

| Log Group | Purpose |
|---|---|
| /aws/codebuild/genai-cicd-build | Build execution and template validation logs |
| /aws/lambda/genai-cicd-inference | Lambda application execution logs |

Review the CodeBuild logs for:

- Dependency installation.
- CloudFormation template validation.
- Build errors.
- Failed validation commands.
- Artifact packaging.

Review the Lambda logs for:

- Application invocation information.
- Input validation errors.
- Foundation model invocation failures.
- Function execution duration.
- Other runtime errors.

### 18.2 Review Application Metrics

Review the following Lambda metrics:

| Metric | Purpose |
|---|---|
| Invocations | Number of application invocations |
| Duration | Lambda function execution time |
| Errors | Number of function execution errors |
| Throttles | Number of throttled requests |
| ConcurrentExecutions | Number of concurrent function executions |

CloudWatch metrics may take time to become available.

The inference latency returned by Amazon Bedrock represents model invocation latency and is different from the overall Lambda execution duration.

### 18.3 Evaluate Pipeline Behavior

Compare the observed behavior with the following expected results.

| Test Scenario | Expected Result |
|---|---|
| Initial Valid Commit | Successful pipeline deployment |
| Valid Application Request | Generated response and inference metrics |
| Invalid Application Request | Function validation error |
| Invalid CloudFormation Resource | Build-stage failure |
| Deployment Following Failed Validation | Not executed for the invalid revision |
| Previously Deployed Application | Remains available |
| Restored Valid Template | Successful validation and deployment processing |
| Lambda Timeout Modification | Automatically updated to 45 seconds |

### 18.4 Understand CI/CD Quality Gates

| Quality Gate | Purpose |
|---|---|
| Source Control | Records and tracks changes |
| Infrastructure Linting | Detects invalid resource definitions |
| Template Validation | Checks CloudFormation template validity |
| Deployment | Creates or updates application resources |
| Application Testing | Verifies deployed application behavior |
| Operational Monitoring | Identifies execution errors and performance issues |

This lab implements automated infrastructure validation followed by deployment.

Application invocation tests are performed manually after deployment.

Production CI/CD pipelines should also automate application tests, security checks, integration tests, and post-deployment verification.

Infrastructure template validation alone does not guarantee that a deployed generative AI application satisfies quality, security, and business requirements.

## Success Criteria

The lab is successful when:

- [ ] AWS CodePipeline retrieves source files from GitHub.
- [ ] AWS CodeBuild successfully validates the CloudFormation template.
- [ ] CloudFormation deploys the Lambda application.
- [ ] The Lambda function successfully invokes Amazon Nova Micro.
- [ ] Generated responses, token usage, and inference latency are returned.
- [ ] Invalid application requests are rejected before model invocation.
- [ ] An invalid infrastructure template causes the build stage to fail.
- [ ] The previously deployed application remains available after the validation failure.
- [ ] Corrected source files restore successful pipeline processing.
- [ ] A valid infrastructure modification automatically updates the application.
- [ ] Available build logs and application monitoring information can be inspected.

## Troubleshooting

| Error or Issue | Recommended Action |
|---|---|
| AccessDeniedException | Verify IAM permissions, resource ARNs, policy attachments, and the default policy version. |
| Connection Status Pending | Complete GitHub authorization and AWS CodeConnections setup. |
| Source Stage Failure | Verify repository access, branch name, connection status, and connection permissions. |
| Buildspec Not Found | Verify that buildspec.yml exists in the repository root. |
| cfn-lint Command Not Found | Verify that dependency installation completed successfully. |
| CloudFormation Validation Denied | Add cloudformation:ValidateTemplate to the CodeBuild service role. |
| Artifact Access Denied | Verify S3 bucket permissions and applicable KMS permissions. |
| Deploy Stage Access Denied | Verify CloudFormation execution role permissions and the CodePipeline role's iam:PassRole permission. |
| CloudFormation Rollback | Review stack events and identify the resource creation failure. |
| Lambda Model Invocation Denied | Verify the Lambda execution role's model and default project permissions. |
| Lambda Timeout | Review inference latency, service availability, and function timeout. |
| FunctionError | Review the returned error payload and CloudWatch execution logs. |
| Pipeline Does Not Start After Git Push | Verify that source change detection is enabled and that the correct branch is configured. |
| Incorrect Lambda Configuration | Verify the deployed source revision and CloudFormation stack events. |
| ExpiredTokenException | Refresh temporary AWS credentials or complete MFA authentication again. |
| Unsupported Python Build Runtime | Select a supported CodeBuild managed image that includes Python 3.12. |

If CloudFormation reports an additional Lambda resource-handler permission requirement, review the failed API operation and grant only the required permission to the designated CloudFormation execution role.

Do not resolve permission errors by attaching AdministratorAccess to the lab identity or service roles.

## Production Enhancements

This exercise demonstrates a simplified CI/CD pipeline for a generative AI application.

A production implementation could incorporate the following additional capabilities:

1. Protected Git branches and mandatory code reviews.
2. Automated Python unit and integration tests.
3. Dependency version pinning and vulnerability scanning.
4. CloudFormation Guard policy validation.
5. Separate development, testing, and production environments.
6. Manual approval before production deployment.
7. CloudFormation change sets.
8. Lambda versions and aliases.
9. Canary and blue/green deployments.
10. Automated rollback strategies.
11. Centralized monitoring and deployment notifications.
12. Automated prompt evaluation and regression testing.
13. Model and prompt version management.
14. Generative AI output quality evaluation.
15. Security and compliance validation.
16. Secrets scanning and secure credential management.
17. Software supply chain security controls.
18. Deployment-specific cost controls.
19. Post-deployment smoke tests.
20. Automated recovery from failed deployments.

Infrastructure template validation alone is insufficient for production generative AI applications.

Application behavior, prompt quality, model performance, security, governance, and operational reliability must also be evaluated.

## Cleanup

Using an authorized administrative identity, remove resources created exclusively for this exercise.

Perform cleanup in the following order.

### 1. Delete the CodePipeline Pipeline

Navigate to AWS CodePipeline and Pipelines.

Stop any active executions that could continue deploying resources, and verify that no deployment action remains active.

Delete:

```text
genai-cicd-pipeline
```

Ensure that additional source commits cannot trigger new deployments.

### 2. Delete the CodeBuild Project

Navigate to AWS CodeBuild and Build projects.

Stop any active builds and verify that they have completed or terminated.

Delete:

```text
genai-cicd-build
```

### 3. Delete the CloudFormation Stack

Navigate to AWS CloudFormation and Stacks.

Delete:

```text
genai-cicd-stack
```

Wait until stack deletion completes.

The application Lambda function is removed as part of stack deletion.

Verify that the following function no longer exists:

```text
genai-cicd-inference
```

Preserve the CloudFormation execution role and Lambda execution role until stack deletion has completed.

### 4. Remove Amazon S3 Artifacts

Locate the artifact bucket used by the pipeline.

Remove temporary artifacts created exclusively for this exercise.

If the bucket was created exclusively for the lab, empty and delete it.

For a versioned bucket, object versions and delete markers must also be removed before deleting the bucket.

Do not delete a shared artifact bucket or artifacts required by other pipelines.

### 5. Remove CloudWatch Log Groups

Delete the following log groups if they are no longer required:

```text
/aws/codebuild/genai-cicd-build
/aws/lambda/genai-cicd-inference
```

Retain logs when required for troubleshooting, auditing, or organizational retention policies.

### 6. Remove the GitHub Connection

Delete:

```text
genai-github-connection
```

Delete the connection only if it was created exclusively for this exercise and is not used by another pipeline.

Review the GitHub connector application's repository access and remove unnecessary authorizations.

Do not uninstall a shared GitHub connector application if other authorized repositories or pipelines depend on it.

### 7. Remove Temporary IAM Resources

Remove the following dedicated IAM resources after verifying successful infrastructure cleanup:

- GenAICICDLambdaRole.
- GenAICICDCloudFormationRole.
- Dedicated CodeBuild service role.
- Dedicated CodePipeline service role.
- GenAILabCICDPolicy.

Detach temporary policies before deleting them.

Delete dedicated inline and customer-managed policies only when they are no longer required.

Do not delete the existing `GenAILabRole`, lab IAM user, or permissions required by other exercises.

### 8. Review Local and GitHub Resources

Optionally remove local test files, including:

```text
test-event.json
response.json
invalid-event.json
invalid-response.json
```

Retain the GitHub source repository if it is needed for future reference.

Delete the repository only if it was created exclusively for this exercise and is no longer required.

### 9. Review AWS Charges

Review AWS Billing and Cost Management to verify that no unnecessary resources remain.

The lab uses serverless Lambda execution and on-demand Amazon Bedrock inference rather than dedicated model hosting.

However, pipeline executions, builds, storage, logging, and model invocations may still incur charges.

Deleting the source repository alone does not remove deployed AWS infrastructure.

## Expected Learning Outcome

After completing this lab, learners should be able to deploy a generative AI application through a CI/CD pipeline using GitHub, AWS CodeConnections, AWS CodeBuild, AWS CodePipeline, and AWS CloudFormation.

Learners should also understand how to configure separate IAM service roles, implement infrastructure validation gates, prevent invalid infrastructure revisions from being deployed, and automatically update deployed applications.

These capabilities provide a foundation for implementing secure, repeatable, and maintainable delivery pipelines for production generative AI applications on AWS.

## AWS Documentation and References

- [AWS CodePipeline User Guide](https://docs.aws.amazon.com/codepipeline/latest/userguide/welcome.html)
- [AWS CodeConnections](https://docs.aws.amazon.com/dtconsole/latest/userguide/connections.html)
- [AWS CodeBuild User Guide](https://docs.aws.amazon.com/codebuild/latest/userguide/welcome.html)
- [CodeBuild Build Specification Reference](https://docs.aws.amazon.com/codebuild/latest/userguide/build-spec-ref.html)
- [AWS CloudFormation User Guide](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html)
- [CloudFormation Linter](https://github.com/aws-cloudformation/cfn-lint)
- [AWS Lambda Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)
- [Amazon Bedrock Converse API](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html)
- [AWS CodePipeline Pricing](https://aws.amazon.com/codepipeline/pricing/)
- [AWS CodeBuild Pricing](https://aws.amazon.com/codebuild/pricing/)
- [AWS Lambda Pricing](https://aws.amazon.com/lambda/pricing/)
- [Amazon Bedrock Pricing](https://aws.amazon.com/bedrock/pricing/)

## Copyright

Copyright © 2026 KnoDAX. All rights reserved.

This hands-on lab is companion educational material for the book **Mastering AWS Certified Generative AI Developer – Professional (AIP-C01)** by SK Singh.

AWS services, interfaces, build environments, SDK versions, service quotas, model availability, and pricing may change over time. Readers should consult the official AWS documentation for the latest information.

This publication is independent and is not affiliated with or endorsed by Amazon Web Services.
