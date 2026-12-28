# Lab 6.16: Building an Enterprise RAG Application

**Book:** Mastering AWS Certified Generative AI Developer – Professional (AIP-C01)  
**Author:** SK Singh  
**Publisher:** KnoDAX

## Overview

This hands-on lab demonstrates how to create an Amazon Bedrock knowledge base using enterprise policy documents stored in Amazon S3.

The application uses Amazon Titan Text Embeddings V2, Amazon S3 Vectors, and Amazon Nova Lite to retrieve relevant information and generate grounded responses with source references.

Learners implement an end-to-end retrieval-augmented generation (RAG) workflow that demonstrates document ingestion, semantic retrieval, context augmentation, response generation, and source attribution.

## Learning Objectives

By completing this lab, you will learn how to:

- Prepare and upload enterprise knowledge documents.
- Configure an Amazon Bedrock knowledge base.
- Configure document parsing and chunking.
- Generate and store document embeddings using Amazon S3 Vectors.
- Synchronize the knowledge base with its data source.
- Retrieve relevant document chunks.
- Generate grounded responses using Amazon Nova Lite.
- Extract source references from generated responses.
- Evaluate response accuracy, groundedness, and source attribution.
- Evaluate application behavior when supporting information is unavailable.

## Prerequisites

- An active AWS sandbox account.
- Python 3.10 or later.
- AWS CLI v2.
- Completion of the one-time AWS hands-on lab environment setup described in the book.
- A configured `genai-lab` AWS CLI profile.
- Updated Boto3 library.
- Appropriate IAM permissions for Amazon Bedrock, Amazon S3, and Amazon S3 Vectors.
- Access to Amazon Titan Text Embeddings V2 and Amazon Nova Lite.
- Internet connectivity to AWS service endpoints.

**Estimated completion time:** 30–45 minutes.

**Cost consideration:** Document ingestion, embedding generation, vector storage, retrieval, and model inference may incur AWS charges.

All AWS resources and service requests in this exercise use the US East (N. Virginia) Region (`us-east-1`).

## Lab Environment

| Component | Configuration |
|---|---|
| Knowledge Management | Amazon Bedrock Knowledge Bases |
| Knowledge Base Name | enterprise-policy-kb |
| Document Storage | Amazon S3 |
| Embedding Model | Amazon Titan Text Embeddings V2 |
| Embedding Model ID | amazon.titan-embed-text-v2:0 |
| Generation Model | Amazon Nova Lite |
| Generation Model ID | amazon.nova-lite-v1:0 |
| Vector Store | Amazon S3 Vectors |
| Embedding Dimensions | 1,024 |
| Vector Data Type | Float32 |
| Distance Metric | Cosine |
| Chunking Strategy | Fixed-size chunking |
| Maximum Tokens per Chunk | 300 |
| Chunk Overlap | 10% |
| Retrieval Results | Up to 2 |
| AWS Region | us-east-1 |
| Programming Language | Python |
| SDK | Boto3 |
| API | RetrieveAndGenerate |
| Application IAM Role | GenAILabRole |
| Application IAM Policy | GenAILabRAGPolicy |
| AWS CLI Profile | genai-lab |

## Lab Architecture

```mermaid
flowchart TD
    subgraph Ingestion[Document Ingestion]
        A[Enterprise Policy Documents]
        B[Amazon S3 Source Bucket]
        C[Amazon Bedrock Knowledge Base]
        D[Document Parsing and Chunking]
        E[Amazon Titan Text Embeddings V2]
        F[Amazon S3 Vectors]

        A --> B
        B --> C
        C --> D
        D --> E
        E --> F
    end

    subgraph Retrieval[Retrieval and Generation]
        G[Python RAG Application]
        H[User Question]
        I[Query Embedding]
        J[Semantic Retrieval]
        K[Retrieved Document Context]
        L[Amazon Nova Lite]
        M[Generated Answer and Source References]

        G --> H
        H --> I
        I --> J
        J --> K
        K --> L
        H --> L
        L --> M
        M --> G
    end

    F --> J
    E -.-> I
```

