# Lab 4.14: Building a Document Processing Pipeline

**Book:** Mastering AWS Certified Generative AI Developer – Professional (AIP-C01)  
**Author:** SK Singh  
**Publisher:** KnoDAX

## Overview

This hands-on lab demonstrates how to extract document text using Amazon Textract, inspect extracted information using Amazon Comprehend, and store approved processing results in Amazon S3.

Documents that fail application-level validation are flagged for manual review, thereby helping prevent unvalidated or potentially sensitive content from entering downstream generative AI applications.

## Learning Objectives

By completing this lab, you will learn how to:

- Create a private Amazon S3 bucket for document processing.
- Upload synthetic documents to Amazon S3.
- Extract document text using Amazon Textract.
- Evaluate text extraction confidence.
- Detect supported personally identifiable information (PII) entities using Amazon Comprehend.
- Generate structured JSON processing results.
- Route approved records and quarantine reports to different S3 prefixes.
- Verify successful document processing and manual review workflows.

## Prerequisites

- An active AWS sandbox account.
- Python 3.10 or later.
- AWS CLI v2.
- Completion of the one-time AWS hands-on lab environment setup described in the book.
- A configured `genai-lab` AWS CLI profile.
- Boto3 and Pillow Python libraries.
- Appropriate IAM permissions for Amazon S3, Amazon Textract, and Amazon Comprehend.
- Internet connectivity to AWS service endpoints.

**Estimated completion time:** 25–35 minutes.

**Cost consideration:** AWS service requests and storage may incur charges. Use fictional information rather than actual confidential records.

All AWS resources and service requests in this exercise use the US East (N. Virginia) Region (`us-east-1`).

## Lab Environment

| Component | Configuration |
|---|---|
| Document Storage | Amazon S3 |
| Text Extraction | Amazon Textract |
| PII Detection | Amazon Comprehend |
| AWS Region | us-east-1 |
| Programming Language | Python |
| Python Libraries | Boto3 and Pillow |
| IAM Role | GenAILabRole |
| IAM Policy | GenAILabDocumentProcessingPolicy |
| AWS CLI Profile | genai-lab |
| Input Format | PNG |
| Output Format | JSON |
| Minimum Extraction Confidence | 90% |

## Lab Architecture

```mermaid
flowchart TD
    A[Synthetic Documents]
    B[Amazon S3 - raw/]
    C[Amazon Textract]
    D[Extracted Text and Confidence]
    E[Application-Level Validation]
    F[Amazon Comprehend PII Detection]
    G{All Validation Rules Passed?}
    H[Approved JSON Record]
    I[Metadata-Only Quarantine Report]
    J[Amazon S3 - processed/]
    K[Amazon S3 - quarantine/]
    L[Downstream AI Applications]
    M[Authorized Manual Review]

    A --> B
    B --> C
    C --> D
    D --> E
    E -->|Eligible Text| F
    E -->|Failed Validation| G
    F --> G
    G -->|Yes| H
    G -->|No| I
    H --> J
    I --> K
    J -.-> L
    K -.-> M
```

The document processing application retrieves documents from the Amazon S3 raw prefix and extracts text using Amazon Textract.

The application evaluates extraction confidence and inspects eligible extracted text for supported PII entities using Amazon Comprehend.

Documents that pass the defined validation rules produce structured JSON records containing extracted text. Documents that fail validation produce metadata-only quarantine reports for authorized manual review.

Downstream AI integration and manual review are conceptual extensions of this lab and are not automated by the Python application.

## Step 1: Prepare the Environment

### 1.1 Create an Amazon S3 Bucket

Using an authorized administrative identity:

1. Sign in to the AWS Management Console.
2. Open the Amazon S3 console.
3. Select Create bucket.
4. Select General purpose as the bucket type.
5. Enter a globally unique bucket name, such as:

```text
genai-doc-lab-123456789012
```

Replace `123456789012` with your AWS account ID. If the bucket name is unavailable, append a unique suffix.

6. Select the US East (N. Virginia) Region (`us-east-1`).
7. Keep Object Ownership set to Bucket owner enforced.
8. Keep Block all public access enabled.
9. Leave bucket versioning disabled for this temporary lab bucket.
10. Select server-side encryption with Amazon S3 managed keys (SSE-S3).
11. Select Create bucket.

