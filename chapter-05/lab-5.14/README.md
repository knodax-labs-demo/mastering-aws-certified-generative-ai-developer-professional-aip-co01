# Lab 5.14: Building a Semantic Search Application

**Book:** Mastering AWS Certified Generative AI Developer – Professional (AIP-C01)  
**Author:** SK Singh  
**Publisher:** KnoDAX

## Overview

This hands-on lab uses Amazon Titan Text Embeddings V2 and Amazon S3 Vectors to generate document embeddings, store vectors with associated metadata, and retrieve semantically similar information.

Learners implement semantic similarity search and metadata filtering to understand the foundational retrieval mechanisms used in retrieval-augmented generation (RAG) applications.

## Learning Objectives

By completing this lab, you will learn how to:

- Create an Amazon S3 vector bucket and vector index.
- Generate document embeddings using Amazon Titan Text Embeddings V2.
- Configure embedding dimensions and normalization.
- Store vector embeddings with associated document metadata.
- Generate query embeddings using the same embedding model.
- Perform semantic similarity searches using cosine distance.
- Retrieve relevant documents using top-K retrieval.
- Apply metadata filtering to restrict search results.
- Understand the retrieval mechanisms used in RAG applications.

## Prerequisites

- An active AWS sandbox account.
- Python 3.10 or later.
- AWS CLI v2 with Amazon S3 Vectors support.
- Completion of the one-time AWS hands-on lab environment setup described in the book.
- A configured `genai-lab` AWS CLI profile.
- Updated Boto3 library.
- Appropriate IAM permissions for Amazon Bedrock and Amazon S3 Vectors.
- Access to Amazon Titan Text Embeddings V2 in the US East (N. Virginia) Region.
- Internet connectivity to AWS service endpoints.

**Estimated completion time:** 20–30 minutes.

**Cost consideration:** Embedding generation, vector storage, vector ingestion, and query requests may incur AWS charges.

All AWS resources and service requests in this exercise use the US East (N. Virginia) Region (`us-east-1`).

## Lab Environment

| Component | Configuration |
|---|---|
| Embedding Service | Amazon Bedrock |
| Embedding Model | Amazon Titan Text Embeddings V2 |
| Model ID | amazon.titan-embed-text-v2:0 |
| Vector Storage | Amazon S3 Vectors |
| Vector Index | enterprise-documents |
| AWS Region | us-east-1 |
| Embedding Dimensions | 256 |
| Vector Data Type | Float32 |
| Normalization | Enabled |
| Distance Metric | Cosine |
| Top-K Results | 2 |
| Programming Language | Python |
| SDK | Boto3 |
| IAM Role | GenAILabRole |
| IAM Policy | GenAILabSemanticSearchPolicy |
| AWS CLI Profile | genai-lab |

## Lab Architecture

```mermaid
flowchart TD
    A[Source Documents]
    B[Amazon Titan Text Embeddings V2]
    C[Normalized 256-Dimensional Document Embeddings]
    D[Amazon S3 Vectors Index]
    E[Document Metadata]
    F[User Search Query]
    G[Query Embedding]
    H[Cosine-Distance Similarity Search]
    I[Metadata Filter]
    J[Unfiltered Search Results]
    K[Department-Filtered Search Results]

    A --> B
    B --> C
    C --> D
    E --> D
    F --> B
    B --> G
    G --> H
    D --> H
    H --> J
    H --> K
    I --> K
```

The Python application converts source documents into normalized 256-dimensional embeddings using Amazon Titan Text Embeddings V2 and stores the vectors with document metadata in an Amazon S3 vector index.

When a user submits a search query, the application generates a query embedding using the same embedding model. Amazon S3 Vectors retrieves nearby document vectors using cosine distance.

Metadata filtering allows the application to restrict semantic search results to documents with specified business attributes, such as department.

## Step 1: Prepare the Environment and Create a Vector Index

### 1.1 Create an Amazon S3 Vector Bucket

Using an authorized administrative identity:

1. Sign in to the AWS Management Console.
2. Open the Amazon S3 console.
3. Select the US East (N. Virginia) Region (`us-east-1`).
4. In the navigation pane, select Vector buckets.
5. Select Create vector bucket.
6. Enter a unique vector bucket name, such as:

```text
genai-vector-lab-123456789012
```