The document ingestion workflow reads enterprise policy documents from Amazon S3, parses their content, divides the documents into chunks, and generates embeddings using Amazon Titan Text Embeddings V2.

The generated embeddings and associated metadata are stored in Amazon S3 Vectors.

When a user submits a question, Amazon Bedrock retrieves relevant document chunks and supplies the retrieved context to Amazon Nova Lite. The generation model produces a response, and the API returns available source references.

The application is also evaluated for its ability to indicate when supporting information is unavailable rather than generating unsupported answers.

## Step 1: Prepare Knowledge Documents

### 1.1 Create the Remote Access Policy Document

Create a local text file named:

```text
remote-access.txt
```

Add the following content:

```text
Enterprise Remote Access Policy

Employees must use multifactor authentication
and company-approved devices when accessing
enterprise systems remotely.
```

### 1.2 Create the Employee Leave Policy Document

Create another text file named:

```text
leave-policy.txt
```

Add the following content:

```text
Employee Leave Policy

Full-time employees receive 20 days of
annual paid leave.

Leave requests require manager approval.
```

These documents contain fictional enterprise policies for demonstration purposes.

### 1.3 Create an Amazon S3 Source Bucket

Using an authorized administrative identity:

1. Sign in to the AWS Management Console.
2. Open the Amazon S3 console.
3. Select Create bucket.
4. Select General purpose as the bucket type.
5. Enter a globally unique bucket name, such as:

```text
genai-rag-documents-123456789012
```

Replace `123456789012` with your AWS account ID. If the bucket name is unavailable, append a unique suffix.

6. Select the US East (N. Virginia) Region (`us-east-1`).
7. Keep Object Ownership set to Bucket owner enforced.
8. Keep Block all public access enabled.
9. Leave bucket versioning disabled for this temporary lab bucket.
10. Select server-side encryption with Amazon S3 managed keys (SSE-S3).
11. Create the bucket.

### 1.4 Upload the Knowledge Documents

Using the Amazon S3 console:

1. Open the newly created bucket.
2. Create a folder named `policies`.
3. Open the policies folder.
4. Upload `remote-access.txt` and `leave-policy.txt`.

Alternatively, use the following AWS CLI commands if your active AWS identity has permission to upload objects to the bucket.

Replace `YOUR-BUCKET` with your actual bucket name.

```bash
aws s3 cp remote-access.txt s3://YOUR-BUCKET/policies/remote-access.txt --region us-east-1

aws s3 cp leave-policy.txt s3://YOUR-BUCKET/policies/leave-policy.txt --region us-east-1
```

The existing restricted `genai-lab` profile may not have upload permissions for this new bucket. Use an authorized administrative or provisioning identity for resource creation and document uploads.

If necessary, explicitly specify the authorized AWS CLI profile using `--profile`.

The resulting S3 object structure should be:

```text
YOUR-BUCKET/
└── policies/
    ├── remote-access.txt
    └── leave-policy.txt
```

## Step 2: Create and Synchronize the Knowledge Base

### 2.1 Understand the IAM Role Configuration

This lab uses two distinct IAM roles.

| IAM Role | Purpose |
|---|---|
| GenAILabRole | Allows the learner's Python application to query the knowledge base and generate responses |
| Bedrock Knowledge Base Service Role | Allows Amazon Bedrock to read source documents, generate embeddings, and access the vector index |

The knowledge base service role is assumed by Amazon Bedrock, whereas `GenAILabRole` is assumed by the learner through the configured AWS CLI profile.

**Important:** Do not use `GenAILabRole` as the Bedrock knowledge base service role.

### 2.2 Create the Amazon Bedrock Knowledge Base

Using an authorized administrative identity:

1. Open the Amazon Bedrock console.
2. Select the US East (N. Virginia) Region (`us-east-1`).
3. Navigate to Knowledge Bases.
4. Select Create.
5. Select Knowledge Base with vector store.
6. Enter the following knowledge base name:

```text
enterprise-policy-kb
```

