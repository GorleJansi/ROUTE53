# Route53: Practical DevOps Examples & Hands-On Scenarios

## Quick Reference: Essential CLI Commands

### 1. **Get Hosted Zone ID**
```bash
# List all hosted zones
aws route53 list-hosted-zones

# Output example:
# {
#     "HostedZones": [
#         {
#             "Id": "/hostedzone/Z1234567890ABC",
#             "Name": "example.com.",
#             "Config": {
#                 "PrivateZone": false
#             },
#             "ResourceRecordSetCount": 15
#         }
#     ]
# }

# Extract just the hosted zone ID
ZONE_ID=$(aws route53 list-hosted-zones --query 'HostedZones[0].Id' --output text | cut -d'/' -f3)
echo $ZONE_ID  # Output: Z1234567890ABC
```

### 2. **List All DNS Records**
```bash
aws route53 list-resource-record-sets --hosted-zone-id Z1234567890ABC

# Filter for specific record
aws route53 list-resource-record-sets \
  --hosted-zone-id Z1234567890ABC \
  --query "ResourceRecordSets[?Name=='api.example.com.']"
```

### 3. **Create A Record**
```bash
aws route53 change-resource-record-sets \
  --hosted-zone-id Z1234567890ABC \
  --change-batch '{
    "Changes": [
      {
        "Action": "CREATE",
        "ResourceRecordSet": {
          "Name": "www.example.com",
          "Type": "A",
          "TTL": 300,
          "ResourceRecords": [
            {"Value": "192.0.2.1"}
          ]
        }
      }
    ]
  }'
```

### 4. **Update Record (UPSERT)**
```bash
# UPSERT = UPDATE or INSERT (create if doesn't exist, update if exists)
aws route53 change-resource-record-sets \
  --hosted-zone-id Z1234567890ABC \
  --change-batch '{
    "Changes": [
      {
        "Action": "UPSERT",
        "ResourceRecordSet": {
          "Name": "api.example.com",
          "Type": "A",
          "TTL": 300,
          "ResourceRecords": [
            {"Value": "203.0.113.50"}
          ]
        }
      }
    ]
  }'
```

### 5. **Delete Record**
```bash
# Must provide EXACT current values
aws route53 change-resource-record-sets \
  --hosted-zone-id Z1234567890ABC \
  --change-batch '{
    "Changes": [
      {
        "Action": "DELETE",
        "ResourceRecordSet": {
          "Name": "old.example.com",
          "Type": "A",
          "TTL": 300,
          "ResourceRecords": [
            {"Value": "192.0.2.1"}
          ]
        }
      }
    ]
  }'
```

---

## Real-World Scenario #1: Blue-Green Deployment with Automatic Rollback

**Context**: You're deploying a new version of your API and need instant rollback capability.

