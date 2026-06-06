# Route53: Terraform Infrastructure as Code Examples

## Basic Hosted Zone Setup

```hcl
# Create a hosted zone for your domain
resource "aws_route53_zone" "main" {
  name = "example.com"

  tags = {
    Name        = "example.com"
    Environment = "production"
    ManagedBy   = "Terraform"
  }
}

# Output the nameservers (you'll point your registrar to these)
output "nameservers" {
  description = "Route53 nameservers - add these to your domain registrar"
  value       = aws_route53_zone.main.name_servers
}
```

---

## Simple A Record

```hcl
# Static IP pointing to a server
resource "aws_route53_record" "www" {
  zone_id = aws_route53_zone.main.zone_id
  name    = "www.example.com"
  type    = "A"
  ttl     = 300
  records = ["203.0.113.50"]
}
```

---

## Alias Records (AWS-Specific)

```hcl
# Alias to ELB (no charge for Route53 queries)
resource "aws_route53_record" "api_elb" {
  zone_id = aws_route53_zone.main.zone_id
  name    = "api.example.com"
  type    = "A"

  alias {
    name                   = aws_lb.main.dns_name
    zone_id                = aws_lb.main.zone_id
    evaluate_target_health = true
  }
}

# Alias to CloudFront
resource "aws_route53_record" "cdn" {
  zone_id = aws_route53_zone.main.zone_id
  name    = "cdn.example.com"
  type    = "A"

  alias {
    name                   = aws_cloudfront_distribution.main.domain_name
    zone_id                = aws_cloudfront_distribution.main.hosted_zone_id
    evaluate_target_health = false
  }
}

# Alias to S3 website
resource "aws_route53_record" "s3_website" {
  zone_id = aws_route53_zone.main.zone_id
  name    = "site.example.com"
  type    = "A"

  alias {
    name                   = aws_s3_bucket_website_configuration.main.website_endpoint
    zone_id                = aws_s3_bucket.main.region
    evaluate_target_health = false
  }
}
```

---

## Health Checks

```hcl
# Health check for endpoint
resource "aws_route53_health_check" "api_primary" {
  fqdn              = "api-primary.example.com"
  port              = 443
  type              = "HTTPS"
  resource_path     = "/health"
  failure_threshold = 3
  request_interval  = 30

  tags = {
    Name = "api-primary-health"
  }
}

# Health check via CloudWatch alarm
resource "aws_route53_health_check" "database" {
  type                            = "CLOUDWATCH_METRIC"
  cloudwatch_alarm_name           = aws_cloudwatch_metric_alarm.db_status.alarm_name
  cloudwatch_alarm_region         = "us-east-1"
  insufficient_data_health_status = "Unhealthy"

  tags = {
    Name = "database-health"
  }
}

# CloudWatch alarm for health check
resource "aws_cloudwatch_metric_alarm" "db_status" {
  alarm_name          = "database-status"
  comparison_operator = "LessThanThreshold"
  evaluation_periods  = "2"
  metric_name         = "DatabaseConnections"
  namespace           = "AWS/RDS"
  period              = "300"
  statistic           = "Average"
  threshold           = "1"
  alarm_description   = "Alert if database has no connections"
  treat_missing_data  = "breaching"

  dimensions = {
    DBInstanceIdentifier = aws_db_instance.main.identifier
  }
}
```

---

## Failover Routing (Active-Passive)

```hcl
# Primary resource
resource "aws_route53_record" "api_primary" {
  zone_id            = aws_route53_zone.main.zone_id
  name               = "api.example.com"
  type               = "A"
  set_identifier     = "primary"
  failover_routing_policy {
    type = "PRIMARY"
  }
  ttl     = 60
  records = [aws_lb.primary.ip]

  # Must have health check for primary
  health_check_id = aws_route53_health_check.api_primary.id
}

# Secondary resource (failover)
resource "aws_route53_record" "api_secondary" {
  zone_id            = aws_route53_zone.main.zone_id
  name               = "api.example.com"
  type               = "A"
  set_identifier     = "secondary"
  failover_routing_policy {
    type = "SECONDARY"
  }
  ttl     = 60
  records = [aws_lb.secondary.ip]
}
```

