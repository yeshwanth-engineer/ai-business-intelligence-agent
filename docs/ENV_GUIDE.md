# 🔐 Environment Variables Guide

Complete reference for all environment variables used in the AI Business Intelligence Agent system.

## Overview

Environment variables configure the system without modifying workflow code. Store sensitive values (API keys) here instead of in workflows.

## Configuration Methods

### Method 1: n8n Environment Panel
1. Go to **Settings** → **Environment Variables**
2. Add variables in key-value pairs
3. Reference in workflows with `{{ $env.VARIABLE_NAME }}`

### Method 2: .env File (Self-Hosted)
Create `.env` file in n8n root:
```env
OPENAI_API_KEY=sk-xxx
GOOGLE_SHEET_ID=xxx
```

Then reference in workflows: `{{ $env.VARIABLE_NAME }}`

### Method 3: Docker Environment
Pass variables when running Docker:
```bash
docker run -e OPENAI_API_KEY=sk-xxx n8nio/n8n
```

## Complete Variables Reference

### OpenAI Configuration

#### OPENAI_API_KEY (Required)
- **Type**: String (secret)
- **Value**: Your OpenAI API key
- **Get from**: https://platform.openai.com/account/api-keys
- **Usage**: Decision Engine workflow for AI analysis
- **Example**: `sk-proj-abc123xyz789...`

```
OPENAI_API_KEY=sk-proj-YOUR_KEY_HERE
```

#### OPENAI_MODEL (Optional)
- **Type**: String
- **Value**: `gpt-4` or `gpt-3.5-turbo`
- **Default**: `gpt-4`
- **Usage**: Choose which OpenAI model to use
- **Note**: GPT-4 is more accurate but costlier

```
OPENAI_MODEL=gpt-4
```

#### OPENAI_TEMPERATURE (Optional)
- **Type**: Number (0.0 - 1.0)
- **Value**: Controls response creativity
- **Default**: `0.7`
- **Usage**: 0.0 = deterministic, 1.0 = creative

```
OPENAI_TEMPERATURE=0.7
```

---

### Google Sheets Configuration

#### GOOGLE_SHEET_ID (Required)
- **Type**: String
- **Value**: Your Spreadsheet ID
- **How to get**: Open Sheets URL: `https://docs.google.com/spreadsheets/d/{ID}/edit`
- **Usage**: All workflows read/write to this sheet

```
GOOGLE_SHEET_ID=1a2b3c4d5e6f7g8h9i0j
```

#### GOOGLE_SHEETS_API (Optional)
- **Type**: String (URL)
- **Value**: Google Sheets API endpoint
- **Default**: `https://sheets.googleapis.com/v4/spreadsheets`
- **Usage**: Internal - usually don't change

```
GOOGLE_SHEETS_API=https://sheets.googleapis.com/v4/spreadsheets
```

#### SHEETS_RANGE_METRICS (Optional)
- **Type**: String
- **Value**: Sheet name for metrics
- **Default**: `Metrics`
- **Usage**: Where to store collected data

```
SHEETS_RANGE_METRICS=Metrics
```

#### SHEETS_RANGE_DECISIONS (Optional)
- **Type**: String
- **Value**: Sheet name for decisions
- **Default**: `Decisions`

```
SHEETS_RANGE_DECISIONS=Decisions
```

#### SHEETS_RANGE_LOGS (Optional)
- **Type**: String
- **Value**: Sheet name for execution logs
- **Default**: `ExecutionLogs`

```
SHEETS_RANGE_LOGS=ExecutionLogs
```

---

### Email Configuration (SendGrid)

#### SENDGRID_API_KEY (Required for email)
- **Type**: String (secret)
- **Value**: Your SendGrid API key
- **Get from**: https://app.sendgrid.com/settings/api_keys
- **Usage**: Send emails via SendGrid node

```
SENDGRID_API_KEY=SG.abc123xyz...
```

#### SENDGRID_FROM_EMAIL (Required for email)
- **Type**: Email address
- **Value**: Sender email address
- **Requirements**: Must be verified in SendGrid
- **Usage**: Appears in email "From" field

```
SENDGRID_FROM_EMAIL=noreply@yourbusiness.com
```

#### SENDGRID_FROM_NAME (Optional)
- **Type**: String
- **Value**: Display name for sender
- **Default**: Your business name
- **Usage**: Appears in email "From" field

```
SENDGRID_FROM_NAME=AI Business Intelligence
```

#### ADMIN_EMAIL (Required)
- **Type**: Email address
- **Value**: Administrator email for reports and alerts
- **Usage**: Receives daily reports and critical alerts

```
ADMIN_EMAIL=admin@yourbusiness.com
```

#### ALERT_EMAILS (Optional)
- **Type**: Comma-separated emails
- **Value**: Multiple email addresses for alerts
- **Usage**: Receives critical and error notifications

```
ALERT_EMAILS=admin@yourbusiness.com,devops@yourbusiness.com
```

---

### SMS/WhatsApp Configuration (Twilio)

