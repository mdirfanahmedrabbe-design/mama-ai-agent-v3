# MAMA AI Agent 3.0

Cloudflare Worker + KV + responsive PWA dashboard + WhatsApp Cloud API text webhook + Gemini multi-key rotation + website knowledge sync + MCP HTTP JSON-RPC endpoint.

## বাংলা নির্দেশিকা
- [Cloudflare ও WhatsApp সেটআপ গাইড](docs/SETUP-BN.md)
- [AI Salesman-এর স্থায়ী নিয়ম](docs/AI-RULES-BN.md)
- [MCP Integration Guide](docs/MCP-GUIDE-BN.md)
- [Feature Scope ও Roadmap](docs/FEATURE-ROADMAP-BN.md)

## Quick deploy
1. `npm install`
2. `npx wrangler login`
3. `npx wrangler kv namespace create AGENT_KV`
4. `npx wrangler kv namespace create AGENT_KV --preview`
5. Paste returned IDs into `wrangler.toml`.
6. Set secrets described in `docs/SETUP-BN.md`.
7. `npx wrangler deploy`

## Important limitations
This is a starter implementation, not a finished production SaaS. WhatsApp text only; one public website page per sync; MCP bearer token auth; no OAuth; no full staff inbox, payment verification, courier integration, image/voice handling or native APK. Do not promise zero latency or zero crashes. Review and test before public launch.

## Security
Never commit `.dev.vars`, API keys, Meta tokens, admin passwords, MCP tokens, or customer data. Back up `KEY_ENCRYPTION_SECRET` securely.