The application uses the following logical Amazon S3 prefixes:

| Prefix | Purpose |
|---|---|
| raw/ | Original input documents |
| processed/ | Approved JSON processing results |
| quarantine/ | Validation reports requiring manual review |

Amazon S3 prefixes do not need to be created manually. They become visible when objects are uploaded.

### 1.2 Configure IAM Permissions

The existing lab IAM policy authorizes Amazon Bedrock operations. This exercise requires additional permissions for Amazon S3, Amazon Textract, and Amazon Comprehend.

Using an authorized administrative identity:

1. Open the IAM console.
2. Navigate to Policies.
3. Select Create policy.
4. Open the JSON editor.
5. Enter the following policy, replacing every occurrence of `YOUR-BUCKET` with your actual S3 bucket name.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowDocumentBucketDiscovery",
      "Effect": "Allow",
      "Action": "s3:GetBucketLocation",
      "Resource": "arn:aws:s3:::YOUR-BUCKET"
    },
    {
      "Sid": "AllowDocumentObjectOperations",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject"
      ],
      "Resource": [
        "arn:aws:s3:::YOUR-BUCKET/raw/*",
        "arn:aws:s3:::YOUR-BUCKET/processed/*",
        "arn:aws:s3:::YOUR-BUCKET/quarantine/*"
      ]
    },
    {
      "Sid": "AllowDocumentTextExtraction",
      "Effect": "Allow",
      "Action": "textract:DetectDocumentText",
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:RequestedRegion": "us-east-1"
        }
      }
    },
    {
      "Sid": "AllowPIIDetection",
      "Effect": "Allow",
      "Action": "comprehend:DetectPiiEntities",
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:RequestedRegion": "us-east-1"
        }
      }
    }
  ]
}
```

6. Enter the following policy name:

```text
GenAILabDocumentProcessingPolicy
```

7. Create the policy.
8. Navigate to IAM, Roles, GenAILabRole, and Permissions.
9. Select Add permissions and Attach policies.
10. Search for and select `GenAILabDocumentProcessingPolicy`.
11. Attach the policy to `GenAILabRole`.
12. Navigate back to the policy and select the Entities attached tab.
13. Verify that `GenAILabRole` appears as an attached entity of type Role.

The existing `GenAILabPolicy` must remain attached to support earlier and subsequent Amazon Bedrock exercises.

**Important:** Creating an IAM permissions policy does not automatically grant permissions to the lab role. Verify the policy attachment before executing the application.

The document processing policy restricts S3 object operations to the specified bucket and prefixes. Textract text extraction and Comprehend PII detection are restricted to `us-east-1`.

### 1.3 Configure the Active AWS Profile

Open a terminal or command prompt.

On macOS or Linux:

```bash
export AWS_PROFILE=genai-lab
```

On Windows PowerShell:

```powershell
$env:AWS_PROFILE = "genai-lab"
```

Verify the configured lab identity:

```bash
aws sts get-caller-identity --profile genai-lab
```

Enter the MFA code when prompted.

Verify that the returned ARN references the assumed `GenAILabRole`.

Readers using an alternative approved AWS credential provider may substitute their authorized profile for `genai-lab` throughout this exercise.

### 1.4 Verify S3 Bucket Access

Execute the following command, replacing `YOUR-BUCKET` with your actual bucket name:

```bash
aws s3api get-bucket-location --bucket YOUR-BUCKET --profile genai-lab
```

For a bucket in `us-east-1`, the expected response is:

```json
{
  "LocationConstraint": null
}
```

The S3 bucket must be located in the same AWS Region as the Textract endpoint used in this exercise.

### 1.5 Prepare the Python Environment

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

Install the required Python libraries:

```bash
python -m pip install --upgrade boto3 "Pillow>=10.1"
```

Verify the installation:

```bash
python -c "import boto3, PIL; print(boto3.__version__); print(PIL.__version__)"
```

Boto3 provides programmatic access to AWS services. Pillow is used to generate synthetic document images for testing.

Use temporary AWS credentials or an approved credential provider. Do not embed AWS credentials in the application or commit them to GitHub.

## Step 2: Create Synthetic Sample Documents

Create a Python file named:

```text
create_sample_documents.py
```

Add the following Python code:

```python
from PIL import Image, ImageDraw, ImageFont

