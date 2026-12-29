# Setting Up the AWS Hands-On Lab Environment

## Overview

This guide provides the one-time AWS account, identity, access, security, and cost management configuration required for the hands-on labs accompanying the book:

**Mastering AWS Certified Generative AI Developer – Professional (AIP-C01)**

Author: SK Singh  
Publisher: KnoDAX

All live hands-on labs should be performed in a dedicated AWS sandbox account using restricted permissions.

Avoid using production AWS accounts or AWS account root credentials for lab execution.

This setup creates a dedicated IAM user, an IAM role, associated IAM policies, MFA authentication, AWS CLI profiles, and budget alerts that can be reused throughout the book.

Complete this setup once before beginning the live hands-on exercises.

## Estimated Completion Time

15–25 minutes, assuming an active AWS account and an authorized administrative identity are already available.

## Prerequisites

- An active AWS sandbox account.
- An authorized administrative identity.
- An approved authentication method.
- An MFA authenticator application.
- AWS CLI v2.
- Python 3.10 or later for Python-based labs.
- Internet connectivity.
- Access to AWS Billing and Cost Management through an authorized identity.

## Important Security Considerations

AWS recommends federation and temporary credentials for human access to AWS accounts.

Where available, use AWS IAM Identity Center or another approved federated credential provider.

The IAM user and assumed-role configuration in this guide provides a consistent educational environment for learners following the book.

Do not use long-term IAM user access keys unless another approved credential provider is unavailable.

The IAM user created in this walkthrough must not receive unrestricted administrative access or direct service-specific permissions.

## Environment Architecture

```mermaid
flowchart TD
    A[Authorized Administrative Identity] --> B[Create Restricted IAM User]
    A --> C[Create Lab IAM Role]
    A --> D[Create Starter IAM Policy]
    A --> E[Configure AWS Budget Alerts]

    B --> F[genai-lab-user]
    F --> G[MFA Authentication]

    G --> H[STS AssumeRole]
    H --> I[GenAILabRole]

    D --> J[GenAILabPolicy]
    J --> I

    I --> K[Temporary AWS Credentials]

    K --> L[AWS CLI]
    K --> M[Boto3 Applications]
    K --> N[AWS Management Console]

    L --> O[Authorized AWS Services]
    M --> O
    N --> O
```

## Shared Lab Configuration

| Component | Configuration |
|---|---|
| AWS account | Dedicated sandbox account |
| IAM user | genai-lab-user |
| IAM role | GenAILabRole |
| Starter role policy | GenAILabPolicy |
| User inline policy | AssumeGenAILabRolePolicy |
| AWS CLI source profile | genai-lab-user |
| AWS CLI role profile | genai-lab |
| Default AWS Region | us-east-1 |
| Maximum role session duration | 1 hour |
| Multi-factor authentication | Enabled |
| Monthly budget name | GenAI-Lab-Budget |
| Suggested monthly budget threshold | $1.00 |

Replace `123456789012` throughout this guide with your actual AWS account ID.

# Step 1: Create the Lab IAM User

Using an authorized administrative identity:

1. Sign in to the AWS Management Console.
2. Open the IAM console.
3. In the navigation pane, select Users.
4. Select Create user.
5. Enter the following user name:

```text
genai-lab-user
```

6. Enable AWS Management Console access.
7. If prompted, select the option indicating that you want to create an IAM user.
8. Configure a secure console password.
9. Complete the user creation process.

Do not attach `AdministratorAccess`, `PowerUserAccess`, or direct AWS service-specific permissions.

The user will assume a dedicated IAM role to perform lab activities.

If using a temporary password that requires a first-time password change, ensure that the permitted password-change process is available to the user.

## Enable Multi-Factor Authentication

1. Navigate to IAM → Users.
2. Select `genai-lab-user`.
3. Open the Security credentials tab.
4. Locate Multi-factor authentication (MFA).
5. Select Assign MFA device.
6. Enter a suitable MFA device name.
7. Select Authenticator app.
8. Register the device using an approved authenticator application.
9. Enter the required authentication codes.
10. Complete MFA registration.

Record the actual ARN of the registered MFA device.

It may resemble:

```text
arn:aws:iam::123456789012:mfa/genai-lab-user
```

