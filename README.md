# 🤖 AI Business Intelligence Agent

A sophisticated, modular n8n automation system that autonomously analyzes business data, makes AI-driven decisions, and executes actions across multiple channels.

## 🎯 Overview

This system simulates a **virtual business analyst + marketing manager** that:

- Collects data from multiple sources (analytics, sales, social media)
- Analyzes data using OpenAI's GPT-4
- Makes structured business decisions with confidence scoring
- Executes actions across email, WhatsApp, and social media
- Learns from past decisions (memory system)
- Handles errors with intelligent retry logic
- Generates daily reports with AI insights

## 🏗️ System Architecture

The system is built with **5 modular, interconnected workflows**:

### 1. **Data Collection Workflow** (Runs every 6 hours)
   - Fetches data from multiple sources
   - Normalizes and merges data
   - Sends structured JSON to decision engine
   - Stores metrics in Google Sheets

### 2. **AI Decision Engine Workflow** (Webhook triggered)
   - Receives aggregated business data
   - Fetches past decisions for context
   - Uses OpenAI to analyze and make decisions
   - Filters by confidence threshold (0.7+)
   - Stores decisions in database

### 3. **Action Execution Workflow** (Webhook triggered)
   - Receives AI decisions
   - Routes actions to appropriate channels:
     - **Discount Campaigns**: Email + WhatsApp
     - **Product Promotions**: Email + Twitter
     - **Conversion Alerts**: Admin Email + SMS
   - Logs all executions

### 4. **Reporting Workflow** (Daily at 8 AM)
   - Aggregates today's metrics and decisions
   - Generates AI-powered summary using OpenAI
   - Sends formatted HTML email report
   - Archives reports in database

### 5. **Error Handling Workflow** (Webhook triggered)
   - Catches and categorizes errors
   - Implements exponential backoff retry logic
   - Sends critical alerts via email and SMS
   - Records all errors for analysis

## 🔄 Data Flow

```
[Cron 6h] → [Data Collection] → [Webhook Trigger]
                                      ↓
                            [AI Decision Engine]
                                      ↓
                            [Action Execution]
                                      ↓
                        [Email/WhatsApp/SMS/Social]

[Cron Daily] → [Reporting] → [Email Report + Archive]

[Error Events] → [Error Handler] → [Retry/Alert/Log]
```

## 🧠 Memory System

The system learns by:
- **Storing past decisions** in Google Sheets
- **Fetching last 5 decisions** before making new ones
- **Passing context to OpenAI** for pattern recognition
- **Tracking confidence scores** to measure decision quality

## 📊 Data Sources

### Current Configuration (Mock/Simulated):
- **Website Analytics**: API endpoint
- **Sales Data**: Google Sheets integration
- **Social Metrics**: Mock JSON API
- **Decision Storage**: Google Sheets

### Example Data Collected:
```json
{
  "timestamp": "2026-04-05T14:30:00Z",
  "metrics": {
    "traffic": 2300,
    "uniqueVisitors": 1250,
    "totalSales": 12000,
    "totalOrders": 45,
    "conversionRate": 1.9,
    "topProduct": "NCC Uniform Shirt",
    "revenueTrend": "positive"
  }
}
```

## 🚀 Getting Started

### Prerequisites
- n8n instance (self-hosted or n8n cloud)
- OpenAI API Key
- Google Sheets API setup (optional, can use Airtable)
- SendGrid account for email
- Twilio account for WhatsApp/SMS (optional)

### Quick Start Steps
1. Copy all 5 workflow JSON files into n8n
2. Set up credentials (OpenAI, Google Sheets, SendGrid)
3. Configure environment variables (see [ENV_GUIDE.md](./docs/ENV_GUIDE.md))
4. Register webhooks between workflows
5. Test with mock data
6. Enable workflows to run

See [SETUP_GUIDE.md](./docs/SETUP_GUIDE.md) for detailed instructions.

## 📁 Project Structure

```
ai-business-intelligence-agent/
├── workflows/
│   ├── 1-data-collection.json
│   ├── 2-ai-decision-engine.json
│   ├── 3-action-execution.json
│   ├── 4-reporting.json
│   └── 5-error-handling.json
├── mock-data/
│   ├── sample-analytics.json
│   ├── sample-sales.json
│   └── sample-decisions.json
├── docs/
│   ├── ARCHITECTURE.md
│   ├── SETUP_GUIDE.md
│   ├── ENV_GUIDE.md
│   ├── NODE_EXPLANATIONS.md
│   ├── MOCK_DATA.md
│   └── INTEGRATION_GUIDE.md
├── .env.example
└── README.md (this file)
```

## 🔑 Key Features

✅ **Modular Design**: Each workflow is independent and reusable  
✅ **AI-Powered Analysis**: GPT-4 integration for intelligent decisions  
✅ **Multi-Channel Execution**: Email, WhatsApp, SMS, Social Media  
✅ **Confidence Scoring**: Only executes high-confidence actions (>0.7)  
✅ **Memory System**: Learns from past decisions  
✅ **Error Resilience**: Intelligent retry with exponential backoff  
✅ **Comprehensive Logging**: All operations tracked in database  
✅ **Daily Reports**: AI-generated business insights  
✅ **Human Approval Mode**: Optional workflow to require approval before execution  

