# VIBEVERSE Client Hunter — Free Runner

This public repository contains only the scheduled runner workflow. The bot source, configuration, filters, deduplication history, delivery history, and secrets stay in the private repository `kirill2211999/vibeverse-client-hunter`.

The workflow checks out the private repository into an ephemeral GitHub-hosted runner, runs its existing `monitor.py`, and writes only the monitor state files back to the private repository. It does not copy private source or state into this public repository.

## Required Actions secrets

Configure these under **Settings → Secrets and variables → Actions → New repository secret**:

- `PRIVATE_REPO_TOKEN`: fine-grained Personal Access Token with access only to `kirill2211999/vibeverse-client-hunter`, repository permission **Contents: Read and write**.
- `TELEGRAM_BOT_TOKEN`: the existing Telegram bot token.
- `TELEGRAM_CHAT_ID`: the existing destination chat ID.
- `TELEGRAM_ADMIN_ID`: the existing administrator ID.
- `TELEGRAM_WEBHOOK_MODE`: same value as in the private monitor workflow, if configured.
- `DELIVERY_WEBHOOK_SECRET`: same secret configured on the Cloudflare Worker as `DELIVERY_WEBHOOK_SECRET` (or its existing `WEBHOOK_SECRET` fallback).

Do not put any token, private configuration, history JSON, or other private data in this public repository or in issues.

## Schedule

Runs every five minutes. Standard GitHub-hosted runners for public repositories are free. Scheduled runs can be delayed by GitHub during high load. The manual workflow starts in safe dry-run mode by default.

No scheduled run sends a test notification. No pull-request workflow is configured.
