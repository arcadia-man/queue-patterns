# queue-patterns

A collection of queue-based processing patterns — each implemented as a self-contained example with its own setup, README, and runnable code.

The goal is to show how the same problem (decoupling work from the HTTP request cycle) is solved with different queue backends. Each pattern folder is independent.

## Patterns

| Pattern | Folder | Queue backend | Status |
|---|---|---|---|
| Webhook processing with Bull | `bull-webhook/` | Bull + Redis | Done |
| Kafka-based async processing | `kafka-consumer/` | Kafka | Planned |
| AWS SQS worker | `sqs-worker/` | AWS SQS | Planned |

## Why queues?

When an external service sends a webhook, you need to respond fast — ideally within 200ms — to avoid timeouts and duplicate deliveries. But the actual work (calling APIs, writing to a database, sending emails) can take seconds. A queue lets you acknowledge the event immediately and process it in a background worker at your own pace. The same pattern applies anywhere you have bursty workloads, slow downstream dependencies, or work that can be retried on failure.

## Adding a new pattern

Each pattern lives in its own folder with:

```
<pattern-name>/
├── index.js          # Entry point (server or producer)
├── processor.js      # Worker / consumer
├── queue/            # Queue setup
├── jobs/             # Job handlers
├── .env.example      # Required environment variables
├── .gitignore
├── package.json
└── README.md         # How it works, setup, design notes
```

## License

MIT