Replace `123456789012` with your AWS account ID. If the bucket name is unavailable, append a unique suffix.

7. Select server-side encryption with Amazon S3 managed keys (SSE-S3).
8. Create the vector bucket.

An Amazon S3 vector bucket is different from a general-purpose S3 bucket. Vector buckets contain vector indexes designed for storing and querying vector embeddings.

### 1.2 Create a Vector Index

1. Open the newly created vector bucket.
2. Select Create vector index.
3. Configure the following settings.

| Setting | Value |
|---|---|
| Vector Index Name | enterprise-documents |
| Data Type | Float32 |
| Dimensions | 256 |
| Distance Metric | Cosine |
| Non-Filterable Metadata Key | text |
| Index Mode, if displayed | CLASSIC |
| Encryption | Inherit bucket encryption |

4. Create the vector index.

The `text` metadata key is configured as non-filterable because it stores the original document content.

The `department` metadata key remains filterable and will be attached to vectors during ingestion.

| Metadata Key | Purpose | Filterable |
|---|---|---|
| text | Original document content | No |
| department | Department associated with the document | Yes |

**Important:** The vector dimensions must match the dimensions generated by the embedding model. Index dimensions, distance metrics, and non-filterable metadata keys cannot be changed after index creation.

If an incorrect configuration is selected, create a new vector index with the required settings.

### 1.3 Configure IAM Permissions

The existing `GenAILabPolicy` authorizes foundation model invocation for earlier labs. This exercise additionally requires permissions to invoke Amazon Titan Text Embeddings V2 and access the selected vector index.

Using an authorized administrative identity:

1. Open the IAM console.
2. Navigate to Policies.
3. Select Create policy.
4. Open the JSON editor.
5. Enter the following IAM policy.

Replace `123456789012` with your AWS account ID and `YOUR-VECTOR-BUCKET` with the vector bucket name created earlier.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowTitanEmbeddingInference",
      "Effect": "Allow",
      "Action": "bedrock:InvokeModel",
      "Resource": [
        "arn:aws:bedrock:us-east-1::foundation-model/amazon.titan-embed-text-v2:0",
        "arn:aws:bedrock:us-east-1:123456789012:project/default"
      ]
    },
    {
      "Sid": "AllowSemanticSearchIndexOperations",
      "Effect": "Allow",
      "Action": [
        "s3vectors:GetIndex",
        "s3vectors:PutVectors",
        "s3vectors:QueryVectors",
        "s3vectors:GetVectors"
      ],
      "Resource": "arn:aws:s3vectors:us-east-1:123456789012:bucket/YOUR-VECTOR-BUCKET/index/enterprise-documents"
    }
  ]
}
```

6. Enter the following policy name:

```text
GenAILabSemanticSearchPolicy
```

7. Create the policy.
8. Navigate to IAM, Roles, GenAILabRole, and Permissions.
9. Select Add permissions and Attach policies.
10. Search for and select `GenAILabSemanticSearchPolicy`.
11. Attach the policy to `GenAILabRole`.
12. Navigate back to the newly created policy.
13. Select the Entities attached tab.
14. Verify that `GenAILabRole` appears as an attached entity of type Role.
15. Verify that the intended policy version is marked as Default.

Retain the existing `GenAILabPolicy` and any other policies required by subsequent exercises.

The new policy authorizes the following operations:

| IAM Permission | Purpose |
|---|---|
| bedrock:InvokeModel | Generate embeddings using Amazon Titan Text Embeddings V2 |
| s3vectors:GetIndex | Retrieve vector index configuration |
| s3vectors:PutVectors | Insert or update document vectors |
| s3vectors:QueryVectors | Perform semantic similarity searches |
| s3vectors:GetVectors | Retrieve vector metadata and support metadata filtering |

**Important:** Creating an IAM policy does not automatically grant permissions to the lab role. Verify that the policy is attached to `GenAILabRole` before executing the application.

### 1.4 Configure the Active AWS Profile

Open a terminal or command prompt.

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

Enter the MFA code when prompted.

Verify that the returned ARN references the assumed `GenAILabRole`.

Readers using an alternative approved AWS credential provider may substitute their authorized profile for `genai-lab` throughout this exercise.

### 1.5 Verify Foundation Model Availability

Execute the following command:

```bash
aws bedrock get-foundation-model --model-identifier amazon.titan-embed-text-v2:0 --region us-east-1 --profile genai-lab
```

A successful response returns metadata describing Amazon Titan Text Embeddings V2.

The model discovery permission is provided by the existing `GenAILabPolicy`.

This operation verifies model discovery permissions without performing embedding generation.

### 1.6 Verify Vector Index Configuration

Replace `YOUR-VECTOR-BUCKET` with the actual vector bucket name.

```bash
aws s3vectors get-index --vector-bucket-name YOUR-VECTOR-BUCKET --index-name enterprise-documents --region us-east-1 --profile genai-lab
```

Verify that the returned index configuration contains the following values:

```json
{
  "index": {
    "dataType": "float32",
    "dimension": 256,
    "distanceMetric": "cosine"
  }
}
```

Additional index configuration fields may also be returned.

If the AWS CLI does not recognize the `s3vectors` command, upgrade AWS CLI v2 to a version that supports Amazon S3 Vectors.

### 1.7 Prepare the Python Environment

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

Verify that the installed SDK supports Amazon S3 Vectors:

```bash
python -c "import boto3; print('s3vectors' in boto3.Session().get_available_services())"
```

Expected output:

```text
True
```

Use temporary AWS credentials or an approved credential provider. Do not embed AWS credentials in the application or commit them to GitHub.

## Step 2: Create the Semantic Search Application

Create a Python file named:

```text
semantic_search.py
```

Replace `YOUR-VECTOR-BUCKET` in the following Python application with your actual vector bucket name.

```python
import json
import boto3
from botocore.exceptions import BotoCoreError, ClientError