font = ImageFont.load_default(size=34)


def create_document(filename, lines):
    image = Image.new(
        "RGB",
        (1400, 800),
        "white"
    )

    draw = ImageDraw.Draw(image)

    y = 60

    for line in lines:
        draw.text(
            (60, y),
            line,
            fill="black",
            font=font
        )
        y += 65

    image.save(filename)
    print("Created:", filename)


create_document(
    "sample.png",
    [
        "Equipment Request Policy",
        "Department: Information Technology",
        "Employees must submit equipment",
        "requests through the approved portal."
    ]
)

create_document(
    "sample_pii.png",
    [
        "Equipment Request Policy",
        "Department: Information Technology",
        "Employees must submit equipment",
        "requests through the approved portal.",
        "Contact: alex.morgan@example.com"
    ]
)
```

Execute the application:

```bash
python create_sample_documents.py
```

Expected output:

```text
Created: sample.png
Created: sample_pii.png
```

The application creates two document images.

| Document | Description | Expected Validation Status |
|---|---|---|
| sample.png | Equipment request policy without intentionally included PII | APPROVED |
| sample_pii.png | Equipment request policy containing a fictional email address | REVIEW |

The email address uses the reserved `example.com` domain and is provided for demonstration purposes.

### Upload the Sample Documents

Execute the following commands, replacing `YOUR-BUCKET` with your actual S3 bucket name.

```bash
aws s3 cp sample.png s3://YOUR-BUCKET/raw/sample.png --region us-east-1 --profile genai-lab

aws s3 cp sample_pii.png s3://YOUR-BUCKET/raw/sample_pii.png --region us-east-1 --profile genai-lab
```

Verify successful upload:

```bash
aws s3api head-object --bucket YOUR-BUCKET --key raw/sample.png --profile genai-lab

aws s3api head-object --bucket YOUR-BUCKET --key raw/sample_pii.png --profile genai-lab
```

Both commands should return object metadata without errors.

## Step 3: Create the Processing Application

Create a Python file named:

```text
process_document.py
```

Replace `YOUR-BUCKET` in the following Python application with your actual S3 bucket name.

```python
import json
import boto3
from botocore.exceptions import BotoCoreError, ClientError

REGION = "us-east-1"
BUCKET = "YOUR-BUCKET"

MIN_CONFIDENCE = 90.0
MAX_TEXT_BYTES = 100000

DOCUMENTS = [
    "raw/sample.png",
    "raw/sample_pii.png"
]

s3 = boto3.client(
    "s3",
    region_name=REGION
)

textract = boto3.client(
    "textract",
    region_name=REGION
)

comprehend = boto3.client(
    "comprehend",
    region_name=REGION
)


def process_document(key):

    response = textract.detect_document_text(
        Document={
            "S3Object": {
                "Bucket": BUCKET,
                "Name": key
            }
        }
    )

    lines = [
        block
        for block in response["Blocks"]
        if block["BlockType"] == "LINE"
    ]

    text = "\n".join(
        line["Text"] for line in lines
    ).strip()

    confidence = min(
        (line["Confidence"] for line in lines),
        default=0
    )

    reasons = []
    pii_types = []

    if not text:
        reasons.append("Empty extracted text")

    if confidence < MIN_CONFIDENCE:
        reasons.append("Low extraction confidence")

    if text:
        if len(text.encode("utf-8")) > MAX_TEXT_BYTES:
            reasons.append(
                "Text exceeds PII inspection limit"
            )
        else:
            pii = comprehend.detect_pii_entities(
                Text=text,
                LanguageCode="en"
            )

            pii_types = sorted({
                entity["Type"]
                for entity in pii["Entities"]
            })

            if pii_types:
                reasons.append(
                    "Potential PII detected"
                )

    record = {
        "source": key,
        "minimum_confidence": round(confidence, 2),
        "pii_types": pii_types,
        "validation_errors": reasons,
        "status": "REVIEW" if reasons else "APPROVED"
    }

    filename = key.rsplit("/", 1)[-1]
    filename = filename.rsplit(".", 1)[0]

    if reasons:
        output_key = f"quarantine/{filename}.json"
    else:
        record["text"] = text
        output_key = f"processed/{filename}.json"

    s3.put_object(
        Bucket=BUCKET,
        Key=output_key,
        Body=json.dumps(
            record,
            indent=2
        ).encode("utf-8"),
        ContentType="application/json"
    )

    print("\nDocument:", key)
    print("Processing status:", record["status"])
    print(
        f"Minimum confidence: {confidence:.2f}%"
    )
    print("PII types:", pii_types)
    print("Validation errors:", reasons)
    print("Output:", output_key)


