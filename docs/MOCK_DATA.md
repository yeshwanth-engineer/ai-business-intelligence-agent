# 📊 Mock Data & Test Scenarios

Sample data and test cases for the AI Business Intelligence Agent system.

## Mock Data Files

These files contain realistic sample data for testing without connecting to real APIs.

### sample-analytics.json

Mock website analytics data:

```json
{
  "timestamp": "2026-04-05T10:00:00Z",
  "data": {
    "pageViews": 2300,
    "users": 1250,
    "avgSessionDuration": 145,
    "bounceRate": 42.5,
    "topPages": [
      {"path": "/products", "views": 450},
      {"path": "/pricing", "views": 320},
      {"path": "/about", "views": 290}
    ]
  }
}
```

### sample-sales.json

Mock sales data from Google Sheets:

```json
{
  "range": "Sales!A1:B6",
  "majorDimension": "ROWS",
  "values": [
    ["Metric", "Value"],
    ["Total Sales", 12000],
    ["Total Orders", 45],
    ["Avg Order Value", 266.67],
    ["Top Product", "NCC Uniform Shirt"],
    ["Return Rate", 3.2]
  ]
}
```

### sample-social.json

Mock social media metrics:

```json
{
  "metrics": {
    "twitter": {
      "followers": 5240,
      "engagement": 8.5,
      "mentions": 23
    },
    "instagram": {
      "followers": 12500,
      "engagement": 12.3,
      "posts": 4
    },
    "linkedin": {
      "connections": 3200,
      "engagement": 5.2
    },
    "sentiment": "positive"
  }
}
```

### sample-decisions.json

Mock AI decisions:

```json
{
  "decisionId": "dec_abc123",
  "timestamp": "2026-04-05T10:45:00Z",
  "analysis": {
    "issues": [
      {
        "description": "Conversion rate is low at 1.9%",
        "impact": "high"
      }
    ],
    "opportunities": [
      {
        "description": "High traffic can be converted with targeted campaigns",
        "potential_roi": 25000
      }
    ]
  },
  "recommendations": [
    {
      "action": "run_discount_campaign",
      "description": "Run 15% discount campaign for existing customers",
      "targetAudience": "existing_customers",
      "priority": "high",
      "confidence": 0.85,
      "estimatedImpact": "Increase conversion rate by 0.5% = 10+ additional sales = $2,700 revenue"
    }
  ],
  "status": "pending_execution"
}
```

---

## Test Scenarios

### Scenario 1: Low Conversion Rate Detection

**Setup**: Collect data with high traffic but low conversions

**Input Data**:
```json
{
  "timestamp": "2026-04-05T10:00:00Z",
  "dataCollectionId": "col_123",
  "metrics": {
    "traffic": 3500,
    "uniqueVisitors": 1800,
    "totalSales": 8500,
    "totalOrders": 30,
    "conversionRate": 0.86,
    "topProduct": "Basic T-Shirt"
  }
}
```

**Expected OpenAI Decision**:
```json
{
  "issues": [
    {
      "description": "Conversion rate is very low at 0.86% - losing potential revenue",
      "impact": "high"
    }
  ],
  "recommendations": [
    {
      "action": "run_discount_campaign",
      "confidence": 0.88,
      "priority": "high"
    },
    {
      "action": "low_conversion",
      "confidence": 0.92,
      "priority": "high"
    }
  ]
}
```

**Expected Actions**:
- ✅ Send discount email to potential customers
- ✅ Send WhatsApp campaign
- ✅ Alert admin about conversion issue

**Success Metric**: Revenue increase > 10%

---

### Scenario 2: High Traffic, High Sales

**Setup**: Excellent sales performance - capitalize on momentum

**Input Data**:
```json
{
  "timestamp": "2026-04-05T14:00:00Z",
  "dataCollectionId": "col_456",
  "metrics": {
    "traffic": 5200,
    "uniqueVisitors": 2800,
    "totalSales": 32000,
    "totalOrders": 120,
    "conversionRate": 4.3,
    "topProduct": "Premium Package",
    "twitterEngagement": 15.2,
    "instagramFollowers": 18500
  }
}
```

