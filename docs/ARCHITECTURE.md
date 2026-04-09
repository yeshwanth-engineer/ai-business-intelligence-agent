# 🏗️ System Architecture

## Overview

The AI Business Intelligence Agent is a modular, event-driven automation system composed of 5 independent but interconnected workflows. The system follows a microservices pattern where each workflow handles a specific responsibility.

## Architectural Patterns

### 1. **Event-Driven Architecture**
- Data Collection triggers at scheduled intervals (Cron)
- Webhooks enable asynchronous communication between workflows
- Error events trigger independent error handling

### 2. **Modular Design**
- Each workflow is self-contained and can be deployed independently
- Workflows communicate via webhooks and shared data storage
- Easy to add/remove workflows without affecting others

### 3. **Separation of Concerns**
- **Collection**: Gathers data
- **Analysis**: Applies AI logic
- **Execution**: Performs actions
- **Reporting**: Summarizes and informs
- **Error Handling**: Manages failures

## System Components

### Component 1: Data Collection Workflow
**Type**: Scheduled (Cron-based)  
**Trigger**: Every 6 hours  
**Responsibility**: Gather business data from multiple sources

```
┌─────────────┐
│    Cron     │ (Every 6 hours)
└──────┬──────┘
       │
       ├─→ [Analytics API] → [Normalize]
       ├─→ [Sales Sheets]  → [Normalize]
       └─→ [Social API]    → [Normalize]
       
       ↓ (Merge all)
       
    [Structured Data]
       ↓
    [Store + Send]
```

**Input**: Scheduled trigger (no input required)

**Processing**:
1. **Parallel Data Fetching** (3 concurrent requests)
   - Website Analytics API
   - Google Sheets (Sales)
   - Social Media metrics

2. **Normalization** (3 parallel function nodes)
   - Convert each source to standard format
   - Extract key metrics
   - Add timestamps

3. **Merge** (1 function node)
   - Combine all normalized data
   - Calculate derived metrics (conversion rate)
   - Add collection metadata

**Output**:
```json
{
  "timestamp": "ISO-8601",
  "dataCollectionId": "uuid",
  "metrics": {
    "traffic": 2300,
    "uniqueVisitors": 1250,
    "totalSales": 12000,
    "totalOrders": 45,
    "conversionRate": 1.9,
    "topProduct": "NCC Uniform Shirt",
    "revenueTrend": "positive|negative"
  }
}
```

**Destinations**:
- Send to Decision Engine via webhook
- Store in Google Sheets (Metrics table)

**Error Handling**:
- If API fails: Retry up to 3 times
- If webhook fails: Log and send alert
- If sheet write fails: Queue for retry

---

### Component 2: AI Decision Engine Workflow
**Type**: Event-driven (Webhook)  
**Trigger**: Receives data from Collection workflow  
**Responsibility**: Analyze data and make AI-driven decisions

```
   [Webhook Input]
        ↓
[Fetch Past Decisions] (Context)
        ↓
  [Prepare Context]
        ↓
   [OpenAI GPT-4]
        ↓
  [Parse Response]
        ↓
[Confidence Filter] (>0.7)
        ↓
 [Store Decision]
        ↓
[Trigger Execution]
```

**Input Webhook Path**: `/decision-engine`

**Processing**:

1. **Context Retrieval** (1 HTTP node)
   - Fetch last 5 decisions from Sheets
   - Build learning context

2. **OpenAI Prompt** (1 OpenAI node)
```
"You are a business analyst. Based on this data:
{{metrics}}

And past decisions:
{{past_decisions}}

Provide structured analysis with:")
- Issues detected
- Opportunities identified
- Specific actions to take
- Confidence score (0-1)
- Expected impact

Return only JSON."
```

3. **Response Parsing** (1 function node)
   - Extract JSON from ChatGPT response
   - Validate structure
   - Add metadata

4. **Confidence Filtering** (1 function node)
   - Keep only decisions with confidence > THRESHOLD
   - Default threshold: 0.7 (configurable)