try:
    for key in DOCUMENTS:
        process_document(key)

except (ClientError, BotoCoreError) as error:
    print("AWS error:", error)
    raise SystemExit(1)
```

### Understanding the Processing Workflow

The application performs the following operations for each input document:

| Operation | Description |
|---|---|
| Document Extraction | Uses Amazon Textract to extract text from the S3 document |
| Confidence Evaluation | Determines the minimum confidence score across extracted text lines |
| Empty Text Validation | Flags documents that contain no extracted text |
| Input Size Validation | Prevents oversized text from being submitted to the synchronous PII inspection operation |
| PII Detection | Identifies supported categories of potentially sensitive information |
| JSON Generation | Creates a structured record containing processing and validation results |
| Output Routing | Stores the record in the processed or quarantine prefix |

### Understanding the Validation Rules

The application flags a document for manual review if any of the following conditions occur:

- No text is extracted from the document.
- The minimum extraction confidence is below 90%.
- The extracted text exceeds the configured PII inspection size limit.
- Amazon Comprehend detects one or more supported PII entities.

The minimum extraction confidence threshold of 90% is an illustrative application-level validation rule rather than a universal AWS requirement.

The application checks text size in UTF-8 bytes rather than character count because characters can occupy different numbers of bytes.

The application flags any supported PII entity returned by Amazon Comprehend for manual review.

### Understanding Approved and Quarantine Routing

Documents that pass all validation rules produce JSON records containing the extracted document text in the `processed/` prefix.

Documents that fail validation produce metadata-only reports in the `quarantine/` prefix. Their extracted text is not copied into the quarantine report.

The original document remains in the protected `raw/` prefix for authorized review.

This implementation provides logical quarantine routing. It does not physically move the original document or enforce a separate quarantine access policy.

If an AWS service request fails, the processing application reports the error and terminates rather than generating a new approval for an unvalidated document.

This simplified lab is designed for a fresh set of input and output objects. Reprocessing modified documents may leave previous approval or quarantine records in place. Production implementations must prevent outdated results from being treated as current validation decisions.

## Step 4: Execute the Processing Application

Ensure that the Python virtual environment is active and the AWS_PROFILE environment variable references the authorized lab profile.

Execute:

```bash
python process_document.py
```

Enter the MFA code if prompted.

The application processes both sample documents and generates a separate JSON result for each document.

### Expected Output

An illustrative output is shown below:

```text
Document: raw/sample.png
Processing status: APPROVED
Minimum confidence: 98.72%
PII types: []
Validation errors: []
Output: processed/sample.json

