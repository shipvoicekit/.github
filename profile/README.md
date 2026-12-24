<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/shipvoicekit/shipvoice/main/docs/assets/lockup-dark.svg">
    <img src="https://raw.githubusercontent.com/shipvoicekit/shipvoice/main/docs/assets/lockup-light.svg" alt="ShipVoice" width="360">
  </picture>
</p>

<h3 align="center">The hard parts of voice agents. Solved, and free.</h3>

<p align="center">
  <a href="https://pypi.org/project/shipvoice/"><img src="https://img.shields.io/pypi/v/shipvoice?style=flat-square&labelColor=0d1117&color=79c0ff&label=shipvoice" alt="shipvoice on PyPI"></a>
  <a href="https://github.com/shipvoicekit/shipvoice/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-f2cc60?style=flat-square&labelColor=0d1117" alt="MIT license"></a>
</p>

Hi, I'm Mahimai. Every team building a voice agent rebuilds the same pieces around the model. I build
them once, in the open, so you can skip to the part that's yours.

**[shipvoice](https://github.com/shipvoicekit/shipvoice)** is one Python package for
[LiveKit](https://docs.livekit.io/agents/) voice agents. Keep your agent and add only the part you need:

```sh
pip install "shipvoice[mem0]"
```

| Your agent needs to | Use |
| --- | --- |
| Hear the caller, not the TV | [Voice isolation](https://github.com/shipvoicekit/shipvoice#voice-isolation) |
| Talk differently to each caller | [Registers](https://docs.shipvoice.dev/registers) |
| Run on Cloudflare or Daily | [Any SFU](https://github.com/shipvoicekit/shipvoice#any-sfu) |
| Remember callers between calls | [Mem0](https://docs.shipvoice.dev/memory/mem0), [Zep](https://docs.shipvoice.dev/memory/zep) |
| Answer from your documents | [Notion](https://docs.shipvoice.dev/knowledge/notion), [Google Drive](https://docs.shipvoice.dev/knowledge/google-drive) |
| Book, text, email, update a CRM | [Plugins](https://github.com/shipvoicekit/shipvoice#plugins) |

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/shipvoicekit/shipvoice/main/docs/assets/overview-dark.png">
    <img src="https://raw.githubusercontent.com/shipvoicekit/shipvoice/main/docs/assets/overview-light.png" alt="The caller reaches a LiveKit agent over LiveKit or Any SFU. ShipVoice adds registers, memory, knowledge, vector databases and plugins around it." width="100%">
  </picture>
</p>

[Read the docs](https://docs.shipvoice.dev) · [Find something to build](https://docs.shipvoice.dev/ideas) · [Write a plugin](https://docs.shipvoice.dev/build-your-own-plugin)

## ShipVoice Pro

Want it all finished? [ShipVoice Pro](https://shipvoice.dev/pro/) is the voice agent platform you host
yourself, for your own business or for your clients. It adds a console, client logins, campaigns and
billing, under your brand and on your own accounts. It's paid and closed source, and it's built on the
free package.

Pro pays for the open work. You can also [sponsor it on GitHub](https://github.com/sponsors/mahimairaja).

## Say hello

Ask on [Discord](https://discord.gg/wyGxC4mJnp), show me what you built on [X](https://x.com/mahimaica),
or write to mahimai@shipvoice.dev.
