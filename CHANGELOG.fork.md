# Chatwoot Fork — Changelog

## custom/human-agent-facebook (2026-02-27)

### Changed
- **`app/services/facebook/send_on_facebook_service.rb`**
  - Added `merge_human_agent_tag` method that overrides `ACCOUNT_UPDATE` with `HUMAN_AGENT` tag
  - Added `human_agent_tag_enabled?` method that checks `ENABLE_MESSENGER_CHANNEL_HUMAN_AGENT` env var
  - Modified `fb_text_message_params` to use `merge_human_agent_tag`
  - Modified `fb_attachment_message_params` to use `merge_human_agent_tag`

### Why
- Meta is deprecating `ACCOUNT_UPDATE` tag (Feb 2026)
- `HUMAN_AGENT` tag allows sending messages up to **7 days** after last user interaction (vs 24h standard)
- Required for the Chatwoot Broadcaster to send broadcasts to 40k+ leads

### How to Enable
1. Set environment variable: `ENABLE_MESSENGER_CHANNEL_HUMAN_AGENT=true`
2. Or toggle in Super Admin at `/super_admin`
3. Rebuild and deploy the Chatwoot container

### Backward Compatible
- When `ENABLE_MESSENGER_CHANNEL_HUMAN_AGENT` is not set or `false`, the original `ACCOUNT_UPDATE` behavior is preserved
- No database migrations required
- No other files modified
