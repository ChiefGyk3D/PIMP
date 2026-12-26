# Proposed architecture

Status: design draft, not implemented. Decisions below are starting points and must be validated during development.

## Components and boundaries

```mermaid
flowchart TD
  A[Platform adapters and authenticated webhooks] --> B[Normalize and deduplicate]
  B --> C[(Durable SQLite event store)]
  C --> D[Rule engine and moderation]
  D --> E[Media library and TTS provider]
  E --> F[Playback dispatcher]
  F --> G[OBS horizontal visual overlay]
  F --> H[Vertical visual overlay]
  F --> I[Single authoritative audio client]
  I --> J[OBS / hardware mixer]
  K[Admin dashboard] --> C
  K --> F
```

Proposed backend: Python/FastAPI, SQLite with migrations and WAL where suitable, optional PostgreSQL only if justified. Browser overlays consume authenticated WebSocket or SSE updates with snapshots on reconnect. Native and container deployment are goals. Reuse Hypeman Social clients when their semantics and licensing are suitable; avoid mandatory sibling services.

## Events and playback

Canonical event envelope: schema version, provider, channel/account ID, event type, stable provider event ID, occurred/received timestamps, validated payload, and correlation ID. Store unique provider/channel/event identity before queueing. If a provider has no stable ID, define a documented bounded fingerprint strategy and test collision/retry behavior.

Separate event identity from playback identity. Persist transitions received, validated/rejected, queued, preparing, ready, playing, completed, failed, skipped, expired, and uncertain. Use atomic claims and bounded leases, retries with backoff, queue caps, expiry, dead-letter or review state, and idempotent acknowledgments. Manual replay creates a new playback ID. Exactly-once physical playback cannot be promised across crashes; ambiguous started playback must not auto-replay without a documented policy. Keep enough event history to diagnose delays and duplicates; minimize retention of viewer text.

All live visual overlays are audio-disabled. An elected, authorized audio client alone can play a playback ID; a lease and fencing token prevent concurrent players, and stale clients stop or refuse playback. Use synchronized start cues and independent reconnect handling. Test main OBS, vertical OBS/Aitum, scene switches, hidden sources, refresh, restarts, and reconnects. Provide a no-audio fallback if no audio client is available. Do not loop OBS monitor output back into captured audio; leave existing microphone processing and hardware ducking untouched.

## Media and theme packs

Versioned manifest defines IDs, display names, event mappings, media paths/types, duration, animation/typography/color settings, audio gain, TTS configuration, and author/license metadata. Support local files and ZIP imports; document safe import of optionally Git-hosted packs. Generic CSS/SVG animations (hearts, confetti, gift box, coin, raid) are preferred; support transparent WebM, MP4, GIF, PNG, and common audio formats. Keep default sounds original or redistributable. Validate size, MIME/signature, archive paths, nesting, and limits; prevent traversal, symlinks, arbitrary script execution, and external resource fetching by default. Provide preview, replace, reset, and versioned import/export. Separate public engine from private creator packs, logos, emotes, and stingers. No StreamElements vendor default assets are bundled; migrations only use assets the operator is entitled to use.

## TTS service

Provider interface: synthesize validated text with voice, speed, and output format to a bounded audio result. Kokoro-82M (Apache-2.0 weights, verify dependency and voice notices) is the first candidate. See https://github.com/hexgrad/kokoro and https://huggingface.co/onnx-community/Kokoro-82M-v1.0-ONNX . CPU-only ONNX/PyTorch service on a separate host or local container, with optional GPU acceleration. Use a warm model, bounded queue, timeout/circuit breaker, request IDs, health checks, and cached fixed phrases when appropriate; no indefinite viewer text cache. Cloud providers disabled unless explicitly enabled. Alternative Piper external service subject to GPL and voice license review; native OS fallback optional.

Starting benchmark budget: 2–4 vCPUs/threads, 4 GB RAM, no GPU passthrough. Run on an existing mostly-idle CPU host, including while concurrent GPU LLM workloads run. Measure cold/warm latency, time to first audio, real-time factor, p50/p95 latency, peak RSS, CPU contention, concurrency, and impact on LLM throughput. Target short typical alerts synthesized faster than playback duration, with graceful visual-only fallback if slow/unavailable. These are sizing hypotheses, not measured requirements.

Treat viewer text as untrusted data: no HTML/SSML, shell, tool calls, or arbitrary template evaluation. Apply length/rate caps, eligibility thresholds, moderation filters, optional local classifier, manual approve/skip/pause, and safe pronunciation rules. Normalize TTS and media independently; protect peak levels and avoid clipping. Never overwrite hardware microphone DSP or required ducking.

## Security and operations

Separate admin and read-only overlay scopes. Local/loopback binding by default; authenticated TLS/reverse proxy for LAN deployments. Use least privilege for OAuth scopes, verify signatures where supported, validate webhooks, handle refresh securely, redact tokens/PII, and exclude secrets from export. CSRF protection for state-changing routes, origin checks for sockets, rate limits, dependency scanning, reproducible pinned images, and safe backup/restore. No public exposure by default. Provide event trace, queue depth, deduplication count, playback uncertainty, TTS latency/failure metrics, and logs with retention controls. Avoid telemetry unless explicitly enabled.

## References

- https://github.com/hexgrad/kokoro
- https://huggingface.co/onnx-community/Kokoro-82M-v1.0-ONNX
- https://github.com/OHF-Voice/piper1-gpl
- https://support.streamelements.com/hc/en-us/articles/16789217829778-Setting-Up-Twitch-Alerts-with-StreamElements-Overlays

Platform capabilities and dependencies must be revalidated against current official docs when implementation begins.