### Setup Script
```bash
#!/bin/bash
# deploy.sh - Deploy with instant rollback capability

set -e

ZONE_ID="Z1234567890ABC"
DOMAIN="api.example.com"
BLUE_ELB="blue-elb-123456.us-east-1.elb.amazonaws.com"
GREEN_ELB="green-elb-789012.us-east-1.elb.amazonaws.com"

# Color output
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m'

# Step 1: Save current configuration (for rollback)
echo -e "${YELLOW}📋 Saving current configuration...${NC}"
CURRENT_CONFIG=$(aws route53 list-resource-record-sets \
  --hosted-zone-id $ZONE_ID \
  --query "ResourceRecordSets[?Name=='${DOMAIN}.']" \
  --output json)
echo "$CURRENT_CONFIG" > /tmp/route53_backup.json
echo -e "${GREEN}✓ Backup saved${NC}"

# Step 2: Deploy green environment (new version)
echo -e "${YELLOW}🚀 Deploying to green environment...${NC}"
./deploy_to_green.sh  # Your deployment script

# Step 3: Start canary (10% traffic to new version)
echo -e "${YELLOW}🔄 Starting canary deployment (10% traffic)...${NC}"
aws route53 change-resource-record-sets \
  --hosted-zone-id $ZONE_ID \
  --change-batch '{
    "Changes": [
      {
        "Action": "UPSERT",
        "ResourceRecordSet": {
          "Name": "'${DOMAIN}'",
          "Type": "A",
          "SetIdentifier": "blue",
          "Weight": 90,
          "AliasTarget": {
            "HostedZoneId": "Z35SXDOTRQ7X7K",
            "DNSName": "'${BLUE_ELB}'",
            "EvaluateTargetHealth": true
          }
        }
      },
      {
        "Action": "UPSERT",
        "ResourceRecordSet": {
          "Name": "'${DOMAIN}'",
          "Type": "A",
          "SetIdentifier": "green",
          "Weight": 10,
          "AliasTarget": {
            "HostedZoneId": "Z35SXDOTRQ7X7K",
            "DNSName": "'${GREEN_ELB}'",
            "EvaluateTargetHealth": true
          }
        }
      }
    ]
  }'
echo -e "${GREEN}✓ 10% of traffic now routes to green${NC}"

# Step 4: Monitor metrics
echo -e "${YELLOW}📊 Monitoring for 5 minutes...${NC}"
MONITOR_DURATION=300
ELAPSED=0
ERROR_RATE_THRESHOLD=1.0  # 1% error rate threshold

while [ $ELAPSED -lt $MONITOR_DURATION ]; do
  # Get error rate from CloudWatch
  ERROR_RATE=$(aws cloudwatch get-metric-statistics \
    --namespace "AWS/ApplicationELB" \
    --metric-name "HTTPCode_Target_5XX_Count" \
    --dimensions Name=TargetGroup,Value=targetgroup/green/* \
    --start-time $(date -u -d '5 minutes ago' +%Y-%m-%dT%H:%M:%S) \
    --end-time $(date -u +%Y-%m-%dT%H:%M:%S) \
    --period 60 \
    --statistics Average \
    --query 'Datapoints[0].Average' \
    --output text)
  
  if [ "$ERROR_RATE" != "None" ] && (( $(echo "$ERROR_RATE > $ERROR_RATE_THRESHOLD" | bc -l) )); then
    echo -e "${RED}❌ Error rate detected: ${ERROR_RATE}%${NC}"
    echo -e "${RED}Rolling back...${NC}"
    
    # ROLLBACK
    aws route53 change-resource-record-sets \
      --hosted-zone-id $ZONE_ID \
      --change-batch "$(cat /tmp/route53_backup.json | jq '{Changes: [.[] | {Action: "UPSERT", ResourceRecordSet: .}]}')"
    
    echo -e "${GREEN}✓ Rollback complete${NC}"
    exit 1
  fi
  
  ELAPSED=$((ELAPSED + 30))
  echo "✓ Monitoring... ($ELAPSED/$MONITOR_DURATION seconds)"
  sleep 30
done

# Step 5: Gradually increase traffic to green
echo -e "${YELLOW}📈 Shifting traffic: 25%...${NC}"
for WEIGHT in 25 50 75; do
  aws route53 change-resource-record-sets \
    --hosted-zone-id $ZONE_ID \
    --change-batch '{
      "Changes": [
        {
          "Action": "UPSERT",
          "ResourceRecordSet": {
            "Name": "'${DOMAIN}'",
            "Type": "A",
            "SetIdentifier": "blue",
            "Weight": '$$((100 - WEIGHT))',
            "AliasTarget": {
              "HostedZoneId": "Z35SXDOTRQ7X7K",
              "DNSName": "'${BLUE_ELB}'",
              "EvaluateTargetHealth": true
            }
          }
        },
        {
          "Action": "UPSERT",
          "ResourceRecordSet": {
            "Name": "'${DOMAIN}'",
            "Type": "A",
            "SetIdentifier": "green",
            "Weight": '${WEIGHT}',
            "AliasTarget": {
              "HostedZoneId": "Z35SXDOTRQ7X7K",
              "DNSName": "'${GREEN_ELB}'",
              "EvaluateTargetHealth": true
            }
          }
        }
      ]
    }'
  
  echo -e "${GREEN}✓ Traffic shifted to ${WEIGHT}%${NC}"
  sleep 300  # Wait 5 minutes between shifts
done

# Step 6: Full switchover
echo -e "${YELLOW}🎯 Complete switchover to green...${NC}"
aws route53 change-resource-record-sets \
  --hosted-zone-id $ZONE_ID \
  --change-batch '{
    "Changes": [
      {
        "Action": "UPSERT",
        "ResourceRecordSet": {
          "Name": "'${DOMAIN}'",
          "Type": "A",
          "TTL": 300,
          "ResourceRecords": [
            {"Value": "'${GREEN_ELB}'"}
          ]
        }
      }
    ]
  }'

echo -e "${GREEN}✓✓✓ Deployment complete!${NC}"
echo -e "${GREEN}All traffic now routes to green environment${NC}"
```