---

## Weighted Routing (Canary Deployments)

```hcl
# Blue environment (stable, 90% traffic)
resource "aws_route53_record" "api_blue" {
  zone_id            = aws_route53_zone.main.zone_id
  name               = "api.example.com"
  type               = "A"
  set_identifier     = "blue"
  weighted_routing_policy {
    weight = 90
  }
  ttl = 60

  alias {
    name                   = aws_lb.blue.dns_name
    zone_id                = aws_lb.blue.zone_id
    evaluate_target_health = true
  }

  health_check_id = aws_route53_health_check.blue.id
}

# Green environment (new, 10% traffic - canary)
resource "aws_route53_record" "api_green" {
  zone_id            = aws_route53_zone.main.zone_id
  name               = "api.example.com"
  type               = "A"
  set_identifier     = "green"
  weighted_routing_policy {
    weight = 10
  }
  ttl = 60

  alias {
    name                   = aws_lb.green.dns_name
    zone_id                = aws_lb.green.zone_id
    evaluate_target_health = true
  }

  health_check_id = aws_route53_health_check.green.id
}

# Update weights during deployment
# During testing: Blue 90%, Green 10%
# After validation: Blue 0%, Green 100%
# Rollback if needed: Blue 100%, Green 0%
```

---

## Latency-Based Routing (Multi-Region)

```hcl
# US Region
resource "aws_route53_record" "api_us" {
  zone_id            = aws_route53_zone.main.zone_id
  name               = "api.example.com"
  type               = "A"
  set_identifier     = "us-east-1"
  latency_routing_policy {
    region = "us-east-1"
  }
  ttl = 60

  alias {
    name                   = aws_lb.us.dns_name
    zone_id                = aws_lb.us.zone_id
    evaluate_target_health = true
  }

  health_check_id = aws_route53_health_check.us.id
}

# EU Region
resource "aws_route53_record" "api_eu" {
  zone_id            = aws_route53_zone.main.zone_id
  name               = "api.example.com"
  type               = "A"
  set_identifier     = "eu-west-1"
  latency_routing_policy {
    region = "eu-west-1"
  }
  ttl = 60

  alias {
    name                   = aws_lb.eu.dns_name
    zone_id                = aws_lb.eu.zone_id
    evaluate_target_health = true
  }

  health_check_id = aws_route53_health_check.eu.id
}

# APAC Region
resource "aws_route53_record" "api_ap" {
  zone_id            = aws_route53_zone.main.zone_id
  name               = "api.example.com"
  type               = "A"
  set_identifier     = "ap-southeast-1"
  latency_routing_policy {
    region = "ap-southeast-1"
  }
  ttl = 60

  alias {
    name                   = aws_lb.ap.dns_name
    zone_id                = aws_lb.ap.zone_id
    evaluate_target_health = true
  }

  health_check_id = aws_route53_health_check.ap.id
}
```

---

## Geolocation Routing

```hcl
# Default (no location specified) - fallback for all other locations
resource "aws_route53_record" "api_default" {
  zone_id            = aws_route53_zone.main.zone_id
  name               = "api.example.com"
  type               = "A"
  set_identifier     = "default"
  geolocation_routing_policy {
    country = "*"
  }
  ttl = 60

  alias {
    name                   = aws_lb.global.dns_name
    zone_id                = aws_lb.global.zone_id
    evaluate_target_health = true
  }
}

# United States
resource "aws_route53_record" "api_us_geo" {
  zone_id            = aws_route53_zone.main.zone_id
  name               = "api.example.com"
  type               = "A"
  set_identifier     = "usa"
  geolocation_routing_policy {
    country = "US"
  }
  ttl = 60

  alias {
    name                   = aws_lb.us.dns_name
    zone_id                = aws_lb.us.zone_id
    evaluate_target_health = true
  }
}

# European Union
resource "aws_route53_record" "api_eu_geo" {
  zone_id            = aws_route53_zone.main.zone_id
  name               = "api.example.com"
  type               = "A"
  set_identifier     = "eu"
  geolocation_routing_policy {
    country = "DE"  # Germany
  }
  ttl = 60

  alias {
    name                   = aws_lb.eu.dns_name
    zone_id                = aws_lb.eu.zone_id
    evaluate_target_health = true
  }
}

# Asia-Pacific
resource "aws_route53_record" "api_ap_geo" {
  zone_id            = aws_route53_zone.main.zone_id
  name               = "api.example.com"
  type               = "A"
  set_identifier     = "apac"
  geolocation_routing_policy {
    country = "SG"  # Singapore
  }
  ttl = 60

  alias {
    name                   = aws_lb.ap.dns_name
    zone_id                = aws_lb.ap.zone_id
    evaluate_target_health = true
  }
}
```

