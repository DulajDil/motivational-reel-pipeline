# Motivational Reel Pipeline

A serverless AWS pipeline that creates short motivational videos and posts them to Instagram and Facebook automatically. It writes the quote, draws the illustration, renders the video, waits for a good posting time, then publishes.

[![CI](https://github.com/DulajDil/motivational-reel-pipeline/actions/workflows/ci.yml/badge.svg)](https://github.com/DulajDil/motivational-reel-pipeline/actions/workflows/ci.yml)

> **Status:** works end to end locally, with 133 passing tests. Not deployed yet, and posting to Meta hasn't been tried with a live account.

**Built with:** TypeScript · AWS CDK · Step Functions · Lambda · DynamoDB · S3 · FFmpeg · Amazon Bedrock · OpenAI · Meta Graph API

---

## How it works

```mermaid
flowchart LR
    A[Daily schedule] --> B[Write quote<br/>+ draw image]
    B --> C[Check image]
    C --> D[Render video<br/>FFmpeg]
    D --> E{Posting time?}
    E -- not yet --> F[Wait] --> G
    E -- yes --> G[Post to Instagram<br/>and Facebook]
```

1. **Create:** an AI model writes the quote and caption, and another draws a pencil-sketch illustration.
2. **Check:** the image is checked automatically and redrawn if it isn't good enough.
3. **Render:** FFmpeg turns it into a 1080×1920 video with the quote written on top.
4. **Schedule:** if it's outside a posting window, the job waits, at no cost, until the window opens.
5. **Publish:** it posts to Instagram and Facebook at the same time. If one fails, the other still goes out.

---

## What makes it reliable

- **No double posts.** Every job and every upload has a unique key, so a repeated trigger never posts the same video twice.
- **Safe by default.** A fresh install can't post anything. It runs a dry run and saves the requests it *would* have sent. Four separate settings must all be switched on to go live.
- **Clean text.** The AI only draws the picture. The quote is added by FFmpeg, so the spelling is always correct.
- **Cost limit.** It stops starting new jobs when a daily or monthly budget is reached.
- **Retries done properly.** Temporary errors are retried with back-off; permanent errors are recorded instead of looping.

More detail: [architecture](docs/architecture.md) · [design decisions](docs/decisions.md) · [data model](docs/data-model.md)

---

## Run it locally

No AWS account or API keys needed. Requires Node.js 20+.

```bash
git clone https://github.com/DulajDil/motivational-reel-pipeline.git
cd motivational-reel-pipeline
npm install
npm run fonts:fetch     # download the handwriting font

npm run render:local    # render one sample video
npm run dry-run         # run a full job with mock AI, no posting
npm test                # run all tests
```

The output is saved in `.local/`. The dry run also writes `meta-payloads.json`, which shows exactly what would have been sent to Instagram and Facebook.

To deploy to AWS, follow [`docs/TODO.md`](docs/TODO.md).

---

## Project layout

```
infra/       AWS CDK stacks
services/    pipeline code: shared helpers, AI and Meta providers, step handlers
renderer/    FFmpeg video rendering
tests/       unit, contract and integration tests
docs/        architecture, decisions, operations and setup guides
```

---

Built by [Dulaj Appuhamy](https://www.linkedin.com/in/dulajappuhamy/). The code is public to read, but no open-source licence is granted.