---

## Real-World Scenario #2: Multi-Region Active-Active Setup

**Context**: Global SaaS application serving users from multiple continents.

### Infrastructure
```
                      Users Worldwide
                            |
              ______________|_____________
             |              |              |
          [US]          [Europe]         [APAC]
             |              |              |
          [ELB]          [ELB]           [ELB]
           50ms           150ms           120ms
             |              |              |
          [API]          [API]           [API]
         [DB]            [DB]            [DB]
```

### Route53 Configuration
```bash
#!/bin/bash
# setup_multi_region.sh

ZONE_ID="Z1234567890ABC"
DOMAIN="api.example.com"

# US Region
aws route53 change-resource-record-sets \
  --hosted-zone-id $ZONE_ID \
  --change-batch '{
    "Changes": [
      {
        "Action": "UPSERT",
        "ResourceRecordSet": {
          "Name": "'${DOMAIN}'",
          "Type": "A",
          "SetIdentifier": "us-east-primary",
          "GeolocationLocation": {
            "CountryCode": "US"
          },
          "TTL": 60,
          "ResourceRecords": [
            {"Value": "us-east-elb.us-east-1.elb.amazonaws.com"}
          ],
          "HealthCheckId": "health-us-east"
        }
      },
      {
        "Action": "UPSERT",
        "ResourceRecordSet": {
          "Name": "'${DOMAIN}'",
          "Type": "A",
          "SetIdentifier": "eu-west-secondary",
          "GeolocationLocation": {
            "CountryCode": "DE"
          },
          "TTL": 60,
          "ResourceRecords": [
            {"Value": "eu-west-elb.eu-west-1.elb.amazonaws.com"}
          ],
          "HealthCheckId": "health-eu-west"
        }
      },
      {
        "Action": "UPSERT",
        "ResourceRecordSet": {
          "Name": "'${DOMAIN}'",
          "Type": "A",
          "SetIdentifier": "ap-southeast-tertiary",
          "GeolocationLocation": {
            "CountryCode": "SG"
          },
          "TTL": 60,
          "ResourceRecords": [
            {"Value": "ap-southeast-elb.ap-southeast-1.elb.amazonaws.com"}
          ],
          "HealthCheckId": "health-ap-southeast"
        }
      }
    ]
  }'

echo "✓ Multi-region setup complete"
```

### DNS Query Flow
```
User in New York
    ↓
Route53 detects US location
    ↓
Returns US ELB IP
    ↓
~50ms latency

User in Berlin
    ↓
Route53 detects Germany location
    ↓
Returns EU ELB IP
    ↓
~150ms latency

User in Tokyo
    ↓
Route53 detects Asia location
    ↓
Returns APAC ELB IP
    ↓
~120ms latency
```

---

## Real-World Scenario #3: Maintenance Window Traffic Rerouting

**Context**: Primary data center needs maintenance; must reroute all traffic without downtime.

### Maintenance Script
```bash
#!/bin/bash
# maintenance.sh

ZONE_ID="Z1234567890ABC"
DOMAIN="api.example.com"
PRIMARY_ELB="primary-elb.us-east-1.elb.amazonaws.com"
BACKUP_ELB="backup-elb.us-west-2.elb.amazonaws.com"

# Colors for output
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m'

# ==== MAINTENANCE MODE ON ====
echo -e "${YELLOW}🔧 Starting maintenance...${NC}"

# Temporarily failover to backup
aws route53 change-resource-record-sets \
  --hosted-zone-id $ZONE_ID \
  --change-batch '{
    "Changes": [
      {
        "Action": "UPSERT",
        "ResourceRecordSet": {
          "Name": "'${DOMAIN}'",
          "Type": "A",
          "TTL": 60,
          "ResourceRecords": [
            {"Value": "'${BACKUP_ELB}'"}
          ]
        }
      }
    ]
  }'

echo -e "${GREEN}✓ Traffic now routes to backup ($BACKUP_ELB)${NC}"
echo -e "${YELLOW}⏱  Maintenance window: 2 hours${NC}"

# Monitor backup health during maintenance
while true; do
  STATUS=$(curl -s -o /dev/null -w "%{http_code}" https://${BACKUP_ELB}/health)
  echo "Backup health: $STATUS"
  
  if [ "$STATUS" != "200" ]; then
    echo -e "${YELLOW}⚠️  Backup degraded! Manual intervention required.${NC}"
    break
  fi
  
  sleep 60
done

# ==== MAINTENANCE COMPLETE ====
echo -e "${YELLOW}✓ Maintenance complete. Failback to primary...${NC}"

aws route53 change-resource-record-sets \
  --hosted-zone-id $ZONE_ID \
  --change-batch '{
    "Changes": [
      {
        "Action": "UPSERT",
        "ResourceRecordSet": {
          "Name": "'${DOMAIN}'",
          "Type": "A",
          "TTL": 60,
          "ResourceRecords": [
            {"Value": "'${PRIMARY_ELB}'"}
          ]
        }
      }
    ]
  }'

echo -e "${GREEN}✓ Maintenance complete. Traffic restored to primary.${NC}"
```

