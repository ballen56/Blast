# ClickUp Invoice & Draw Management AI Agent

An intelligent AI agent that monitors your ClickUp workspace and automates invoice collection, lien release management, and draw package assembly processes.

## 🚀 Features

- **Real-time ClickUp Monitoring**: Responds to task changes, status updates, and comments
- **AI-Powered Analysis**: Uses OpenAI to categorize invoices and determine next actions
- **External Tool Integration**: Connects with Zapier, Pipedream, and Retool workflows
- **Automated Workflows**: Handles invoice collection, lien releases, and draw packages
- **Intelligent Escalation**: Knows when human review is needed

## 🏗️ Architecture

```
ClickUp Webhooks → AI Agent → External Integrations
                     ↓
              [Zapier | Pipedream | Retool]
                     ↓
           [Email | OneDrive | Approvals]
```

## 📋 Prerequisites

- Node.js 18+
- ClickUp API access
- OpenAI API key
- Configured Zapier/Pipedream/Retool workflows

## 🛠️ Installation

1. **Clone and Install**
   ```bash
   git clone <your-repo>
   cd clickup-agent
   npm install
   ```

2. **Environment Setup**
   ```bash
   cp .env.example .env
   # Edit .env with your API keys and webhook URLs
   ```

3. **Local Development**
   ```bash
   npm run dev
   ```

## 🌐 Deployment Options

### Option 1: Vercel (Recommended)
```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel --prod
```

### Option 2: Railway
```bash
# Install Railway CLI
npm install -g @railway/cli

# Deploy
railway login
railway link
railway up
```

### Option 3: Heroku
```bash
# Install Heroku CLI and deploy
heroku create your-app-name
git push heroku main
```

## ⚙️ Configuration

### ClickUp Webhook Setup
1. Go to your ClickUp workspace settings
2. Navigate to Integrations → Webhooks
3. Create webhook pointing to: `https://your-domain.com/webhook/clickup`
4. Select events: Task Created, Task Updated, Task Status Updated, Comment Posted

### Required Environment Variables
```env
CLICKUP_API_TOKEN=your_token
OPENAI_API_KEY=your_key
ZAPIER_INVOICE_WEBHOOK=your_webhook_url
PIPEDREAM_DOCUMENT_ENDPOINT=your_endpoint
RETOOL_DASHBOARD_API=your_api_url
```

## 🔄 Workflow Examples

### Invoice Collection Process
1. **Task Created** → AI detects invoice-related task
2. **Analysis** → Categorizes and determines priority
3. **Zapier Trigger** → Sends collection emails to contractors
4. **Status Update** → Moves task to "In Progress"
5. **Pipedream** → Processes received documents
6. **OneDrive** → Stores categorized invoices

### Lien Release Management
1. **Comment Trigger** → "request lien release" in task comment
2. **AI Processing** → Identifies contractors and amounts
3. **Zapier Email** → Sends lien release requests
4. **Tracking** → Creates follow-up tasks
5. **Retool Update** → Updates approval dashboard

## 🧪 Testing

### Manual Testing Endpoints
```bash
# Test task processing
POST /api/process-task/TASK_ID

# Check agent status
GET /api/status

# Test Zapier integration
POST /api/integrations/zapier/trigger

# Test Retool integration
POST /api/integrations/retool/update
```

### Webhook Testing
Use tools like ngrok for local webhook testing:
```bash
ngrok http 3000
# Use the ngrok URL in ClickUp webhook settings
```

## 📊 Monitoring

### Health Check
```bash
GET /health
```

### Logs
- Error logs: `logs/error.log`
- Combined logs: `logs/combined.log`
- Console output in development

### Agent Status
```bash
GET /api/status
```
Returns current agent status, processed tasks count, and capabilities.

## 🔧 Customization

### Adding New Actions
1. Edit `src/services/aiAgent.js` to add new analysis logic
2. Update `src/handlers/webhookHandler.js` for new action handlers
3. Add integration endpoints in `src/services/externalIntegrations.js`

### Custom Invoice Categories
Modify the `knowledgeBase.invoiceCategories` array in `aiAgent.js`:
```javascript
invoiceCategories: [
  'Labor',
  'Materials', 
  'Equipment',
  'Your Custom Category'
]
```

## 🚨 Security

- All API keys stored in environment variables
- Webhook signature validation (implement as needed)
- Rate limiting on endpoints
- Input validation and sanitization

## 📈 Scaling

- **Horizontal**: Deploy multiple instances behind load balancer
- **Database**: Add Redis/PostgreSQL for task state persistence
- **Queue**: Implement job queue for heavy processing
- **Monitoring**: Add APM tools like DataDog or New Relic

## 🤝 Integration Examples

### Zapier Workflow
```javascript
// Webhook payload sent to Zapier
{
  "taskId": "123",
  "action": "collect_invoices",
  "contractors": [
    {"name": "ABC Construction", "email": "billing@abc.com"}
  ],
  "dueDate": "2024-01-15"
}
```

### Retool Dashboard Update
```javascript
// Data sent to Retool
{
  "taskId": "123",
  "metrics": {
    "completionPercentage": 75,
    "daysRemaining": 5,
    "priorityScore": 3
  }
}
```

## 🆘 Troubleshooting

### Common Issues
1. **Webhook not receiving**: Check ClickUp webhook configuration
2. **AI analysis failing**: Verify OpenAI API key and quota
3. **External integrations failing**: Check webhook URLs and API keys
4. **Task not detected**: Review `isInvoiceRelatedTask()` logic

### Debug Mode
Set `NODE_ENV=development` for detailed logging.

## 📞 Support

For issues or questions:
1. Check the logs for error details
2. Verify all environment variables are set
3. Test individual endpoints manually
4. Review ClickUp webhook delivery logs

---

**Built with ❤️ by Codegen AI**