The actual device ARN depends on the registered device name.

A virtual TOTP authenticator is used in this exercise because the demonstrated AWS CLI role profile supports interactive MFA code entry.

Never share the MFA QR code, secret, or authentication codes.

# Step 2: Create the Lab IAM Permissions Policy

Using the authorized administrative identity, navigate to:

IAM → Policies → Create policy

Select the JSON editor.

Enter the following starter policy.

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

Enter the following policy name:

```text
GenAILabPolicy
```

Create the policy.

This starter policy grants permissions for model discovery and Amazon Nova Micro foundation model invocation in Chapter 1.

It does not grant permission to:

- Create IAM users or roles.
- Modify IAM policies.
- Provision SageMaker endpoints.
- Create vector databases.
- Create Amazon Bedrock knowledge bases.
- Create Lambda functions.
- Create unrestricted AWS resources.

Additional permissions required by subsequent labs should be created and attached as instructed in their respective README files.

Avoid adding unrestricted permissions to the starter policy merely to simplify later exercises.

# Step 3: Create the Lab IAM Role

Using the authorized administrative identity, navigate to:

IAM → Roles → Create role

1. Select Custom trust policy as the trusted entity type.
2. Enter the following trust policy.
3. Replace `123456789012` with your AWS account ID.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:user/genai-lab-user"
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "Bool": {
          "aws:MultiFactorAuthPresent": "true"
        }
      }
    }
  ]
}
```

Select Next.

Locate and select the permissions policy:

```text
GenAILabPolicy
```

Enter the following role name:

```text
GenAILabRole
```

Create the role.

Set the maximum session duration to one hour.

## Verify the Role Permissions

1. Open IAM → Roles.
2. Select `GenAILabRole`.
3. Open the Permissions tab.
4. Verify that `GenAILabPolicy` appears among the attached policies.
5. If the policy is missing, select Add permissions → Attach policies.
6. Search for `GenAILabPolicy`.
7. Select and attach the policy.

## Verify the Policy Attachment

1. Navigate to IAM → Policies.
2. Search for `GenAILabPolicy`.
3. Open the policy.
4. Select the Entities attached tab.
5. Verify that `GenAILabRole` appears as an attached entity of type Role.
6. Open the Policy versions tab.
7. Verify that the intended policy version is marked as Default.

## Understand the Trust and Permissions Policies

| Policy Type | Purpose |
|---|---|
| Role trust policy | Determines which principals can assume the IAM role |
| Role permissions policy | Determines what AWS operations the assumed role can perform |
| User identity policy | Grants the IAM user permission to request role assumption |

The role trust policy restricts role assumption to the designated lab IAM user authenticated with MFA.

The attached role permissions policy determines which AWS service operations can be performed after role assumption.

IMPORTANT:

Creating a customer-managed IAM policy does not automatically grant permissions to an IAM role.

The policy must be explicitly attached to the role.

Without this attachment, role assumption may succeed while subsequent AWS service requests fail with `AccessDeniedException`.

# Step 4: Grant the IAM User Permission to Assume the Role

Navigate to:

IAM → Users → genai-lab-user → Permissions

Create an inline policy using the following JSON.

Replace `123456789012` with your actual AWS account ID.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowAssumeGenAILabRole",
      "Effect": "Allow",
      "Action": "sts:AssumeRole",
      "Resource": "arn:aws:iam::123456789012:role/GenAILabRole"
    }
  ]
}
```

Name the inline policy:

```text
AssumeGenAILabRolePolicy
```

Save the policy.

The IAM user now has an explicit identity-based permission to assume the dedicated lab role.

The MFA requirement remains enforced by the role trust policy.

Do not attach `GenAILabPolicy` directly to `genai-lab-user`.

The service permissions should remain on the assumed IAM role.

# Step 5: Switch to the Lab Role

1. Sign in to the AWS Management Console as `genai-lab-user`.
2. Complete MFA authentication.
3. Open the account menu in the upper-right corner.
4. Select Switch role.
5. Enter your AWS account ID.
6. Enter the following role name:

```text
GenAILabRole
```

7. Select Switch Role.
8. Select US East (N. Virginia) as the AWS Region.