---

## Real-World Scenario #4: Health Check & Auto-Failover

**Context**: Detect when servers are unhealthy and automatically failover.

### Health Check Setup
```bash
#!/bin/bash
# health_check_setup.sh

# Create health check for primary server
PRIMARY_HEALTH=$(aws route53 create-health-check \
  --caller-reference "primary-$(date +%s)" \
  --health-check-config '{
    "Type": "HTTPS",
    "ResourcePath": "/api/health",
    "FullyQualifiedDomainName": "api-primary.example.com",
    "Port": 443,
    "RequestInterval": 30,
    "FailureThreshold": 3
  }' \
  --query 'HealthCheck.Id' \
  --output text)

echo "Primary health check ID: $PRIMARY_HEALTH"

# Create health check for secondary (failover)
SECONDARY_HEALTH=$(aws route53 create-health-check \
  --caller-reference "secondary-$(date +%s)" \
  --health-check-config '{
    "Type": "HTTPS",
    "ResourcePath": "/api/health",
    "FullyQualifiedDomainName": "api-secondary.example.com",
    "Port": 443,
    "RequestInterval": 30,
    "FailureThreshold": 3
  }' \
  --query 'HealthCheck.Id' \
  --output text)

echo "Secondary health check ID: $SECONDARY_HEALTH"

# Create CloudWatch alarm for primary
aws cloudwatch put-metric-alarm \
  --alarm-name route53-primary-health \
  --alarm-description "Alert if primary Route53 health check fails" \
  --metric-name HealthCheckStatus \
  --namespace AWS/Route53 \
  --statistic Minimum \
  --period 60 \
  --threshold 1 \
  --comparison-operator LessThanThreshold \
  --alarm-actions arn:aws:sns:us-east-1:123456789:AlertTopic

echo "✓ Health checks configured"
```

### Failover DNS Configuration
```bash
#!/bin/bash
# failover_dns_setup.sh

ZONE_ID="Z1234567890ABC"
DOMAIN="api.example.com"
PRIMARY_IP="192.0.2.1"
SECONDARY_IP="192.0.2.2"

aws route53 change-resource-record-sets \
  --hosted-zone-id $ZONE_ID \
  --change-batch '{
    "Changes": [
      {
        "Action": "UPSERT",
        "ResourceRecordSet": {
          "Name": "'${DOMAIN}'",
          "Type": "A",
          "SetIdentifier": "primary",
          "Failover": "PRIMARY",
          "TTL": 60,
          "ResourceRecords": [{"Value": "'${PRIMARY_IP}'"}],
          "HealthCheckId": "health-check-id-primary"
        }
      },
      {
        "Action": "UPSERT",
        "ResourceRecordSet": {
          "Name": "'${DOMAIN}'",
          "Type": "A",
          "SetIdentifier": "secondary",
          "Failover": "SECONDARY",
          "TTL": 60,
          "ResourceRecords": [{"Value": "'${SECONDARY_IP}'"}]
        }
      }
    ]
  }'

echo "✓ Failover DNS configured"
echo "Primary: ${PRIMARY_IP}"
echo "Secondary: ${SECONDARY_IP}"
```

