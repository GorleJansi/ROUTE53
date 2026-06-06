# Route53: Troubleshooting & Quick Reference Guide

## Quick Reference Cheatsheet

### DNS Record Types at a Glance

| Type | Purpose | Example |
|------|---------|---------|
| **A** | IPv4 address | `example.com → 192.0.2.1` |
| **AAAA** | IPv6 address | `example.com → 2001:db8::1` |
| **CNAME** | Alias to domain | `www → example.com` |
| **MX** | Mail server | `mail.example.com (priority 10)` |
| **TXT** | Text data | SPF, DKIM, DMARC |
| **NS** | Nameserver | Route53 delegation |
| **SOA** | Authority | Zone metadata |
| **SRV** | Service | `_service._proto.name` |
| **PTR** | Reverse DNS | IP to domain |
| **CAA** | Certificate auth | Who can issue certs |

---

## Routing Policies Comparison

| Policy | Use Case | Example |
|--------|----------|---------|
| **Simple** | Single resource, no routing logic | www.example.com → Single IP |
| **Weighted** | Canary/Blue-green deployments | 80% → Blue, 20% → Green |
| **Latency** | Route to lowest latency region | US users → US servers |
| **Failover** | Active-Passive failover | Primary → Standby if fails |
| **Geolocation** | Route by user location | US users → US, EU users → EU |
| **Geoproximity** | Geographic with bias | Route nearby with adjustable bias |
| **Multi-value** | Multiple healthy resources | Return up to 8 records |

---

## Common TTL Values

| Scenario | TTL | Why |
|----------|-----|-----|
| Deployment/Migration | 60 | Quick propagation for changes |
| High availability | 300 | Balance between propagation & caching |
| Stable production | 3600 | Reduce DNS query load |
| Very stable records | 86400 | Maximum caching for static content |

---

## Troubleshooting Guide

### Issue 1: DNS Not Resolving

**Symptoms**: `nslookup example.com` returns NXDOMAIN or times out

**Diagnosis Steps**:
```bash
# Step 1: Check nameservers are set at registrar
whois example.com | grep -i nameserver

# Step 2: Verify Route53 has the zone
aws route53 list-hosted-zones | grep example.com

# Step 3: Query Route53 nameservers directly
nslookup example.com ns-123.awsdns-45.com

# Step 4: Check if record exists
aws route53 list-resource-record-sets \
  --hosted-zone-id Z1234567890ABC \
  --query "ResourceRecordSets[?Name=='example.com.']"

# Step 5: Global DNS check
dig @8.8.8.8 example.com +short
dig @1.1.1.1 example.com +short
```

**Solutions**:
- Verify nameservers at your registrar match Route53 nameservers
- Ensure NS records exist in Route53 hosted zone
- Wait 24-48 hours for DNS propagation
- Clear local DNS cache: `sudo dscacheutil -flushcache` (macOS)

---

### Issue 2: DNS Changes Not Propagating

**Symptoms**: Changed DNS record but old value still resolves

**Diagnosis Steps**:
```bash
# Check current TTL
aws route53 list-resource-record-sets \
  --hosted-zone-id Z1234567890ABC \
  --query "ResourceRecordSets[?Name=='api.example.com.'].TTL"

# Check propagation status
for ns in 8.8.8.8 1.1.1.1 208.67.222.222; do
  echo "DNS Server: $ns"
  dig @$ns api.example.com +short
done

# Check Route53 change status
aws route53 get-change --id /change/C1234567890ABC
```

**Solutions**:
- Lower TTL BEFORE making changes (60 seconds)
- Wait for old TTL to expire (current TTL minutes)
- Clear local DNS cache
- Allow more time for global propagation (varies by ISP)

---

### Issue 3: Health Check Failing

**Symptoms**: Failover not triggering even though endpoint is down

**Diagnosis Steps**:
```bash
# Check health check configuration
aws route53 get-health-check --health-check-id abc123

# Get health check status from all regions
aws route53 get-health-check-status \
  --health-check-id abc123 \
  --query 'HealthCheckObservations[*].[Region,StatusReport.Status]'

# Test endpoint manually
curl -v https://api.example.com/health

# Check response time
time curl https://api.example.com/health

# Monitor endpoint response codes
curl -s -o /dev/null -w "%{http_code}\n" https://api.example.com/health
```

