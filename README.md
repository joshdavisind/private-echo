# Private Echo

A lightweight framework for processing ambient audio moments.

## Overview

Private Echo provides a simple pipeline for capturing, tagging, and routing real-time conversation snippets via webhooks. Built for wearable-first workflows where ambient audio needs intelligent filtering and routing.

## Features

- **Moment Capture** — Hook into audio moment events from supported devices
- **Tagging & Classification** — Automatic topic detection and priority scoring
- **Webhook Routing** — Route tagged moments to downstream services
- **Privacy-First** — All processing happens locally; raw audio never leaves the device

## Quick Start

```bash
npm install private-echo
```

```javascript
import { EchoListener } from 'private-echo';

const echo = new EchoListener({
  webhookUrl: process.env.ECHO_WEBHOOK_URL,
  filters: ['action-items', 'decisions', 'starred'],
});

echo.on('moment', (moment) => {
  console.log(`Captured: ${moment.summary}`);
});

echo.start();
```

## Configuration

| Variable | Description | Default |
|----------|-------------|---------|
| `ECHO_WEBHOOK_URL` | Downstream webhook endpoint | — |
| `ECHO_FILTERS` | Comma-separated moment types | `all` |
| `ECHO_MIN_SCORE` | Minimum relevance score (0-100) | `40` |
| `ECHO_PRIVACY_MODE` | Strip PII before routing | `true` |

## Architecture

```
Device → Moment Stream → Filter Pipeline → Webhook Router → Downstream
```

## Roadmap

- [ ] Starred moment webhooks (priority capture)
- [ ] Multi-device sync
- [ ] Conversation threading
- [ ] Custom filter plugins

## License

MIT