REGION = "us-east-1"
BUCKET = "YOUR-VECTOR-BUCKET"
INDEX = "enterprise-documents"

MODEL_ID = "amazon.titan-embed-text-v2:0"
DIMENSIONS = 256

documents = [
    (
        "doc-1",
        "Use multifactor authentication for remote access.",
        "IT"
    ),
    (
        "doc-2",
        "Annual leave requires manager approval.",
        "HR"
    ),
    (
        "doc-3",
        "Protect accounts using strong passwords.",
        "IT"
    )
]


def embed(text):

    response = bedrock.invoke_model(
        modelId=MODEL_ID,
        body=json.dumps({
            "inputText": text,
            "dimensions": DIMENSIONS,
            "normalize": True
        }),
        contentType="application/json",
        accept="application/json"
    )

    result = json.loads(
        response["body"].read()
    )

    embedding = result["embedding"]

    if len(embedding) != DIMENSIONS:
        raise ValueError(
            "Unexpected embedding dimensions"
        )

    return embedding


def display_results(response):

    for item in response["vectors"]:
        metadata = item["metadata"]

        print("Document:", item["key"])
        print(
            f"Distance: {item['distance']:.4f}"
        )
        print("Department:", metadata["department"])
        print("Text:", metadata["text"])
        print()


try:
    bedrock = boto3.client(
        "bedrock-runtime",
        region_name=REGION
    )

    store = boto3.client(
        "s3vectors",
        region_name=REGION
    )

    vectors = []

    print("Generating document embeddings...")

    for doc_id, text, department in documents:

        embedding = embed(text)

        vectors.append({
            "key": doc_id,
            "data": {
                "float32": embedding
            },
            "metadata": {
                "text": text,
                "department": department
            }
        })

        print(
            f"{doc_id}: {len(embedding)} dimensions"
        )

    store.put_vectors(
        vectorBucketName=BUCKET,
        indexName=INDEX,
        vectors=vectors
    )

    print("\nVectors stored:", len(vectors))

    query = "How can users secure logins?"

    query_embedding = embed(query)

    query_parameters = {
        "vectorBucketName": BUCKET,
        "indexName": INDEX,
        "queryVector": {
            "float32": query_embedding
        },
        "topK": 2,
        "returnDistance": True,
        "returnMetadata": True
    }

    print("\nSearch query:", query)

    print("\nUnfiltered search results:")

    response = store.query_vectors(
        **query_parameters
    )

    display_results(response)

    print("\nDepartment-filtered search results:")

    filtered_response = store.query_vectors(
        **query_parameters,
        filter={
            "department": {
                "$eq": "IT"
            }
        }
    )

    display_results(filtered_response)

except (ClientError, BotoCoreError, ValueError) as error:
    print("Application error:", error)
    raise SystemExit(1)
