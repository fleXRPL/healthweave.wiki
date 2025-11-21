# Operations

Operational guide for running and maintaining HealthWeave in production.

## Monitoring

### Health Checks

**Backend Health Endpoint:**

```bash
curl http://localhost:4000/health
```

**Response:**

```json
{
  "status": "healthy",
  "timestamp": "2025-01-21T10:00:00.000Z",
  "environment": "production"
}
```

### Key Metrics to Monitor

1. **API Response Times**

   - Document upload time
   - Analysis completion time
   - PDF generation time

2. **Error Rates**

   - Failed document uploads
   - Analysis failures
   - PDF generation errors

3. **Resource Usage**

   - S3 storage size
   - DynamoDB read/write capacity
   - Bedrock token usage

4. **User Activity**
   - Documents uploaded per day
   - Reports generated
   - Active users

### Logging

**Log Levels:**

- `debug`: Detailed debugging (development only)
- `info`: General information
- `warn`: Warning messages
- `error`: Error messages

**Log Locations:**

- **Development**: Console output
- **Production**: CloudWatch Logs (recommended)

**Structured Logging:**
All logs include structured metadata:

```typescript
logger.info("Document analysis started", {
  userId: "user-123",
  fileCount: 2,
  hasContext: true,
});
```

## Maintenance

### Database Maintenance

**DynamoDB:**

- Monitor table size and capacity
- Review GSI usage
- Clean up old reports (if retention policy)

**Query Performance:**

```bash
# Check table metrics
aws dynamodb describe-table \
  --table-name healthweave-reports \
  --region us-east-1
```

### Storage Maintenance

**S3:**

- Monitor bucket size
- Implement lifecycle policies
- Review access patterns

**Lifecycle Policy Example:**

```json
{
  "Rules": [
    {
      "Id": "ArchiveOldDocuments",
      "Status": "Enabled",
      "Transitions": [
        {
          "Days": 90,
          "StorageClass": "GLACIER"
        }
      ]
    }
  ]
}
```

### Backup and Recovery

**S3:**

- Enable versioning
- Enable cross-region replication (optional)
- Regular backup verification

**DynamoDB:**

- Enable point-in-time recovery
- Regular backup exports
- Test restore procedures

## Troubleshooting

### Common Issues

#### 1. Document Upload Fails

**Symptoms:**

- 400/500 errors on upload
- Files not appearing in S3

**Diagnosis:**

```bash
# Check S3 bucket exists
aws s3 ls s3://healthweave-patient-data

# Check IAM permissions
aws iam get-user

# Check backend logs
tail -f backend/logs/app.log
```

**Solutions:**

- Verify S3 bucket exists
- Check IAM permissions
- Verify file size limits (10MB)
- Check network connectivity

#### 2. Analysis Timeout

**Symptoms:**

- Analysis takes too long
- Timeout errors

**Diagnosis:**

- Check Bedrock service status
- Review document size
- Check token limits

**Solutions:**

- Increase timeout in API client
- Split large documents
- Use async processing for large files

#### 3. PDF Generation Fails

**Symptoms:**

- 500 errors on PDF download
- Empty PDF files

**Diagnosis:**

```bash
# Check report exists
aws dynamodb get-item \
  --table-name healthweave-reports \
  --key '{"id": {"S": "report-id"}}'

# Check backend logs
grep "PDF" backend/logs/app.log
```

**Solutions:**

- Verify report exists in DynamoDB
- Check PDFKit dependencies
- Review error logs for details

#### 4. CORS Errors

**Symptoms:**

- Browser console shows CORS errors
- API requests blocked

**Solutions:**

- Verify `CORS_ORIGIN` environment variable
- Check backend CORS configuration
- Ensure frontend URL matches allowed origins

### Performance Issues

#### Slow Analysis

**Causes:**

- Large documents
- Complex analysis
- Bedrock throttling

**Solutions:**

- Implement document chunking
- Add request queuing
- Use async processing
- Cache similar analyses

#### High DynamoDB Costs

**Causes:**

- Excessive reads/writes
- Inefficient queries
- No caching

**Solutions:**

- Implement caching layer
- Optimize queries
- Use on-demand billing
- Review access patterns

## Scaling

### Horizontal Scaling

**Backend:**

- Stateless API design
- Load balancer required
- Session management (if needed)

**Frontend:**

- Next.js static generation
- CDN for assets
- API routes scale with backend

### Vertical Scaling

**Database:**

- Increase DynamoDB capacity
- Use on-demand billing
- Enable auto-scaling

**Storage:**

- S3 scales automatically
- No manual scaling needed

## Security Operations

### Audit Log Review

**Regular Reviews:**

- Weekly audit log analysis
- Unusual access pattern detection
- Compliance verification

**Query Audit Logs:**

```typescript
// Get user audit logs
const logs = await auditService.getUserAuditLogs(
  userId,
  startDate,
  endDate,
  100,
);
```

### Access Control

**Regular Reviews:**

- IAM policy reviews
- User access audits
- Service account rotation

### Incident Response

**Security Incident:**

1. Isolate affected systems
2. Preserve audit logs
3. Notify security team
4. Document incident
5. Implement remediation

## Disaster Recovery

### Backup Strategy

**S3:**

- Versioning enabled
- Cross-region replication (optional)
- Regular backup verification

**DynamoDB:**

- Point-in-time recovery
- Regular exports
- Cross-region backups

### Recovery Procedures

**S3 Recovery:**

```bash
# Restore from version
aws s3api restore-object \
  --bucket healthweave-patient-data \
  --key "path/to/file" \
  --restore-request '{"Days":7,"GlacierJobParameters":{"Tier":"Expedited"}}'
```

**DynamoDB Recovery:**

```bash
# Restore from backup
aws dynamodb restore-table-from-backup \
  --target-table-name healthweave-reports-restored \
  --backup-arn "arn:aws:dynamodb:..."
```

## Updates and Deployments

### Deployment Process

1. **Pre-Deployment:**

   - Review changelog
   - Test in staging
   - Backup production data

2. **Deployment:**

   - Deploy backend
   - Deploy frontend
   - Verify health checks

3. **Post-Deployment:**
   - Monitor metrics
   - Check error rates
   - Verify functionality

### Rollback Procedures

**Backend:**

```bash
# Revert to previous version
git checkout <previous-commit>
npm run build
# Redeploy
```

**Frontend:**

```bash
# Revert deployment
# Use deployment platform rollback feature
```

## Compliance

### HIPAA Compliance

**Regular Tasks:**

- Audit log reviews
- Access control audits
- Security assessments
- BAA maintenance

**Documentation:**

- Maintain compliance documentation
- Update security policies
- Document incident responses

### Data Retention

**Policies:**

- Define retention periods
- Implement automated deletion
- Document retention rules

## Support

### Getting Help

1. **Check Logs**: Review application logs
2. **Check Documentation**: Review wiki pages
3. **Check Issues**: GitHub issues
4. **Contact Support**: For production issues

### Escalation

**Severity Levels:**

- **Critical**: System down, data loss
- **High**: Major functionality broken
- **Medium**: Minor issues, workarounds available
- **Low**: Feature requests, enhancements

## Related Documentation

- [Architecture](Architecture)
- [Configuration](Configuration)
- [Best Practices](Best-Practices)
- [Monitoring](Monitoring)
