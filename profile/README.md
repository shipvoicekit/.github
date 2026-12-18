# ShipVoice

The harness for voice AI agencies, built on LiveKit Agents.

Hi, I'm Mahimai. I build ShipVoice, and I research voice agents in the open.

## What is open

Everything you plug in is open source and MIT:

- **[shipvoice-plugins](https://github.com/shipvoicekit/shipvoice-plugins)**: 41 plugins: 35 speech, LLM and realtime providers, 3 memory, 2 knowledge and 1 noise cancellation. Each one is its own package, going up on PyPI now.
- **[shipvoice-sdk](https://pypi.org/project/shipvoice-sdk/)**: the contract a plugin fits, a fake host to test it on, and `check` and `new`.
- **[livekit-any-sfu](https://github.com/shipvoicekit/livekit-any-sfu)**: run a LiveKit agent on another SFU, such as Cloudflare Realtime.
- **More voice AI tools** from my lab under [mahimailabs](https://github.com/mahimailabs): latency and cold-start benchmarks, voice pricing data, SIPREC for LiveKit and more.

```python
from shipvoice_plugins.providers import deepgram
from shipvoice_plugins.memory import mem0
```

## What is paid

**ShipVoice Pro Core** is closed source. It's the part that turns plugins into a business: the console, agents per client, calls, campaigns, evals, deploys to your own servers.

No vendor is built into Core. Every STT, LLM, TTS, memory and knowledge vendor is a plugin you pick, and you can swap one without touching Core.

It's white-label: your brand on top, not ours.

[Get ShipVoice Pro](https://shipvoice.dev) · [Docs](https://docs.shipvoice.dev)

## How it fits together

![The 7 parts of a ShipVoice Pro install](https://raw.githubusercontent.com/shipvoicekit/.github/main/profile/shipvoice-pro-7-parts.png)

The Control Plane, Console, Voice Worker and ShipVoice AI are the paid, closed part. Postgres, storage and cache are standard infrastructure on your own servers. The open plugins run inside the Voice Worker. You bring your own LiveKit, Cloud or self-hosted.

## Why it's built this way

I'm an independent researcher working on voice agent harnesses and applied voice AI.

Pro sales pay for that research. The research comes back here as open plugins, tools and write-ups.

If you use the open parts and want more of them, you can [sponsor me on GitHub](https://github.com/sponsors/mahimairaja).

Questions: mahimai@shipvoice.dev
