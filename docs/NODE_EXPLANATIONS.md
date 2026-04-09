# 📋 Node-by-Node Explanations

Detailed breakdown of every node in all 5 workflows.

## Workflow 1: Data Collection

### 1️⃣ Cron - Every 6 Hours
**Type**: Cron node  
**Purpose**: Trigger data collection at regular intervals  
**Configuration**:
```
Rule: Every Hours
Hours Interval: 6
```
**Output**: Triggers the workflow every 6 hours  
**Notes**: Adjust interval based on business needs (3h, 6h, 12h, 24h)

---

### 2️⃣ Fetch Website Analytics
**Type**: HTTP Request node  
**Purpose**: Get traffic, visitors, and engagement metrics  
**Configuration**:
```
URL: https://api.example.com/analytics
Method: GET
Authentication: API Key from {{ $env.ANALYTICS_API_KEY }}
```
**Output**:
```json
{
  "data": {
    "pageViews": 2300,
    "users": 1250,
    "avgSessionDuration": 145,
    "bounceRate": 42.5
  }
}
```
**Error Handling**: Fails if API unreachable or auth invalid

---

### 3️⃣ Fetch Sales Data
**Type**: HTTP Request node (Google Sheets)  
**Purpose**: Get sales figures from Google Sheets  
**Configuration**:
```
URL: https://sheets.googleapis.com/v4/spreadsheets/{ID}/values/Sales
Method: GET
```
**Output**: Sales data from Sheets
**Notes**: Requires Google Sheets API credentials

---

### 4️⃣ Fetch Social Metrics
**Type**: HTTP Request node  
**Purpose**: Get social media engagement stats  
**Configuration**:
```
URL: https://api.example.com/social-metrics
Method: GET
```
**Output**: Twitter, Instagram, LinkedIn metrics  
**Notes**: Mock API - update with real social data provider

---

### 5️⃣ Normalize Analytics
**Type**: Function node  
**Purpose**: Convert analytics data to standard format  
**Code Logic**:
```javascript
// Extract metrics from response
const analyticsData = $input.first().json.data;

// Standardize field names and add timestamp
return {
  traffic: analyticsData.pageViews || 0,
  uniqueVisitors: analyticsData.users || 0,
  avgSessionDuration: analyticsData.avgSessionDuration || 0,
  bounceRate: analyticsData.bounceRate || 0,
  timestamp: new Date().toISOString()
};
```
**Output**: Normalized analytics object  
**Why**: Different APIs return different field names; normalize them here

---

### 6️⃣ Normalize Sales
**Type**: Function node  
**Purpose**: Convert Google Sheets data to standard format  
**Code Logic**:
```javascript
// Google Sheets returns as array of arrays
const values = $input.first().json.values || [];

// Extract and standardize
return {
  totalSales: values[1]?.[1] || 0,  // Row 2, Col 2
  totalOrders: values[2]?.[1] || 0, // Row 3, Col 2
  avgOrderValue: values[3]?.[1] || 0,
  topProduct: values[4]?.[1] || 'N/A',
  returnRate: values[5]?.[1] || 0
};
```
**Output**: Standardized sales metrics  
**Notes**: Adjust array indices based on your Sheets layout

---

### 7️⃣ Normalize Social
**Type**: Function node  
**Purpose**: Standardize social media metrics  
**Code Logic**:
```javascript
const socialData = $input.first().json.metrics;

return {
  twitterFollowers: socialData.twitter?.followers || 0,
  twitterEngagement: socialData.twitter?.engagement || 0,
  instagramFollowers: socialData.instagram?.followers || 0,
  linkedinConnections: socialData.linkedin?.connections || 0,
  overallSentiment: socialData.sentiment || 'neutral'
};
```
**Output**: Standardized social metrics

---

### 8️⃣ Merge All Data
**Type**: Function node  
**Purpose**: Combine all normalized data into single object  
**Code Logic**:
```javascript
// Get all normalized inputs
const items = $input.all();
const merged = {
  timestamp: new Date().toISOString(),
  dataCollectionId: Math.random().toString(36).substring(7),
  metrics: {}
};

// Combine all data
items.forEach(item => {
  merged.metrics = { ...merged.metrics, ...item.json };
});

// Calculate derived metrics
const conversionRate = merged.metrics.traffic > 0 
  ? ((merged.metrics.totalOrders / merged.metrics.traffic) * 100).toFixed(2)
  : 0;

merged.metrics.conversionRate = parseFloat(conversionRate);
merged.metrics.revenueTrend = merged.metrics.totalSales > 10000 
  ? 'positive' 
  : 'needs_attention';

return merged;
```
**Output**: Complete, normalized business metrics  
**Key Features**:
- Creates unique ID for this collection
- Calculates conversion rate
- Assesses revenue trend