Verify that the active console identity references `GenAILabRole`.

Perform authorized console-based lab operations using the assumed role.

Resource provisioning and IAM administration requiring additional permissions must be performed separately using the authorized administrative identity.

# Step 6: Configure AWS CLI and SDK Access

For labs requiring local AWS CLI or Boto3 access, configure an approved AWS credential provider.

AWS IAM Identity Center and federated access are preferred where available.

The following procedure uses an IAM user access key as the source credential for an MFA-protected assumed-role profile.

Use this method only if another approved credential provider is unavailable.

## Create the Source Access Key

Using an authorized administrative identity:

1. Navigate to IAM → Users.
2. Select `genai-lab-user`.
3. Open the Security credentials tab.
4. Locate Access keys.
5. Create an access key for the approved CLI use case.
6. Securely retain the access key ID and secret access key.

The secret access key is sensitive information.

Never store it in source code, GitHub repositories, screenshots, shared documents, or application logs.

## Verify AWS CLI Installation

```bash
aws --version
```

If AWS CLI v2 is not installed, follow the installation instructions in the official AWS CLI documentation.

## Configure the Source Credentials

Execute:

```bash
aws configure --profile genai-lab-user
```

Enter the requested values.

```text
AWS Access Key ID: YOUR_ACCESS_KEY_ID
AWS Secret Access Key: YOUR_SECRET_ACCESS_KEY
Default region name: us-east-1
Default output format: json
```

The source profile provides credentials for the restricted IAM user.

Do not use the source profile directly to invoke Amazon Bedrock or other lab services.

## Configure the Assumed-Role Profile

Open the AWS CLI configuration file.

On macOS or Linux:

```text
~/.aws/config
```

On Windows:

```text
%USERPROFILE%\.aws\config
```

Add the following role profile.

```ini
[profile genai-lab]
role_arn = arn:aws:iam::123456789012:role/GenAILabRole
source_profile = genai-lab-user
mfa_serial = arn:aws:iam::123456789012:mfa/genai-lab-user
duration_seconds = 3600
region = us-east-1
output = json
```

Replace `123456789012` with your AWS account ID.

Use the actual ARN of the registered MFA device.

Do not place access keys or secret keys inside Python application files.

The AWS CLI normally stores source credentials separately in the local shared credentials file.

On macOS or Linux:

```text
~/.aws/credentials
```

On Windows:

```text
%USERPROFILE%\.aws\credentials
```

Protect these local files against unauthorized access.

## Verify the Role Configuration

Execute:

```bash
aws sts get-caller-identity --profile genai-lab
```

Enter the MFA authentication code when prompted.

Illustrative successful output:

```json
{
    "UserId": "AROAEXAMPLE:botocore-session-example",
    "Account": "123456789012",
    "Arn": "arn:aws:sts::123456789012:assumed-role/GenAILabRole/botocore-session-example"
}
```

The returned ARN should contain:

```text
assumed-role/GenAILabRole/
```

If the returned identity references `genai-lab-user` directly, verify that the assumed-role profile is being used.

## Configure the Active AWS Profile

On macOS or Linux:

```bash
export AWS_PROFILE=genai-lab
export AWS_DEFAULT_REGION=us-east-1
```

On Windows PowerShell:

```powershell
$env:AWS_PROFILE = "genai-lab"
$env:AWS_DEFAULT_REGION = "us-east-1"
```

Verify the active identity.

```bash
aws sts get-caller-identity
```

Before running any application, verify that it will use the intended sandbox account and assumed IAM role.

Existing AWS credential environment variables may affect credential selection.

## Install Boto3

Verify Python availability.

```bash
python --version
```

Install or upgrade Boto3.

```bash
python -m pip install --upgrade boto3
```

Verify the SDK installation.

```bash
python -c "import boto3; print(boto3.__version__)"
```

Use `python3` instead of `python` if required by your operating system.

AWS CLI commands and Boto3 applications can now obtain temporary credentials through the assumed IAM role.

Boto3 may request an MFA code when establishing a new role session.

# Step 7: Verify the Lab Environment

Verify that the completed environment contains the following configuration.

