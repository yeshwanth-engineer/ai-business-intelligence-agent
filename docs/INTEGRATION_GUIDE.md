# 🔗 Integration Guide

Advanced integrations and extensions for the AI Business Intelligence Agent.

## Overview

This guide covers how to extend the system with additional tools, APIs, and platforms.

## Standard Integrations

### Email Notifications

#### SendGrid (Recommended)
Already integrated in main workflows.

**Setup**:
1. Create SendGrid account
2. Verify sender domain
3. Get API key
4. Add `SENDGRID_API_KEY` to environment

**Features**:
- HTML email formatting
- Email tracking
- Bounce handling
- Rate limiting protection

---

### SMS & WhatsApp

#### Twilio
Already integrated for SMS/WhatsApp alerts.

**Setup**:
1. Create Twilio account (https://twilio.com)
2. Get Account SID and Auth Token
3. Get phone number
4. Add credentials to environment

**Configuration in Workflow**:
```json
{
  "credentials": "twilio",
  "from": "{{ $env.TWILIO_PHONE_NUMBER }}",
  "to": "{{ customerPhone }}",
  "message": "Your notification here"
}
```

**Cost**: ~$0.0075 per SMS (varies by country)

---

### Social Media

#### Twitter / X
Already integrated for product promotions.

**Setup**:
1. Create Twitter Developer account
2. Generate API keys and tokens
3. Upgrade to API v2 (required)
4. Set environment variables

**Configuration**:
```
TWITTER_API_KEY=your_key
TWITTER_API_SECRET=your_secret
TWITTER_BEARER_TOKEN=your_bearer_token
```

**Workflow Integration**:
```json
{
  "url": "https://api.twitter.com/2/tweets",
  "method": "POST",
  "body": {
    "text": "Your tweet here #hashtag"
  }
}
```

#### LinkedIn
Available for B2B promotions.

**Setup**:
1. Create LinkedIn App
2. Request marketing developer access
3. Get access token
4. Use LinkedIn REST API

**Example Post**:
```json
{
  "url": "https://api.linkedin.com/v2/me/posts",
  "method": "POST",
  "body": {
    "commentary": "Check out our new product!",
    "visibility": "PUBLIC"
  }
}
```

---

## Advanced Integrations

### CRM Integration: Salesforce

**Purpose**: Sync decisions with CRM, track customer actions

**Setup**:

1. Create Salesforce connected app
2. Generate OAuth credentials
3. Get your Salesforce instance URL

**Configuration**:
```env
SALESFORCE_INSTANCE_URL=https://your-instance.salesforce.com
SALESFORCE_CLIENT_ID=your_client_id
SALESFORCE_CLIENT_SECRET=your_client_secret
```

**Add to Action Execution Workflow**:

```json
{
  "id": "salesforce-update",
  "name": "Update Opportunity in Salesforce",
  "type": "n8n-nodes-base.salesforce",
  "parameters": {
    "resource": "opportunity",
    "operation": "update",
    "id": "{{ $json.opportunityId }}",
    "fields": {
      "Probability": "{{ $json.confidence * 100 }}",
      "Description": "AI Action: {{ $json.action }}",
      "Amount": "{{ $json.estimatedImpact }}"
    }
  }
}
```

**Use Cases**:
- Update lead score based on AI confidence
- Create tasks for sales team
- Log action history in opportunities
- Sync decision metadata

---

### CRM Integration: HubSpot

**Purpose**: Segment contacts, track campaign performance

**Setup**:
1. Get HubSpot API key from settings
2. Create custom properties if needed

**Configuration**:
```env
HUBSPOT_API_KEY=your_api_key
HUBSPOT_PORTAL_ID=your_portal_id
```

**Add to Action Execution**:
```json
{
  "id": "hubspot-contact-update",
  "name": "Update HubSpot Contact",
  "type": "n8n-nodes-base.hubspot",
  "parameters": {
    "operation": "upsert",
    "email": "{{ $json.customerEmail }}",
    "properties": {
      "hs_lead_status": "marketingqualifiedlead",
      "lifecyclestage": "customer",
      "notes": "AI recommended action: {{ $json.action }}"
    }
  }
}
```

**Benefits**:
- Automatic lead scoring
- Campaign attribution
- Lead nurturing sequences
- Contact history tracking

---

### Analytics Integration: Google Analytics 4

**Purpose**: Feed real user behavior data into decisions

**Setup**:
1. Enable Google Analytics 4
2. Set up Service Account
3. Grant Analyze permission
4. Get JSON key file

**Add to Data Collection Workflow**:

Create new node after "Fetch Website Analytics":

```json
{
  "id": "ga4-metrics",
  "name": "Fetch Google Analytics 4",
  "type": "n8n-nodes-base.googleAnalytics",
  "parameters": {
    "propertyId": "{{ $env.GA_PROPERTY_ID }}",
    "dateRange": "LAST_7_DAYS",
    "metrics": ["activeUsers", "newUsers", "sessions"],
    "dimensions": ["pagePath", "source"]
  }
}
```

**Real Data Points**:
```json
{
  "activeUsers": 2340,
  "newUsers": 580,
  "sessions": 3200,
  "topReferrer": "google/organic",
  "topPage": "/products",
  "bounceRate": 42.3
}
```

---

### Inventory Management: Shopify

**Purpose**: Check stock before promotions, update inventory

**Setup**:
1. Create Shopify private app
2. Generate API credentials
3. Get access token

**Configuration**:
```env
SHOPIFY_SHOP_URL=your-store.myshopify.com
SHOPIFY_API_TOKEN=your_token
```

**Add to Decision Engine**:

Before recommending product promotion, check stock:

```json
{
  "id": "shopify-check-stock",
  "name": "Check Product Stock",
  "type": "n8n-nodes-base.shopify",
  "parameters": {
    "operation": "get",
    "resource": "product",
    "id": "{{ $json.productId }}",
    "fields": ["id", "title", "inventory_quantity"]
  }
}
```

**Add Inventory Check before Action Execution**:

```json
{
  "id": "if-stock-available",
  "name": "If Stock > 10",
  "type": "n8n-nodes-base.if",
  "parameters": {
    "conditions": {
      "number": [
        {
          "value1": "{{ $json.inventory }}",
          "operator": "gt",
          "value2": 10
        }
      ]
    }
  }
}
```

**Update Inventory After Promotion**:
```json
{
  "id": "shopify-reduce-stock",
  "name": "Reduce Stock",
  "type": "n8n-nodes-base.shopify",
  "parameters": {
    "operation": "update",
    "resource": "inventoryItem",
    "id": "{{ $json.inventoryItemId }}",
    "fields": {
      "quantity": "{{ $json.currentStock - 5 }}"
    }
  }
}
```

---

### Communication: Slack Notifications

**Purpose**: Send workflow updates to team Slack channel

**Setup**:
1. Create Slack workspace
2. Create bot/app
3. Get webhook URL
4. Add channel integrations

**Configuration**:
```env
SLACK_WEBHOOK_URL=https://hooks.slack.com/services/YOUR/WEBHOOK/URL
SLACK_BOT_TOKEN=xoxb-your-token
```

**Add to Reporting Workflow**:

```json
{
  "id": "slack-daily-report",
  "name": "Send Report to Slack",
  "type": "n8n-nodes-base.slack",
  "parameters": {
    "channel": "#ai-reports",
    "text": "📊 Daily Report",
    "attachments": [
      {
        "color": "good",
        "title": "Today's Performance",
        "fields": [
          {
            "title": "Sales",
            "value": "{{ $json.totalSales }}",
            "short": true
          },
          {
            "title": "Conversions",
            "value": "{{ $json.conversions }}",
            "short": true
          }
        ]
      }
    ]
  }
}
```

**Add to Action Execution**:

Notify when high-impact action executes:

```json
{
  "id": "slack-action-notification",
  "name": "Notify Team of Major Action",
  "type": "n8n-nodes-base.slack",
  "parameters": {
    "operation": "message",
    "channelId": "#marketing",
    "text": "🚀 AI executed: {{ $json.action }}",
    "blocks": [
      {
        "type": "section",
        "text": {
          "type": "mrkdwn",
          "text": "*Action*: {{ $json.action }}\n*Confidence*: {{ ($json.confidence * 100).toFixed(0) }}%\n*Target*: {{ $json.targetAudience }}"
        }
      }
    ]
  }
}
```

---

### Monitoring: Datadog

**Purpose**: Monitor workflow health, costs, performance

**Setup**:
1. Create Datadog account
2. Get API key and app key
3. Send metrics from n8n

**Configuration**:
```env
DATADOG_API_KEY=your_key
DATADOG_APP_KEY=your_app_key
DATADOG_SITE=datadoghq.com
```

**Add Monitoring Node** (post-workflow):

```json
{
  "id": "datadog-metrics",
  "name": "Send Metrics to Datadog",
  "type": "n8n-nodes-base.httpRequest",
  "parameters": {
    "url": "https://api.{{ $env.DATADOG_SITE }}/api/v1/series",
    "method": "POST",
    "headers": {
      "DD-API-KEY": "{{ $env.DATADOG_API_KEY }}"
    },
    "body": {
      "series": [
        {
          "metric": "ai.decisions.made",
          "points": [[{{ now }}, {{ $json.decisionCount }}]],
          "tags": ["workflow:decision-engine"]
        },
        {
          "metric": "ai.actions.executed",
          "points": [[{{ now }}, {{ $json.executionCount }}]],
          "tags": ["workflow:action-execution"]
        }
      ]
    }
  }
}
```

**Dashboards to Create**:
- OpenAI API usage and cost
- Workflow execution rates
- Decision accuracy (confidence trends)
- Error rates and types
- Email delivery success

---

### Incident Management: PagerDuty

**Purpose**: Create incidents for critical errors

**Setup**:
1. Create PagerDuty account
2. Create service
3. Get integration key

**Add to Error Handling Workflow**:

```json
{
  "id": "pagerduty-critical",
  "name": "Create PagerDuty Incident",
  "type": "n8n-nodes-base.httpRequest",
  "parameters": {
    "url": "https://events.pagerduty.com/v2/enqueue",
    "method": "POST",
    "body": {
      "routing_key": "{{ $env.PAGERDUTY_INTEGRATION_KEY }}",
      "event_action": "trigger",
      "payload": {
        "summary": "CRITICAL: {{ $json.workflow }} - {{ $json.errorType }}",
        "severity": "critical",
        "source": "AI Business Intelligence",
        "custom_details": {
          "error_id": "{{ $json.errorId }}",
          "error_message": "{{ $json.errorMessage }}",
          "workflow": "{{ $json.workflow }}"
        }
      }
    }
  }
}
```

---

### Database: Airtable (Alternative to Google Sheets)

**Purpose**: Use Airtable as primary database instead of Sheets

**Setup**:
1. Create Airtable bases for Metrics, Decisions, Logs
2. Generate API key
3. Get table IDs

**Configuration**:
```env
AIRTABLE_API_KEY=your_api_key
AIRTABLE_BASE_ID=your_base_id
```

**Replace Sheets Nodes with Airtable**:

```json
{
  "id": "airtable-store-metrics",
  "name": "Store Metrics in Airtable",
  "type": "n8n-nodes-base.airtable",
  "parameters": {
    "operation": "create",
    "baseId": "{{ $env.AIRTABLE_BASE_ID }}",
    "tableId": "Metrics",
    "fields": {
      "Timestamp": "{{ $json.timestamp }}",
      "Traffic": "{{ $json.metrics.traffic }}",
      "Sales": "{{ $json.metrics.totalSales }}"
    }
  }
}
```

**Advantages over Sheets**:
- Better for large datasets
- More flexible schemas
- Rich relationship support
- Easier automation

---

### Dashboard: Retool

**Purpose**: Build custom dashboard for monitoring

**Setup**:
1. Create Retool app
2. Connect to Airtable/Sheets (data source)
3. Add charts and tables

**Example Dashboard Components**:
- Real-time metrics display
- Recent decisions list
- Action execution history
- Error log viewer
- Confidence score chart
- Revenue impact indicator

**Embed in Retool**:
```json
{
  "dataSource": "airtable",
  "tables": [
    "Metrics",
    "Decisions",
    "ExecutionLogs"
  ],
  "charts": [
    {
      "type": "line",
      "title": "Sales Trend",
      "dataColumn": "Sales",
      "groupBy": "Timestamp"
    },
    {
      "type": "bar",
      "title": "Decision Confidence",
      "dataColumn": "Confidence"
    }
  ]
}
```

---

## Custom Code Extensions

### Add Custom Analysis Function

Replace OpenAI with custom logic for specific analysis:

```json
{
  "id": "custom-analysis",
  "name": "Custom Business Analysis",
  "type": "n8n-nodes-base.function",
  "parameters": {
    "functionCode": "
      const data = $json.metrics;
      
      // Custom rules (example)
      const analysis = {};
      
      if (data.traffic > 5000 && data.conversionRate < 1) {
        analysis.issue = 'High traffic but low conversion';
        analysis.action = 'run_discount_campaign';
        analysis.confidence = 0.9;
      } else if (data.topProduct === 'Premium') {
        analysis.action = 'promote_product';
        analysis.confidence = 0.85;
      }
      
      return analysis;
    "
  }
}
```

### Add ML Model Integration

Use third-party ML platforms:

```json
{
  "id": "ml-prediction",
  "name": "ML Model Prediction",
  "type": "n8n-nodes-base.httpRequest",
  "parameters": {
    "url": "https://api.your-ml-platform.com/predict",
    "method": "POST",
    "body": {
      "metrics": "{{ $json.metrics }}",
      "model": "conversion_prediction_v2"
    }
  }
}
```

---

## Serverless Deployments

### AWS Lambda Integration

Send decision execution to Lambda:

```json
{
  "id": "aws-lambda",
  "name": "Trigger Lambda Function",
  "type": "n8n-nodes-base.awsLambda",
  "parameters": {
    "region": "us-east-1",
    "functionName": "process-ai-decision",
    "payload": "{{ $json }}"
  }
}
```

---

## Testing Integrations

### Test Checklist
- ✅ Credentials are configured correctly
- ✅ API keys are valid and not expired
- ✅ Rate limits are respected
- ✅ Error handling works
- ✅ Data formats match expectations
- ✅ Webhook responses are handled

### Manual Integration Test

1. Add integration node to workflow
2. Test with sample data
3. Verify output in execution history
4. Check target system (Salesforce, Slack, etc.)
5. Monitor for errors
6. Document any quirks

---

## Best Practices

1. **Credentials**: Store all API keys in n8n Credentials Manager
2. **Error Handling**: Add error handling for each integration
3. **Rate Limiting**: Respect API rate limits
4. **Testing**: Test integrations in staging before production
5. **Documentation**: Document which systems are connected
6. **Monitoring**: Monitor integration health and performance
7. **Redundancy**: Have fallback options for critical integrations

---

## Troubleshooting Integration Issues

### Integration Not Triggering
- Verify credentials are set up correctly
- Check API key validity
- Review rate limiting
- Check execution logs for errors

### Data Not Syncing
- Verify data format matches API requirements
- Check field mappings
- Ensure required fields are present
- Review API documentation

### Performance Issues
- Reduce batch sizes
- Add rate limiting delays
- Optimize SQL queries
- Use pagination

---

**Last Updated**: April 2026