5. **Decision Storage** (1 Sheets node)
   - Store in Decisions table
   - Include timestamp and ID

**Output**:
```json
{
  "decisionId": "uuid",
  "timestamp": "ISO-8601",
  "analysis": {
    "issues": [{
      "description": "Low conversion rate",
      "impact": "high"
    }],
    "opportunities": [{
      "description": "Increase product awareness",
      "potential_roi": 25000
    }]
  },
  "recommendations": [{
    "action": "run_discount_campaign|promote_product|low_conversion",
    "description": "...",
    "targetAudience": "existing_customers",
    "priority": "high|medium|low",
    "confidence": 0.85,
    "estimatedImpact": "Increase sales by 15%"
  }],
  "status": "pending_execution"
}
```

**Valid Action Types**:
- `run_discount_campaign` - Send promotional offers
- `promote_product` - Feature product across channels
- `low_conversion` - Flag conversion issue
- `optimize_inventory` - Adjust stock levels
- `email_nurture` - Send educational content

**Error Handling**:
- If OpenAI fails: Retry with exponential backoff
- If parsing fails: Log error and trigger error handler
- If confidence filter removes all decisions: Log and continue

---

### Component 3: Action Execution Workflow
**Type**: Event-driven (Webhook)  
**Trigger**: Receives decisions from Decision Engine  
**Responsibility**: Execute decisions across multiple channels

```
   [Webhook Input]
        ↓
  [Split Actions]
        ↓
    ┌───┴───────┬──────────┐
    │           │          │
[IF Discount] [IF Promote] [IF Alert]
    │           │          │
    ├─→[Email] ├─→[Email] └─→[Email]
    └─→[SMS]   └─→[Twitter]  [SMS]
        ↓           ↓         ↓
    [Log Execution]
        ↓
   [Store Logs]
```

**Input Webhook Path**: `/action-execution`

**Processing**:

1. **Split Actions** (1 function node)
   - Convert recommendations array to individual items
   - Add execution metadata

2. **Action Routing** (3 IF nodes)
   - Route based on `action` field
   - Each branch handles different channel combinations

3. **Channel Execution** (Multiple nodes)
   - **For Discount Campaign**:
     - SendGrid node (HTML email)
     - Twilio node (WhatsApp)
   - **For Product Promotion**:
     - SendGrid node (HTML email)
     - Twitter API node (social post)
   - **For Alerts**:
     - SendGrid node (admin email)
     - Twilio node (SMS alert)

4. **Execution Logging** (1 function node)
   - Record what was executed
   - Capture timestamps
   - Store channel information

5. **Persistence** (1 Sheets node)
   - Store in ExecutionLogs table
   - Track success/failure

**Output**:
```json
{
  "executionId": "uuid",
  "action": "run_discount_campaign",
  "timestamp": "ISO-8601",
  "status": "success",
  "channels": ["email", "whatsapp"],
  "confidence": 0.85
}
```

**Supported Channels**:
- Email (SendGrid)
- WhatsApp (Twilio)
- SMS (Twilio)
- Twitter (deprecated, can use API)
- LinkedIn (via API)
- Slack (optional)

**Error Handling**:
- If email fails: Retry with SendGrid
- If SMS fails: Log and continue
- If all channels fail: Trigger error handler

---

### Component 4: Reporting Workflow
**Type**: Scheduled (Cron)  
**Trigger**: Daily at 8:00 AM  
**Responsibility**: Generate AI-powered business reports

```
   [Cron Daily]
        ↓
    ┌───┴───────┬──────────┐
    │           │          │
[Metrics]  [Decisions]  [Logs]
    │           │          │
    └───────────┼──────────┘
                ↓
         [Aggregate Data]
                ↓
        [OpenAI Summary]
                ↓
         [Format Report]
                ↓
         ┌──────┴──────┐
         │             │
      [Email]      [Archive]
```

**Cron Schedule**: 8:00 AM daily (configurable)

**Processing**:

1. **Data Aggregation** (3 parallel HTTP nodes)
   - Fetch today's metrics from Sheets
   - Fetch today's decisions
   - Fetch execution logs

