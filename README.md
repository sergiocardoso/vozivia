<div align="center">
  <img src="assets/vozivia-icon.svg" width="116" alt="Vozivia logo">

# Vozivia

**Conversations fade. Knowledge remains.**

Private AI Conversation Intelligence · by Flokin

[Português (Brasil)](README.pt-BR.md) · [Releases](https://github.com/sergiocardoso/vozivia/releases) · [Website](https://sergiocardoso.dev)

</div>

> **Pre-release development.** The first public installer is not available yet. Distribution is pending packaging, licensing and security validation.

## From conversation to memory. From memory to intelligence.

Vozivia is a local-first desktop application designed to turn meetings, sprint planning, technical discussions and brainstorming into persistent, searchable and reusable knowledge.

It captures audio, transcribes conversations locally and organizes information so that decisions, requirements, ideas and their supporting context can be recovered instead of disappearing when a meeting ends.

![Vozivia desktop overview with demonstration data](assets/overview-demo.png)

*Development preview with demonstration data; the final release interface may differ.*

## Beyond transcription

| Capability | Purpose |
| --- | --- |
| Audio capture | Record microphone and system audio as separate streams. |
| Local transcription | Convert recordings into searchable text using local speech recognition. |
| Conversation library | Retrieve conversations, excerpts and relevant information. |
| Knowledge graphs | Represent entities, decisions, tasks, relationships and supporting evidence. |
| Context exports | Export Markdown, Mermaid, JSON and compact context for reuse in AI workflows. |
| Optional integrations | Publish selected content to Notion or export to an Obsidian vault. |

Local AI analysis requires a configured model. Integrations are optional and some require network access. The first public build is still undergoing validation.

## The engineering vision

Vozivia applies four complementary disciplines:

- **AI Engineering** — audio processing, language models, semantic extraction and software pipelines.
- **Memory Engineering** — persistent, structured and retrievable memory.
- **Context Engineering** — organizing relevant information for people, language models and agent workflows.
- **Knowledge Engineering** — explicit semantic relationships and knowledge graphs.

**Product concept:** Capture → Transcription → Memory → Context → Agents

The last step describes the intended reuse of exported context by external agents, not a built-in autonomous agent runtime.

![Vozivia About page in English](assets/about-en-dark.png)

## A note from the creator

Throughout my career as a software engineer, I have noticed how much valuable knowledge disappears during everyday professional conversations. With the rise of language models and agentic systems, losing that context has become an engineering problem as well.

Vozivia is my attempt to build a knowledge architecture that preserves the reasoning behind decisions and makes it reusable.

> The intelligence of a system lies not only in the model it uses, but also in the engineering that supports its memory, knowledge and context.

**Sérgio Cardoso** · Senior Software Engineer  
AI & Agentic Engineering · Software Architecture

## Availability

The initial target is Ubuntu 24.04+ on x86-64. Windows and macOS are not currently supported. Installation instructions will be published with the first validated release.

- [Installation status](docs/INSTALLATION.md)
- [Privacy and data handling](PRIVACY.md)
- [Security reporting](SECURITY.md)
- [Changelog](CHANGELOG.md)

This repository is the public presentation and distribution channel. Application source code is maintained separately and is not open source. Third-party components retain their own licenses.

## Support

[Creator's website](https://sergiocardoso.dev) · [Buy Me a Coffee](https://buymeacoffee.com/sergiocardoso)

Designed and developed as a Flokin product.