Document: raw/sample_pii.png
Processing status: REVIEW
Minimum confidence: 97.85%
PII types: ['EMAIL']
Validation errors: ['Potential PII detected']
Output: quarantine/sample_pii.json
```

Actual confidence scores and detected PII entities may vary between executions.

### 4.1 Verify the Approved Document

Download the approved processing result:

```bash
aws s3 cp s3://YOUR-BUCKET/processed/sample.json processed_sample.json --region us-east-1 --profile genai-lab
```

Open `processed_sample.json`.

An illustrative approved JSON record is shown below:

```json
{
  "source": "raw/sample.png",
  "minimum_confidence": 98.72,
  "pii_types": [],
  "validation_errors": [],
  "status": "APPROVED",
  "text": "Equipment Request Policy\nDepartment: Information Technology\nEmployees must submit equipment\nrequests through the approved portal."
}
```

The approved JSON record contains source metadata, extraction confidence, validation results, and extracted document text.

### 4.2 Verify the Quarantined Document

Download the quarantine report:

```bash
aws s3 cp s3://YOUR-BUCKET/quarantine/sample_pii.json quarantine_sample_pii.json --region us-east-1 --profile genai-lab
```

Open `quarantine_sample_pii.json`.

An illustrative quarantine JSON record is shown below:

```json
{
  "source": "raw/sample_pii.png",
  "minimum_confidence": 97.85,
  "pii_types": [
    "EMAIL"
  ],
  "validation_errors": [
    "Potential PII detected"
  ],
  "status": "REVIEW"
}
```

The quarantine report identifies the detected PII category without including the extracted document text or the detected email address.

If the actual output location differs from the expected location, inspect the validation errors and use the output key displayed by the application to retrieve the corresponding record.

## Step 5: Evaluate the Results

The following table summarizes the expected processing results.

| Validation Metric | Sample Document | Sample PII Document |
|---|---|---|
| Text Extraction | Successful | Successful |
| Minimum Confidence Threshold | 90% | 90% |
| Detected PII | None expected | EMAIL expected |
| Expected Processing Status | APPROVED | REVIEW |
| Expected Output Prefix | processed/ | quarantine/ |
| Extracted Text Included | Yes | No |
| Original Document Retained | Yes | Yes |

The results demonstrate how document extraction, confidence evaluation, and PII inspection can help prevent unsuitable content from entering downstream generative AI workflows.

An approved processing status indicates that the document passed the defined validation rules. It does not guarantee that the document contains no sensitive information.

OCR confidence and automated PII detection are probabilistic and may produce false positives or false negatives.

Production applications should implement additional security controls and human review based on the sensitivity of the information being processed.

## Step 6: Extend the Experiment

Modify the sample documents or application configuration to explore additional processing scenarios.

| Experiment | Expected Behavior |
|---|---|
| Blank Document | Flag the document because extracted text is empty |
| Low-Quality Image | Flag the document if extraction confidence falls below the threshold |
| Document Containing an Email Address | Route the report to quarantine if an EMAIL entity is detected |
| Document Containing a Fictional Phone Number | Route the report to quarantine if a PHONE entity is detected |
| Higher Confidence Threshold | Apply a stricter document quality requirement |
| Oversized Extracted Text | Flag documents exceeding the configured inspection limit |

Use fictional information for all experiments.

Automated detection results may differ depending on image quality, document content, and service behavior.

When repeating experiments with modified documents, use unique input and output identifiers or remove the previous processing results before rerunning the application.

## Success Criteria

The lab is successful when:

- [ ] Both sample documents are successfully uploaded to Amazon S3.
- [ ] Amazon Textract extracts text from both documents.
- [ ] Minimum extraction confidence is calculated.
- [ ] Amazon Comprehend evaluates the extracted text for supported PII entities.
- [ ] The clean document produces an approved JSON record.
- [ ] The document containing the fictional email address produces a quarantine report.
- [ ] The quarantine report excludes extracted document text.
- [ ] Both output records are successfully stored in Amazon S3.
- [ ] The learner understands the limitations of automated document validation.

## Troubleshooting

| Error | Recommended Action |
|---|---|
| AccessDeniedException | Verify that GenAILabDocumentProcessingPolicy is attached to GenAILabRole and that the required permissions are present. |
| InvalidS3ObjectException | Verify the S3 bucket name, object key, Region, and s3:GetObject permissions. |
| UnsupportedDocumentException | Verify that the input document is a supported PNG or JPEG image for this exercise. |
| BadDocumentException | Verify that the document is readable and not corrupted. |
| DocumentTooLargeException | Reduce the input document size. |
| TextSizeLimitExceededException | Reduce extracted text size or implement compliant document chunking before PII detection. |
| ThrottlingException | Reduce request frequency and implement bounded retries. |
| NoSuchBucket | Verify the configured S3 bucket name. |
| NoSuchKey | Verify that the input or output object exists at the specified key. |
| ProfileNotFound | Verify that the genai-lab AWS CLI profile exists. |
| ModuleNotFoundError | Install Boto3 and Pillow in the active Python environment. |
| ExpiredTokenException | Refresh temporary credentials or sign in again. |
| EndpointConnectionError | Verify network connectivity and AWS Region configuration. |

If permissions have recently been updated, allow a short time for IAM changes to propagate.

Verify the policy attachment using the Entities attached tab and confirm that the intended policy version is active.

## Production Enhancements

This exercise demonstrates a simplified, locally executed document processing workflow.

A production implementation could use Amazon S3 events, AWS Lambda, Amazon SQS, and AWS Step Functions to automate document ingestion and processing.

Additional enhancements include:

1. Idempotent processing to prevent duplicate results.
2. Document version tracking and unique output identifiers.
3. File format and size validation.
4. Asynchronous text extraction for larger or multi-page documents.
5. Configurable PII detection confidence thresholds.
6. Redaction or restricted quarantine storage.
7. Bounded retries and failure-handling workflows.
8. Monitoring through Amazon CloudWatch.
9. Human review for sensitive or low-confidence documents.
10. Separate access controls for raw, processed, and quarantine data.
11. Encryption and data retention controls appropriate to document sensitivity.
12. Audit trails for document processing and approval decisions.
13. Language detection and language-specific inspection.
14. Prevention of stale approval records when modified documents are reprocessed.

Production implementations should ensure that downstream generative AI applications cannot directly access unapproved raw or quarantined documents unless explicitly authorized.

## Cleanup

Delete the sample input documents and generated output records after completing the exercise.

Replace `YOUR-BUCKET` with your actual S3 bucket name.

```bash
aws s3 rm s3://YOUR-BUCKET/raw/sample.png --region us-east-1 --profile genai-lab

