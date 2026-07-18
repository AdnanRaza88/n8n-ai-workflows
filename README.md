# n8n AI Workflows Repository

This repo contains two production-ready **n8n** workflows focused on AI automation and GTM (Go-To-Market) processes.

## 1. AI Self-Healing Executor

**Purpose**: Robust, self-repairing API caller that uses LLM (GPT-4o-mini) to validate responses and automatically heal/fix failing payloads.

### How it Works (Step-by-step):
1. **Receive Input** → Accepts payload
2. **Initialize Retry Counters** → Sets retryCount=0, maxRetries=3
3. **Call Target API** → POST with payload
4. **Validate With LLM** → GPT-4o-mini checks if response is successful
5. **Parse AI Result** → Extracts validation decision
6. **Route By Validity**:
   - Valid → Return Success
   - Invalid → Check Retry Limit
7. **Heal Payload With AI** → GPT analyzes error + original payload → generates corrected version
8. **Exponential Backoff** → Wait 2^attempt seconds
9. Loop back to Call API until success or max retries

**Key Features**:
- AI-powered response validation & payload repair
- Exponential backoff (2s, 4s, 8s...)
- Full state tracking (attempts, reasons, last response)
- Never fails silently (`neverError: true`)

**Use Cases**: Unreliable third-party APIs, rate-limited services, flaky integrations.

## 2. Inbound Lead Routing (GTM Demo)

**Purpose**: Complete inbound lead qualification, scoring, and smart routing system for sales teams.

### Flow:
1. **Form Trigger** → Professional lead capture form
2. **Enrich & Score Lead** (Pure JS Code Node):
   - Name splitting (first/last)
   - Email domain analysis (business vs free email penalty)
   - Company size scoring (1-10 → 1000+)
   - Budget parsing & scoring ($ values from text)
   - Timeline scoring
   - Final score (0-100) + Tier assignment (Hot ≥60, Warm ≥30)
3. **Upsert HubSpot Contact**
4. **Log to Google Sheet** (full audit trail)
5. **Route by Tier**:
   - **Hot**: Email AE + Slack #sales-hot-leads
   - **Warm/Cold**: Slack notifications

**Key Features**:
- No external enrichment API needed (heuristic only)
- Smart budget text parsing (handles "10k", "$12,500", ranges)
- Tier-based routing with different urgency levels
- Complete logging for analysis

## Setup Instructions

1. Import the `.json` files into n8n
2. Configure credentials:
   - OpenAI API
   - HubSpot
   - Google Sheets
   - Gmail
   - Slack
3. Update placeholders (target API URL, AE email, Slack channels)
4. Activate workflows

## Tech Stack
- **n8n** core + Code nodes, HTTP, Switch, Wait
- **OpenAI** GPT-4o-mini (JSON mode)
- HubSpot, Google Sheets, Gmail, Slack

Perfect portfolio pieces for **AI Automation Engineers**, **GTM Engineers**, and **n8n enthusiasts**.

⭐ Star if helpful! Contributions welcome.

---
Made with ❤️ by Adnan Raza for the n8n & AI community.