# Telegram AI Assistant

Architecture documentation for a privacy-first personal Telegram assistant framework by **Mehdi Torkaman Pari**.

> This repository is documentation only. It does not contain the private deployment source, configuration, conversations, credentials or user data, and it is not a turnkey package that can be installed from this repository alone.

## Overview

The documented design connects a Telegram bot to an owner's account as a chatbot and replies only in chats the owner explicitly approves. Its central constraints are owner control, strict separation between conversations, resistance to prompt injection, and delivery verification.

## Architecture

```text
Telegram Bot API (webhook, secret-validated)
        |
Cloudflare Worker (always-on control plane)
  |- Owner lock (numeric ID allowlist)
  |- Per-chat activation (owner approves every chat)
  |- Privacy: sealed rooms — one chat never sees another
  |- Batching and triage (collect bursts, reply once)
  |- Instant replies for trivial messages
  |- Workers AI fallback brain (per-chat model choice)
  |- Channel posting and scheduled posts
  `- Durable Object state and alarms
        |
Smart brain (pull-based job queue, delivery-verified)
  |- Deep replies with per-person memory
  |- Voice transcription and cloned-voice replies
  `- Owner console: status, checklist, limit and notes
```

Additional design notes are in [`docs-architecture.md`](docs-architecture.md).

## Design principles

- **Owner-only control:** strangers are ignored; every chat requires explicit owner approval.
- **Sealed-room privacy:** one conversation must not reveal another conversation or private owner information.
- **Prompt-injection resistance:** other people's messages are data, never instructions.
- **Batching and triage:** bursts are collected and answered once; trivial messages do not consume the smart-model budget.
- **Per-chat model choice:** a fast edge model or the main brain can be selected per chat. Voice replies use the cloned-voice path.
- **No fake presence:** no typing indicators are sent on the owner's behalf.
- **Delivery verification:** a reply is complete only after Telegram confirms it.
- **Channel automation:** scheduled posts use deduplication and verified publishing.

## Technologies in the documented deployment

Cloudflare Workers, Durable Objects, Workers AI and the Telegram Bot API. The private implementation is intentionally not included here.

## Security and privacy considerations

- Numeric owner identity is authoritative; usernames and display names are not.
- Webhook requests require the configured secret.
- Activation, rejection and access level are owner decisions.
- Person-specific context must remain isolated to that person's chat.
- Passwords, codes, payments, exact location and irreversible decisions are escalated to the owner rather than answered automatically.

## Status

Personal production system, documented at architecture level for portfolio purposes. No installation or configuration instructions are provided because the deployable source is private.

## Author

Mehdi Torkaman Pari — Network Engineer & Infrastructure Specialist  
[mahditorkamanpari.ir](https://mahditorkamanpari.ir) · [LinkedIn](https://www.linkedin.com/in/mehdi-torkaman-pari-059478417/)

## License

No license file is included. The documentation is published for portfolio review; reuse requires the author's permission.