2. **Aggregation Summary** (1 function node)
   - Count metrics, decisions, executions
   - Calculate totals and averages
   - Compute confidence statistics

3. **OpenAI Report Generation** (1 OpenAI node)
```
"Summarize this business day:

Metrics Collected: {{count}}
Decisions Made: {{count}}
Actions Executed: {{count}}

Sales Data: ${{total_sales}}
Conversions: {{total_conversions}}
Average Confidence: {{avg_confidence}}%

Provide: Executive summary, KPI analysis, 
and tomorrow's recommendations.

Keep it concise and actionable."
```

4. **Report Formatting** (1 function node)
   - Create HTML report with styling
   - Include charts/tables
   - Add branding

5. **Distribution** (2 parallel nodes)
   - Send email via SendGrid
   - Store in Reports table

**Output Format**:
```html
<!DOCTYPE html>
<html>
  <h1>Daily AI Business Report</h1>
  <section>
    <h2>Key Metrics</h2>
    <table>Metrics summary</table>
  </section>
  <section>
    <h2>AI Analysis</h2>
    <p>Generated by OpenAI</p>
  </section>
</html>
```

**Report Recipients**:
- Admin email (defined in env)
- Optional: Multiple email addresses
- Optional: Slack channel

**Error Handling**:
- If OpenAI fails: Send manual summary
- If email fails: Retry tomorrow
- Data aggregation failures: Partial report

---

### Component 5: Error Handling Workflow
**Type**: Event-driven (Webhook)  
**Trigger**: Error events from other workflows  
**Responsibility**: Handle and recover from errors

```
   [Error Webhook]
        ↓
  [Parse Error]
        ↓
 [Categorize]
        ├─────────────────┐
        │                 │
   [IF Auto-Retry]   [IF Critical]
        │                 │
  [Schedule]        [Alert Email]
   [Wait]           [Alert SMS]
  [Retry]               │
        │                 │
        └─────────┬──────┘
                  ↓
            [Log Error]
                  ↓
          [Store in DB]
```

**Webhook Path**: `/error-handler`

**Processing**:

1. **Error Parsing** (1 function node)
   - Extract error details
   - Identify source workflow
   - Add metadata

2. **Categorization** (1 function node)
   - Determine severity: LOW | MEDIUM | CRITICAL
   - Check if auto-retry possible
   - Set flags for handling

3. **Routing** (2 IF nodes)
   - If can retry: Schedule retry
   - If critical: Send alerts

4. **Retry Logic** (for retryable errors)
   - Schedule retry with exponential backoff
   - 1st retry: 10 seconds (2^1 * 5)
   - 2nd retry: 20 seconds (2^2 * 5)
   - 3rd retry: 40 seconds (2^3 * 5)
   - After 3 retries: Move to critical

5. **Alert System** (for critical errors)
   - SendGrid email to admin
   - Twilio SMS to ops team
   - Slack notification (optional)

6. **Logging** (1 Sheets node)
   - Store in ErrorLogs table
   - Include retry count
   - Store resolution status

**Error Severity Levels**:

| Severity | Reason | Action |
|----------|--------|--------|
| CRITICAL | Auth error, API key invalid, connection refused | Alert immediately, manual intervention |
| MEDIUM | Timeout, rate limit, temporary API down | Retry 3x with backoff |
| LOW | Data parsing, format error, validation fail | Log and skip |

**Output**:
```json
{
  "errorLogId": "uuid",
  "workflow": "data-collection",
  "errorType": "API_TIMEOUT",
  "severity": "MEDIUM",
  "timestamp": "ISO-8601",
  "retryCount": 0,
  "status": "retry_scheduled",
  "requiresHumanIntervention": false
}
```

---

## Data Storage Architecture

### Google Sheets Tables

#### 1. Metrics Table
Stores collected business metrics

```
| Timestamp | Traffic | Visitors | Sales | Orders | Conv Rate | Top Product |
|-----------|---------|----------|-------|--------|-----------|-------------|
| 2026-04-05T06:00:00Z | 2300 | 1250 | 12000 | 45 | 1.96 | Shirt |
```

