# VIBEVERSE Client Hunter — Free Runner

This public repository contains only the runner workflow. The bot source, configuration, filters, deduplication history, delivery history, and secrets stay in the private repository `kirill2211999/vibeverse-client-hunter`.

The runner obtains the private source through an authenticated endpoint on the Cloudflare Worker. The Worker uses its existing GitHub credential to retrieve the source archive and to commit only these allowlisted state files back to the private repository:

- `seen.json`
- `bot_state.json`
- `lead_fingerprints.json`
- `source_fetch_state.json`

No private source, configuration, or history is copied into this public repository. The runner does not need a GitHub PAT for the private repository.

## Required Actions secrets

Configure these under **Settings → Secrets and variables → Actions**:

- `TELEGRAM_BOT_TOKEN`: the existing Telegram bot token.
- `TELEGRAM_CHAT_ID`: the existing destination chat ID.
- `TELEGRAM_ADMIN_ID`: the existing administrator ID.
- `TELEGRAM_WEBHOOK_MODE`: same value as in the private monitor workflow, if configured.
- `DELIVERY_WEBHOOK_SECRET` or `WEBHOOK_SECRET` is preferred. As a last-resort fallback, the workflow can use the existing `TELEGRAM_BOT_TOKEN`; the Worker accepts the same fallback for Runner-only routes.

Do not put any token, private configuration, history JSON, or other private data in this public repository or in issues.

## Schedule and safety

The five-minute schedule is paused until the authenticated Worker relay is deployed and verified. The manual workflow starts in safe dry-run mode by default. Scheduled live runs will be enabled after the relay passes its source-fetch and state-save checks.

No test notification is sent by the workflow.