7. Under IAM permissions, select Create and use a new service role.
8. Enter a service role name if requested, or retain the automatically generated name.
9. Select Amazon S3 as the data source type.
10. Select Next.

**Important:** Select the knowledge base option that uses a configurable vector store. Do not select the fully managed knowledge base type for this exercise because the lab requires the RetrieveAndGenerate API.

### 2.3 Configure the Amazon S3 Data Source

Configure the following settings:

| Setting | Value |
|---|---|
| Data Source Name | enterprise-policy-documents |
| Data Source Type | Amazon S3 |
| Data Source URI | s3://YOUR-BUCKET/policies/ |
| Parsing Strategy | Default parser |
| Chunking Strategy | Fixed-size chunking |
| Maximum Tokens per Chunk | 300 |
| Chunk Overlap | 10% |
| Data Deletion Policy | Delete |

Replace `YOUR-BUCKET` with the actual source bucket name.

Select Next.

Fixed-size chunking divides source documents into text segments of a configured maximum token length.

Chunk overlap helps preserve context between adjacent chunks by including some content from the preceding chunk.

### 2.4 Configure the Embedding Model

Select the following embedding model and configuration:

| Setting | Value |
|---|---|
| Embedding Model | Amazon Titan Text Embeddings V2 |
| Model Identifier | amazon.titan-embed-text-v2:0 |
| Embedding Dimensions | 1,024 |
| Embedding Data Type | Floating-point (Float32) |

The embedding model converts source document chunks and retrieval queries into numerical vector representations.

### 2.5 Configure Amazon S3 Vectors

Under the vector store configuration:

1. Select Quick create a new vector store.
2. Select Amazon S3 Vectors, which may be displayed as S3 vector bucket.
3. Leave the optional AWS KMS key configuration unchecked for this exercise.
4. Select Next.
5. Review the knowledge base configuration.
6. Select Create knowledge base.

Amazon Bedrock creates a dedicated vector bucket and vector index with the appropriate configuration.

The expected logical configuration is:

| Setting | Value |
|---|---|
| Vector Store | Amazon S3 Vectors |
| Vector Bucket | Automatically created |
| Vector Index | Automatically created |
| Vector Dimensions | 1,024 |
| Vector Data Type | Float32 |
| Distance Metric | Cosine |

If creating the vector store manually instead, create a dedicated vector index with the same embedding dimensions and configure the following non-filterable metadata keys:

```text
AMAZON_BEDROCK_TEXT
AMAZON_BEDROCK_METADATA
```

These metadata keys are used by Amazon Bedrock Knowledge Bases to store document content and associated metadata.

**Important:** Do not reuse the semantic search index from Chapter 5 because that index uses 256-dimensional embeddings and a different metadata configuration.

### 2.6 Verify the Knowledge Base Service Role

After the knowledge base is created, identify the associated service role from the knowledge base details page.

Navigate to IAM, Roles, and open the knowledge base service role.

Verify that its permissions policies authorize the following operations:

| IAM Permission | Purpose |
|---|---|
| s3:ListBucket | Discover source documents |
| s3:GetObject | Read source documents |
| bedrock:InvokeModel | Generate Titan text embeddings |
| s3vectors:GetIndex | Retrieve vector index configuration |
| s3vectors:PutVectors | Store generated embeddings |
| s3vectors:GetVectors | Retrieve stored vectors and metadata |
| s3vectors:QueryVectors | Perform vector similarity searches |
| s3vectors:DeleteVectors | Delete obsolete vectors during synchronization and cleanup |

For embedding model invocation, verify that the role has permission to access both the Titan embedding model and the account's default Bedrock project.

The following example IAM statement illustrates the required embedding model permissions:

```json
{
  "Effect": "Allow",
  "Action": "bedrock:InvokeModel",
  "Resource": [
    "arn:aws:bedrock:us-east-1::foundation-model/amazon.titan-embed-text-v2:0",
    "arn:aws:bedrock:us-east-1:123456789012:project/default"
  ]
}
```

Replace `123456789012` with your AWS account ID.

If either resource permission is missing, ask your AWS administrator to update the appropriate service role permissions policy.

