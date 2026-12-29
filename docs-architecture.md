# Architecture notes

- Webhook intake validates the Telegram secret header; non-owner direct commands are dropped.
- Activation flow: new chat → owner notification with approve/reject + access level + model choice.
- Privacy probes are counted; after repeated attempts that single message is ignored, the chat stays active.
- Important topics are flagged to an owner checklist with reminders.
- Scheduled channel posts use per-item dedupe keys and delivery-verified publishing.
- Free-tier guard: daily AI neuron budget with graceful queueing.
