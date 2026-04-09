# 🚀 Setup Guide

Complete step-by-step instructions to deploy the AI Business Intelligence Agent system.

## Prerequisites

Before starting, ensure you have:

- ✅ n8n instance (self-hosted or cloud)
- ✅ OpenAI API key (GPT-4 or GPT-3.5-turbo)
- ✅ Google account with Google Sheets enabled
- ✅ SendGrid account
- ✅ (Optional) Twilio account for SMS/WhatsApp
- ✅ (Optional) Twitter/LinkedIn API keys for social

## Step 1: Install n8n

### Option A: Use n8n Cloud
1. Go to https://n8n.cloud
2. Sign up and create account
3. Start free instance
4. You'll have immediate access to editor

### Option B: Self-Hosted (Docker)
```bash
docker run -d --name n8n -p 5678:5678 -e N8N_HOST=localhost n8nio/n8n
```
Then access at `http://localhost:5678`

### Option C: Self-Hosted (npm)
```bash
npm install -g n8n
n8n start
```

## Step 2: Set Up Credentials

In n8n Editor, go to **Credentials**.

### 2.1 OpenAI Credential
1. Click **New** → **OpenAI**
2. Enter your API key from https://platform.openai.com/account/api-keys
3. Name it: `OpenAI (GPT-4)`
4. Save

### 2.2 Google Sheets Credential
1. Click **New** → **Google Sheets**
2. Click **Sign in with Google**
3. Select your account
4. Grant permissions
5. Name it: `Google Sheets`
6. Save

**Note**: Get your Spreadsheet ID from the URL:
```
https://docs.google.com/spreadsheets/d/{SPREADSHEET_ID}/edit
```
Save this ID for later.

### 2.3 SendGrid Credential
1. Get API key from https://app.sendgrid.com/settings/api_keys
2. Click **New** → **SendGrid**
3. Paste API key
4. Name it: `SendGrid`
5. Save

### 2.4 Twilio Credential (Optional)
1. Get Account SID and Auth Token from https://twilio.com/console
2. Click **New** → **Twilio**
3. Enter credentials
4. Name it: `Twilio`
5. Save

## Step 3: Create Google Sheets Database

### Create Spreadsheet
1. Go to https://sheets.google.com
2. Create new spreadsheet: "AI Business Intelligence"
3. Get the Spreadsheet ID (from URL)

### Create Tables

Add multiple sheets for each table:

#### Sheet 1: Metrics
Headers:
```
Timestamp | Traffic | Visitors | Sales | Orders | ConversionRate | TopProduct | RevenueTrend
```

#### Sheet 2: Decisions
Headers:
```
DecisionID | Issue | Insight | Action | Priority | Confidence | Status | Timestamp | Summary
```

#### Sheet 3: ExecutionLogs
Headers:
```
ExecutionID | Action | Channels | Status | Timestamp | Confidence | TargetAudience
```

#### Sheet 4: ErrorLogs
Headers:
```
ErrorID | Workflow | ErrorType | Severity | Status | Timestamp | RetryCount | Message
```

#### Sheet 5: Reports
Headers:
```
ReportID | GeneratedAt | MetricsCount | DecisionCount | Status | Summary
```

## Step 4: Import Workflows

### 4.1 Import First Workflow
1. In n8n, go to **Workflows**
2. Click **Import**
3. Open `1-data-collection.json` from `workflows/` folder
4. Review nodes
5. Click **Save**

Repeat for all 5 workflows:
- `1-data-collection.json`
- `2-ai-decision-engine.json`
- `3-action-execution.json`
- `4-reporting.json`
- `5-error-handling.json`

## Step 5: Configure Environment Variables

These can be set in n8n or in `.env` file (depending on n8n setup).

### Get Your Webhook URLs

For each webhook-triggered workflow:

1. Open workflow in editor
2. Find the Webhook node
3. Copy the Webhook URL (appears when node is selected)
4. Format: `https://your-instance.n8n.cloud/webhook/workflow-name`

**Example URLs**:
```
Data Collection: (no webhook, uses Cron)
Decision Engine: https://n8n.example.com/webhook/decision-engine
Action Execution: https://n8n.example.com/webhook/action-execution
Error Handler: https://n8n.example.com/webhook/error-handler
```

### Set Environment Variables

