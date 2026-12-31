# Real-Time Chat Moderation Console (Chat Guard v0.4)

**December 2026 · Software engineering / applied AI**

A local, browser-based operator console for event chat moderation. The prototype combines deterministic message rules with an optional offline LLM classification layer. Human operators review candidates; warnings are not sent automatically.

## Engineering
- Python HTTP service, SQLite state, browser console and a Zoom Meeting SDK integration module.
- Bounded queues and caches, message deduplication, batching and timeouts.
- Resource-aware fallback to rule-only processing when AI or resource telemetry fails; recovery after stability checks.
- Separate demo and live environments, authentication, operator roles, and retained audit history.
- Synthetic load experiments, regression tests and Python heap churn experiments.

## Documented validation
| Test | Recorded outcome |
|---|---|
| Completed 120-second synthetic HTTP test | 1,932 chat requests, 1,800 polling requests, zero HTTP errors; chat p95 27 ms |
| Rule-based detection in the same test | 194 expected / 194 detected |
| AI application in the same test | 1,512 / 1,932 (78.26%), simulated inference |
| Separate rule-only churn | 100,000 synthetic messages; bounded Python heap after warm-up |
| Separate cache churn | 15,360 synthetic messages; post-warm-up retained Python heap growth 0.003 MiB |

A 61-minute test was started, but only its 210-second intermediate evidence is available; its completion, sustained memory behavior and final metrics are **unverified**. None of these trials establishes live Zoom performance, GPU/LLM quality, or streaming impact.

## Public scope
This portfolio case study summarizes the v0.4 package and recorded synthetic tests. Live configuration, operational detection rules, proprietary SDK assets, participant data, event-specific details and original live implementation are not redistributed. A runnable, anonymized local adaptation is available in [Chat Guard demo](https://github.com/Siyul-sta/chat-guard-demo). The public CLI does not support live meetings.

**Skills:** Python, SQLite, asynchronous processing, LLM integration, software testing, reliability engineering, performance analysis.