#### TWILIO_ACCOUNT_SID (Optional for SMS)
- **Type**: String (secret)
- **Value**: Your Twilio Account SID
- **Get from**: https://twilio.com/console
- **Usage**: Send SMS and WhatsApp messages

```
TWILIO_ACCOUNT_SID=ACxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

#### TWILIO_AUTH_TOKEN (Optional for SMS)
- **Type**: String (secret)
- **Value**: Your Twilio Auth Token
- **Get from**: https://twilio.com/console
- **Requirements**: Keep secret, regenerate if exposed

```
TWILIO_AUTH_TOKEN=xxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

#### TWILIO_PHONE_NUMBER (Optional for SMS)
- **Type**: Phone number
- **Value**: Your Twilio phone number
- **Format**: `+1234567890`
- **Usage**: Source for SMS/WhatsApp messages

```
TWILIO_PHONE_NUMBER=+15551234567
```

#### ADMIN_PHONE (Optional for alerts)
- **Type**: Phone number
- **Value**: Admin phone for SMS alerts
- **Format**: `+1234567890`
- **Usage**: Receives critical alerts via SMS

```
ADMIN_PHONE=+15559876543
```

---

### Webhook Configuration

#### DECISION_ENGINE_WEBHOOK (Required)
- **Type**: URL
- **Value**: n8n webhook URL for decision engine
- **Format**: `https://your-instance/webhook/decision-engine`
- **Usage**: Data collection sends data here
- **Note**: Must be publicly accessible

```
DECISION_ENGINE_WEBHOOK=https://n8n.example.com/webhook/decision-engine
```

#### ACTION_EXECUTION_WEBHOOK (Required)
- **Type**: URL
- **Value**: n8n webhook URL for action execution
- **Format**: `https://your-instance/webhook/action-execution`
- **Usage**: Decision engine triggers actions here

```
ACTION_EXECUTION_WEBHOOK=https://n8n.example.com/webhook/action-execution
```

#### ERROR_HANDLER_WEBHOOK (Required)
- **Type**: URL
- **Value**: n8n webhook URL for error handling
- **Format**: `https://your-instance/webhook/error-handler`
- **Usage**: Any workflow can send errors here

```
ERROR_HANDLER_WEBHOOK=https://n8n.example.com/webhook/error-handler
```

#### WEBHOOK_AUTH_TOKEN (Optional)
- **Type**: String (secret)
- **Value**: Authentication token for webhooks
- **Usage**: Add security to public webhooks
- **Note**: Add to `X-Auth-Token` header

```
WEBHOOK_AUTH_TOKEN=your_secure_token_here
```

---

### Business Logic Configuration

#### CONFIDENCE_THRESHOLD (Optional)
- **Type**: Number (0.0 - 1.0)
- **Value**: Minimum confidence to execute actions
- **Default**: `0.7`
- **Usage**: Only actions with confidence > this execute
- **Recommendation**: 0.7 (balanced)

```
CONFIDENCE_THRESHOLD=0.7
```

#### MAX_RETRIES (Optional)
- **Type**: Number
- **Value**: Maximum retry attempts for failed workflows
- **Default**: `3`
- **Usage**: How many times to retry on error

```
MAX_RETRIES=3
```

#### RETRY_DELAY_MULTIPLIER (Optional)
- **Type**: Number
- **Value**: Exponential backoff multiplier (in seconds)
- **Default**: `5`
- **Usage**: Retry delays = 2^attempt * multiplier
- **Example**: 1st retry = 10s, 2nd = 20s, 3rd = 40s

```
RETRY_DELAY_MULTIPLIER=5
```

#### ENABLE_HUMAN_APPROVAL (Optional)
- **Type**: Boolean
- **Value**: `true` or `false`
- **Default**: `false`
- **Usage**: Require manual approval before action execution

```
ENABLE_HUMAN_APPROVAL=false
```

---

### Data Collection Configuration

#### DATA_COLLECTION_INTERVAL (Optional)
- **Type**: Number (hours)
- **Value**: How often to collect data
- **Default**: `6`
- **Usage**: Set cron interval for data collection

```
DATA_COLLECTION_INTERVAL=6
```

#### ANALYTICS_API_KEY (Optional)
- **Type**: String (secret)
- **Value**: Analytics provider API key
- **Usage**: Authenticate to analytics data source
- **Optional**: Use for real analytics API

```
ANALYTICS_API_KEY=your_api_key_here
```

#### ANALYTICS_API_URL (Optional)
- **Type**: URL
- **Value**: Analytics provider endpoint
- **Usage**: Where to fetch analytics data
- **Optional**: Use for real analytics API

```
ANALYTICS_API_URL=https://api.provider.com/analytics
```

---

### Social Media Configuration (Optional)

#### TWITTER_API_KEY (Optional)
- **Type**: String (secret)
- **Value**: Twitter API key
- **Get from**: https://developer.twitter.com/
- **Usage**: Post to Twitter from Action Execution