#### 2. Decisions Table
Stores AI decisions and confidence scores

```
| DecisionID | Issue | Insight | Action | Priority | Confidence | Status | Timestamp |
|------------|-------|---------|--------|----------|------------|--------|-----------|
| abc123 | Low conversion | Traffic high | run_discount_campaign | HIGH | 0.85 | executed | 2026-04-05T07:30:00Z |
```

#### 3. ExecutionLogs Table
Tracks which actions were executed

```
| ExecutionID | Action | Channels | Status | Timestamp | Confidence |
|-------------|--------|----------|--------|-----------|------------|
| exec1 | run_discount_campaign | email,sms | success | 2026-04-05T07:35:00Z | 0.85 |
```

#### 4. ErrorLogs Table
Records system errors and recovery

```
| ErrorID | Workflow | ErrorType | Severity | Status | Timestamp | RetryCount |
|---------|----------|-----------|----------|--------|-----------|------------|
| err1 | data-collection | API_TIMEOUT | MEDIUM | retry_scheduled | 2026-04-05T08:00:00Z | 1 |
```

#### 5. Reports Table
Archives generated reports

```
| ReportID | GeneratedAt | MetricsCount | DecisionCount | Summary | Status |
|----------|-------------|--------------|---------------|---------|--------|
| rep1 | 2026-04-05T08:00:00Z | 4 | 2 | Daily performance summary | sent |
```

---

## Communication Protocols

### Webhook Protocol
```
POST /webhook-path
Content-Type: application/json
X-Workflow-ID: sender-workflow-id

{
  "data": {...},
  "metadata": {
    "timestamp": "ISO-8601",
    "sourceWorkflow": "data-collection"
  }
}
```

### Response Format
```json
{
  "success": true,
  "receivedAt": "ISO-8601",
  "processedBy": "decision-engine"
}
```

---

## Workflow Sequence Diagram

```
Timeline:
6h interval: [Data Collection] ──webhook──> [Decision Engine]
                                               │
                                               ├──webhook──> [Action Execution]
                                               │              │
                                               │              ├──> [Email]
                                               │              ├──> [SMS]
                                               │              └──> [Logs]
                                               │
                                               └──> [Sheets: Decisions]

8h cron:     [Reporting] ──read──> [Decisions] ──analyze──> [OpenAI]
                                       ↑                       │
                                    [Email]<──send──────────────┘

Error:       [Any Workflow] ──webhook──> [Error Handler]
                                            │
                                            ├──> [Retry]
                                            ├──> [Alert]
                                            └──> [Log]
```

---

## Scalability Considerations

### Horizontal Scaling
- Each workflow can be cloned for load distribution
- Multiple instances can share the same data storage
- Webhook routing can balance across instances

### Vertical Scaling
- Increase API rate limits
- Upgrade Sheets to premium
- Use more powerful OpenAI models

### Performance Optimization
- Parallel data collection (currently 3x API calls)
- Batch operations to Sheets
- Cache past decisions
- Implement request deduplication

---

## Security Architecture

### API Key Management
- Store credentials in n8n Credential Manager
- Reference via `{{ $env.KEY_NAME }}`
- Never expose in logs or exports

### Data Flow Protection
- Webhooks should be private (part of n8n instance)
- Database should have access controls
- Email should use verified domain

### Error Handling Security
- Never log sensitive data
- Mask API keys in error messages
- Secure error webhooks with auth

---

## Future Enhancement Opportunities

1. **Machine Learning**: Track decision outcomes and optimize prompts
2. **Multi-Model**: Use different OpenAI models for different tasks
3. **Caching**: Cache API responses to reduce costs
4. **A/B Testing**: Test different decision strategies
5. **Custom Integrations**: Add CRM, ERP, inventory systems
6. **Real-time Dashboards**: Visualization of metrics and decisions
7. **Slack Bot**: Interactive decision management
8. **Custom Actions**: Extend beyond email/SMS

---

*Architecture last updated: April 2026*