| Component | Configuration |
|---|---|
| IAM user | genai-lab-user |
| IAM role | GenAILabRole |
| Role permissions policy | GenAILabPolicy |
| User inline policy | AssumeGenAILabRolePolicy |
| AWS CLI source profile | genai-lab-user |
| AWS CLI role profile | genai-lab |
| AWS Region | us-east-1 |
| Maximum role session duration | 1 hour |
| MFA | Enabled |

## Verify Amazon Bedrock Model Discovery

Execute:

```bash
aws bedrock get-foundation-model \
  --model-identifier amazon.nova-micro-v1:0 \
  --region us-east-1 \
  --profile genai-lab
```

On Windows PowerShell, use the following single-line command.

```powershell
aws bedrock get-foundation-model --model-identifier amazon.nova-micro-v1:0 --region us-east-1 --profile genai-lab
```

The command should return model information if the model and required permissions are available.

The model-discovery request does not perform model inference.

## Verify Boto3 Authentication

Create an optional local file named `verify_environment.py`.

```python
import boto3

REGION = "us-east-1"
PROFILE = "genai-lab"

session = boto3.Session(
    profile_name=PROFILE,
    region_name=REGION
)

sts = session.client("sts")

identity = sts.get_caller_identity()

print("AWS Account:", identity["Account"])
print("AWS Identity:", identity["Arn"])
print("AWS Region:", session.region_name)

if ":assumed-role/GenAILabRole/" not in identity["Arn"]:

    raise SystemExit(
        "Unexpected AWS identity. "
        "Verify the genai-lab profile."
    )

print("Lab environment verification: PASSED")
```

Execute:

```bash
python verify_environment.py
```

Illustrative output:

```text
AWS Account: 123456789012

AWS Identity:
arn:aws:sts::123456789012:assumed-role/GenAILabRole/botocore-session-example

AWS Region: us-east-1

Lab environment verification: PASSED
```

Verify that the account ID corresponds to your dedicated sandbox account.

This script verifies authentication without invoking a foundation model.

# Step 8: Configure AWS Budget Controls

Using an authorized administrative identity with appropriate billing permissions:

1. Open the AWS Billing and Cost Management console.
2. Navigate to Budgets.
3. Select Create budget.
4. Choose Cost budget using the applicable budget creation workflow.
5. Configure the following settings.

| Setting | Value |
|---|---|
| Budget name | GenAI-Lab-Budget |
| Budget period | Monthly |
| Budget amount | $1.00 |
| Budget type | Recurring monthly cost budget |
| Budget scope | Dedicated sandbox account |
| Notification recipient | Your email address |

If the sandbox account is part of AWS Organizations or consolidated billing, configure the appropriate linked-account scope using an authorized billing identity.

## Configure Actual-Spending Alerts

Configure the following notification thresholds.

| Threshold | Dollar Amount | Recommended Action |
|---|---:|---|
| 25% | $0.25 | Early warning |
| 50% | $0.50 | Review cumulative spending |
| 75% | $0.75 | Stop initiating new labs |
| 100% | $1.00 | Budget threshold reached |

Configure email notifications for each threshold.

Verify that the notification email address is correct and complete any required subscription confirmation.

## Optional: Configure an AWS Budget Action

Where supported and appropriate, configure an automatic AWS Budget Action at the 75% threshold.

AWS Budgets can apply designated IAM policies and, in eligible AWS Organizations environments, service control policies when configured thresholds are reached.

A carefully designed Budget Action may restrict operations such as:

- Creating additional cost-sensitive infrastructure.
- Starting new hosting resources.
- Submitting additional model inference requests.
- Provisioning additional dedicated resources.

Budget Actions require appropriate permissions and configuration.

An authorized administrator should test the restrictions before relying on them.

Do not configure restrictions that prevent authorized administrators from deleting resources, performing cleanup, reviewing billing information, or recovering the sandbox environment.

Review current AWS Budgets pricing and feature availability before enabling optional automation.

## Important Budget Limitations

The $1.00 monthly budget is a monitoring threshold, not a guaranteed hard spending cap.

AWS billing information and budget notifications may be delayed.

Budget Actions also depend on the availability of updated billing information and the specific operations or resources covered by the action.

Existing resources may continue incurring charges after a threshold is reached.

A Budget Action that restricts future resource creation does not necessarily stop or delete existing resources.