**Solutions**:
- Verify endpoint returns 200 OK
- Ensure firewall allows Route53 health check IPs (AWS published)
- Check health check resource path exists
- Verify endpoint certificate is valid (HTTPS)
- Increase failure threshold if endpoint occasionally times out
- Reduce request interval if you need faster failover

---

### Issue 4: Weighted Routing Not Distributing Correctly

**Symptoms**: Traffic not distributing according to weights

**Diagnosis Steps**:
```bash
# Verify weights sum to 100%
aws route53 list-resource-record-sets \
  --hosted-zone-id Z1234567890ABC \
  --query "ResourceRecordSets[?Type=='A' && Weight].[SetIdentifier,Weight]"

# Check SetIdentifiers are unique
aws route53 list-resource-record-sets \
  --hosted-zone-id Z1234567890ABC \
  --query "ResourceRecordSets[?Name=='api.example.com.'].[SetIdentifier,Weight]"

# Monitor traffic distribution (if using ELB)
aws cloudwatch get-metric-statistics \
  --namespace AWS/ApplicationELB \
  --metric-name TargetResponseTime \
  --dimensions Name=TargetGroup,Value=targetgroup/api/* \
  --start-time $(date -u -d '1 hour ago' +%Y-%m-%dT%H:%M:%S) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%S) \
  --period 300 \
  --statistics Average
```

**Solutions**:
- Verify each weighted record has unique SetIdentifier
- Weights don't need to sum to 100% (works with any total)
- Higher weight = more traffic
- Enable health checks if you need failover within weights
- Traffic distribution is approximate, not exact

---

### Issue 5: Alias Record Not Working

**Symptoms**: Alias record returns no response or wrong target

**Diagnosis Steps**:
```bash
# Verify alias target exists
aws route53 list-resource-record-sets \
  --hosted-zone-id Z1234567890ABC \
  --query "ResourceRecordSets[?Name=='api.example.com.']" \
  --output json | jq '.[] | select(.Type=="A")'

# Check ELB exists and is active
aws elbv2 describe-load-balancers \
  --query 'LoadBalancers[?DNSName==`api-elb.us-east-1.elb.amazonaws.com`]'

# Verify IAM permissions allow Route53 to query resource
aws iam get-role-policy --role-name route53-role --policy-name policy-name

# Test resolution
dig api.example.com @ns-123.awsdns-45.com
```

**Solutions**:
- Verify AWS resource (ELB, CloudFront, S3) exists
- Check hosted zone ID matches resource region
- Ensure evaluate_target_health is set appropriately
- Verify IAM permissions are correct

---

## Performance Optimization

### Reduce DNS Query Latency

```bash
# Monitor DNS query latency
aws cloudwatch get-metric-statistics \
  --namespace AWS/Route53 \
  --metric-name DNSQueries \
  --start-time 2024-01-15T00:00:00Z \
  --end-time 2024-01-15T23:59:59Z \
  --period 3600 \
  --statistics Sum,Average

# Tips for optimization:
# 1. Use appropriate TTL (not too low)
# 2. Use ALIAS records for AWS resources (no query charge)
# 3. Use CloudFront for static content (caching)
# 4. Use health checks wisely (frequent checks = more load)
# 5. Monitor query patterns and adjust routing
```

### Cost Optimization

```bash
# Calculate Route53 costs
aws route53 list-hosted-zones --query 'HostedZones[*].ResourceRecordSetCount'

# Cost formula:
# Per hosted zone: $0.50/month
# Per million queries: $0.40 (first 1B), $0.20 (1B+)
# Health check: $0.50/month (standard), $1.00 (CloudWatch)

# Optimization strategies:
# - Use ALIAS records instead of standard A records (free)
# - Increase TTL for stable records
# - Consolidate similar records where possible
# - Review unused hosted zones and delete them
```

---

## Monitoring Best Practices

### CloudWatch Metrics to Monitor

