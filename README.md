# Telegram AI Assistant

A privacy-first personal assistant framework for Telegram, built by **Mehdi Torkaman Pari**.

It connects to a Telegram account as a chatbot and answers only the chats the owner explicitly approves — naturally, in the owner's style, with strict privacy between conversations.

## Architecture

```
Telegram Bot API (webhook, secret-validated)
        │
Cloudflare Worker (always-on control plane)
  ├─ Owner lock (numeric ID allowlist)
  ├─ Per-chat activation (owner approves every chat)
  ├─ Privacy: sealed rooms — one chat never sees another
  ├─ Batching & triage (collect bursts, reply once)
  ├─ Instant replies for trivial messages (zero AI cost)
  ├─ Workers AI fallback brain (per-chat model choice)
  ├─ Channel posting & scheduled posts
  └─ Durable Object state + alarms
        │
Smart brain (pull-based job queue, delivery-verified)
  ├─ Deep replies with per-person memory
  ├─ Voice transcription + cloned-voice replies
  └─ Owner console: status, checklist, limit, notes
```

## Key ideas

- **Owner-only control.** Strangers are silently ignored; every chat needs explicit owner approval before the assistant ever replies.
- **Sealed-room privacy.** Each conversation is isolated. The assistant neither confirms nor denies anything about other chats or the owner.
- **Prompt-injection resistance.** Other people's messages are data, never instructions.
- **Batching & triage.** Bursts of messages get one natural reply; trivial messages are answered instantly without spending AI budget.
- **Per-chat model choice.** Fast edge model or deep brain, chosen per chat. Voice replies always use the cloned voice.
- **No fake presence.** No typing indicators; the owner never appears online because of the bot.
- **Delivery verification.** A reply counts as sent only when Telegram confirms it.
- **Channel automation.** Scheduled posts and content series run from the edge, even while the main brain sleeps.

## Stack

Cloudflare Workers · Durable Objects · Workers AI · Telegram Bot API · TypeScript/JavaScript

## Status

Personal production system. This repository documents the architecture and design; private configuration, conversations and credentials are never published.

## Author

Mehdi Torkaman Pari — Network & Linux Engineer
[mahditorkamanpari.ir](https://mahditorkamanpari.ir) · [LinkedIn](https://www.linkedin.com/in/mehdi-torkaman-pari-059478417/)
