# bull-webhook

A webhook receiver that immediately queues incoming events using Bull and processes them in a background worker backed by Redis.

## Why this pattern

Webhook senders (GitHub, Stripe, etc.) expect a fast HTTP response — typically within a few seconds. If your processing logic is slow or unreliable, you risk timeouts and duplicate event delivery. This pattern solves that by decoupling receipt from processing: the Express server acknowledges the webhook instantly and pushes the work onto a Bull queue; a separate worker process pulls jobs off the queue and handles them at its own pace.

## Tech Stack

Node.js · Express · Bull · Redis · ioredis · dotenv

## How It Works

```
Webhook sender
  → POST /webhook/github
      → Express server acknowledges (200 OK)
          → webhookQueue.add({ event, payload })
              → Bull persists job in Redis
                  → Worker process picks up job
                      → webhookJob processor handles it
```

The server and worker run as separate processes. This means the worker can crash and restart without dropping queued jobs — Bull persists everything in Redis.

## Getting Started

### Prerequisites

Node.js 18+ · Redis running locally or via a hosted URL

### Setup

```bash
cd bull-webhook
cp .env.example .env   # set your REDIS_URL
npm install
```

### Run

```bash
# Terminal 1 — HTTP server (receives webhooks)
npm run start

# Terminal 2 — Worker (processes queued jobs)
npm run worker
```

Server listens on `http://localhost:3000` (or `PORT` from env).

### Test with curl

```bash
curl -X POST http://localhost:3000/webhook/github \
  -H "Content-Type: application/json" \
  -H "x-github-event: push" \
  -d '{"repository":{"full_name":"arcadia-man/test"},"pusher":{"name":"pritam"},"head_commit":{"message":"test commit"}}'
```

## Project Structure

```
bull-webhook/
├── index.js          # Express server — receives webhooks, adds to queue
├── processor.js      # Starts the Bull worker
├── queue/
│   └── WebhookQueue.js   # Bull queue initialisation
├── jobs/
│   └── webhookJob.js     # Job handler — processes each webhook event
├── .env.example
└── package.json
```

## Design Decisions and Trade-offs

**Separate server and worker processes** — the server and worker are intentionally split. In production you would run multiple worker processes for throughput, or deploy the worker as a separate service entirely.

**Bull over raw Redis** — Bull handles retries, delays, job priorities, and concurrency out of the box. The trade-off is a dependency on a specific Redis schema; if you need portability across brokers, an abstraction layer would help.

**No job result persistence** — jobs are removed from Redis after completion. If you need a job history or audit trail, configure Bull's `removeOnComplete: false` and query the completed queue.

## Roadmap

- Retry on failure with configurable backoff
- Dead letter queue for permanently failed jobs
- Job result storage and status endpoint
