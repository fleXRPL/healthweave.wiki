# AWS Integration

HealthWeave integrates with multiple AWS services for storage, AI, database, and authentication.

## AWS Services Used

### Amazon S3

**Purpose**: Secure document storage

**Configuration:**

- Bucket: `healthweave-patient-data` (configurable)
- Region: `us-east-1` (configurable)
- Encryption: AES256 (dev) / KMS (production)

**Key Features:**

- User-scoped paths: `users/{userId}/documents/{fileId}/`
- Server-side encryption
- Metadata tracking (userId, timestamp)
- Presigned URLs for secure access

**Code Location**: `backend/src/services/storage.ts`

### AWS Bedrock

**Purpose**: AI-powered clinical analysis

**Configuration:**

- Model: Claude 3.5 Sonnet (production) / Mistral (dev)
- Region: `us-east-1`
- HIPAA: Requires BAA for production

**Key Features:**

- Zero data retention
- HIPAA-compliant with BAA
- Multiple model support
- Fallback mechanisms

**Code Location**: `backend/src/services/bedrock.ts`

### Amazon DynamoDB

**Purpose**: Report and audit log storage

**Tables:**

1. **healthweave-reports**

   - Primary Key: `id` (HASH), `createdAt` (RANGE)
   - GSI: `UserIdIndex` (userId, createdAt)
   - Stores: Analysis reports

2. **healthweave-audit-logs**
   - Primary Key: `id` (HASH), `timestamp` (RANGE)
   - GSI: `UserIdIndex` (userId, timestamp)
   - Stores: HIPAA audit trail

**Code Location**:

- Reports: `backend/src/services/report.ts`
- Audit: `backend/src/services/audit.ts`

### Amazon Cognito (Planned)

**Purpose**: User authentication and authorization

**Status**: Planned for production deployment

**Features:**

- JWT token generation
- User pool management
- MFA support
- Password policies

## LocalStack Integration

### Development Setup

LocalStack emulates AWS services locally:

```yaml
# docker-compose.yml
services:
  localstack:
    image: localstack/localstack:latest
    ports:
      - "4566:4566"
    environment:
      - SERVICES=s3,lambda,dynamodb,cognito-idp,sts,iam,bedrock,bedrock-runtime
      - AWS_DEFAULT_REGION=us-east-1
```

### Service Endpoints

All services accessible at: `http://localhost:4566`

**S3**: `http://localhost:4566`
**DynamoDB**: `http://localhost:4566`
**Bedrock**: `http://localhost:4566` (via Ollama)

### Configuration

```env
AWS_ENDPOINT=http://localhost:4566
AWS_REGION=us-east-1
```

### Credentials

LocalStack uses dummy credentials:

```typescript
credentials: {
  accessKeyId: 'test',
  secretAccessKey: 'test'
}
```

## Production AWS Setup

### Prerequisites

1. **AWS Account** with appropriate permissions
2. **IAM User/Role** with service access
3. **Bedrock BAA** (Business Associate Agreement)
4. **S3 Bucket** created and configured
5. **DynamoDB Tables** created
6. **Cognito User Pool** (optional)

### IAM Permissions

Required permissions:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:GetObject",
        "s3:DeleteObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::healthweave-patient-data",
        "arn:aws:s3:::healthweave-patient-data/*"
      ]
    },
    {
      "Effect": "Allow",
      "Action": ["bedrock:InvokeModel"],
      "Resource": [
        "arn:aws:bedrock:us-east-1::foundation-model/anthropic.claude-3-5-sonnet-20241022-v2:0"
      ]
    },
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:PutItem",
        "dynamodb:GetItem",
        "dynamodb:Query",
        "dynamodb:Scan"
      ],
      "Resource": [
        "arn:aws:dynamodb:us-east-1:*:table/healthweave-reports",
        "arn:aws:dynamodb:us-east-1:*:table/healthweave-audit-logs"
      ]
    }
  ]
}
```

### S3 Bucket Setup

**Create Bucket:**

```bash
aws s3api create-bucket \
  --bucket healthweave-patient-data \
  --region us-east-1
```

**Enable Encryption:**

```bash
aws s3api put-bucket-encryption \
  --bucket healthweave-patient-data \
  --server-side-encryption-configuration '{
    "Rules": [{
      "ApplyServerSideEncryptionByDefault": {
        "SSEAlgorithm": "AES256"
      }
    }]
  }'
```

**Enable Versioning:**

```bash
aws s3api put-bucket-versioning \
  --bucket healthweave-patient-data \
  --versioning-configuration Status=Enabled