Preserve the other permissions created by the knowledge base setup process.

The service role's trust relationship must allow the Amazon Bedrock service principal, `bedrock.amazonaws.com`, to assume the role.

### 2.7 Synchronize the Knowledge Base

1. Open `enterprise-policy-kb` in the Amazon Bedrock console.
2. Navigate to the Data sources section.
3. Select `enterprise-policy-documents`.
4. Select Sync.
5. Wait until the ingestion job completes successfully.
6. Review the ingestion job details.
7. Verify that both source documents were processed without failures.

During synchronization, Amazon Bedrock performs the following operations:

1. Reads the source documents from Amazon S3.
2. Parses the document content.
3. Divides the documents into chunks.
4. Generates embeddings using Amazon Titan Text Embeddings V2.
5. Stores embeddings and metadata in Amazon S3 Vectors.

### 2.8 Record Resource Identifiers

Record the following resource identifiers for subsequent use:

| Resource | Value |
|---|---|
| Knowledge Base Name | enterprise-policy-kb |
| Knowledge Base ID | Copy from the knowledge base details page |
| Data Source Name | enterprise-policy-documents |
| Data Source ID | Copy from the data source details page |
| Source Bucket | Your general-purpose S3 bucket |
| Vector Bucket | Automatically created vector bucket |
| Vector Index | Automatically created vector index |
| Service Role | Automatically created Bedrock service role |

Do not proceed until the knowledge base is available and data source synchronization has completed successfully.

## Step 3: Configure Application Permissions

### 3.1 Create the Application IAM Policy

The existing `GenAILabRole` requires additional permissions to query the knowledge base and generate responses.

Using an authorized administrative identity:

1. Open the IAM console.
2. Navigate to Policies.
3. Select Create policy.
4. Open the JSON editor.
5. Enter the following permissions policy.

Replace `123456789012` with your AWS account ID and `YOUR-KB-ID` with your actual knowledge base identifier.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowKnowledgeBaseAccess",
      "Effect": "Allow",
      "Action": [
        "bedrock:GetKnowledgeBase",
        "bedrock:Retrieve"
      ],
      "Resource": "arn:aws:bedrock:us-east-1:123456789012:knowledge-base/YOUR-KB-ID"
    },
    {
      "Sid": "AllowRetrieveAndGenerate",
      "Effect": "Allow",
      "Action": "bedrock:RetrieveAndGenerate",
      "Resource": "*",
      "Condition": {
        "StringEquals": {
          "aws:RequestedRegion": "us-east-1"
        }
      }
    },
    {
      "Sid": "AllowNovaLiteGeneration",
      "Effect": "Allow",
      "Action": "bedrock:InvokeModel",
      "Resource": [
        "arn:aws:bedrock:us-east-1::foundation-model/amazon.nova-lite-v1:0",
        "arn:aws:bedrock:us-east-1:123456789012:project/default"
      ]
    }
  ]
}
```

6. Enter the following policy name:

```text
GenAILabRAGPolicy
```

7. Create the policy.
8. Navigate to IAM, Roles, GenAILabRole, and Permissions.
9. Select Add permissions and Attach policies.
10. Search for and select `GenAILabRAGPolicy`.
11. Attach the policy to `GenAILabRole`.
12. Navigate back to the policy.
13. Select the Entities attached tab.
14. Verify that `GenAILabRole` appears as an attached entity of type Role.
15. Verify that the intended policy version is marked as Default.

The `bedrock:RetrieveAndGenerate` action uses a wildcard resource because it does not support resource-level permissions in this policy configuration.

The policy separately scopes direct knowledge base access to the selected knowledge base and grants generation model invocation permissions for Amazon Nova Lite and the default Bedrock project.

The wildcard permission should not be interpreted as restricting RetrieveAndGenerate access to only this knowledge base. Production applications must implement appropriate authorization and isolation controls.

Do not remove existing shared policies required by other labs.

### 3.2 Configure the Active AWS Profile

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

### 3.3 Verify Knowledge Base Access

Replace `YOUR-KB-ID` with the actual knowledge base ID.

```bash
aws bedrock-agent get-knowledge-base --knowledge-base-id YOUR-KB-ID --region us-east-1 --profile genai-lab
```

Verify that the knowledge base configuration is returned and that its status is `ACTIVE`.

### 3.4 Verify Knowledge Base Retrieval

Execute the following command:

```bash
aws bedrock-agent-runtime retrieve --knowledge-base-id YOUR-KB-ID --retrieval-query "text=What controls are required for remote access?" --region us-east-1 --profile genai-lab
```

The command should return relevant document chunks, retrieval scores, and source locations.

This test verifies knowledge base retrieval independently of response generation.

Retrieval may incur AWS charges.

### 3.5 Prepare the Python Environment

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

Use temporary AWS credentials or an approved credential provider. Do not embed AWS credentials in the application or commit them to GitHub.

## Step 4: Create the Enterprise RAG Application

Create a Python file named:

```text
enterprise_rag.py
```

Replace `YOUR-KB-ID` with the actual knowledge base identifier obtained from the Amazon Bedrock console.

```python
import boto3
from botocore.exceptions import BotoCoreError, ClientError

