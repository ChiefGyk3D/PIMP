# Roadmap

**Deferred:** Finish Reach Around and SIMP first. This is a quality-of-life project, not a blocker for those direct cost-saving projects. No due dates, implementation work, or infrastructure changes are authorized by this plan.

## Phase 0 — Discovery and design
- Validate Twitch/YouTube/Kick API access and event semantics; investigate Streamer.bot as optional bridge.
- Decide event storage, playback lease protocol, and core API contracts.
- Benchmark CPU-only Kokoro on an existing host; choose provider contract and license/compliance strategy.

## Phase 1 — Reliable local MVP
- Project skeleton, migrations, deployment, and CI.
- Durable normalized event ingestion, queue, deduplication, recovery, and history.
- Twitch adapter, synthetic test events, configurable alert rules, and playback controls.
- OBS main and vertical visual renderers with exactly one audio destination.
- Local Kokoro TTS provider, moderation, and gain controls.
- Original generic alert assets and safe replaceable theme packs.
- Local admin dashboard, security baseline, logs, and backups.

**Exit criteria:** demonstrate intentional replay, no duplicate audio with multiple visual overlays, recovery after process/OBS restart, graceful TTS outage, and secure import/export. Test alongside existing alert system in an isolated OBS scene; no cutover until verified.

## Phase 2 — StreamElements replacement
- YouTube/Kick event adapters where supported; optional tip provider adapters.
- Visual theme editor, event-specific variations, and previews.
- Optional OBS WebSocket, Stream Deck, and Streamer.bot integrations.
- Goals, counters, event feed, and chat overlay.
- Authorized personal media migration and private pack support.

## Phase 3 — Production and community
- Multi-PC authenticated deployments, observability, and chaos/recovery testing.
- Additional integrations based on documented demand and API permission.
- Community theme pack documentation, accessibility, and contribution guidelines.
- Evaluate optional PostgreSQL for actual multi-instance needs.

## Non-goals for MVP
Payment processing, cloud hosting as a requirement, duplicating proprietary media, replacing OBS/RØDECaster microphone processing, AI-generated music requirements, and comprehensive chat moderation.

All work is tracked in [GitHub Issues](https://github.com/ChiefGyk3D/PIMP/issues). Priorities are provisional and may change when development resumes.