Create `.env` file or set in n8n:

```env
# OpenAI
OPENAI_API_KEY=sk-YOUR_API_KEY_HERE

# Google Sheets
GOOGLE_SHEET_ID=YOUR_SPREADSHEET_ID_HERE
GOOGLE_SHEETS_API=https://sheets.googleapis.com/v4/spreadsheets

# Webhooks (update after importing workflows)
DECISION_ENGINE_WEBHOOK=https://n8n.example.com/webhook/decision-engine
ACTION_EXECUTION_WEBHOOK=https://n8n.example.com/webhook/action-execution
ERROR_HANDLER_WEBHOOK=https://n8n.example.com/webhook/error-handler

# Email
ADMIN_EMAIL=your-email@example.com
SENDER_EMAIL=noreply@yourcompany.com

# Configuration
CONFIDENCE_THRESHOLD=0.7
MAX_RETRIES=3

# Sample Data (for testing)
MOCK_MODE=true
```

## Step 6: Update Workflow References

For each workflow that sends webhooks, update the target URLs:

### In Data Collection Workflow:
1. Find "Send to Decision Engine" node
2. Update URL to: `{{ $env.DECISION_ENGINE_WEBHOOK }}`
3. Save

### In Decision Engine Workflow:
1. Find "Trigger Action Execution" node
2. Update URL to: `{{ $env.ACTION_EXECUTION_WEBHOOK }}`
3. Save

### In All Workflows:
1. For SendGrid nodes: Set email addresses
2. For Twilio nodes: Set phone numbers

## Step 7: Test with Mock Data

### Test Data Collection Workflow
1. Open `1-data-collection.json`
2. Find the **Cron** node
3. Click **Test** (skip cron, execute immediately)
4. Verify output in **Merge All Data** node
5. Check if data was saved to Sheets

**Expected Output**:
```json
{
  "timestamp": "2026-04-05T14:30:00Z",
  "dataCollectionId": "abc123",
  "metrics": {
    "traffic": 2300,
    "conversionRate": 1.9
  }
}
```

### Test Decision Engine Workflow
1. Open `2-ai-decision-engine.json`
2. Find the **Webhook** node
3. Click **Test** to get webhook URL
4. Use curl or Postman to send test data:

```bash
curl -X POST https://n8n.example.com/webhook/decision-engine \
  -H "Content-Type: application/json" \
  -d '{
    "timestamp": "2026-04-05T14:30:00Z",
    "metrics": {
      "traffic": 2300,
      "totalSales": 12000,
      "totalOrders": 45,
      "conversionRate": 1.9
    }
  }'
```

5. Check **Parse Decision** node for output
6. Verify decision was saved to Sheets

### Test Action Execution Workflow
1. Open `3-action-execution.json`
2. Send test decision data:

```bash
curl -X POST https://n8n.example.com/webhook/action-execution \
  -H "Content-Type: application/json" \
  -d '{
    "recommendations": [{
      "action": "run_discount_campaign",
      "description": "Run 20% discount for existing customers",
      "targetAudience": "existing_customers",
      "priority": "high",
      "confidence": 0.85,
      "estimatedImpact": "Increase revenue by 15%"
    }]
  }'
```

3. Check execution logs
4. Verify emails were queued (without actually sending)

### Other Test Options
- See [MOCK_DATA.md](./MOCK_DATA.md) for complete test scenarios
- Use n8n's built-in test feature on each node

## Step 8: Configure Schedules

### Data Collection Schedule
1. Open `1-data-collection.json`
2. Go to **Cron - Every 6 Hours** node
3. Verify settings:
   - Rule: **Every Hours**
   - Hours Interval: **6**
4. Save

### Reporting Schedule
1. Open `4-reporting.json`
2. Go to **Cron - Daily at 8 AM** node
3. Verify settings:
   - Rule: **Every Day**
   - Hour: **8**
   - Minute: **0**
4. Save

## Step 9: Enable Workflows

1. Go to **Workflows** in n8n
2. For each workflow:
   - Click to open
   - In top menu, toggle **Active** to ON
   - Confirm scheduled workflows have valid times

**Status Check**:
- ✅ Green dot = workflow is active
- ❌ Gray dot = workflow is inactive

## Step 10: Verify System is Working