```bash
# 1. DNS Query Count
aws cloudwatch get-metric-statistics \
  --namespace AWS/Route53 \
  --metric-name DNSQueries \
  --dimensions Name=HostedZoneId,Value=Z1234567890ABC \
  --start-time $(date -u -d '24 hours ago' +%Y-%m-%dT%H:%M:%S) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%S) \
  --period 3600 \
  --statistics Sum

# 2. Health Check Status
aws cloudwatch get-metric-statistics \
  --namespace AWS/Route53 \
  --metric-name HealthCheckStatus \
  --dimensions Name=HealthCheckId,Value=abc123 \
  --start-time $(date -u -d '24 hours ago' +%Y-%m-%dT%H:%M:%S) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%S) \
  --period 300 \
  --statistics Minimum

# 3. Health Check Percentage
aws cloudwatch get-metric-statistics \
  --namespace AWS/Route53 \
  --metric-name HealthCheckPercentageHealthy \
  --dimensions Name=HealthCheckId,Value=abc123 \
  --start-time $(date -u -d '24 hours ago' +%Y-%m-%dT%H:%M:%S) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%S) \
  --period 300 \
  --statistics Average
```

### Set Up Alarms

```bash
# Alert when health check fails
aws cloudwatch put-metric-alarm \
  --alarm-name route53-health-check-failed \
  --alarm-description "Alert if Route53 health check fails" \
  --metric-name HealthCheckStatus \
  --namespace AWS/Route53 \
  --statistic Minimum \
  --period 60 \
  --threshold 1 \
  --comparison-operator LessThanThreshold \
  --evaluation-periods 1 \
  --alarm-actions arn:aws:sns:us-east-1:123456789:AlertTopic

# Alert on unusual query volume
aws cloudwatch put-metric-alarm \
  --alarm-name route53-high-query-volume \
  --alarm-description "Alert on unusual DNS query volume" \
  --metric-name DNSQueries \
  --namespace AWS/Route53 \
  --statistic Sum \
  --period 3600 \
  --threshold 1000000 \
  --comparison-operator GreaterThanThreshold \
  --evaluation-periods 1 \
  --alarm-actions arn:aws:sns:us-east-1:123456789:AlertTopic
```

---

## Security Best Practices

### IAM Permissions (Least Privilege)

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "Route53ReadOnly",
      "Effect": "Allow",
      "Action": [
        "route53:GetHostedZone",
        "route53:ListResourceRecordSets",
        "route53:ListHostedZones",
        "route53:GetHealthCheck",
        "route53:ListHealthChecks"
      ],
      "Resource": "*"
    },
    {
      "Sid": "Route53ModifySpecificZone",
      "Effect": "Allow",
      "Action": [
        "route53:ChangeResourceRecordSets",
        "route53:GetChange"
      ],
      "Resource": [
        "arn:aws:route53:::hostedzone/Z1234567890ABC",
        "arn:aws:route53:::change/*"
      ]
    },
    {
      "Sid": "DenyDangerousActions",
      "Effect": "Deny",
      "Action": [
        "route53:DeleteHostedZone",
        "route53:DeleteHealthCheck",
        "route53:AssociateVPCWithHostedZone"
      ],
      "Resource": "*"
    }
  ]
}
```

### Enable DNSSEC

```bash
# Get KSK signing status
aws route53 get-dnssec --hosted-zone-id Z1234567890ABC

# Enable DNSSEC
aws route53 enable-dnssec --hosted-zone-id Z1234567890ABC

# Verify DS records (add to registrar)
aws route53 get-dnssec --hosted-zone-id Z1234567890ABC \
  --query 'Status.ServeSignature'
```

---

## Disaster Recovery Procedures

### Backup DNS Records

```bash
#!/bin/bash
# backup_dns.sh - Backup all DNS records to JSON

ZONE_ID="Z1234567890ABC"
BACKUP_FILE="dns_backup_$(date +%Y%m%d_%H%M%S).json"

aws route53 list-resource-record-sets \
  --hosted-zone-id $ZONE_ID > $BACKUP_FILE

echo "✓ Backup saved to $BACKUP_FILE"

# Upload to S3 for safekeeping
aws s3 cp $BACKUP_FILE s3://my-backup-bucket/dns/
```

### Restore DNS Records

```bash
#!/bin/bash
# restore_dns.sh - Restore DNS records from backup

ZONE_ID="Z1234567890ABC"
BACKUP_FILE="dns_backup_20240115_120000.json"

# Convert backup to change batch format
cat $BACKUP_FILE | jq '{
  Changes: [
    .ResourceRecordSets[] | select(.Type != "NS" and .Type != "SOA") |
    {
      Action: "UPSERT",
      ResourceRecordSet: .
    }
  ]
}' > changes.json