---

### 9️⃣ Send to Decision Engine
**Type**: HTTP Request node  
**Purpose**: Trigger AI decision engine with collected data  
**Configuration**:
```
URL: {{ $env.DECISION_ENGINE_WEBHOOK }}
Method: POST
Body: {{ $json }} (entire merged data)
Headers: X-Workflow-ID: data-collection
```
**Output**: Webhook response from decision engine  
**Notes**: This is critical - data must be valid JSON

---

### 🔟 Store Metrics in Sheets
**Type**: Google Sheets node  
**Purpose**: Persist collected metrics to database  
**Configuration**:
```
Spreadsheet ID: {{ $env.GOOGLE_SHEET_ID }}
Range: Metrics!A:H
KeyRow: 0 (use first row as headers)
```
**Output**: Append row to Metrics sheet  
**Data Structure**: One row per collection cycle

---

## Workflow 2: AI Decision Engine

### 1️⃣ Webhook - Data Received
**Type**: Webhook node  
**Purpose**: Receive data from Data Collection  
**Configuration**: 
```
Path: decision-engine
Method: POST
Response Mode: On Received
```
**Output**: Awaits POST request with business metrics  
**Usage**: Called by Data Collection workflow

---

### 2️⃣ Fetch Past 5 Decisions
**Type**: HTTP Request node  
**Purpose**: Get historical decisions for learning context  
**Configuration**:
```
URL: Google Sheets API
Method: GET
Query: Fetch last 5 rows from Decisions sheet
```
**Output**: Previous decisions in array format  
**Why**: Provides context so AI learns from past decisions

---

### 3️⃣ Prepare OpenAI Context
**Type**: Function node  
**Purpose**: Format past decisions as readable context  
**Code Logic**:
```javascript
const pastDecisions = $input.first().json.values || [];
let context = 'PAST DECISIONS CONTEXT:\n';

if (pastDecisions.length > 1) {
  pastDecisions.slice(1, 6).forEach((decision, index) => {
    context += `${index + 1}. Issue: ${decision[1]}, Action: ${decision[3]}, Result: ${decision[5] || 'pending'}\n`;
  });
}

return {
  pastDecisionsContext: context,
  currentMetrics: $input.all()[1]?.json || {}
};
```
**Output**: Formatted context string for OpenAI  
**Example Output**:
```
PAST DECISIONS CONTEXT:
1. Issue: Low conversion rate, Action: run_discount_campaign, Result: +15% sales
2. Issue: High traffic low sales, Action: promote_product, Result: pending
```

---

### 4️⃣ OpenAI Analysis
**Type**: OpenAI node (ChatGPT)  
**Purpose**: Analyze business data and make decisions  
**Configuration**:
```
Model: gpt-4
Message Content:
"You are a business analyst. Based on:
[Past decisions context]
[Current metrics]

Identify issues, opportunities, and suggest actions.

Return JSON only with format:
{
  "issues": [],
  "opportunities": [],
  "recommendations": [...],
  "summary": "..."
}"
```
**Output**: ChatGPT response (JSON)  
**Critical**: Prompt is carefully crafted to ensure valid JSON response  
**Cost**: ~$0.10-0.30 per analysis

---

### 5️⃣ Parse Decision
**Type**: Function node  
**Purpose**: Extract and validate OpenAI JSON response  
**Code Logic**:
```javascript
const responseText = $input.first().json.choices[0].message.content;

let parsedResponse;
try {
  // Extract JSON from response
  const jsonMatch = responseText.match(/\{[\s\S]*\}/);
  if (!jsonMatch) throw new Error('No JSON found');
  
  parsedResponse = JSON.parse(jsonMatch[0]);
} catch (error) {
  return {
    error: true,
    message: 'Failed to parse response',
    rawResponse: responseText
  };
}

const decisionPackage = {
  decisionId: Math.random().toString(36).substring(7),
  timestamp: new Date().toISOString(),
  analysis: parsedResponse,
  status: 'pending_execution',
  recommendations: parsedResponse.recommendations || []
};

return decisionPackage;
```
**Output**: Structured decision object  
**Error Handling**: Catches JSON parsing errors

---