### Create a Manual Trigger
1. Open `1-data-collection.json`
2. Go to **Cron** node
3. Click **Test** (Execute once immediately)
4. Monitor execution in **Execution History**

### Check Propagation
1. After data collection test, check `2-ai-decision-engine.json` Execution History
2. Then check `3-action-execution.json` Execution History
3. Verify logs in Google Sheets:
   - Metrics table has new row
   - Decisions table has new entry
   - ExecutionLogs has actions documented

### Verify Output
- Check Sheets tables for data
- Check SendGrid dashboard (Email tab) for queued emails
- Check n8n Execution History for any errors

## Step 11: Production Deployment Checklist

Before running in production:

- ✅ All credentials are stored in n8n (not in workflows)
- ✅ All webhook URLs are configured correctly
- ✅ Confidence threshold is set appropriately (0.7 recommended)
- ✅ Error handling workflow is active
- ✅ Reporting schedule matches business needs
- ✅ SendGrid has verified domain
- ✅ Google Sheets has proper access controls
- ✅ All test workflows have been disabled
- ✅ Monitoring/alerting is configured
- ✅ Backup of Sheets data exists
- ✅ Log retention policy is defined

## Common Issues & Troubleshooting

### Issue: Webhooks Not Being Called
**Solution**:
1. Verify webhook URL in workflow matches environment variable
2. Check that receiving workflow is **Active** (green dot)
3. Verify webhook path is correct (no extra slashes)
4. Test webhook using curl/Postman

**curl test**:
```bash
curl -X POST https://your-instance/webhook/path -H "Content-Type: application/json" -d '{}'
```

### Issue: OpenAI Errors
**Solutions**:
1. Verify API key is correct (not expired)
2. Check OpenAI dashboard for usage/limits
3. Ensure credential is selected in OpenAI node
4. Try simpler prompt if timeout occurs

### Issue: Google Sheets Not Updating
**Solutions**:
1. Verify Spreadsheet ID is correct
2. Check that Google Sheets credential is authenticated
3. Ensure sheet names match exactly (case-sensitive)
4. Verify columns are defined in first row

### Issue: Emails Not Sending
**Solutions**:
1. Verify SendGrid API key is correct
2. Check that sender email is verified in SendGrid
3. Ensure recipient email is valid
4. Check SendGrid dashboard for bounces/blocks

### Issue: Workflows Not Triggering
**Solutions**:
1. Confirm workflow is **Active** (toggle on)
2. Check cron schedule format
3. Verify system time is correct (for cron)
4. Check n8n execution history for errors

### Issue: Slow Performance
**Solutions**:
1. Reduce API request frequency (change cron interval)
2. Implement data caching
3. Use smaller date ranges
4. Upgrade n8n instance

## Advanced Configuration

### Custom Confidence Thresholds
For different action types, use different thresholds:
- High-risk actions: 0.9
- Marketing campaigns: 0.75
- Alerts: 0.5

### Load Balancing
- Clone workflows across multiple n8n instances
- Use external load balancer
- Configure webhook routing

### Rate Limiting
- Add delays using **Wait** nodes
- Configure OpenAI rate limits
- Batch Sheets operations

### Custom Actions
Extend beyond email/SMS by adding:
- Slack integration
- Telegram bot
- Custom HTTP endpoints
- Database operations

See [INTEGRATION_GUIDE.md](./INTEGRATION_GUIDE.md) for details.

## Monitoring & Alerts

### Monitor These Metrics
- Workflow execution count (should be predictable)
- Error rate (should be <1%)
- Average decision confidence (should be > 0.75)
- Action execution success rate

### Set Up Alerts
1. Create a monitoring dashboard
2. Set email alerts for:
   - Workflow failures
   - High error rates
   - Low confidence scores

### Review Logs Daily
1. Check ErrorLogs sheet
2. Review failed decisions
3. Monitor cost (OpenAI usage)

## Next Steps

1. ✅ System is deployed and running
2. 📊 Monitor initial results for 1 week
3. 🔧 Adjust confidence thresholds based on results
4. 📈 Add more data sources
5. 🎨 Customize decision prompts
6. 🚀 Scale to production

See [INTEGRATION_GUIDE.md](./INTEGRATION_GUIDE.md) for advanced integrations.

---

**Last Updated**: April 2026