REGION = "us-east-1"
KNOWLEDGE_BASE_ID = "YOUR-KB-ID"

MODEL_ARN = (
    "arn:aws:bedrock:us-east-1::"
    "foundation-model/amazon.nova-lite-v1:0"
)

questions = [
    "What controls are required for remote access?",
    "How many days of annual paid leave do "
    "full-time employees receive?",
    "Who must approve employee leave requests?",
    "What is the company travel reimbursement policy?"
]


def ask_question(question):

    response = client.retrieve_and_generate(
        input={
            "text": question
        },
        retrieveAndGenerateConfiguration={
            "type": "KNOWLEDGE_BASE",
            "knowledgeBaseConfiguration": {
                "knowledgeBaseId": KNOWLEDGE_BASE_ID,
                "modelArn": MODEL_ARN,
                "retrievalConfiguration": {
                    "vectorSearchConfiguration": {
                        "numberOfResults": 2
                    }
                },
                "generationConfiguration": {
                    "inferenceConfig": {
                        "textInferenceConfig": {
                            "maxTokens": 256,
                            "temperature": 0.1
                        }
                    }
                }
            }
        }
    )

    print("\nQuestion:", question)

    print("\nAnswer:")
    print(response["output"]["text"])

    sources = set()

    for citation in response.get("citations", []):
        for reference in citation.get(
            "retrievedReferences", []
        ):

            location = reference.get(
                "location", {}
            )
            s3_location = location.get(
                "s3Location", {}
            )

            uri = s3_location.get("uri")
            if uri:
                sources.add(uri)

    print("\nSources:")

    if sources:
        for source in sorted(sources):
            print(source)
    else:
        print("No source references returned.")

    return response


try:
    client = boto3.client(
        "bedrock-agent-runtime",
        region_name=REGION
    )

    for question in questions:
        ask_question(question)

except (ClientError, BotoCoreError) as error:
    print("AWS error:", error)
    raise SystemExit(1)
```

### Understanding the Application

The application uses the Amazon Bedrock RetrieveAndGenerate API to perform an integrated RAG workflow.

| Operation | Description |
|---|---|
| Query Submission | Sends the user's natural language question |
| Query Embedding | Converts the question into a vector representation |
| Semantic Retrieval | Retrieves relevant document chunks from the vector store |
| Context Augmentation | Supplies retrieved information to the generation model |
| Response Generation | Uses Amazon Nova Lite to generate a natural language response |
| Source Attribution | Returns available citations identifying source documents |

The application extracts S3 source URIs from the returned citations and removes duplicate source references.

Each question is submitted independently without reusing a session ID. This makes it easier to evaluate retrieval and response generation without introducing conversational context from earlier questions.

### Retrieval and Generation Configuration

| Parameter | Value |
|---|---|
| Embedding Model | Amazon Titan Text Embeddings V2 |
| Generation Model | Amazon Nova Lite |
| Vector Store | Amazon S3 Vectors |
| Number of Retrieval Results | Up to 2 |
| Maximum Output Tokens | 256 |
| Temperature | 0.1 |
| Source Data | Amazon S3 |

The low temperature setting is intended to reduce generation randomness. It does not guarantee factual accuracy or prevent hallucinations.

## Step 5: Execute the Enterprise RAG Application

Ensure that the Python virtual environment is active and the AWS_PROFILE environment variable references the authorized lab profile.

Execute the application:

```bash
python enterprise_rag.py
```

Enter the MFA code if prompted.

The application submits four independent questions to the knowledge base and displays generated answers and source references.

### Sample Output

An illustrative output is shown below:

```text
Question: What controls are required for remote access?