```

### Understanding the Sample Documents

The application uses three sample enterprise documents.

| Document ID | Document Text | Department |
|---|---|---|
| doc-1 | Use multifactor authentication for remote access. | IT |
| doc-2 | Annual leave requires manager approval. | HR |
| doc-3 | Protect accounts using strong passwords. | IT |

Each document is assigned a unique vector key and associated department metadata.

### Understanding the Application

The application performs the following operations:

| Operation | Description |
|---|---|
| Document Embedding | Converts each document into a 256-dimensional vector |
| Vector Normalization | Normalizes embeddings for similarity comparison |
| Vector Ingestion | Stores document embeddings and metadata in Amazon S3 Vectors |
| Query Embedding | Converts the search query into a vector using the same embedding model |
| Semantic Retrieval | Retrieves up to two nearest matching document vectors |
| Metadata Retrieval | Returns original document text and department information |
| Metadata Filtering | Restricts search results to documents belonging to the IT department |

The application generates three document embeddings and one query embedding.

The query embedding is reused for both similarity searches to avoid unnecessary embedding generation and associated charges.

### Embedding and Retrieval Configuration

| Parameter | Value |
|---|---|
| Model Identifier | amazon.titan-embed-text-v2:0 |
| Embedding Dimensions | 256 |
| Normalization | Enabled |
| Vector Data Type | Float32 |
| Distance Metric | Cosine |
| Top-K Results | 2 |
| Return Distance | True |
| Return Metadata | True |

Using the same embedding model and dimensionality for both documents and queries ensures that vectors are represented in a compatible embedding space.

## Step 3: Execute the Semantic Search Application

Ensure that the Python virtual environment is active and the AWS_PROFILE environment variable references the authorized lab profile.

Execute the application:

```bash
python semantic_search.py
```

Enter the MFA code if prompted.

### Sample Output

An illustrative output is shown below:

```text
Generating document embeddings...

doc-1: 256 dimensions
doc-2: 256 dimensions
doc-3: 256 dimensions

Vectors stored: 3

Search query: How can users secure logins?

Unfiltered search results:

Document: doc-1
Distance: 0.1820
Department: IT
Text: Use multifactor authentication for remote access.

Document: doc-3
Distance: 0.3610
Department: IT
Text: Protect accounts using strong passwords.

Department-filtered search results:

Document: doc-1
Distance: 0.1820
Department: IT
Text: Use multifactor authentication for remote access.

Document: doc-3
Distance: 0.3610
Department: IT
Text: Protect accounts using strong passwords.
```

Actual document rankings and distance measurements may vary.

## Step 4: Understand Cosine Distance

Cosine similarity measures the directional similarity between two vectors.

The cosine similarity formula is:

```text
Cosine Similarity = (A · B) / (||A|| × ||B||)
```

Where:

- A and B represent two nonzero vectors.
- A · B represents the dot product of the vectors.
- ||A|| represents the magnitude of vector A.
- ||B|| represents the magnitude of vector B.

Cosine distance is calculated as follows:

```text
Cosine Distance = 1 − Cosine Similarity
```

Lower cosine distance values indicate greater directional similarity between vectors.

For the illustrative search results:

| Document | Cosine Distance | Interpretation |
|---|---:|---|
| doc-1 | 0.1820 | More semantically similar to the query |
| doc-3 | 0.3610 | Less similar than doc-1 |

The corresponding cosine similarity values are:

For doc-1:

```text
Cosine Similarity = 1 − 0.1820
                  = 0.8180
```

For doc-3:

```text
Cosine Similarity = 1 − 0.3610
                  = 0.6390