**Expected OpenAI Decision**:
```json
{
  "opportunities": [
    {
      "description": "Exceptional sales performance - scale the winning strategy",
      "potential_roi": 50000
    }
  ],
  "recommendations": [
    {
      "action": "promote_product",
      "description": "Scale the Premium Package promotion across all channels",
      "confidence": 0.92,
      "priority": "high"
    }
  ]
}
```

**Expected Actions**:
- ✅ Post about Premium Package on Twitter
- ✅ Email existing customers about limited availability
- ✅ Log successful execution

---

### Scenario 3: Trending Product Detection

**Setup**: One product is trending - seize the opportunity

**Input Data**:
```json
{
  "timestamp": "2026-04-05T18:00:00Z",
  "dataCollectionId": "col_789",
  "metrics": {
    "traffic": 2100,
    "totalSales": 15000,
    "totalOrders": 68,
    "topProduct": "Limited Edition Hoodie",
    "twitterMentions": 45,
    "overallSentiment": "positive",
    "twitterEngagement": 18.5
  }
}
```

**Expected Decision**:
```json
{
  "recommendations": [
    {
      "action": "promote_product",
      "description": "Limited Edition Hoodie is trending - increase inventory and promotion",
      "targetAudience": "all_customers",
      "confidence": 0.89,
      "priority": "high",
      "estimatedImpact": "Increase sales by 30-40%"
    }
  ]
}
```

**Expected Actions**:
- ✅ Email about trending product
- ✅ Post to Twitter and LinkedIn
- ✅ Increase prominence in marketing

---

### Scenario 4: API Timeout Error Handling

**Setup**: API fails to respond - test retry mechanism

**Input**: API request times out after 30 seconds

**Expected Error Handling**:
1. Error detected: "API_TIMEOUT"
2. Categorized as: MEDIUM severity
3. Auto-retry enabled: YES
4. Retry 1: Wait 10 seconds, retry
5. Retry 2: Wait 20 seconds, retry
6. Retry 3: Wait 40 seconds, retry
7. If still failing: Log in ErrorLogs, escalate

