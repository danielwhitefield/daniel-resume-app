# Daniel Whitefield — Interactive Resume

A Node/Express app that serves an interactive, AI-powered resume. Each deployment targets a specific role. The API key stays server-side.

## Local development

```bash
npm install
cp .env.example .env
# Add your ANTHROPIC_API_KEY to .env
npm start
# Visit http://localhost:3000
```

## Deploy to Railway

1. Push this repo to GitHub
2. In Railway: New Project > Deploy from GitHub repo
3. Set environment variables in Railway dashboard:
   - `ANTHROPIC_API_KEY` — your Anthropic API key
   - `ROLE_TARGET` — e.g. "Senior Customer Activation Manager, Partnerships"
   - `COMPANY` — e.g. "Ramp"
   - `STATS` — JSON array (see .env.example)
   - `CHIPS` — JSON array (see .env.example)
4. Railway auto-detects Node, runs `npm start`, assigns a public URL

## Deploying for a new role

Option A: New Railway service in same project, different env vars
Option B: New Railway project entirely (cleaner, easier to delete)

Cost: ~$0.50-1/month per active deployment. Delete the service when the application cycle ends.

## Customizing per role

All role-specific content is controlled via environment variables — no code changes needed.

- `SYSTEM_PROMPT` — full context blob (optional override; default is Ramp-targeted)
- `ROLE_TARGET` — shown in the UI subtitle and footer tag
- `COMPANY` — shown in footer
- `STATS` — three metric cards as JSON array: [{"num":"...","label":"..."}]
- `CHIPS` — suggested questions as JSON array: [{"label":"...","prompt":"..."}]