```

The search query asks how users can secure logins.

Documents describing multifactor authentication and strong passwords are expected to be more relevant than the document describing annual leave approval.

Unlike traditional keyword search, semantic search retrieves information based on relationships in meaning represented by embeddings, even when the search query does not exactly match the stored document text.

Cosine similarity scores are not probabilities or guaranteed measures of relevance.

## Step 5: Apply Metadata Filtering

The application already performs a filtered similarity search using the following metadata filter:

```python
filter={
    "department": {
        "$eq": "IT"
    }
}
```

The `$eq` operator restricts retrieval to vectors whose department metadata equals `IT`.

The following documents satisfy this filter:

| Document | Department | Included in Filtered Search |
|---|---|---|
| doc-1 | IT | Yes |
| doc-2 | HR | No |
| doc-3 | IT | Yes |

### Search Using a Different Department Filter

To demonstrate a different filtering condition, modify the filter as follows:

```python
filter={
    "department": {
        "$eq": "HR"
    }
}
```

Execute the application again:

```bash
python semantic_search.py
```

The filtered search should return only the HR document because it is the only stored vector in this lab that satisfies the metadata filter.

However, the original login-security query is not semantically related to annual leave. A metadata filter restricts eligible documents but does not guarantee that the returned documents are relevant to the query.

### Perform a More Relevant HR Search

Change the search query to:

```python
query = "How do employees request vacation?"
```

Ensure that the metadata filter specifies the HR department:

```python
filter={
    "department": {
        "$eq": "HR"
    }
}
```

Execute the application:

```bash
python semantic_search.py
```

An illustrative filtered result is:

```text
Department-filtered search results:

