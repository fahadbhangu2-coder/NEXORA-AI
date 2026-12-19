# NEXORA AI — API CONTRACT
   
## Project
Autonomous Multi-Agent Business Intelligence Platform.

## Backend Health
GET /health

## Dashboard
GET /api/dashboard

## AI Orchestrator
POST /api/ai/analyze

Request:
{
  "query": "Why are my sales declining?"
}

Response:
{
  "status": "completed",
  "agents_used": ["sales", "customer"],
  "summary": "Business analysis completed",
  "findings": [],
  "recommendations": []
}

## Agents
GET /api/agents

## Approvals
POST /api/approvals

## Team Ownership
- Fahad: AI Orchestrator and Gemini integration.
- Abdurehman: Backend and database.
- Kashif: Specialist AI agents and analytics.
- Huzaira: Frontend and dashboard.
- Urooj: Testing and documentation.

## Integration Rules
- Use consistent JSON responses.
- Validate all API inputs.
- Handle errors properly.
- Never expose API keys.
- Verify endpoints before frontend integration.