### 6️⃣ Confidence Filter (0.7+)
**Type**: Function node  
**Purpose**: Only keep high-confidence decisions  
**Code Logic**:
```javascript
const THRESHOLD = parseFloat(process.env.CONFIDENCE_THRESHOLD || '0.7');

const filteredRecommendations = $json.recommendations.filter(
  rec => rec.confidence >= THRESHOLD
);

return {
  ...JSON.parse(JSON.stringify($json)),
  recommendations: filteredRecommendations,
  filteredCount: $json.recommendations.length - filteredRecommendations.length
};
```
**Output**: Filtered decisions (confidence > 0.7)  
**Why**: Prevents executing low-confidence actions  
**Configurable**: Adjust CONFIDENCE_THRESHOLD in environment variables

---

### 7️⃣ If Recommendations Exist
**Type**: IF node  
**Purpose**: Branch only if there are decisions to execute  
**Configuration**:
```
Condition: {{ $json.recommendations.length > 0 }}
```
**True Path**: Send to action execution  
**False Path**: No action (no recommendations)

---

### 8️⃣ Store Decision in Sheets
**Type**: Google Sheets node  
**Purpose**: Persist decisions to database  
**Configuration**:
```
Spreadsheet ID: {{ $env.GOOGLE_SHEET_ID }}
Range: Decisions!A:I
```
**Stored Fields**: DecisionID, Issue, Action, Priority, Confidence, Status, Timestamp  
**Why**: Build history for future learning

---

### 9️⃣ Trigger Action Execution
**Type**: HTTP Request node  
**Purpose**: Send decisions to action execution workflow  
**Configuration**:
```
URL: {{ $env.ACTION_EXECUTION_WEBHOOK }}
Method: POST
Body: {{ $json }} (complete decision package)
```
**Output**: Action execution response  
**Timing**: Runs after decisions are stored

---

## Workflow 3: Action Execution

### 1️⃣ Webhook - Execute Actions
**Type**: Webhook node  
**Purpose**: Receive decisions and execute them  
**Configuration**:
```
Path: action-execution
Method: POST
```
**Input**: Decision package with recommendations

---

### 2️⃣ Split Actions
**Type**: Function node  
**Purpose**: Convert recommendations array to individual items  
**Code Logic**:
```javascript
const recommendations = $json.recommendations || [];
return recommendations.map((rec, index) => ({
  ...rec,
  actionIndex: index,
  executionId: Math.random().toString(36).substring(7)
}));
```
**Output**: Individual action objects (one per recommendation)  
**Why**: Allows routing each recommendation to appropriate channels

---

### 3️⃣ If Action = Discount Campaign
**Type**: IF node  
**Purpose**: Route discount campaign actions  
**Condition**:
```
{{ $json.action }} equals "run_discount_campaign"
```
**True Path**: Execute discount → Email + WhatsApp  
**False Path**: Skip discount logic

---

### 4️⃣ If Action = Promote Product
**Type**: IF node  
**Purpose**: Route product promotion actions  
**Condition**:
```
{{ $json.action }} equals "promote_product"
```
**True Path**: Execute promotion → Email + Twitter  

---

### 5️⃣ If Action = Low Conversion Alert
**Type**: IF node  
**Purpose**: Route conversion alerts  
**Condition**:
```
{{ $json.action }} equals "low_conversion"
```
**True Path**: Send admin alert

---

### 6️⃣ Send Discount Email
**Type**: SendGrid node  
**Purpose**: Email customers about discount  
**Configuration**:
```
To: Customer email list
From: {{ $env.SENDGRID_FROM_EMAIL }}
Subject: Exclusive Discount Campaign
Body: HTML email with offer details
```
**Template Content**:
```html
<h2>EXCLUSIVE DISCOUNT</h2>
<p>We're offering special discounts on {{ $json.targetAudience }}</p>
<p>Confidence: {{ ($json.confidence * 100).toFixed(0) }}%</p>
```

---

### 7️⃣ Send WhatsApp Campaign
**Type**: Twilio node  
**Purpose**: Send WhatsApp message about discount  
**Configuration**:
```
From: {{ $env.TWILIO_PHONE_NUMBER }}
To: Customer phone numbers
Message: Campaign details
```
**Output**: Twilio delivery status

---

### 8️⃣ Send Product Promotion Email
**Type**: SendGrid node  
**Purpose**: Email about product promotion  
**Template**:
```html
<h2>FEATURED PRODUCT</h2>
<p>{{ $json.targetAudience }} - Featured based on market trends</p>
```

---

### 9️⃣ Post to Twitter
**Type**: HTTP Request node  
**Purpose**: Share promotion on Twitter  
**Configuration**:
```
URL: https://api.twitter.com/2/tweets
Method: POST
Body: Tweet content with hashtags
```

---