Document: doc-2
Department: HR
Text: Annual leave requires manager approval.
```

The application also displays the cosine distance returned by Amazon S3 Vectors.

Metadata filtering combines semantic relevance with structured business attributes.

Common metadata filtering attributes include:

- Department.
- Document category.
- Geographic Region.
- Creation date.
- Product identifier.
- Document classification.
- Tenant identifier.

**Security consideration:** Metadata filtering is a retrieval constraint, not a replacement for IAM authorization or tenant isolation. Production applications must independently enforce document access permissions.

## Step 6: Evaluate and Extend the Experiment

Repeat the exercise with different search queries.

| Search Query | Expected Relevant Documents |
|---|---|
| How can users secure logins? | doc-1 and doc-3 |
| How do employees request vacation? | doc-2 |
| How can remote access be protected? | doc-1 |
| What makes an account password secure? | doc-3 |

For HR-related queries, compare the unfiltered results or change the department filter to HR.

These examples illustrate how embeddings support retrieval based on semantic relationships even when the search query does not exactly match the stored document text.

### Experiment with Top-K Retrieval

Modify the `topK` parameter in the `query_parameters` dictionary:

```python
"topK": 1
```

Execute the application and compare the results with the original configuration.

Repeat the experiment using:

```python
"topK": 3
```

The following table summarizes the expected behavior:

| Top-K Value | Expected Behavior |
|---|---|
| 1 | Retrieves up to one nearest matching document |
| 2 | Retrieves up to two nearest matching documents |
| 3 | Retrieves up to three nearest matching documents |

The number of returned documents depends on the eligible vectors available in the index and any applied metadata filters.

The application uses `topK=2` by default, so it may return an additional, less relevant document even when only one document is strongly related to the query.

Production applications may use relevance thresholds, reranking, or additional retrieval constraints to improve result quality.

### Experiment with Additional Documents

Add new documents to the `documents` list using unique vector keys.

For example:

```python
(
    "doc-4",
    "Employees must complete annual cybersecurity training.",
    "IT"
),
(
    "doc-5",
    "New employees must complete onboarding within 30 days.",
    "HR"
)
```

Execute the application again to generate and store embeddings for the expanded dataset.

Inserting vectors with existing vector keys replaces their stored values. This helps avoid duplicate records when rerunning the lab.

Removing a document from the local Python list does not automatically delete its previously stored vector from the index.

## Success Criteria

The lab is successful when:

- [ ] Amazon Titan Text Embeddings V2 generates embeddings without errors.
- [ ] Each generated embedding contains 256 dimensions.
- [ ] All three initial document vectors are successfully stored.
- [ ] The query embedding is generated using the same embedding model.
- [ ] The vector query returns relevant documents.
- [ ] Original document text and department metadata are returned.
- [ ] Cosine distance values are displayed.
- [ ] Metadata filtering restricts results to the specified department.
- [ ] The learner understands the relationship between semantic search, vector embeddings, and RAG.

## Troubleshooting

| Error | Recommended Action |
|---|---|
| AccessDeniedException during model invocation | Verify Titan embedding model and default Bedrock project permissions. |
| AccessDeniedException during vector operations | Verify that GenAILabSemanticSearchPolicy is attached to GenAILabRole. |
| AccessDeniedException during GetIndex | Verify that s3vectors:GetIndex is included in the attached IAM policy and that the index ARN is correct. |
| AccessDeniedException during metadata retrieval or filtering | Verify both s3vectors:QueryVectors and s3vectors:GetVectors permissions. |
| ValidationException | Verify vector dimensions, data type, metadata filter syntax, and request parameters. |
| ResourceNotFoundException or NotFoundException | Verify the vector bucket name, index name, and AWS Region. |
| UnknownServiceError | Upgrade Boto3 to a version supporting Amazon S3 Vectors. |
| Invalid AWS CLI choice involving s3vectors | Upgrade AWS CLI v2. |
| ThrottlingException | Reduce request frequency and implement bounded retries. |
| ProfileNotFound | Verify that the genai-lab AWS CLI profile exists. |
| ExpiredTokenException | Refresh temporary credentials or sign in again. |
| ModuleNotFoundError | Install Boto3 in the active Python environment. |
| EndpointConnectionError | Verify network connectivity and AWS Region configuration. |
| Unexpected embedding dimensions | Verify that the embedding model configuration uses 256 dimensions and matches the vector index. |

If IAM permissions have recently been updated, allow a short time for changes to propagate.

Verify the policy attachment through the Entities attached tab and confirm that the intended policy version is active before retrying the application.

## Production Enhancements

This exercise demonstrates a simplified semantic search application using a small collection of enterprise documents.

A production semantic search implementation may include:

1. Document chunking and preprocessing.
2. Parallel or batch embedding workflows.
3. Document version tracking and incremental indexing.
4. Additional metadata attributes.
5. Hybrid keyword and semantic search.
6. Retrieval relevance thresholds.
7. Result reranking.
8. Monitoring of retrieval accuracy, latency, and cost.
9. Access control and tenant isolation.
10. Integration with retrieval-augmented generation pipelines.
11. Automated document ingestion and embedding updates.
12. Embedding model version and configuration tracking.
13. Removal of obsolete vectors when documents are deleted.
14. Representative retrieval evaluation datasets.

When documents are updated, their corresponding embeddings should also be updated.

When the embedding model or dimensionality changes, existing documents may need to be re-embedded and stored in a compatible vector index.

## Cleanup

Amazon S3 Vectors stores persistent vector data. Delete resources that are no longer required to avoid unnecessary storage charges.

Using an authorized administrative identity:

1. Open the Amazon S3 console.
2. Select Vector buckets.
3. Open the vector bucket created for this exercise.
4. Locate the `enterprise-documents` vector index.
5. Verify that the index is not required by subsequent exercises.
6. Delete the vector index.

**Important:** Deleting the vector index permanently removes all vectors and associated metadata stored within it.

Complete the following additional cleanup activities:

1. Delete the vector bucket if it contains no other required indexes.
2. Open the IAM console.
3. Detach `GenAILabSemanticSearchPolicy` from `GenAILabRole` if its permissions are no longer required.
4. Delete the temporary IAM policy if it is no longer used.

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

After completing this lab, learners should be able to generate document and query embeddings, store vectors with associated metadata, perform cosine-distance similarity searches, and apply metadata filtering using Amazon S3 Vectors.

These capabilities provide a foundation for developing enterprise semantic search applications, intelligent knowledge retrieval systems, and retrieval-augmented generation pipelines.

## AWS Documentation

- [Amazon Bedrock User Guide](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html)
- [Amazon Titan Embeddings Models](https://docs.aws.amazon.com/bedrock/latest/userguide/titan-embedding-models.html)
- [Amazon S3 Vectors](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-vectors.html)
- [Amazon S3 Vectors API Reference](https://docs.aws.amazon.com/AmazonS3/latest/API/API_Operations_Amazon_S3_Vectors.html)
- [Amazon Bedrock Pricing](https://aws.amazon.com/bedrock/pricing/)
- [Amazon S3 Pricing](https://aws.amazon.com/s3/pricing/)
- [Boto3 Documentation](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html)

## Copyright

Copyright © 2026 KnoDAX. All rights reserved.

This hands-on lab is companion educational material for the book **Mastering AWS Certified Generative AI Developer – Professional (AIP-C01)** by SK Singh.

AWS services, interfaces, service quotas, model availability, and pricing may change over time. Readers should consult the official AWS documentation for the latest information.

This publication is independent and is not affiliated with or endorsed by Amazon Web Services.
