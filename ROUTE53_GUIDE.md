# AWS Route53: Complete Guide for DevOps

## Table of Contents
1. [What is Route53?](#what-is-route53)
2. [Core Concepts](#core-concepts)
3. [Key Features](#key-features)
4. [Real-World DevOps Examples](#real-world-devops-examples)
5. [Day-to-Day DevOps Activities](#day-to-day-devops-activities)
6. [Best Practices](#best-practices)

---

## What is Route53?

**Route53** is AWS's fully managed Domain Name System (DNS) web service. The name "Route53" refers to port 53, which is the standard port for DNS queries.

"Amazon Route 53 is a highly available and scalable DNS service used to route user requests to AWS resources such as ALBs, EC2 instances, CloudFront distributions, and APIs using DNS records, routing policies, and health checks."

### Simple Definition:
Route53 translates human-readable domain names (like `www.example.com`) into IP addresses (like `192.0.2.1`) that computers use to communicate over the internet.

### Key Role:
- Acts as the "phonebook" of the internet
- Directs user traffic to your applications
- Manages DNS records for your domains
- Provides intelligent routing capabilities

---

## Core Concepts

### 1. **DNS Records**

| Record Type | Purpose | Example |
|-----------|---------|---------|
| **A** | Maps domain to IPv4 address | `example.com → 192.0.2.1` |
| **AAAA** | Maps domain to IPv6 address | `example.com → 2001:db8::1` |
| **CNAME** | Aliases one domain to another | `www.example.com → example.com` |
| **MX** | Mail server routing | `mail.example.com` |
| **TXT** | Text records (SPF, DKIM, DMARC) | Email authentication |
| **NS** | Nameserver delegation | Points to Route53 nameservers |
| **SOA** | Start of Authority | Administrative info |
| **SRV** | Service records | `_service._proto.example.com` |

### 2. **Hosted Zones**

A **Hosted Zone** is a container for all DNS records for a specific domain.

```
Hosted Zone: example.com
├── A record: example.com → 192.0.2.1
├── CNAME record: www.example.com → example.com
├── MX record: mail.example.com
└── TXT record: SPF validation
```

### 3. **Routing Policies**

#### Simple Routing
- Single resource, one DNS record
- No health checks

#### Weighted Routing
- Distribute traffic by percentage
- **Example**: 70% to Production, 30% to Canary deployment

#### Latency-based Routing
- Route to lowest latency endpoint
- **Example**: US users → US servers, EU users → EU servers

#### Failover Routing
- Active-Passive failover
- **Example**: Primary DB → Standby DB if primary fails

#### Geolocation Routing
- Route based on user's geographic location
- **Example**: Serve content in local language/currency

#### Geoproximity Routing
- Route based on geographic location with bias
- **Example**: Prefer nearby region with adjustable bias

#### Multi-value Answer Routing
- Multiple healthy resources
- Returns up to 8 random records

---

## Key Features

### ✅ **Domain Registration**
- Register and manage domains directly
- Auto-renewal
- Privacy protection

### ✅ **Health Checks**
- Monitor endpoint health
- Trigger automatic failovers
- SNS notifications for failures

### ✅ **Alias Records**
- AWS-specific feature
- No additional charges for queries
- Route to AWS resources (ELB, CloudFront, S3, etc.)

### ✅ **Traffic Policies**
- Create complex routing rules visually
- Version control for policies
- Reusable across multiple domains

### ✅ **DDoS Protection**
- Built-in DDoS protection
- Integrated with AWS Shield Standard

---

## Real-World DevOps Examples

### Example 1: Multi-Region High Availability

**Scenario**: E-commerce platform running in US-East (primary) and EU-West (secondary)

```yaml
# Route53 Configuration
Hosted Zone: shop.example.com

A Record - Latency-Based Routing:
  shop.example.com:
    - Region: us-east-1
      Value: 192.0.2.10 (ELB)
      Health Check: /health
      Set ID: us-east-primary
    
    - Region: eu-west-1
      Value: 203.0.113.20 (ELB)
      Health Check: /health
      Set ID: eu-west-secondary
```

**How it works**:
- US users automatically routed to US-East (lowest latency)
- EU users automatically routed to EU-West
- If US-East fails health check, ALL users route to EU-West
- If US-East recovers, traffic shifts back

**Day-to-day impact**:
```
Morning: US peak hours → 90% traffic to US-East
Evening: EU peak hours → Traffic shifts to EU-West automatically
No manual intervention needed
```

---

### Example 2: Blue-Green Deployment

**Scenario**: Deploying new API version with zero downtime

```yaml
# Current Setup (Blue - Stable)
api.example.com → ELB-Blue (v1.5.0)

# Deploy new version (Green - Testing)
# Both running in parallel

# Step 1: Deploy to Green environment
Green Deployment:
  - New instances running v2.0.0
  - Connected to test database
  - Health checks passing

# Step 2: Update Route53 (Weighted Routing)
api.example.com - Weighted:
  - Blue (v1.5.0): 100% traffic
  - Green (v2.0.0): 0% traffic

# Step 3: Gradual shift
api.example.com - Weighted:
  - Blue (v1.5.0): 90% traffic (Monitor metrics)
  - Green (v2.0.0): 10% traffic (Canary)
  
# Step 4: Full switchover
api.example.com - Weighted:
  - Blue (v1.5.0): 0% traffic
  - Green (v2.0.0): 100% traffic

# If issues detected, instant rollback:
api.example.com:
  - Blue (v1.5.0): 100% traffic
```

**CLI Example**:
```bash
# Get current weighted routing
aws route53 list-resource-record-sets \
  --hosted-zone-id Z1234567890ABC \
  --query "ResourceRecordSets[?Name=='api.example.com']"

# Update to canary deployment (10% to new version)
aws route53 change-resource-record-sets \
  --hosted-zone-id Z1234567890ABC \
  --change-batch '{
    "Changes": [
      {
        "Action": "UPSERT",
        "ResourceRecordSet": {
          "Name": "api.example.com",
          "Type": "A",
          "SetIdentifier": "api-green",
          "Weight": 10,
          "AliasTarget": {
            "HostedZoneId": "Z35SXDOTRQ7X7K",
            "DNSName": "api-green-elb.us-east-1.elb.amazonaws.com",
            "EvaluateTargetHealth": true
          }
        }
      }
    ]
  }'
```

---

### Example 3: Database Failover

**Scenario**: Primary RDS database fails, automatic failover to standby

```yaml
# Normal Operation
db.example.com (A Record):
  - Primary RDS: 10.0.1.100 (us-east-1)
  - Health Check: TCP port 3306, every 30 seconds

# Primary database fails (Health check fails)
# Route53 automatically updates:

db.example.com (Failover - Secondary):
  - Standby RDS: 10.0.2.100 (us-east-1)
  - Connection string updates immediately
  - Application reconnects to standby

# Result:
- Automatic failover in ~30 seconds
- No manual DNS update needed
- Applications reconnect automatically
```

**Lambda Function for Monitoring**:
```python
import boto3
import json

route53 = boto3.client('route53')
rds = boto3.client('rds')

def health_check_handler(event, context):
    """Custom health check for RDS database"""
    
    db_instance = rds.describe_db_instances(
        DBInstanceIdentifier='production-db'
    )['DBInstances'][0]
    
    status = db_instance['DBInstanceStatus']
    
    # Return healthy only if status is 'available'
    is_healthy = status == 'available'
    
    return {
        'statusCode': 200 if is_healthy else 503,
        'body': json.dumps({
            'healthy': is_healthy,
            'status': status
        })
    }
```

---

### Example 4: Traffic Shifting for Cost Optimization

**Scenario**: Reduce expensive on-demand instances during off-peak hours

```yaml
# Peak Hours (9 AM - 5 PM, Mon-Fri)
api.example.com - Weighted:
  - On-Demand instances: 80% (Fast, expensive)
  - Spot instances: 20% (Cheaper, for test)

# Off-Peak Hours (5 PM - 9 AM, Mon-Fri + Weekends)
api.example.com - Weighted:
  - On-Demand instances: 0% (Scaled down)
  - Spot instances: 100% (Cost-effective)
  - Reserved instances: 0% (Idle)

# Cost Savings:
- Peak: 80% on-demand = ~$2000/day
- Off-Peak: 100% spot = ~$200/day
- Monthly Savings: ~$54,000
```

**Terraform Configuration**:
```hcl
# Peak hours (9 AM - 5 PM)
resource "aws_route53_record" "api_peak" {
  zone_id = aws_route53_zone.main.zone_id
  name    = "api.example.com"
  type    = "A"
  
  weighted_routing_policy {
    weight = 80
  }
  
  set_identifier = "on-demand"
  alias {
    name                   = aws_lb.on_demand.dns_name
    zone_id                = aws_lb.on_demand.zone_id
    evaluate_target_health = true
  }
}

# Off-peak hours (5 PM - 9 AM)
resource "aws_route53_record" "api_offpeak" {
  zone_id = aws_route53_zone.main.zone_id
  name    = "api.example.com"
  type    = "A"
  
  weighted_routing_policy {
    weight = 100
  }
  
  set_identifier = "spot-instances"
  alias {
    name                   = aws_lb.spot.dns_name
    zone_id                = aws_lb.spot.zone_id
    evaluate_target_health = true
  }
}
```

---

## Day-to-Day DevOps Activities

### 🔧 **Daily Tasks**

#### 1. Monitor Health Checks
```bash
# Check health of endpoints
aws route53 get-health-check-status \
  --health-check-id abcdef12-3456-7890-abcd-ef1234567890 \
  --query 'HealthCheckObservations[*]'

# Expected output:
# Shows each health checker location (Ohio, N.Virginia, etc.)
# Shows pass/fail status from each location
```

#### 2. View DNS Query Metrics
```bash
# Via AWS CloudWatch
aws cloudwatch get-metric-statistics \
  --namespace AWS/Route53 \
  --metric-name DNSQueries \
  --start-time 2024-01-15T00:00:00Z \
  --end-time 2024-01-15T23:59:59Z \
  --period 3600 \
  --statistics Sum
```

#### 3. Check Current Routing Configuration
```bash
# List all records in hosted zone
aws route53 list-resource-record-sets \
  --hosted-zone-id Z1234567890ABC \
  --output table

# Filter specific domain
aws route53 list-resource-record-sets \
  --hosted-zone-id Z1234567890ABC \
  --query "ResourceRecordSets[?Name=='api.example.com.']"
```

### 📋 **Weekly Tasks**

#### 1. Review Traffic Distribution
```bash
# Analyze weighted routing distribution
aws route53 list-resource-record-sets \
  --hosted-zone-id Z1234567890ABC \
  --query "ResourceRecordSets[?Type=='A' && Weight]" \
  --output table
```

#### 2. Audit DNS Records for Compliance
```bash
# Find outdated records
aws route53 list-resource-record-sets \
  --hosted-zone-id Z1234567890ABC \
  | grep -i "old-server"

# Remove deprecated records
aws route53 change-resource-record-sets \
  --hosted-zone-id Z1234567890ABC \
  --change-batch '{
    "Changes": [{
      "Action": "DELETE",
      "ResourceRecordSet": {
        "Name": "old-server.example.com",
        "Type": "A",
        "TTL": 300,
        "ResourceRecords": [{"Value": "192.0.2.1"}]
      }
    }]
  }'
```

#### 3. Test Failover Procedures
```bash
# Temporarily disable primary endpoint
aws route53 update-health-check \
  --health-check-id abcdef12-3456-7890-abcd-ef1234567890 \
  --failure-threshold 1

# Monitor failover
aws route53 get-health-check-status \
  --health-check-id abcdef12-3456-7890-abcd-ef1234567890

# Re-enable after testing
aws route53 update-health-check \
  --health-check-id abcdef12-3456-7890-abcd-ef1234567890 \
  --failure-threshold 3
```

### 🚨 **Incident Response**

#### Scenario: API endpoint down

```bash
# Step 1: Check health status
aws route53 get-health-check-status --health-check-id <ID>

# Step 2: If primary failed, verify failover
aws route53 list-resource-record-sets \
  --hosted-zone-id <ID> \
  --query "ResourceRecordSets[?Type=='A']"

# Step 3: If failover didn't work, manually update DNS
aws route53 change-resource-record-sets \
  --hosted-zone-id Z1234567890ABC \
  --change-batch '{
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

# Step 4: Notify team in Slack
curl -X POST $SLACK_WEBHOOK \
  -H 'Content-Type: application/json' \
  -d '{
    "text": "🚨 API failover triggered",
    "blocks": [{
      "type": "section",
      "text": {
        "type": "mrkdwn",
        "text": "*Incident*: api.example.com failover\n*Status*: Active\n*Time*: '$(date)'"
      }
    }]
  }'
```

---

## Best Practices

### ✅ **DNS Configuration**
1. **Low TTL for critical services** (60-300 seconds)
2. **High TTL for stable records** (3600-86400 seconds)
3. **Always enable health checks** for production traffic
4. **Use ALIAS records** for AWS resources (free queries)

### ✅ **Redundancy**
```yaml
# DON'T: Single point of failure
api.example.com → us-east-1 (only)

# DO: Multi-region redundancy
api.example.com:
  - Primary: us-east-1 (latency-based)
  - Secondary: eu-west-1 (latency-based)
  - Tertiary: ap-southeast-1 (latency-based)
```

### ✅ **Monitoring**
```bash
# Set up CloudWatch alarms
aws cloudwatch put-metric-alarm \
  --alarm-name route53-health-check-failed \
  --alarm-description "Alert if Route53 health check fails" \
  --metric-name HealthCheckStatus \
  --namespace AWS/Route53 \
  --statistic Minimum \
  --period 60 \
  --threshold 1 \
  --comparison-operator LessThanThreshold \
  --alarm-actions arn:aws:sns:us-east-1:123456789:AlertTopic
```

### ✅ **Documentation**
- Document all DNS records
- Keep change history
- Record business purpose for each record
- Update when infrastructure changes

### ✅ **Security**
```yaml
# DNS Security Best Practices
1. Enable DNSSEC for domain integrity
2. Restrict IAM permissions:
   - Only allow specific users to modify DNS
   - Require MFA for production changes
3. Monitor DNS query logs
4. Implement DDoS protection (AWS Shield)
```

---

## Summary: Route53 in DevOps

| Activity | Frequency | Tool/Command | Impact |
|----------|-----------|--------------|--------|
| Monitor health checks | Every hour | `get-health-check-status` | Uptime |
| View traffic metrics | Daily | CloudWatch dashboard | Performance |
| Update routing weights | Weekly | `change-resource-record-sets` | Cost optimization |
| Test failover | Monthly | Manual simulation | Disaster recovery |
| Audit DNS records | Monthly | `list-resource-record-sets` | Security/compliance |

**Key Takeaway**: Route53 is the central nervous system of your AWS infrastructure, directing traffic intelligently and enabling zero-downtime deployments, multi-region failovers, and cost optimization.