### 🔟 Send Admin Alert
**Type**: SendGrid node  
**Purpose**: Alert admin about conversion issues  
**Configuration**:
```
To: {{ $env.ADMIN_EMAIL }}
Subject: ⚠️ Conversion Rate Alert
```
**Body**: Details about the issue requiring attention

---

### 1️⃣1️⃣ Log Execution
**Type**: Function node  
**Purpose**: Record execution details  
**Code Logic**:
```javascript
return {
  executionId: $json.executionId,
  action: $json.action,
  timestamp: new Date().toISOString(),
  status: 'success',
  channels: ['email', 'whatsapp'],
  confidence: $json.confidence
};
```
**Output**: Execution log record

---

### 1️⃣2️⃣ Store in Execution Logs
**Type**: Google Sheets node  
**Purpose**: Persist execution records  
**Configuration**:
```
Range: ExecutionLogs!A:F
```
**Data**: ExecutionID, Action, Status, Timestamp, Confidence  
**Why**: Track which AI recommendations resulted in actions

---

## Workflow 4: Reporting

### 1️⃣ Cron - Daily at 8 AM
**Type**: Cron node  
**Purpose**: Trigger daily report generation  
**Configuration**:
```
Rule: Every Day
Hour: 8
Minute: 0
```
**Notes**: Adjust time based on business hours

---

### 2️⃣ Fetch Today's Metrics
**Type**: HTTP Request node  
**Purpose**: Get metrics collected today  
**Configuration**:
```
URL: Google Sheets API - Metrics table
Method: GET
```
**Output**: Today's metrics records

---

### 3️⃣ Fetch Today's Decisions
**Type**: HTTP Request node  
**Purpose**: Get decisions made today  
**Configuration**:
```
URL: Google Sheets API - Decisions table
```

---

### 4️⃣ Fetch Execution Results
**Type**: HTTP Request node  
**Purpose**: Get execution logs from today  
**Configuration**:
```
URL: Google Sheets API - ExecutionLogs table
```

---

### 5️⃣ Aggregate Data
**Type**: Function node  
**Purpose**: Summarize metrics, decisions, executions  
**Code Logic**:
```javascript
const summary = {
  date: new Date().toISOString().split('T')[0],
  metricsCount: metricsData.length - 1,
  decisionsCount: decisionsData.length - 1,
  executionsCount: logsData.length - 1,
  totalSalesValue: sum of sales column,
  totalConversions: sum of conversions,
  averageConfidence: average of confidence scores
};
```
**Output**: Daily summary statistics

---

### 6️⃣ Generate Report with OpenAI
**Type**: OpenAI node  
**Purpose**: Create AI-powered narrative summary  
**Prompt**:
```
Generate a professional daily report based on:
Date: {{ $json.date }}
Metrics: {{ $json.metricsCount }}
Decisions: {{ $json.decisionsCount }}
Actions: {{ $json.executionsCount }}

Provide:
1. Executive Summary
2. Key Metrics Performance
3. Today's AI Decision Impact
4. Recommendations for Tomorrow
```
**Output**: Narrative report from ChatGPT

---