```

### DynamoDB Table Setup

**Reports Table:**

```bash
aws dynamodb create-table \
  --table-name healthweave-reports \
  --attribute-definitions \
    AttributeName=id,AttributeType=S \
    AttributeName=createdAt,AttributeType=N \
    AttributeName=userId,AttributeType=S \
  --key-schema \
    AttributeName=id,KeyType=HASH \
    AttributeName=createdAt,KeyType=RANGE \
  --global-secondary-indexes \
    IndexName=UserIdIndex,KeySchema=[{AttributeName=userId,KeyType=HASH},{AttributeName=createdAt,KeyType=RANGE}],Projection={ProjectionType=ALL},ProvisionedThroughput={ReadCapacityUnits=5,WriteCapacityUnits=5} \
  --billing-mode PROVISIONED \
  --provisioned-throughput ReadCapacityUnits=5,WriteCapacityUnits=5
```

**Audit Logs Table:**

```bash
aws dynamodb create-table \
  --table-name healthweave-audit-logs \
  --attribute-definitions \
    AttributeName=id,AttributeType=S \
    AttributeName=timestamp,AttributeType=N \
    AttributeName=userId,AttributeType=S \
  --key-schema \
    AttributeName=id,KeyType=HASH \
    AttributeName=timestamp,KeyType=RANGE \
  --global-secondary-indexes \
    IndexName=UserIdIndex,KeySchema=[{AttributeName=userId,KeyType=HASH},{AttributeName=timestamp,KeyType=RANGE}],Projection={ProjectionType=ALL},ProvisionedThroughput={ReadCapacityUnits=5,WriteCapacityUnits=5} \
  --billing-mode PROVISIONED \
  --provisioned-throughput ReadCapacityUnits=5,WriteCapacityUnits=5
```

### Bedrock Setup

**Request Model Access:**

1. Go to AWS Bedrock console
2. Request access to Claude 3.5 Sonnet
3. Wait for approval (usually instant)

**Request BAA:**

1. Contact AWS Support
2. Request Business Associate Agreement
3. Complete HIPAA compliance setup

**Verify Access:**

```bash
aws bedrock list-foundation-models \
  --region us-east-1 \
  --query 'modelSummaries[?contains(modelId, `claude`)].modelId'
```

## Service Initialization

### Automatic Initialization

In development (LocalStack), services auto-create:

**S3 Bucket:**

```typescript
// backend/src/services/storage.ts
private async initializeBucket(): Promise<void> {
  // Auto-creates if doesn't exist
}
```

**DynamoDB Tables:**

```typescript
// backend/src/services/report.ts & audit.ts
private async initializeTable(): Promise<void> {
  // Auto-creates if doesn't exist
}
```

### Manual Initialization

In production, create resources manually (see above) or use Infrastructure as Code (Terraform/CDK).

## Error Handling

### Service Unavailable

All services have error handling:

- **S3**: Retry logic, fallback error messages
- **Bedrock**: Fallback to Anthropic API or Ollama
- **DynamoDB**: Graceful degradation, error logging

### Connection Issues

**LocalStack:**

- Verify Docker is running
- Check port 4566 is available
- Review LocalStack logs

**Production AWS:**

- Verify credentials
- Check IAM permissions
- Verify region configuration
- Check network connectivity

## Cost Optimization

### Development

- Use LocalStack (free)
- Use Ollama (free)
- Minimal AWS usage

### Production

**S3:**

- Use lifecycle policies for old documents
- Enable compression
- Use appropriate storage classes

**DynamoDB:**

- Use on-demand billing for variable workloads
- Use provisioned for predictable workloads
- Enable auto-scaling

**Bedrock:**

- Cache similar analyses
- Batch requests when possible
- Monitor token usage

## Security Best Practices

1. **Encryption**: Enable at rest and in transit
2. **Access Control**: Least privilege IAM policies
3. **Audit Logging**: Comprehensive audit trail
4. **Secrets Management**: Use AWS Secrets Manager
5. **VPC**: Deploy in private subnets (production)
6. **WAF**: Web Application Firewall for API

## Monitoring

### CloudWatch Metrics

Monitor:

- S3 request counts
- DynamoDB read/write capacity
- Bedrock invocation counts
- API Gateway errors

### CloudWatch Logs

All services log to CloudWatch:

- Application logs
- Access logs
- Error logs

## Related Documentation

- [Architecture](Architecture)
- [Bedrock Integration](Bedrock-Integration)
- [Configuration](Configuration)
- [Operations](Operations)