---

## Traffic Policy (Complex Routing)

```hcl
# Traffic policy document (JSON)
resource "aws_route53_traffic_policy" "api" {
  name             = "api-routing-policy"
  document         = jsonencode({
    "AWSPolicyFormatVersion": "2015-10-01",
    "RecordType": "A",
    "Endpoints": {
      "prod-endpoint": {
        "Type": "A",
        "Region": "us-east-1",
        "HealthCheck": aws_route53_health_check.prod.id
      },
      "canary-endpoint": {
        "Type": "A",
        "Region": "us-east-1",
        "HealthCheck": aws_route53_health_check.canary.id
      }
    },
    "RootRecordType": "A",
    "Policies": {
      "prod-policy": {
        "EvaluateTargetHealth": true,
        "GeoproximityLocation": [{
          "Bias": 0,
          "EndpointReference": "prod-endpoint",
          "Region": "us-east-1"
        }]
      }
    }
  })
  type = "A"
}

# Apply traffic policy to domain
resource "aws_route53_traffic_policy_instance" "api" {
  zone_id             = aws_route53_zone.main.zone_id
  name                = "api.example.com"
  traffic_policy_id   = aws_route53_traffic_policy.api.id
  traffic_policy_version = aws_route53_traffic_policy.api.latest_version
  ttl                 = 60
}
```

---

## Complete Multi-Region Setup Example

```hcl
# variables.tf
variable "aws_regions" {
  type = list(object({
    name     = string
    elb_dns  = string
    priority = number
  }))
  default = [
    { name = "us-east-1", elb_dns = "elb-us.amazonaws.com", priority = 1 },
    { name = "eu-west-1", elb_dns = "elb-eu.amazonaws.com", priority = 2 },
    { name = "ap-southeast-1", elb_dns = "elb-ap.amazonaws.com", priority = 3 }
  ]
}

# main.tf
resource "aws_route53_zone" "main" {
  name = "api.example.com"
}

# Health checks for each region
resource "aws_route53_health_check" "regions" {
  for_each = { for r in var.aws_regions : r.name => r }

  fqdn              = each.value.elb_dns
  port              = 443
  type              = "HTTPS"
  resource_path     = "/health"
  failure_threshold = 3
  request_interval  = 30

  tags = {
    Name   = "health-${each.key}"
    Region = each.key
  }
}

# Latency-based routing records
resource "aws_route53_record" "api" {
  for_each = { for r in var.aws_regions : r.name => r }

  zone_id            = aws_route53_zone.main.zone_id
  name               = "api.example.com"
  type               = "A"
  set_identifier     = each.value.name
  latency_routing_policy {
    region = each.value.name
  }
  ttl = 60

  alias {
    name                   = each.value.elb_dns
    zone_id                = aws_lb.regions[each.key].zone_id
    evaluate_target_health = true
  }

  health_check_id = aws_route53_health_check.regions[each.key].id

  depends_on = [aws_route53_health_check.regions]
}

# Outputs
output "nameservers" {
  value = aws_route53_zone.main.name_servers
}

output "regional_endpoints" {
  value = {
    for region, record in aws_route53_record.api :
    region => record.fqdn
  }
}
```

---

## DNS Records Management