Answer:
Employees must use multifactor authentication
and company-approved devices when accessing
enterprise systems remotely.

Sources:
s3://YOUR-BUCKET/policies/remote-access.txt


Question: How many days of annual paid leave do
full-time employees receive?

Answer:
Full-time employees receive 20 days of
annual paid leave.

Sources:
s3://YOUR-BUCKET/policies/leave-policy.txt


Question: Who must approve employee leave requests?

Answer:
Employee leave requests require manager approval.

Sources:
s3://YOUR-BUCKET/policies/leave-policy.txt


Question: What is the company travel reimbursement
policy?

Answer:
The available policy documents do not provide
information about the company's travel
reimbursement policy.

Sources:
No source references returned.
```

Actual generated responses, citation formatting, and source references may vary between executions.

## Step 6: Evaluate Response Quality

### 6.1 Compare Generated Responses with Expected Answers

Evaluate the generated responses using the following expected results.

| Test Question | Expected Answer | Expected Source |
|---|---|---|
| What controls are required for remote access? | MFA and company-approved devices | remote-access.txt |
| How many days of annual paid leave do full-time employees receive? | 20 days | leave-policy.txt |
| Who must approve employee leave requests? | Manager approval | leave-policy.txt |
| What is the company travel reimbursement policy? | Information unavailable | No supporting document |

The fourth question evaluates how the RAG application behaves when the knowledge base does not contain the requested information.

A well-grounded application should indicate that supporting information is unavailable rather than inventing a policy.

This behavior is an evaluation objective, not a guaranteed property of the generation model.

If the model generates an unsupported answer or cites unrelated documents, record the result as a grounding or source attribution failure.

### 6.2 Evaluate Retrieval and Grounding

Use the following evaluation criteria:

| Evaluation Metric | Description |
|---|---|
| Retrieval Relevance | Whether retrieved document chunks are relevant to the question |
| Answer Accuracy | Whether the generated response matches the source documents |
| Groundedness | Whether generated claims are supported by retrieved evidence |
| Source Attribution | Whether citations identify the appropriate source documents |
| Abstention Behavior | Whether the model appropriately indicates insufficient information |
| Response Completeness | Whether the answer includes all relevant policy requirements |

### 6.3 Calculate Answer Accuracy

For the three questions with supporting source documents, manually compare each generated answer against its expected answer.

```text
Answer Accuracy (%) =
    (Number of Correct Supported Answers
    / Total Supported Questions) × 100
```

For example, if the application correctly answers all three supported questions:

```text
Answer Accuracy = (3 / 3) × 100
                = 100%
```

Evaluate the unsupported question separately to determine whether the application appropriately abstains from answering.

This distinction prevents answer accuracy from obscuring unsupported response generation.

### 6.4 Evaluate Source Attribution

Review the returned S3 source references for each supported answer.

A citation is appropriate when the cited document contains evidence supporting the generated answer.

Source references improve traceability but do not independently guarantee that every generated claim is supported.

The application displays deduplicated source URIs for simplicity. A production application may also inspect citation spans and retrieved document content to evaluate the relationship between specific generated claims and supporting evidence.

## Step 7: Extend the Experiment

### 7.1 Experiment with Retrieval Configuration

Modify the `numberOfResults` parameter in the Python application.

For example:

```python
"vectorSearchConfiguration": {
    "numberOfResults": 1
}
```

Execute the application again and compare the results with the original configuration.

Repeat the experiment using:

```python
"vectorSearchConfiguration": {
    "numberOfResults": 4
}
```

Compare:

- Retrieved document relevance.
- Answer completeness.
- Source attribution.
- Potential inclusion of irrelevant context.
- Response latency.

The number of available document chunks may be smaller than the requested number of retrieval results.

### 7.2 Add a New Knowledge Document

Create a new text file named:

```text
travel-policy.txt
```

Add the following fictional policy:

```text
Enterprise Travel Reimbursement Policy

