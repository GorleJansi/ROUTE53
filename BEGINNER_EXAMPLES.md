# Route53: Beginner's Step-by-Step Guide

## 🎯 What Will You Learn?

This guide teaches Route53 using **simple, real examples** you can practice. No prior knowledge needed!

---

## Part 1: Understanding DNS (5 minutes)

### What is DNS?

Think of DNS like a **phonebook for the internet**:
- You want to visit `google.com`
- Your browser asks: "What's the IP address for google.com?"
- DNS responds: "142.250.185.46"
- Browser connects to that IP address

### Simple Diagram
```
You type in browser: google.com
         ↓
    DNS Phonebook
         ↓
Returns: 142.250.185.46
         ↓
Browser connects to that IP
```

---

## Part 2: Route53 Basics (10 minutes)

### What Does Route53 Do?

Route53 is **Amazon's DNS service**. It:
1. Stores your domain's records (phonebook entries)
2. Answers DNS queries (where is example.com?)
3. Routes traffic intelligently (which server should this user go to?)

### Example: Your Website

```
Your Domain: example.com

Your Server in AWS: 192.0.2.50

Route53 Record:
  example.com → 192.0.2.50

When someone visits example.com:
  1. Browser asks Route53: "Where is example.com?"
  2. Route53 answers: "192.0.2.50"
  3. Browser connects to 192.0.2.50
```

---

## Part 3: Simple Practice Examples

### Example 1: Check if a Domain Uses Route53

**What you're doing**: Checking which DNS service manages a domain

**Command to run**:
```bash
nslookup google.com
```

**What happens**:
```
Server:         192.168.1.1
Address:        192.168.1.1#53

Non-authoritative answer:
Name:   google.com
Address: 142.250.185.46
```

**What it means**:
- Your computer asked: "What's the IP for google.com?"
- DNS answered: "142.250.185.46"

---

### Example 2: Look Up a Different Domain

**Command to run**:
```bash
nslookup amazon.com
```

**What happens**:
```
Server:         192.168.1.1
Address:        192.168.1.1#53

Non-authoritative answer:
Name:   amazon.com
Address: 54.239.28.30
```

**What it means**:
- amazon.com's IP address is 54.239.28.30
- Different domain = different IP address

---

### Example 3: Using `dig` (More Detailed)

**What it does**: Shows MORE information than `nslookup`

**Command to run**:
```bash
dig example.com
```

**Expected Output**:
```
; <<>> DiG 9.10.6 <<>> example.com
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 12345
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; QUESTION SECTION:
;example.com.                   IN      A

;; ANSWER SECTION:
example.com.            3599    IN      A       93.184.216.34

;; Query time: 45 msec
;; SERVER: 192.168.1.1#53(192.168.1.1)
;; WHEN: Fri Jan 15 10:30:45 PST 2024
;; MSG SIZE  rcvd: 45
```

**What each part means**:
- `QUESTION SECTION` = "What are we looking for?" (example.com)
- `ANSWER SECTION` = "Here's the answer!" (93.184.216.34)
- `TTL: 3599` = How long to remember this answer
- `Query time: 45 msec` = How long it took

---

### Example 4: Check ALL Records for a Domain

**What you're doing**: See all DNS records (not just the IP)

**Command to run**:
```bash
dig example.com ANY
```

**What it shows**:
```
; <<>> DiG 9.10.6 <<>> example.com ANY
;; QUESTION SECTION:
;example.com.                   IN      ANY

;; ANSWER SECTION:
example.com.            86400   IN      A       93.184.216.34
example.com.            3600    IN      MX      10 mail.example.com.
example.com.            3600    IN      TXT     "v=spf1 include:_spf.google.com ~all"
example.com.            3600    IN      NS      a.iana-servers.net.
example.com.            3600    IN      SOA     ns.icann.org. nstld.icann.org. ...
```

**Translation**:
- `A record` = IP address (93.184.216.34)
- `MX record` = Mail server (mail.example.com)
- `TXT record` = Text information (SPF for emails)
- `NS record` = Nameserver (who manages DNS)
- `SOA record` = Authority information

---

## Part 4: Understanding Record Types (15 minutes)

### A Record - Maps Domain to IPv4 Address

**Simple version**:
```
Domain: example.com
IP: 192.0.2.50

When someone visits example.com, they go to 192.0.2.50
```