### Health Check Status Monitoring
```bash
#!/bin/bash
# monitor_health.sh

HEALTH_CHECK_ID="your-health-check-id"
SLACK_WEBHOOK="https://hooks.slack.com/services/YOUR/WEBHOOK/URL"

# Function to send Slack notification
notify_slack() {
  local status=$1
  local message=$2
  
  curl -X POST $SLACK_WEBHOOK \
    -H 'Content-Type: application/json' \
    -d '{
      "text": "'$message'",
      "attachments": [{
        "color": "'$([ "$status" = "Healthy" ] && echo "good" || echo "danger")'",
        "title": "Health Check Status: '$status'",
        "ts": '$(date +%s)'
      }]
    }'
}

# Check health status every 60 seconds
while true; do
  STATUS=$(aws route53 get-health-check-status \
    --health-check-id $HEALTH_CHECK_ID \
    --query 'HealthCheckObservations[0].StatusReport.Status' \
    --output text)
  
  if [ "$STATUS" = "Failure" ]; then
    notify_slack "Unhealthy" "API primary server is DOWN!"
  elif [ "$STATUS" = "Success" ]; then
    notify_slack "Healthy" "API primary server is UP"
  fi
  
  sleep 60
done
```

---

## DevOps Cheat Sheet

### Common Operations
```bash
# List all hosted zones
aws route53 list-hosted-zones

# Get all records in zone
aws route53 list-resource-record-sets --hosted-zone-id Z1234567890ABC

# View specific record
aws route53 list-resource-record-sets --hosted-zone-id Z1234567890ABC \
  --query "ResourceRecordSets[?Name=='example.com.']"

# Create/update batch changes
aws route53 change-resource-record-sets --hosted-zone-id Z1234567890ABC \
  --change-batch file://changes.json

# Get health check status
aws route53 get-health-check-status --health-check-id abc123

# List health checks
aws route53 list-health-checks

# Get change status
aws route53 get-change --id /change/C1234567890ABC
```

### Bash Functions (Add to ~/.bashrc)
```bash
# Get zone ID by domain name
get_zone_id() {
  aws route53 list-hosted-zones --query "HostedZones[?Name=='${1}.'].Id" --output text | cut -d'/' -f3
}

# List records for domain
list_records() {
  local ZONE_ID=$(get_zone_id $1)
  aws route53 list-resource-record-sets --hosted-zone-id $ZONE_ID
}

# Quick DNS lookup
dns_lookup() {
  dig +short $1 @8.8.8.8
}

# Test DNS propagation globally
test_dns_propagation() {
  echo "Testing DNS propagation for $1"
  for ns in ns1.google.com ns1.quad9.net a.ns.apple.com; do
    echo -n "$ns: "
    dig +short $1 @$ns
  done
}

# Usage examples:
# get_zone_id example.com
# list_records example.com
# dns_lookup api.example.com
# test_dns_propagation example.com
```

---

## Troubleshooting Common Issues

### Issue 1: DNS Changes Take Too Long to Propagate
```bash
# Check TTL (should be low for critical services)
aws route53 list-resource-record-sets --hosted-zone-id Z1234567890ABC \
  --query "ResourceRecordSets[?Name=='api.example.com.'].TTL"

# Lower TTL before making changes
aws route53 change-resource-record-sets --hosted-zone-id Z1234567890ABC \
  --change-batch '{
    "Changes": [{
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "api.example.com",
        "Type": "A",
        "TTL": 60,
        "ResourceRecords": [{"Value": "192.0.2.1"}]
      }
    }]
  }'
```

### Issue 2: Health Check Failing
```bash
# Check health check configuration
aws route53 get-health-check --health-check-id abc123

# Test endpoint manually
curl -v https://api.example.com/health

# Check CloudWatch metrics
aws cloudwatch get-metric-statistics \
  --namespace AWS/Route53 \
  --metric-name HealthCheckStatus \
  --dimensions Name=HealthCheckId,Value=abc123 \
  --start-time 2024-01-15T00:00:00Z \
  --end-time 2024-01-15T23:59:59Z \
  --period 300 \
  --statistics Average
```

### Issue 3: Weighted Routing Not Distributing Traffic
```bash
# Verify weights are set correctly
aws route53 list-resource-record-sets --hosted-zone-id Z1234567890ABC \
  --query "ResourceRecordSets[?Type=='A'].{Name:Name,Weight:Weight,SetIdentifier:SetIdentifier}"

# Expected: Weights should sum to 100
# Verify SetIdentifier is different for each weighted record
```

---

## Performance Tips

1. **Use low TTL during deployments** (60-300 seconds)
2. **Use high TTL for stable records** (3600-86400 seconds)
3. **Use ALIAS records** for AWS resources (no query charges)
4. **Monitor DNS query volume** via CloudWatch
5. **Cache DNS responses** on application servers