```hcl
# Mail server (MX records)
resource "aws_route53_record" "mx" {
  zone_id = aws_route53_zone.main.zone_id
  name    = "example.com"
  type    = "MX"
  ttl     = 3600
  records = [
    "10 mail.example.com",
    "20 mail2.example.com"
  ]
}

# Email authentication (SPF, DKIM, DMARC)
resource "aws_route53_record" "spf" {
  zone_id = aws_route53_zone.main.zone_id
  name    = "example.com"
  type    = "TXT"
  ttl     = 3600
  records = ["v=spf1 include:_spf.google.com ~all"]
}

resource "aws_route53_record" "dkim" {
  zone_id = aws_route53_zone.main.zone_id
  name    = "default._domainkey.example.com"
  type    = "TXT"
  ttl     = 3600
  records = ["v=DKIM1; k=rsa; p=MIGfMA0GCSqGSIb3..."]
}

resource "aws_route53_record" "dmarc" {
  zone_id = aws_route53_zone.main.zone_id
  name    = "_dmarc.example.com"
  type    = "TXT"
  ttl     = 3600
  records = ["v=DMARC1; p=quarantine; rua=mailto:admin@example.com"]
}

# CNAME record
resource "aws_route53_record" "cname" {
  zone_id = aws_route53_zone.main.zone_id
  name    = "www.example.com"
  type    = "CNAME"
  ttl     = 300
  records = ["example.com"]
}

# NS record for subdomain delegation
resource "aws_route53_record" "subdomain_ns" {
  zone_id = aws_route53_zone.main.zone_id
  name    = "api.example.com"
  type    = "NS"
  ttl     = 300
  records = [
    "ns1.api.example.com",
    "ns2.api.example.com"
  ]
}

# CAA record (Certificate Authority Authorization)
resource "aws_route53_record" "caa" {
  zone_id = aws_route53_zone.main.zone_id
  name    = "example.com"
  type    = "CAA"
  ttl     = 3600
  records = [
    "0 issue \"letsencrypt.org\"",
    "0 issuewild \";\"",
    "0 iodef \"mailto:admin@example.com\""
  ]
}
```

---

## Terraform Plan & Apply

```bash
# Initialize Terraform
terraform init

# Validate configuration
terraform validate

# Plan changes (see what will be created)
terraform plan -out=tfplan

# Show detailed plan
terraform show tfplan

# Apply changes
terraform apply tfplan

# Destroy resources
terraform destroy

# Target specific resource
terraform apply -target=aws_route53_record.api_blue

# View current state
terraform state show aws_route53_record.api_blue
terraform state list
```

---

## Common Terraform Patterns

### Pattern 1: Dynamic Record Creation
```hcl
locals {
  services = {
    api      = "api-elb.us-east-1.elb.amazonaws.com"
    web      = "web-elb.us-east-1.elb.amazonaws.com"
    cdn      = "d123456.cloudfront.net"
    database = "db.abcdef123456.us-east-1.rds.amazonaws.com"
  }
}

resource "aws_route53_record" "services" {
  for_each = local.services

  zone_id = aws_route53_zone.main.zone_id
  name    = "${each.key}.example.com"
  type    = "CNAME"
  ttl     = 300
  records = [each.value]
}
```

### Pattern 2: Conditional Routing
```hcl
resource "aws_route53_record" "api" {
  zone_id            = aws_route53_zone.main.zone_id
  name               = "api.example.com"
  type               = "A"
  set_identifier     = "production"

  # Use weighted routing only in production
  weighted_routing_policy {
    weight = var.environment == "production" ? 100 : 50
  }

  alias {
    name                   = aws_lb.api.dns_name
    zone_id                = aws_lb.api.zone_id
    evaluate_target_health = true
  }
}
```

### Pattern 3: Blue-Green with Terraform
```hcl
variable "active_version" {
  description = "Which version is active: blue or green"
  type        = string
  default     = "blue"
}

resource "aws_route53_record" "api" {
  zone_id = aws_route53_zone.main.zone_id
  name    = "api.example.com"
  type    = "A"
  ttl     = 60

  alias {
    name = var.active_version == "blue" ? 
           aws_lb.blue.dns_name : 
           aws_lb.green.dns_name
    zone_id                = aws_lb.blue.zone_id
    evaluate_target_health = true
  }
}

# Deploy new version:
# terraform apply -var='active_version=green'
```

