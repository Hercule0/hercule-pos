# Hercule POS Cloud AI Gateway

The production endpoint is:

`POST /public/api/ai_chat.php`

The desktop app sends only the license identity, HWID, and the user's question for intent routing. Store database contents remain local to the desktop application.

## Azure App Service environment variables

Set these in **Azure Portal → App Service → Configuration / Environment variables**. Never commit real secrets to GitHub.

Required provider credentials:

- `GEMINI_API_KEY`
- `GROQ_API_KEY`
- `CLOUDFLARE_AI_TOKEN`
- `CLOUDFLARE_ACCOUNT_ID`

Default provider order:

`HERCULE_AI_PROVIDER_ORDER=gemini,groq,cloudflare`

Default models:

- `GEMINI_MODEL=gemini-2.5-flash-lite`
- `GROQ_MODEL=openai/gpt-oss-20b`
- `CLOUDFLARE_AI_MODEL=@cf/meta/llama-3.1-8b-instruct-fast`

Rate-limit defaults:

- `HERCULE_AI_PER_LICENSE_RPM=12`
- `HERCULE_AI_GLOBAL_RPM=30`
- `HERCULE_AI_IP_RPM=60`
- `HERCULE_AI_429_COOLDOWN_SEC=45`
- `HERCULE_AI_FAILURE_COOLDOWN_SEC=20`

## Security properties

- Provider API keys never reach Electron clients.
- The endpoint requires an active Hercule license and activated HWID.
- Blocked devices are rejected.
- Intent names are allow-listed by `public/api/intent_catalog.json`.
- Provider output cannot create arbitrary SQL or arbitrary actions.
- Per-IP, per-license, and global throttles protect free provider quotas.
- Provider failures trigger a short circuit-breaker cooldown and automatic fallback to the next configured provider.

## Expected request

```json
{
  "license_key": "XXXX-XXXX-XXXX-XXXX-XXXX",
  "hwid": "device-hwid",
  "question": "شكد المبيعات اليوم؟"
}
```

Successful routing response:

```json
{
  "ok": true,
  "provider": "gemini",
  "route": {
    "intent": "sales_summary",
    "entity_type": "none",
    "entity_query": ""
  }
}
```

The endpoint is a routing service, not a database execution service. The desktop application remains responsible for executing the approved local report handler and enforcing its own user permissions.

## Server-07 quota deployment

Drain old workers before replacing the gateway and quota manager together. Use one persistent private HERCULE_AI_QUOTA_DIR outside the web root on a filesystem supporting flock and atomic rename. Independent replicas with separate volumes do not share limits. Preserve existing daily JSON files. On AI_QUOTA_STORAGE_UNAVAILABLE (503), inspect storage permissions, disk space and the ledger, then restore a verified copy if damaged. Do not delete the ledger to clear the error.

Concurrent identical license/mode/prompt requests receive 429 AI_REQUEST_IN_PROGRESS. Retry after the indicated delay. Completed responses are reused only while cached. Cache eviction, disabled caching, process death before cache publication and retries after expiry can incur a new charge. This is not durable request-ID deduplication. Test with php tests/ai_gateway_security_test.php before rollout.

## Server-08 retry contract

Deploy both PHP files together before desktop rollout. Run php -l on both and php tests/ai_gateway_security_test.php. Verify persistent storage, locking and atomic replacement before enabling traffic. Keep current and previous UTC ledgers including receipts across restarts and rollback. Never run mixed writers. Verify X-Hercule-AI-Receipts: 1 reaches the desktop.

Optional request_id is 32 lowercase hex characters per logical call. Paid reservations store a hash scoped by license and device plus a mode/prompt digest in the same atomic write. A settled failure releases the receipt with its refund. While today's or yesterday's receipt exists, matching cached replay is free, changed content or a missing answer yields 409 without another upstream call. No raw prompts or answers are added to receipts. A crash may leave a charged reservation without an answer. Do not retry 409 with a new ID automatically. An initial free cache hit does not create a paid reservation. No replay guarantee for legacy clients, restored older ledgers, or fresh calls after a desktop restart.
