# Local Meeting Assistant Prototype

**December 2026 · Applied AI / local application**

A Windows-oriented prototype for reviewing meeting transcripts and producing AI-assisted response notes in a local browser dashboard.

- Designed explicit meeting selection, incremental transcript updates and periodic polling.
- Separated a synthetic demo mode from connected transcript and AI services.
- Included opt-in consent gating, rate-limited analysis, local access controls and in-memory session state.
- Wrote smoke tests for synthetic transcript handling, incremental changes, start/stop behavior and unauthorized API access.

The package documents an intended Tactiq OAuth and OpenAI API integration. Actual account authentication, production transcript latency and real-world service compatibility are not established by the included demo tests.

Confidential meeting materials, transcripts, account identifiers, credentials, and the original operational implementation are excluded from this public case study. [Meeting Copilot demo](https://github.com/Siyul-sta/meeting-copilot-demo) is a runnable anonymized adaptation with simulated transcripts and advice; live external integrations are disabled.

**Skills:** Python, HTTP APIs, OAuth integration design, LLM workflow orchestration, automated testing.