**Real command (using AWS CLI)**:
```bash
aws route53 list-resource-record-sets \
  --hosted-zone-id Z1234567890ABC \
  --query "ResourceRecordSets[?Type=='A']"
```

**What you'll see**:
```
Name: example.com
Type: A
Value: 192.0.2.50
TTL: 300
```

---

### CNAME Record - Alias for Another Domain

**Simple version**:
```
www.example.com → example.com

Instead of remembering two IPs,
www just points to the main example.com
```

**Real example**:
```bash
nslookup www.example.com
```

**Output**:
```
Name:   www.example.com
Address: 192.0.2.50
```

**What it means**:
- You looked up www.example.com
- DNS says: "That's actually example.com"
- example.com's IP is 192.0.2.50
- So www.example.com also leads to 192.0.2.50

---

### MX Record - Mail Server

**Simple version**:
```
When someone sends you an email to user@example.com,
MX record says: "Send it to mail.example.com"
```

**Find mail server for a domain**:
```bash
dig example.com MX
```

**Output**:
```
;; ANSWER SECTION:
example.com.            3600    IN      MX      10 mail.example.com.
example.com.            3600    IN      MX      20 mail2.example.com.
```

**What it means**:
- Primary mail server (priority 10): mail.example.com
- Backup mail server (priority 20): mail2.example.com
- Lower number = higher priority

---

### TXT Record - Text Information

**Simple version**:
```
Store text information about your domain
Common uses:
- SPF (proves emails really come from you)
- DKIM (email signature)
- Verification (prove you own the domain)
```

**Check email security records**:
```bash
dig example.com TXT
```

**Output**:
```
;; ANSWER SECTION:
example.com.            3600    IN      TXT     "v=spf1 include:_spf.google.com ~all"
```

**What it means**:
- Email rule: "Emails from Google's servers are valid"
- Prevents email spoofing/fraud

---

## Part 5: Using AWS CLI (No Shell Experience Needed)

### Setup: Get Your Hosted Zone ID

**What you need**: Your domain's ID in Route53

**Command**:
```bash
aws route53 list-hosted-zones
```

**What you see**:
```
{
    "HostedZones": [
        {
            "Id": "/hostedzone/Z1234567890ABC",
            "Name": "example.com.",
            "ResourceRecordSetCount": 5
        }
    ]
}
```

**Extract just the ID**:
```bash
aws route53 list-hosted-zones \
  --query "HostedZones[0].Id" \
  --output text
```

**Output**:
```
/hostedzone/Z1234567890ABC
```