aws s3 rm s3://YOUR-BUCKET/raw/sample_pii.png --region us-east-1 --profile genai-lab

aws s3 rm s3://YOUR-BUCKET/processed/sample.json --region us-east-1 --profile genai-lab

aws s3 rm s3://YOUR-BUCKET/quarantine/sample_pii.json --region us-east-1 --profile genai-lab
```

If either document was routed to a different output prefix, also delete the corresponding generated JSON object.

Using an authorized administrative identity:

1. Open the Amazon S3 console.
2. Inspect the lab bucket and verify that it contains no remaining required objects.
3. Delete the bucket if it was created exclusively for this exercise and is not required by subsequent labs.
4. Detach `GenAILabDocumentProcessingPolicy` from `GenAILabRole` if its permissions are no longer required.
5. Delete the temporary policy if it is no longer used.

Retain the shared `GenAILabRole` and `GenAILabPolicy` for subsequent exercises.

Optionally, delete the locally generated sample images and downloaded JSON records when they are no longer needed.

Review AWS charges and deactivate the Python virtual environment:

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

After completing this lab, learners should be able to build a document processing pipeline that extracts text, evaluates extraction confidence, identifies supported PII categories, and separates approved processing results from documents requiring manual review.

These capabilities provide a foundation for developing secure document ingestion workflows for retrieval-augmented generation systems, knowledge bases, enterprise search applications, and other generative AI solutions.

## AWS Documentation

- [Amazon S3 User Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [Amazon Textract Developer Guide](https://docs.aws.amazon.com/textract/latest/dg/what-is.html)
- [Amazon Textract DetectDocumentText API](https://docs.aws.amazon.com/textract/latest/dg/API_DetectDocumentText.html)
- [Amazon Comprehend Developer Guide](https://docs.aws.amazon.com/comprehend/latest/dg/what-is.html)
- [Amazon Comprehend DetectPiiEntities API](https://docs.aws.amazon.com/comprehend/latest/APIReference/API_DetectPiiEntities.html)
- [Amazon S3 Pricing](https://aws.amazon.com/s3/pricing/)
- [Amazon Textract Pricing](https://aws.amazon.com/textract/pricing/)
- [Amazon Comprehend Pricing](https://aws.amazon.com/comprehend/pricing/)
- [Boto3 Documentation](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html)

## Copyright

Copyright © 2026 KnoDAX. All rights reserved.

This hands-on lab is companion educational material for the book **Mastering AWS Certified Generative AI Developer – Professional (AIP-C01)** by SK Singh.

AWS services, interfaces, service quotas, capabilities, and pricing may change over time. Readers should consult the official AWS documentation for the latest information.

This publication is independent and is not affiliated with or endorsed by Amazon Web Services.