```
TWITTER_API_KEY=xxxxxxxxxxxxxxxxxxxx
```

#### TWITTER_API_SECRET (Optional)
- **Type**: String (secret)
- **Value**: Twitter API secret
- **Get from**: https://developer.twitter.com/

```
TWITTER_API_SECRET=xxxxxxxxxxxxxxxxxxxx
```

#### LINKEDIN_API_KEY (Optional)
- **Type**: String (secret)
- **Value**: LinkedIn API key
- **Get from**: https://www.linkedin.com/developers/

```
LINKEDIN_API_KEY=xxxxxxxxxxxxxxxxxxxx
```

---

### System Configuration

#### NODE_ENV (Optional)
- **Type**: String
- **Value**: `development`, `staging`, or `production`
- **Default**: `production`
- **Usage**: Controls logging level and behavior

```
NODE_ENV=production
```

#### LOG_LEVEL (Optional)
- **Type**: String
- **Value**: `debug`, `info`, `warn`, `error`
- **Default**: `info`
- **Usage**: Controls console logging verbosity

```
LOG_LEVEL=info
```

#### MOCK_MODE (Optional)
- **Type**: Boolean
- **Value**: `true` or `false`
- **Default**: `false`
- **Usage**: Use mock data instead of real APIs (for testing)

```
MOCK_MODE=false
```

#### TIMEZONE (Optional)
- **Type**: String (IANA format)
- **Value**: `America/New_York`, `Europe/London`, etc.
- **Default**: `UTC`
- **Usage**: Affects scheduled reports and cron jobs

```
TIMEZONE=America/New_York
```

---

## Complete .env File Example

```env
# OpenAI Configuration
OPENAI_API_KEY=sk-proj-YOUR_API_KEY_HERE
OPENAI_MODEL=gpt-4
OPENAI_TEMPERATURE=0.7

# Google Sheets
GOOGLE_SHEET_ID=1a2b3c4d5e6f7g8h9i0j
GOOGLE_SHEETS_API=https://sheets.googleapis.com/v4/spreadsheets

# Email (SendGrid)
SENDGRID_API_KEY=SG.abc123xyz...
SENDGRID_FROM_EMAIL=noreply@yourbusiness.com
SENDGRID_FROM_NAME=AI Business Intelligence
ADMIN_EMAIL=admin@yourbusiness.com

# SMS/WhatsApp (Twilio)
TWILIO_ACCOUNT_SID=ACxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
TWILIO_AUTH_TOKEN=xxxxxxxxxxxxxxxxxxxxxxxxxxxxx
TWILIO_PHONE_NUMBER=+15551234567
ADMIN_PHONE=+15559876543

# Webhooks
DECISION_ENGINE_WEBHOOK=https://n8n.example.com/webhook/decision-engine
ACTION_EXECUTION_WEBHOOK=https://n8n.example.com/webhook/action-execution
ERROR_HANDLER_WEBHOOK=https://n8n.example.com/webhook/error-handler

# Business Logic
CONFIDENCE_THRESHOLD=0.7
MAX_RETRIES=3
RETRY_DELAY_MULTIPLIER=5

# Data Collection
DATA_COLLECTION_INTERVAL=6
ANALYTICS_API_URL=https://api.example.com/analytics

# System
NODE_ENV=production
LOG_LEVEL=info
TIMEZONE=America/New_York
```

## Security Best Practices

### ✅ DO:
- Store secrets (API keys) in n8n Credentials Manager
- Use environment variables for configuration
- Regenerate API keys if exposed
- Use HTTPS for all URLs
- Restrict webhook access with authentication
- Rotate credentials quarterly

### ❌ DON'T:
- Hardcode API keys in workflows
- Share .env files publicly
- Use same API key across environments
- Log API keys or passwords
- Expose webhook URLs publicly without auth
- Keep expired credentials active

## Variable Validation

Before deploying, verify:

```bash
# Check that variables are set
echo $OPENAI_API_KEY          # Should not be empty
echo $GOOGLE_SHEET_ID         # Should be valid ID
echo $ADMIN_EMAIL             # Should be valid email

# Test API keys
curl -s -H "Authorization: Bearer $OPENAI_API_KEY" \
  https://api.openai.com/v1/models | head -20

# Test Google Sheets access
curl -s -H "Authorization: Bearer $GOOGLE_SHEETS_API" \
  "https://sheets.googleapis.com/v4/spreadsheets/$GOOGLE_SHEET_ID"
```

## Environment-Specific Settings

### Development
```env
NODE_ENV=development
LOG_LEVEL=debug
CONFIDENCE_THRESHOLD=0.5
MOCK_MODE=true
```

### Staging
```env
NODE_ENV=staging
LOG_LEVEL=info
CONFIDENCE_THRESHOLD=0.7
MOCK_MODE=false
```

### Production
```env
NODE_ENV=production
LOG_LEVEL=warn
CONFIDENCE_THRESHOLD=0.8
MOCK_MODE=false
```

---

**Last Updated**: April 2026
