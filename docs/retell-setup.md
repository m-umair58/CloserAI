# Retell setup

1. Create a Retell account and API key (webhook-capable key).
2. Create a **Conversation Flow** agent (not a custom LLM WebSocket).
3. Select a Retell-managed response engine / voice.
4. Import knowledge-base documents from `docs/retell-knowledge-base/`.
5. Add dynamic variables listed in README / agent prompt.
6. Create custom functions pointing to:
   - `POST {API_URL}/api/retell/functions/get_lead_context`
   - `.../save_call_discovery`
   - `.../check_availability`
   - `.../book_meeting`
   - `.../schedule_callback`
   - `.../mark_do_not_call`
   - `.../update_lead_status`
   - `.../get_pricing_information`
   - `.../create_human_handoff`
7. Enable transfer-call and end-call tools.
8. Configure custom post-call analysis fields (see webhook docs).
9. Purchase/import a phone number; bind the outbound agent.
10. Set webhook URL to `{public_api}/api/webhooks/retell` for `call_started`, `call_ended`, `call_analyzed`.
11. Test from Retell dashboard, then set `RETELL_API_KEY`, `RETELL_AGENT_ID`, `RETELL_PHONE_NUMBER` in `.env`.
12. Expose local API via tunnel (ngrok/cloudflared) for webhooks and functions during development.