Do not assume that AWS automatically shuts down all resources when the configured budget is exceeded.

Some labs involving dedicated model endpoints, model customization, persistent infrastructure, or managed evaluation services may exceed the suggested budget.

# Step 9: Follow Lab Cost and Security Guidelines

## Cost Management Guidelines

1. Use the dedicated sandbox account for all live exercises.
2. Prefer on-demand inference and cost-effective foundation models.
3. Limit inference requests and maximum output token consumption.
4. Use the small synthetic datasets provided by the labs.
5. Avoid unnecessary dedicated infrastructure.
6. Review AWS charges regularly.
7. Stop initiating new labs when the remaining budget is insufficient.
8. Delete temporary resources immediately after completing each exercise.
9. Review the pricing of optional managed services before creating them.
10. Skip cost-sensitive labs when the required expenditure is not approved.

## Security Guidelines

1. Use the designated lab IAM identity.
2. Enable MFA authentication.
3. Assume the dedicated IAM role before performing lab operations.
4. Use temporary credentials whenever possible.
5. Grant only the permissions required by the current lab.
6. Remove permissions that are no longer required.
7. Never embed AWS credentials in source code.
8. Never commit credentials or tokens to GitHub.
9. Use fictional or publicly available information.
10. Avoid using production accounts and confidential data.
11. Keep source document storage private.
12. Use authorized administrative identities for AWS resource provisioning.
13. Do not disable authentication, authorization, or security controls to resolve application errors.

# Step 10: Manage Additional Lab Permissions

Individual hands-on labs may require permissions beyond the starter `GenAILabPolicy`.

Examples include:

| Lab Area | Additional Permissions May Include |
|---|---|
| Document processing | Amazon S3, Textract, Comprehend |
| Semantic search | Amazon Bedrock embeddings, S3 Vectors |
| RAG application | Amazon Bedrock Knowledge Bases retrieval |
| Agent development | Bedrock Agents, Lambda, AgentCore |
| Guardrails | Amazon Bedrock ApplyGuardrail |
| Model evaluation | Amazon Bedrock Evaluations, S3 |
| Monitoring | CloudWatch metrics and logs |
| CI/CD | CodeBuild, CodePipeline, deployment services |

Each lab contains its applicable IAM permissions requirements.

Follow this process:

1. Review the permissions specified by the selected lab.
2. Use an authorized administrative identity to create the dedicated permissions policy.
3. Attach the policy to the appropriate role.
4. Verify the policy attachment.
5. Perform the lab using the authorized identity.
6. Complete the resource cleanup procedure.
7. Detach temporary permissions when no longer required.

Do not grant unrestricted administrative access to `GenAILabRole`.

Do not grant unrestricted `iam:PassRole` or IAM role creation permissions to the lab identity.

Some labs require separately trusted service roles.

Permissions belonging to a knowledge base, evaluation service, Lambda execution role, or other managed service role should not automatically be attached to the lab user.

# Troubleshooting the Lab Environment

| Error or Issue | Recommended Action |
|---|---|
| ProfileNotFound | Verify that the profile is defined in the AWS CLI configuration file |
| NoCredentialsError | Verify the approved source credential provider |
| InvalidClientTokenId | Verify source access keys or temporary credentials |
| SignatureDoesNotMatch | Verify credentials, system time, and request configuration |
| AccessDenied during AssumeRole | Verify the user policy, role trust policy, account ID, and MFA requirement |
| MFA code rejected | Verify the registered device, device ARN, and current authentication code |
| ExpiredTokenException | Establish a new authenticated role session |
| AccessDeniedException during Bedrock invocation | Verify model permissions, applicable project permissions, and policy attachment |
| Model unavailable | Verify model availability, account access, and selected Region |
| AccessDeniedException during retrieval | Verify the knowledge base ARN and bedrock:Retrieve permission |
| Inconsistent AWS account | Verify the assumed-role ARN and sandbox account ID |
| ModuleNotFoundError | Install Boto3 in the active Python environment |
| ThrottlingException | Reduce request frequency and concurrency |
| Unexpected AWS charges | Review active resources, billing information, and cleanup status |

## Verify the Active Identity

```bash
aws sts get-caller-identity --profile genai-lab
```

