# PIMP — Platform Interaction & Media Processor

**PIMP your stream, not your wallet.**

A planned, local-first, self-hosted broadcast alert and overlay engine. Own your alerts, animations, audio, and text-to-speech instead of relying on a hosted alert box. Built for streamers who want reliability, privacy, and control, not another subscription.

> **Status: Planning only.** Active implementation is deferred until Reach Around and SIMP are ready. No releases or installation instructions exist yet.

## Goals

- Persistent, observable alert delivery with deduplication, expiry, and intentional replay.
- Twitch first, then YouTube and Kick as API access permits.
- Synchronized OBS horizontal and vertical overlays with a single authoritative audio output.
- Local TTS via Kokoro or a compatible provider, with optional cloud providers explicitly opt-in.
- Original, lightweight default animations, replaceable media, and a portable theme pack format.
- Local-first Docker/Podman deployment, with a web administration dashboard.
- Audio normalization and configurable gains without taking over microphone processing or hardware mixing.

PIMP is standalone. Stream Daemon handles stream announcements, SIMP handles social interactions, Reach Around handles creator presence and analytics, and Hypeman Social may provide reusable platform clients where appropriate. No sibling project is required to run PIMP.

## Planning documents

- [Architecture](ARCHITECTURE.md)
- [Roadmap](ROADMAP.md)
- [Issue backlog](https://github.com/ChiefGyk3D/PIMP/issues)

## License and assets

Apache License 2.0 for project code. Third-party dependencies and media retain their individual licenses. Default assets must be original or explicitly redistributable; community packs declare asset provenance and licenses. Personal logos, stingers, emotes, and private themes are maintained separately, not committed here.

Community always comes first.
