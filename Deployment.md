# Deployment

Guide for deploying HealthWeave to production AWS environment.

## Prerequisites

### AWS Account Setup

1. **AWS Account** with appropriate permissions
2. **IAM User/Role** with service access
3. **Bedrock Access** - Request Claude model access
4. **Bedrock BAA** - Business Associate Agreement for HIPAA

### Required AWS Services

- Amazon S3 (document storage)
- AWS Bedrock (AI analysis)
- Amazon DynamoDB (reports and audit logs)
- Amazon Cognito (authentication - optional)
- AWS Secrets Manager (secrets - recommended)

## Pre-Deployment Checklist

- [ ] AWS account configured
- [ ] IAM permissions set up
- [ ] Bedrock model access approved
- [ ] Bedrock BAA in place (for HIPAA)
- [ ] S3 bucket created and configured
- [ ] DynamoDB tables created
- [ ] Environment variables prepared
- [ ] Secrets stored securely
- [ ] Domain name configured (if applicable)
- [ ] SSL certificates ready

## Infrastructure Setup

### 1. S3 Bucket

```bash
# Create bucket
aws s3api create-bucket \
  --bucket healthweave-patient-data-prod \
  --region us-east-1

# Enable encryption
aws s3api put-bucket-encryption \
  --bucket healthweave-patient-data-prod \
  --server-side-encryption-configuration '{
    "Rules": [{
      "ApplyServerSideEncryptionByDefault": {
        "SSEAlgorithm": "AES256"
      }
    }]
  }'

# Enable versioning
aws s3api put-bucket-versioning \
  --bucket healthweave-patient-data-prod \
  --versioning-configuration Status=Enabled
```

### 2. DynamoDB Tables

**Reports Table:**

```bash
aws dynamodb create-table \
  --table-name healthweave-reports-prod \
  --attribute-definitions \
    AttributeName=id,AttributeType=S \
    AttributeName=createdAt,AttributeType=N \
    AttributeName=userId,AttributeType=S \
  --key-schema \
    AttributeName=id,KeyType=HASH \
    AttributeName=createdAt,KeyType=RANGE \
  --global-secondary-indexes \
    IndexName=UserIdIndex,KeySchema=[{AttributeName=userId,KeyType=HASH},{AttributeName=createdAt,KeyType=RANGE}],Projection={ProjectionType=ALL},BillingMode=PAY_PER_REQUEST \
  --billing-mode PAY_PER_REQUEST
```

**Audit Logs Table:**

```bash
aws dynamodb create-table \
  --table-name healthweave-audit-logs-prod \
  --attribute-definitions \
    AttributeName=id,AttributeType=S \
    AttributeName=timestamp,AttributeType=N \
    AttributeName=userId,AttributeType=S \
  --key-schema \
    AttributeName=id,KeyType=HASH \
    AttributeName=timestamp,KeyType=RANGE \
  --global-secondary-indexes \
    IndexName=UserIdIndex,KeySchema=[{AttributeName=userId,KeyType=HASH},{AttributeName=timestamp,KeyType=RANGE}],Projection={ProjectionType=ALL},BillingMode=PAY_PER_REQUEST \
  --billing-mode PAY_PER_REQUEST
```

### 3. Bedrock Setup

**Request Model Access:**

1. Go to AWS Bedrock Console
2. Navigate to "Model access"
3. Request access to Claude 3.5 Sonnet
4. Wait for approval

**Request BAA:**

1. Contact AWS Support
2. Request Business Associate Agreement
3. Complete HIPAA compliance setup

### 4. Cognito (Optional)

```bash
# Create user pool
aws cognito-idp create-user-pool \
  --pool-name healthweave-users \
  --policies '{
    "PasswordPolicy": {
      "MinimumLength": 8,
      "RequireUppercase": true,
      "RequireLowercase": true,
      "RequireNumbers": true,
      "RequireSymbols": true
    }
  }'
```

## Application Deployment

### Backend Deployment

**Option 1: EC2/ECS**

```bash
# Build
cd backend
npm run build

# Deploy to EC2/ECS
# Use your preferred deployment method
```

**Option 2: AWS Lambda**

- Package as Lambda function
- Configure API Gateway
- Set environment variables

**Option 3: Elastic Beanstalk**

```bash
eb init
eb create healthweave-backend
eb deploy
```

### Frontend Deployment

**Option 1: Vercel (Recommended)**

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
cd frontend
vercel --prod
```

**Option 2: AWS Amplify**

- Connect GitHub repository
- Configure build settings
- Deploy automatically

**Option 3: S3 + CloudFront**

```bash
# Build
cd frontend
npm run build

# Upload to S3
aws s3 sync out/ s3://healthweave-frontend-prod

# Configure CloudFront
# Point to S3 bucket
```

## Environment Configuration

### Backend Environment Variables

Set in your deployment platform:

```env
NODE_ENV=production
PORT=4000
HOST=0.0.0.0

AWS_REGION=us-east-1
# AWS_ENDPOINT=  # Leave empty for real AWS
BEDROCK_MODEL_ID=anthropic.claude-3-5-sonnet-20241022-v2:0

S3_BUCKET_NAME=healthweave-patient-data-prod
S3_BUCKET_REGION=us-east-1

DYNAMODB_TABLE_REPORTS=healthweave-reports-prod
DYNAMODB_TABLE_AUDIT=healthweave-audit-logs-prod

JWT_SECRET=<generate-strong-secret>
ENCRYPTION_KEY=<generate-32-char-key>

CORS_ORIGIN=https://yourdomain.com

COGNITO_USER_POOL_ID=us-east-1_xxxxx
COGNITO_CLIENT_ID=xxxxxxxxxxxxx

LOG_LEVEL=info
```

### Frontend Environment Variables

```env
NEXT_PUBLIC_API_URL=https://api.yourdomain.com
```

## Post-Deployment

### Verification

1. **Health Check**

   ```bash
   curl https://api.yourdomain.com/health
   ```

2. **Test Upload**

   - Upload test document
   - Verify analysis completes
   - Check PDF generation

3. **Monitor Logs**
   - Check CloudWatch logs
   - Verify no errors
   - Check performance metrics

### Monitoring Setup

**CloudWatch:**

- Set up log groups
- Configure alarms
- Create dashboards

**Metrics to Monitor:**

- API response times
- Error rates
- S3 storage usage
- DynamoDB capacity
- Bedrock token usage

## Security Hardening

### Network Security

- Deploy in VPC (private subnets)
- Use security groups
- Enable WAF (if using API Gateway)

### Access Control

- Least privilege IAM policies
- Regular access reviews
- MFA for admin accounts

### Data Protection

- Enable encryption everywhere
- Use KMS for key management
- Implement data retention policies

## Rollback Procedure

If deployment fails:

1. **Identify Issue**

   - Check logs
   - Review metrics
   - Test endpoints

2. **Rollback**

   ```bash
   # Revert to previous version
   git checkout <previous-commit>
   # Redeploy
   ```

3. **Verify**
   - Health checks passing
   - Functionality restored
   - No data loss

## Maintenance

### Regular Tasks

- Monitor costs
- Review logs
- Update dependencies
- Security patches
- Backup verification

### Updates

- Test in staging first
- Deploy during low-traffic periods
- Monitor closely after deployment
- Have rollback plan ready

## Related Documentation

- [Configuration](Configuration)
- [AWS Integration](AWS-Integration)
- [Operations](Operations)
- [Best Practices](Best-Practices)