## 🎨 Advanced Features

### Confidence Threshold Filtering
Actions are only executed if confidence score > 0.7 (configurable). Lower confidence decisions are stored but not executed.

### Error Handling Strategy
- **Retries**: Up to 3 attempts with exponential backoff
- **Severity Classification**: LOW, MEDIUM, CRITICAL
- **Alerts**: Critical errors trigger email + SMS alerts
- **Logging**: All errors stored for analysis

### Data Persistence
All data is stored in Google Sheets tables:
- **Metrics**: Daily business metrics
- **Decisions**: AI decisions and confidence scores
- **ExecutionLogs**: Actions executed and results
- **ErrorLogs**: System errors and recovery attempts
- **Reports**: Daily AI-generated reports

## 📈 Example Decision Scenarios

### Scenario 1: Low Conversion Rate
```
Data: Traffic 2300, Conversions 45, Rate 1.9%
AI Decision: Implement conversion optimization
Action: Send email campaign to engaged users
Priority: HIGH
Confidence: 0.85
```

### Scenario 2: High Traffic, Low Sales
```
Data: Visitors 3000, Sales $5000, Orders 20
AI Decision: Promote best-selling product
Action: Post on Twitter + Send promo email
Priority: MEDIUM
Confidence: 0.78
```

### Scenario 3: Trending Product
```
Data: Top product mentions up 50%, engagement high
AI Decision: Increase inventory + run campaign
Action: Email existing customers about new stock
Priority: HIGH
Confidence: 0.92
```

## 🧪 Testing

### With Mock Data
1. Load workflows into n8n
2. Manually trigger Data Collection with mock data:
```json
{
  "sales": 12000,
  "orders": 45,
  "traffic": 2300,
  "conversion_rate": 1.9
}
```
3. Monitor decision engine workflow
4. Verify execution logs

See [MOCK_DATA.md](./docs/MOCK_DATA.md) for complete test scenarios.

## 📚 Documentation

- [ARCHITECTURE.md](./docs/ARCHITECTURE.md) - Detailed system design
- [SETUP_GUIDE.md](./docs/SETUP_GUIDE.md) - Installation & configuration
- [ENV_GUIDE.md](./docs/ENV_GUIDE.md) - Environment variables reference
- [NODE_EXPLANATIONS.md](./docs/NODE_EXPLANATIONS.md) - Each node explained
- [MOCK_DATA.md](./docs/MOCK_DATA.md) - Sample data and test scenarios
- [INTEGRATION_GUIDE.md](./docs/INTEGRATION_GUIDE.md) - Webhook configuration

## ⚙️ Configuration

### Critical Environment Variables
```
OPENAI_API_KEY=sk-...
GOOGLE_SHEET_ID=xxx
GOOGLE_SHEETS_API=xxx
SENDGRID_API_KEY=sg-xxx
TWILIO_ACCOUNT_SID=xxx
TWILIO_AUTH_TOKEN=xxx
CONFIDENCE_THRESHOLD=0.7
ADMIN_EMAIL=admin@example.com
```

See [.env.example](./.env.example) for all variables.

## 🔐 Security Considerations

1. **API Keys**: Store in n8n credentials, not in workflows
2. **Google Sheets**: Use service account for API access
3. **Email**: Use verified SendGrid domain
4. **Webhooks**: Add authentication headers if public
5. **Rate Limiting**: Configure OpenAI usage limits
6. **Data Privacy**: Don't expose PII in logs

## 🐛 Troubleshooting

### Workflows Not Triggering
- Check cron schedules in n8n
- Verify webhook URLs are registered
- Check execution history for errors

### No Decisions Being Made
- Verify OpenAI API key is valid
- Check confidence threshold (default 0.7)
- Ensure data is being collected correctly

### Emails Not Sending
- Verify SendGrid API key
- Check recipient email addresses
- Review SendGrid dashboard for bounces

See [SETUP_GUIDE.md](./docs/SETUP_GUIDE.md#troubleshooting) for more.

## 📊 Success Metrics

Monitor these KPIs in your dashboard:
- **Decisions Made**: Total AI decisions per day
- **Execution Rate**: % of decisions that execute
- **Average Confidence**: Mean confidence score
- **Action Results**: Revenue from executed actions
- **Error Rate**: % of executions that fail
- **Retry Success**: % of retries that succeed

## 🚀 Production Deployment

For production use:
1. Set appropriate cron schedules
2. Use persistent storage (not in-memory)
3. Enable workflow versioning
4. Set up monitoring/alerting
5. Configure log retention
6. Test error handling scenarios
7. Set up backup webhooks

## 💡 Customization Ideas

- Add Telegram bot interface
- Integrate with CRM (Salesforce, HubSpot)
- Add Slack channel notifications
- Create custom dashboard
- Implement human approval mode
- Add A/B testing for campaigns
- Integrate with inventory management
- Add voice/TTS notifications

## 📞 Support & Contributing

For issues or feature requests, check:
- n8n documentation: https://docs.n8n.io
- OpenAI API: https://platform.openai.com/docs
- Google Sheets API: https://developers.google.com/sheets

## 📄 License

This automation system is provided as-is for business automation purposes.

---

**Built with ❤️ for AI-powered business automation**

*Last Updated: April 2026*