## Verify Available Profiles

```bash
aws configure list-profiles
```

## Verify the Profile Configuration

```bash
aws configure list --profile genai-lab
```

## Verify the AWS CLI Version

```bash
aws --version
```

## Verify the Boto3 Version

```bash
python -c "import boto3; print(boto3.__version__)"
```

Do not resolve authorization issues by attaching unrestricted administrative permissions.

Identify the missing permission, incorrect resource ARN, policy attachment problem, authentication issue, or service configuration error.

# Lab Environment Readiness Checklist

Before starting the first live hands-on lab, verify:

- [ ] A dedicated AWS sandbox account is available.
- [ ] The account ID matches the intended sandbox environment.
- [ ] The restricted genai-lab-user IAM user has been created.
- [ ] MFA has been configured.
- [ ] GenAILabRole has been created.
- [ ] The role requires MFA authentication.
- [ ] GenAILabPolicy is attached to GenAILabRole.
- [ ] AssumeGenAILabRolePolicy is attached to the IAM user.
- [ ] The approved AWS credential provider is configured.
- [ ] The genai-lab AWS CLI profile is configured.
- [ ] The assumed-role identity has been verified.
- [ ] The selected AWS Region is correct.
- [ ] AWS CLI v2 is installed.
- [ ] Python and Boto3 are installed where required.
- [ ] Amazon Bedrock model availability has been verified.
- [ ] Budget alerts have been configured.
- [ ] Security and cost management guidelines have been reviewed.

Once these checks are complete, proceed to the first hands-on lab.

# Cleanup After Completing All Labs

The shared lab environment should remain available while you are actively completing the book's exercises.

Do not delete `GenAILabRole`, `GenAILabPolicy`, or `genai-lab-user` after each individual lab.

After completing all hands-on exercises:

1. Delete remaining AWS resources created for the labs.
2. Verify that no dedicated inference endpoints remain active.
3. Delete unnecessary knowledge bases and vector indexes.
4. Delete unnecessary general-purpose and vector S3 buckets.
5. Remove temporary application deployments.
6. Remove unnecessary monitoring resources.
7. Detach and delete temporary lab-specific IAM policies.
8. Remove dedicated service roles that are no longer required.
9. Deactivate and delete unused IAM user access keys.
10. Remove local stored credentials that are no longer required.
11. Delete the shared lab role and starter policy if the environment will not be reused.
12. Delete the dedicated IAM user if it is no longer required.
13. Review AWS billing information for remaining charges.

Retain budget alerts until you have verified that no additional unintended AWS expenditure is occurring.

Delete only resources created exclusively for this learning environment.

# AWS Documentation

- AWS IAM Security Best Practices:  
  https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html

- AWS IAM Users:  
  https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users.html

- AWS IAM Roles:  
  https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html

- AWS Multi-Factor Authentication:  
  https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_mfa.html

- AWS CLI Installation:  
  https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html

- AWS CLI Role Configuration:  
  https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-role.html

- Boto3 Credentials Configuration:  
  https://boto3.amazonaws.com/v1/documentation/api/latest/guide/credentials.html

- Amazon Bedrock Documentation:  
  https://docs.aws.amazon.com/bedrock/

- AWS Budgets:  
  https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html

- AWS Budget Actions:  
  https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-controls.html

- AWS Pricing Calculator:  
  https://calculator.aws/

- Amazon Bedrock Pricing:  
  https://aws.amazon.com/bedrock/pricing/

# Next Step

Return to the [Main Repository README](../README.md) to review the available hands-on labs, recommended learning paths, and cost considerations.

Begin with:

[Lab 1.11: Invoking Your First Foundation Model](../chapter-01/lab-1.11/)

# Disclaimer

This guide is intended for educational and certification preparation purposes.

AWS service capabilities, console interfaces, IAM requirements, authentication methods, billing behavior, and pricing may change.

Always verify current AWS documentation before provisioning resources or modifying security configurations.

The suggested $1.00 monthly budget is a monitoring threshold rather than a guaranteed spending cap.

Learners are responsible for their AWS account usage, security configuration, resource cleanup, and associated charges.

Copyright © 2026 KnoDAX. All rights reserved.