**Expected Outcomes**:
- ✅ Error logged in ErrorLogs sheet
- ✅ Retries scheduled with exponential backoff
- ✅ Workflow continues (doesn't crash)
- ✅ If all retries fail: Alert sent

---

### Scenario 5: Critical Auth Error

**Setup**: Invalid OpenAI API key

**Input**: OpenAI returns 401 Unauthorized

**Expected Handling**:
1. Error: "AUTH_INVALID"
2. Severity: CRITICAL
3. Auto-retry: NO (auth errors rarely self-heal)
4. Critical Alert: Email to admin
5. SMS Alert: Text to ops team
6. Log: Store full error details

**Expected Alerts**:
```
Email Subject: 🚨 CRITICAL: OpenAI Auth Error
SMS: 🚨 CRITICAL ERROR in decision-engine. OpenAI auth invalid. Immediate action!
```

**Admin Action**: Fix API key, resume workflow

---

## Manual Testing Guide

### Test 1: Data Collection Only

**Steps**:
1. Open workflow: `1-data-collection.json`
2. Find Cron node
3. Click **Test** button
4. Observe output in **Merge All Data** node

**Verify**:
- ✅ Data structure is valid JSON
- ✅ All fields are populated
- ✅ Timestamp is current
- ✅ Derived metrics calculated (conversion rate, trend)

---

### Test 2: Complete Data → Decision → Action Flow

**Steps**:
1. Run Data Collection test
2. Copy output from **Merge All Data** node
3. Open Decision Engine workflow
4. Find Webhook node, click to get URL
5. Use curl/Postman to send data:

```bash
curl -X POST https://n8n.example.com/webhook/decision-engine \
  -H "Content-Type: application/json" \
  -d '{"timestamp":"2026-04-05T10:00:00Z","metrics":{"traffic":2300,..."}}' 
```

6. Check Decision Engine execution history
7. Verify decision was stored in Sheets
8. Check Action Execution logs

---

### Test 3: Error Handling Flow

**Steps**:
1. Manually trigger error by:
   - Disabling OpenAI credential temporarily
   - Running Decision Engine workflow
   - Wait for failure

2. Observe error handling:
   - Error caught by workflow
   - Error sent to error handler
   - Error logged and categorized

**Verify**:
- ✅ Error appears in ErrorLogs sheet
- ✅ Severity is correctly assessed
- ✅ Retry scheduled (if applicable)
- ✅ Critical alert sent (if critical)

---

### Test 4: Daily Reporting

**Steps**:
1. Open Reporting workflow
2. Find Cron node
3. Adjust to run in next minute
4. Wait for execution
5. Check email for daily report

**Verify**:
- ✅ Email received with HTML report
- ✅ Report contains today's metrics
- ✅ Report includes AI-generated summary
- ✅ Report archived in Sheets

---

## Sample API Response Structures

### Website Analytics API Response
```json
{
  "statusCode": 200,
  "data": {
    "pageViews": 2300,
    "users": 1250,
    "sessions": 980,
    "avgSessionDuration": 145.5,
    "bounceRate": 42.3,
    "goalCompletions": 95,
    "goalValue": 14250,
    "topPages": [
      {
        "pagePath": "/products",
        "pageViews": 450,
        "users": 350,
        "bounceRate": 25.5
      }
    ]
  }
}
```

### Google Sheets API Response
```json
{
  "spreadsheetId": "1a2b3c4d5e6f...",
  "range": "Sales!A1:B6",
  "majorDimension": "ROWS",
  "values": [
    ["Metric", "Value"],
    ["Total Sales", 12000],
    ["Total Orders", 45],
    ["Avg Order Value", 266.67],
    ["Top Product", "NCC Uniform Shirt"],
    ["Return Rate", 3.2]
  ]
}
```

### OpenAI ChatGPT Response
```json
{
  "id": "chatcmpl-xxx",
  "object": "chat.completion",
  "choices": [
    {
      "message": {
        "role": "assistant",
        "content": "{\"issues\":[...],\"recommendations\":[...]}"
      },
      "finish_reason": "stop"
    }
  ]
}
```

### SendGrid Email Response
```json
{
  "message": "success",
  "messageId": "abc123xyz...@sendgrid.net"
}
```

### Twilio SMS Response
```json
{
  "sid": "SMxxx",
  "account_sid": "ACxxx",
  "to": "+15551234567",
  "from": "+15559876543",
  "message_status": "queued",
  "num_media": "0"
}
```

---

## Test Data Loading

### Load Test Data into Google Sheets

1. Create a new Sheets tab named "TestData"
2. Paste sample data:

```
Timestamp | Traffic | Visitors | Sales | Orders | ConvRate | TopProduct
2026-04-05T10:00:00Z | 2300 | 1250 | 12000 | 45 | 1.96 | Shirt
2026-04-05T16:00:00Z | 2100 | 1100 | 11500 | 42 | 2.00 | Hoodie
2026-04-06T10:00:00Z | 3500 | 1800 | 32000 | 120 | 3.43 | Premium
```

3. Reference in workflows for testing

---

## Performance Testing

### Test Concurrent Decisions

```json
[
  {"metrics": {"traffic": 1000, "sales": 5000}},
  {"metrics": {"traffic": 2000, "sales": 12000}},
  {"metrics": {"traffic": 3000, "sales": 20000}},
  {"metrics": {"traffic": 4000, "sales": 25000}}
]
```

Monitor:
- Execution time per decision
- OpenAI API usage
- Sheets write performance

---

## Regression Testing Checklist

- ✅ Data collection gets all data sources
- ✅ Normalization handles missing fields
- ✅ OpenAI returns valid JSON
- ✅ Confidence filtering applies correctly
- ✅ Actions route to correct channels
- ✅ Emails send successfully
- ✅ Sheets persist data correctly
- ✅ Errors are caught and logged
- ✅ Retries work with backoff
- ✅ Critical alerts send immediately

---

**Last Updated**: April 2026