**Save it in a variable (so you don't have to type it every time)**:
```bash
ZONE_ID="Z1234567890ABC"
echo $ZONE_ID
```

---

### Practice 1: View All DNS Records

**What you're doing**: See what DNS records exist for your domain

**Command**:
```bash
ZONE_ID="Z1234567890ABC"

aws route53 list-resource-record-sets --hosted-zone-id $ZONE_ID
```

**What you'll see**:
```
{
    "ResourceRecordSets": [
        {
            "Name": "example.com.",
            "Type": "A",
            "TTL": 300,
            "ResourceRecords": [
                {
                    "Value": "192.0.2.50"
                }
            ]
        },
        {
            "Name": "www.example.com.",
            "Type": "A",
            "TTL": 300,
            "ResourceRecords": [
                {
                    "Value": "192.0.2.50"
                }
            ]
        }
    ]
}
```

**Translation**:
- example.com points to 192.0.2.50
- www.example.com also points to 192.0.2.50
- Both cache for 300 seconds (TTL)

---

### Practice 2: Create Your First DNS Record

**What you're doing**: Add a new A record (domain → IP)

**Scenario**: You have a server with IP `203.0.113.100` and want to point `api.example.com` to it

**Step 1: Create a file with your changes**
```bash
cat > change.json << 'EOF'
{
  "Changes": [
    {
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "api.example.com",
        "Type": "A",
        "TTL": 300,
        "ResourceRecords": [
          {
            "Value": "203.0.113.100"
          }
        ]
      }
    }
  ]
}
EOF
```

**Step 2: Apply the change**
```bash
ZONE_ID="Z1234567890ABC"

aws route53 change-resource-record-sets \
  --hosted-zone-id $ZONE_ID \
  --change-batch file://change.json
```

**What you'll see**:
```
{
    "ChangeInfo": {
        "Id": "/change/C1234567890ABC",
        "Status": "PENDING",
        "SubmittedAt": "2024-01-15T10:30:45.000Z"
    }
}
```

**What happened**:
- Status: PENDING = Change is being applied (usually takes 30-60 seconds)
- After a minute, try: `nslookup api.example.com`
- You should see: 203.0.113.100

---

### Practice 3: Verify the Record Was Created

**Command**:
```bash
ZONE_ID="Z1234567890ABC"

aws route53 list-resource-record-sets \
  --hosted-zone-id $ZONE_ID \
  --query "ResourceRecordSets[?Name=='api.example.com.']"
```

**Output**:
```
[
    {
        "Name": "api.example.com.",
        "Type": "A",
        "TTL": 300,
        "ResourceRecords": [
            {
                "Value": "203.0.113.100"
            }
        ]
    }
]
```

**Translation**:
- ✓ Record created successfully!
- Domain: api.example.com
- Points to: 203.0.113.100

---

### Practice 4: Update a Record

**Scenario**: Your server moved to a new IP: `203.0.113.200`

**Step 1: Create update file**
```bash
cat > update.json << 'EOF'
{
  "Changes": [
    {
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "api.example.com",
        "Type": "A",
        "TTL": 300,
        "ResourceRecords": [
          {
            "Value": "203.0.113.200"
          }
        ]
      }
    }
  ]
}
EOF
```

**Step 2: Apply change**
```bash
ZONE_ID="Z1234567890ABC"

aws route53 change-resource-record-sets \
  --hosted-zone-id $ZONE_ID \
  --change-batch file://update.json
```

**Verify it worked**:
```bash
nslookup api.example.com
```

**Output after 1-2 minutes**:
```
Name:   api.example.com
Address: 203.0.113.200
```

---

### Practice 5: Delete a Record

**Scenario**: You no longer need the `api.example.com` record

**Important**: You MUST include the EXACT current value

**Step 1: Get current value**
```bash
ZONE_ID="Z1234567890ABC"

aws route53 list-resource-record-sets \
  --hosted-zone-id $ZONE_ID \
  --query "ResourceRecordSets[?Name=='api.example.com.']" \
  --output json
```

**Output**:
```
[
    {
        "Name": "api.example.com.",
        "Type": "A",
        "TTL": 300,
        "ResourceRecords": [
            {
                "Value": "203.0.113.200"
            }
        ]
    }
]
```

**Step 2: Create deletion file with exact values**
```bash
cat > delete.json << 'EOF'
{
  "Changes": [
    {
      "Action": "DELETE",
      "ResourceRecordSet": {
        "Name": "api.example.com",
        "Type": "A",
        "TTL": 300,
        "ResourceRecords": [
          {
            "Value": "203.0.113.200"
          }
        ]
      }
    }
  ]
}
EOF
```

**Step 3: Delete it**
```bash
ZONE_ID="Z1234567890ABC"

aws route53 change-resource-record-sets \
  --hosted-zone-id $ZONE_ID \
  --change-batch file://delete.json
```

**Verify it's gone**:
```bash
nslookup api.example.com
```

**Output**:
```
** server can't find api.example.com: NXDOMAIN
```

**Translation**: Record deleted ✓

---

## Part 6: Real Scenario - Build a Simple Website

### What We'll Build

```
website.example.com → Your Server (192.0.2.100)
www.example.com → Same Server (192.0.2.100)
```

### Step 1: Get Your Zone ID

```bash
aws route53 list-hosted-zones
# Copy your Zone ID: Z1234567890ABC

ZONE_ID="Z1234567890ABC"
```

### Step 2: Create Both Records

```bash
cat > website_setup.json << 'EOF'
{
  "Changes": [
    {
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "website.example.com",
        "Type": "A",
        "TTL": 300,
        "ResourceRecords": [{"Value": "192.0.2.100"}]
      }
    },
    {
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "www.example.com",
        "Type": "A",
        "TTL": 300,
        "ResourceRecords": [{"Value": "192.0.2.100"}]
      }
    }
  ]
}
EOF
```

### Step 3: Apply

```bash
aws route53 change-resource-record-sets \
  --hosted-zone-id $ZONE_ID \
  --change-batch file://website_setup.json
```

### Step 4: Verify

```bash
# Check both resolve to the same IP
nslookup website.example.com
nslookup www.example.com

# Both should show: 192.0.2.100
```

---

## Part 7: Understanding TTL (Time to Live)

### What is TTL?

TTL = **"How long to remember this answer"**

```
You ask Route53: "What's the IP for example.com?"
Route53 answers: "192.0.2.50"
         AND says: "Remember this for 300 seconds"

Your computer remembers the answer for 5 minutes.
Within those 5 minutes, if someone asks again,
your computer answers without asking Route53 again.
```

### When to Use Different TTLs

| Scenario | TTL | Why |
|----------|-----|-----|
| **Stable website** | 3600 (1 hour) | Less DNS queries = cheaper & faster |
| **Changing servers soon** | 300 (5 min) | Quick updates when you change IP |
| **Emergency maintenance** | 60 (1 min) | Very fast updates during incidents |
| **Testing** | 60 (1 min) | See changes immediately |

### Example: Set Low TTL Before Changing IP

**Day 1**: Prepare (set TTL to 60 seconds)
```bash
cat > prepare.json << 'EOF'
{
  "Changes": [{
    "Action": "UPSERT",
    "ResourceRecordSet": {
      "Name": "api.example.com",
      "Type": "A",
      "TTL": 60,
      "ResourceRecords": [{"Value": "192.0.2.50"}]
    }
  }]
}
EOF

aws route53 change-resource-record-sets \
  --hosted-zone-id $ZONE_ID \
  --change-batch file://prepare.json
```

**Day 2**: Change IP (DNS updates quickly now)
```bash
cat > change_ip.json << 'EOF'
{
  "Changes": [{
    "Action": "UPSERT",
    "ResourceRecordSet": {
      "Name": "api.example.com",
      "Type": "A",
      "TTL": 60,
      "ResourceRecords": [{"Value": "203.0.113.100"}]
    }
  }]
}
EOF

aws route53 change-resource-record-sets \
  --hosted-zone-id $ZONE_ID \
  --change-batch file://change_ip.json
```

Within 1-2 minutes, everyone uses the new IP!

---

## Part 8: Common Beginner Mistakes & How to Avoid Them

### Mistake 1: Forgetting the Trailing Dot

**Wrong**:
```json
"Name": "api.example.com"
```

**Right**:
```json
"Name": "api.example.com."
```

**Why**: DNS uses a dot at the end. Route53 usually adds it automatically, but sometimes you need to be explicit.

---

### Mistake 2: Not Waiting for Changes to Propagate

**Wrong**:
```bash
# Change DNS
aws route53 change-resource-record-sets ...

# Immediately check
nslookup api.example.com
# Still shows old IP!
```

**Right**:
```bash
# Change DNS
aws route53 change-resource-record-sets ...

# Wait 1-2 minutes
sleep 60

# Check
nslookup api.example.com
# Now shows new IP ✓
```

---

### Mistake 3: Wrong Action Type

**Wrong**:
```json
"Action": "UPDATE"  // This doesn't exist!
```

**Right**:
```json
"Action": "UPSERT"  // Create or Update
// OR
"Action": "CREATE"  // Only create new
// OR
"Action": "DELETE"  // Delete
```

---

### Mistake 4: TTL Too High Before Changing

**Wrong**:
```json
"TTL": 86400  // 24 hours
// You change IP, but users see old IP for a FULL DAY
```

**Right** (before making changes):
```json
"TTL": 60  // 1 minute
// Change IP, users see new IP in 1-2 minutes
```

---

## Part 9: Quick Practice Exercises

### Exercise 1: List All Records
**Goal**: See all DNS records for your domain

**Command**:
```bash
ZONE_ID="Z1234567890ABC"
aws route53 list-resource-record-sets --hosted-zone-id $ZONE_ID
```

**Success**: You see a list of all your records

---

### Exercise 2: Create a Test Record
**Goal**: Add a test DNS record

**Command**:
```bash
cat > test.json << 'EOF'
{
  "Changes": [{
    "Action": "CREATE",
    "ResourceRecordSet": {
      "Name": "test.example.com",
      "Type": "A",
      "TTL": 300,
      "ResourceRecords": [{"Value": "192.0.2.200"}]
    }
  }]
}
EOF

ZONE_ID="Z1234567890ABC"
aws route53 change-resource-record-sets \
  --hosted-zone-id $ZONE_ID \
  --change-batch file://test.json
```

**Verify**:
```bash
nslookup test.example.com
# Should show: 192.0.2.200
```

---

### Exercise 3: Update That Record
**Goal**: Change the IP address

**Command**:
```bash
cat > test_update.json << 'EOF'
{
  "Changes": [{
    "Action": "UPSERT",
    "ResourceRecordSet": {
      "Name": "test.example.com",
      "Type": "A",
      "TTL": 300,
      "ResourceRecords": [{"Value": "192.0.2.201"}]
    }
  }]
}
EOF

aws route53 change-resource-record-sets \
  --hosted-zone-id $ZONE_ID \
  --change-batch file://test_update.json
```

**Verify**:
```bash
nslookup test.example.com
# Should show: 192.0.2.201
```

---

### Exercise 4: Delete That Record
**Goal**: Remove the test record

**Command**:
```bash
cat > test_delete.json << 'EOF'
{
  "Changes": [{
    "Action": "DELETE",
    "ResourceRecordSet": {
      "Name": "test.example.com",
      "Type": "A",
      "TTL": 300,
      "ResourceRecords": [{"Value": "192.0.2.201"}]
    }
  }]
}
EOF

aws route53 change-resource-record-sets \
  --hosted-zone-id $ZONE_ID \
  --change-batch file://test_delete.json
```

**Verify**:
```bash
nslookup test.example.com
# Should say: NXDOMAIN (not found)
```

---

## Part 10: Cheat Sheet - Copy & Paste Commands

### Get Your Zone ID
```bash
aws route53 list-hosted-zones --query "HostedZones[0].Id" --output text | cut -d'/' -f3
```

### List All Records
```bash
aws route53 list-resource-record-sets --hosted-zone-id Z1234567890ABC
```

### Create A Record
```bash
aws route53 change-resource-record-sets \
  --hosted-zone-id Z1234567890ABC \
  --change-batch '{
    "Changes": [{
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "api.example.com",
        "Type": "A",
        "TTL": 300,
        "ResourceRecords": [{"Value": "192.0.2.100"}]
      }
    }]
  }'
```

### Update A Record
```bash
aws route53 change-resource-record-sets \
  --hosted-zone-id Z1234567890ABC \
  --change-batch '{
    "Changes": [{
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "api.example.com",
        "Type": "A",
        "TTL": 300,
        "ResourceRecords": [{"Value": "192.0.2.200"}]
      }
    }]
  }'
```

### Delete A Record
```bash
aws route53 change-resource-record-sets \
  --hosted-zone-id Z1234567890ABC \
  --change-batch '{
    "Changes": [{
      "Action": "DELETE",
      "ResourceRecordSet": {
        "Name": "api.example.com",
        "Type": "A",
        "TTL": 300,
        "ResourceRecords": [{"Value": "192.0.2.200"}]
      }
    }]
  }'
```

### Check DNS Globally
```bash
# Check with Google DNS
dig @8.8.8.8 example.com +short

# Check with CloudFlare DNS
dig @1.1.1.1 example.com +short

# Check with quad9 DNS
dig @9.9.9.9 example.com +short
```

---

## Summary: What You Now Know

✅ What DNS is (phonebook for internet)
✅ What Route53 does (DNS service)
✅ DNS record types (A, CNAME, MX, TXT)
✅ How to list records
✅ How to create records
✅ How to update records
✅ How to delete records
✅ What TTL means
✅ Common mistakes to avoid

---

## Next Steps

1. **Practice** all 4 exercises above
2. **Read** ROUTE53_GUIDE.md (the detailed version)
3. **Explore** multi-server setups in PRACTICAL_EXAMPLES.md
4. **Learn** Infrastructure as Code in TERRAFORM_IaC.md

---

## Need Help?

- **DNS not working?** See TROUBLESHOOTING_GUIDE.md
- **Want step-by-step real scenario?** See PRACTICAL_EXAMPLES.md
- **Want to code it (Terraform)?** See TERRAFORM_IaC.md
- **Need to understand concepts?** See ROUTE53_GUIDE.md