# Apply changes
aws route53 change-resource-record-sets \
  --hosted-zone-id $ZONE_ID \
  --change-batch file://changes.json

echo "✓ DNS records restored"
```

---

## Common Commands Quick Reference

```bash
# List all hosted zones
aws route53 list-hosted-zones

# Get zone ID
aws route53 list-hosted-zones \
  --query "HostedZones[?Name=='example.com.'].Id" \
  --output text | cut -d'/' -f3

# List all records in zone
aws route53 list-resource-record-sets --hosted-zone-id $ZONE_ID

# Create record
aws route53 change-resource-record-sets \
  --hosted-zone-id $ZONE_ID --change-batch file://change.json

# Update record
aws route53 change-resource-record-sets \
  --hosted-zone-id $ZONE_ID --change-batch file://change.json

# Delete record
aws route53 change-resource-record-sets \
  --hosted-zone-id $ZONE_ID --change-batch file://change.json

# Get change status
aws route53 get-change --id $CHANGE_ID

# Health check status
aws route53 get-health-check-status --health-check-id $HEALTH_CHECK_ID

# Test DNS locally
nslookup example.com
dig example.com
dig @ns-123.awsdns-45.com example.com

# Test propagation globally
for server in 8.8.8.8 1.1.1.1 208.67.222.222; do
  echo "Server: $server"
  dig @$server example.com +short
done
```

---

## Real-World Incident Examples

### Incident 1: Forgotten Failover Records

**What Happened**: After migration, old records weren't deleted. DNS queries returned stale IPs.

**Resolution**:
```bash
# Find orphaned records
aws route53 list-resource-record-sets --hosted-zone-id Z123 \
  --query "ResourceRecordSets[?Type=='A']" > current_records.json

# Compare with known good records
# Delete orphaned records
aws route53 change-resource-record-sets \
  --hosted-zone-id Z123 --change-batch '{
    "Changes": [{
      "Action": "DELETE",
      "ResourceRecordSet": {
        "Name": "old.example.com",
        "Type": "A",
        "TTL": 300,
        "ResourceRecords": [{"Value": "192.0.2.1"}]
      }
    }]
  }'

# Lesson: Regular DNS audit
aws route53 list-resource-record-sets --hosted-zone-id Z123 \
  --output table > dns_audit_$(date +%Y%m%d).txt
```

### Incident 2: Health Check False Positive

**What Happened**: Health check failed due to connection timeout, triggered unwanted failover.

**Resolution**:
```bash
# Increase failure threshold
aws route53 update-health-check \
  --health-check-id abc123 \
  --failure-threshold 5  # from 3 to 5

# Increase request interval for less frequent checks
aws route53 update-health-check \
  --health-check-id abc123 \
  --request-interval 30  # from 10 to 30 seconds

# Lesson: Balance sensitivity vs. false positives
# Too sensitive = unnecessary failovers
# Too lenient = missed actual failures
```

### Incident 3: TTL Too High

**What Happened**: Changed DNS record but users saw old IP for hours.

**Resolution**:
```bash
# Lower TTL BEFORE changes
aws route53 change-resource-record-sets \
  --hosted-zone-id Z123 --change-batch '{
    "Changes": [{
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "api.example.com",
        "Type": "A",
        "TTL": 60,  # Reduced from 3600
        "ResourceRecords": [{"Value": "192.0.2.1"}]
      }
    }]
  }'

# Wait for propagation (old TTL seconds)
sleep 3600  # Wait for old TTL to expire

# Then make the change
aws route53 change-resource-record-sets \
  --hosted-zone-id Z123 --change-batch '{
    "Changes": [{
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "api.example.com",
        "Type": "A",
        "TTL": 60,
        "ResourceRecords": [{"Value": "203.0.113.50"}]
      }
    }]
  }'

# Restore normal TTL after change
sleep 300  # Wait for low TTL to propagate

aws route53 change-resource-record-sets \
  --hosted-zone-id Z123 --change-batch '{
    "Changes": [{
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "api.example.com",
        "Type": "A",
        "TTL": 3600,  # Back to normal
        "ResourceRecords": [{"Value": "203.0.113.50"}]
      }
    }]
  }'

# Lesson: Always plan for TTL when making DNS changes
```