Employees must obtain manager approval
before booking business travel.

Approved travel expenses must be submitted
within 30 days of completing the trip.
```

Upload the document to the existing Amazon S3 policies prefix using the console or an authorized AWS CLI profile.

The resulting object structure should be:

```text
YOUR-BUCKET/
└── policies/
    ├── remote-access.txt
    ├── leave-policy.txt
    └── travel-policy.txt
```

Open the Amazon Bedrock knowledge base and synchronize its data source again.

Wait until the ingestion job completes successfully.

Execute the Python application:

```bash
python enterprise_rag.py
```

The previously unsupported travel reimbursement question now has a relevant source document.

An expected grounded response is:

```text
Employees must obtain manager approval before
booking business travel and submit approved
travel expenses within 30 days of completing
the trip.
```

The expected source is:

```text
s3://YOUR-BUCKET/policies/travel-policy.txt
```

This experiment demonstrates how knowledge base synchronization makes newly added enterprise information available to the RAG application without retraining the foundation model.

## Success Criteria

The lab is successful when:

- [ ] Both initial knowledge documents are successfully uploaded to Amazon S3.
- [ ] The knowledge base is created and synchronized successfully.
- [ ] Amazon Titan Text Embeddings V2 generates document embeddings.
- [ ] Document embeddings are stored in Amazon S3 Vectors.
- [ ] The knowledge base retrieves relevant document chunks.
- [ ] Amazon Nova Lite generates responses without errors.
- [ ] Supported answers include relevant source references.
- [ ] Generated answers are compared against the source documents.
- [ ] The application is evaluated for unsupported questions and potential hallucinations.

## Troubleshooting

| Error or Issue | Recommended Action |
|---|---|
| AccessDeniedException during retrieval | Verify that GenAILabRAGPolicy is attached to GenAILabRole and includes bedrock:Retrieve. |
| AccessDeniedException during response generation | Verify bedrock:RetrieveAndGenerate, generation model, and default project permissions. |
| Knowledge Base Creation Failure | Verify the service role trust relationship and associated permissions. |
| Data Source Synchronization Failure | Verify S3 read, embedding model, and S3 Vectors permissions on the knowledge base service role. |
| ValidationException | Verify knowledge base ID, model ARN, AWS Region, and retrieval configuration. |
| Unsupported Knowledge Base Type | Verify that the knowledge base was created using the Knowledge Base with vector store option. |
| Embedding Dimension Mismatch | Verify that vector index dimensions match the embedding model configuration. |
| ResourceNotFoundException | Verify that the knowledge base exists in us-east-1. |
| Empty Retrieval Results | Verify successful ingestion and the presence of relevant source documents. |
| Missing Citations | Verify that relevant documents were retrieved and that the generation configuration supports citation output. |
| Unsupported Generated Answer | Inspect retrieved evidence and evaluate grounding instructions, retrieval configuration, and generation behavior. |
| Outdated Policy Information | Verify that the latest source documents have been uploaded and that synchronization completed successfully. |
| ThrottlingException | Reduce request frequency and implement bounded retries. |
| ProfileNotFound | Verify that the genai-lab AWS CLI profile exists. |
| ExpiredTokenException | Refresh temporary credentials or sign in again. |
| ModuleNotFoundError | Install Boto3 in the active Python environment. |

If IAM permissions have recently been updated, allow a short time for changes to propagate.

Verify the policy attachment using the Entities attached tab and confirm that the intended policy version is active.

## Production Enhancements

This exercise demonstrates a simplified enterprise RAG application using Amazon Bedrock Knowledge Bases.

A production enterprise RAG solution may include:

1. Automated document ingestion and synchronization.
2. Document version tracking and deletion management.
3. Advanced chunking strategies.
4. Metadata-based retrieval filtering.
5. Retrieval reranking.
6. Prompt customization and response grounding instructions.
7. PII detection and sensitive data protection.
8. Document-level authorization and tenant isolation.
9. Amazon Bedrock Guardrails.
10. Retrieval, quality, latency, and cost monitoring.
11. Human review for high-risk responses.
12. Automated RAG evaluation using representative question-and-answer datasets.
13. Protection against malicious instructions embedded in retrieved documents.
14. Citation-level evidence verification.
15. Configurable abstention behavior when supporting information is unavailable.
16. Continuous evaluation following document, model, and retrieval configuration changes.

Source citations improve traceability but do not independently guarantee factual correctness.

Generated responses should be evaluated against retrieved evidence before being used in sensitive or business-critical workflows.

## Cleanup

Using an authorized administrative identity:

1. Open the Amazon Bedrock console.
2. Navigate to Knowledge Bases.
3. Select `enterprise-policy-kb`.
4. Verify that no ingestion jobs are currently running.
5. Delete the lab data source and allow associated vector deletion to complete.
6. Delete the knowledge base.
7. Open the Amazon S3 console.
8. Navigate to Vector buckets.
9. Locate the vector bucket associated with this lab.
10. Verify whether the vector index still exists.
11. Delete any remaining lab-specific vector index.
12. Delete the vector bucket if it contains no other required indexes.
13. Delete the source policy documents from the general-purpose S3 bucket.
14. Delete the source bucket if it was created exclusively for this exercise.
15. Detach `GenAILabRAGPolicy` from `GenAILabRole` if it is no longer needed.
16. Delete the lab-specific policy and Bedrock knowledge base service role if they are no longer used.

Include the optional `travel-policy.txt` document in the cleanup if you completed the extended experiment.

**Important:** Deleting a knowledge base does not necessarily delete all associated storage infrastructure.

Verify that the vector index, vector bucket, source documents, and temporary IAM resources created exclusively for this exercise have been removed.

Retain the shared `GenAILabRole` and `GenAILabPolicy` for subsequent exercises.

Review AWS usage charges and deactivate the Python virtual environment:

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

After completing this lab, learners should be able to configure an Amazon Bedrock knowledge base, ingest enterprise documents, generate and store embeddings, retrieve relevant document chunks, and generate natural language responses with source references.

Learners should also understand how to evaluate response accuracy, retrieval relevance, groundedness, source attribution, and application behavior when supporting information is unavailable.

These capabilities provide a foundation for developing enterprise knowledge assistants, intelligent search applications, customer support solutions, and production retrieval-augmented generation systems.

## AWS Documentation

- [Amazon Bedrock User Guide](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html)
- [Amazon Bedrock Knowledge Bases](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html)
- [Amazon Bedrock RetrieveAndGenerate API](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_agent-runtime_RetrieveAndGenerate.html)
- [Amazon Bedrock Retrieve API](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_agent-runtime_Retrieve.html)
- [Amazon Titan Embeddings Models](https://docs.aws.amazon.com/bedrock/latest/userguide/titan-embedding-models.html)
- [Amazon Nova Lite](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-nova-lite.html)
- [Amazon S3 Vectors](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-vectors.html)
- [Amazon Bedrock Pricing](https://aws.amazon.com/bedrock/pricing/)
- [Amazon S3 Pricing](https://aws.amazon.com/s3/pricing/)
- [Boto3 Documentation](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html)

## Copyright

Copyright © 2026 KnoDAX. All rights reserved.

This hands-on lab is companion educational material for the book **Mastering AWS Certified Generative AI Developer – Professional (AIP-C01)** by SK Singh.

AWS services, interfaces, service quotas, model availability, and pricing may change over time. Readers should consult the official AWS documentation for the latest information.

This publication is independent and is not affiliated with or endorsed by Amazon Web Services.