### 7️⃣ Format Report
**Type**: Function node  
**Purpose**: Create HTML report with styling  
**Code Logic**:
```javascript
const htmlReport = `
<!DOCTYPE html>
<html>
<style>
  body { font-family: Arial; }
  .header { background: #1e3a8a; color: white; }
  .metric { background: #f0f9ff; padding: 10px; }
</style>
<body>
  <div class="header">
    <h1>Daily Report</h1>
    <p>${date}</p>
  </div>
  <div class="metrics">
    <div class="metric">Metrics: ${metricsCount}</div>
    ...
  </div>
</body>
</html>
`;
```
**Output**: Formatted HTML email body

---

### 8️⃣ Send Daily Report Email
**Type**: SendGrid node  
**Purpose**: Email report to admin  
**Configuration**:
```
To: {{ $env.ADMIN_EMAIL }}
From: {{ $env.SENDGRID_FROM_EMAIL }}
Subject: Daily AI Report - {{ date }}
Body: {{ $json.htmlReport }}
```

---

### 9️⃣ Archive Report in Sheets
**Type**: Google Sheets node  
**Purpose**: Store report in database  
**Configuration**:
```
Range: Reports!A:E
```
**Data**: ReportID, GeneratedAt, MetricsCount, Status

---

### 🔟 Log Report Generation
**Type**: Function node  
**Purpose**: Track report delivery  
**Output**:
```json
{
  "reportId": "uuid",
  "generatedAt": "timestamp",
  "status": "sent",
  "metricsIncluded": true
}
```

---

## Workflow 5: Error Handling

### 1️⃣ Webhook - Error Notification
**Type**: Webhook node  
**Purpose**: Receive error events  
**Configuration**:
```
Path: error-handler
Method: POST
```
**Input Format**:
```json
{
  "error": {
    "type": "API_TIMEOUT",
    "message": "Request timeout",
    "stackTrace": "..."
  },
  "workflow": "data-collection"
}
```

---

### 2️⃣ Parse Error Details
**Type**: Function node  
**Purpose**: Extract and structure error information  
**Output**:
```json
{
  "errorId": "uuid",
  "workflow": "data-collection",
  "errorType": "API_TIMEOUT",
  "errorMessage": "Request timeout",
  "timestamp": "ISO-8601",
  "retryCount": 0,
  "maxRetries": 3,
  "status": "pending"
}
```

---

### 3️⃣ Categorize Error
**Type**: Function node  
**Purpose**: Determine severity and handling strategy  
**Logic**:
```
AUTH/CREDENTIAL errors → CRITICAL (require manual fix)
TIMEOUT/API errors → MEDIUM (retry 3x)
PARSE/DATA errors → LOW (log and skip)
```
**Output**: Error with severity flag and autoRetry boolean

---

### 4️⃣ If Can Auto-Retry
**Type**: IF node  
**Condition**: {{ $json.autoRetry }} equals true  
**Path**: Schedule retry (for MEDIUM errors)

---

### 5️⃣ If Critical Error
**Type**: IF node  
**Condition**: {{ $json.severity }} equals "CRITICAL"  
**Path**: Send alerts to admin/ops

---

### 6️⃣ Schedule Retry
**Type**: Function node  
**Purpose**: Calculate exponential backoff delay  
**Code Logic**:
```javascript
const retryCount = $json.retryCount + 1;
const delaySeconds = Math.pow(2, retryCount) * 5;
// 1st: 10s, 2nd: 20s, 3rd: 40s

return {
  ...JSON.parse(JSON.stringify($json)),
  retryCount: retryCount,
  nextRetryIn: delaySeconds,
  status: 'retry_scheduled'
};
```

---

### 7️⃣ Wait Before Retry
**Type**: Wait node  
**Purpose**: Pause before retry attempt  
**Configuration**:
```
Duration: {{ $json.nextRetryIn }} seconds
```
**Why**: Allows API to recover before retry

---

### 8️⃣ Retry Failed Workflow
**Type**: HTTP Request node  
**Purpose**: Trigger failed workflow again  
**Configuration**:
```
URL: {{ $json.retryWebhook }}
Method: POST
Body: Original request data
```

---

### 9️⃣ Send Critical Alert
**Type**: SendGrid node  
**Purpose**: Email admin about critical error  
**Template**:
```html
<h2>🚨 CRITICAL ERROR</h2>
<p>Workflow: {{ $json.workflow }}</p>
<p>Error: {{ $json.errorMessage }}</p>
<p>Action Required: Immediate investigation</p>
```

---

### 🔟 Send SMS Alert
**Type**: Twilio node  
**Purpose**: SMS to ops team about critical error  
**Message**:
```
🚨 CRITICAL ERROR in {{ workflow }}
{{ errorMessage }}
Immediate action required!
```

---

### 1️⃣1️⃣ Format Error Log
**Type**: Function node  
**Purpose**: Prepare error record for storage  
**Output**:
```json
{
  "errorLogId": "uuid",
  "workflow": "data-collection",
  "errorType": "API_TIMEOUT",
  "severity": "MEDIUM",
  "timestamp": "ISO-8601",
  "retryCount": 1,
  "status": "retry_scheduled"
}
```

---

### 1️⃣2️⃣ Store Error in Logs
**Type**: Google Sheets node  
**Purpose**: Persist error for analysis  
**Configuration**:
```
Range: ErrorLogs!A:H
```
**Data**: ErrorID, Workflow, ErrorType, Severity, Status, Timestamp, RetryCount, Message

---

## Node Types Summary

| Node Type | Purpose | Common Uses |
|-----------|---------|-------------|
| **Cron** | Schedule triggers | Data collection, reporting |
| **Webhook** | Receive HTTP requests | Workflow triggering |
| **HTTP Request** | Call APIs | Fetch data, send webhooks |
| **Function** | Custom JavaScript | Data transformation |
| **OpenAI** | AI analysis | Decision making |
| **IF** | Conditional branching | Route based on conditions |
| **Google Sheets** | Read/write spreadsheets | Data persistence |
| **SendGrid** | Send emails | Notifications |
| **Twilio** | Send SMS/WhatsApp | Alerts |
| **Wait** | Delay execution | Rate limiting, retries |

---

**Last Updated**: April 2026
