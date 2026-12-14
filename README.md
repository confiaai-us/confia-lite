# CONFIA Lite

**A private AI that runs entirely on your own Mac.**

CONFIA Lite chats, searches your documents, takes dictation, summarises meetings, translates, tracks tasks, generates images and edits code — without sending anything to anyone.

No account. No cloud. No telemetry. **After setup, nothing leaves your machine.**

---

## This is a developer preview

Version 7.2.0 is a beta for technical users. Installing it means a terminal, two dependencies and a model download — about 20 to 30 minutes. There's no double-click installer yet; that comes later.

If that's fine with you, you're who this release is for, and your bug reports are worth a great deal.

**[Install guide](INSTALL.md)** · **[Download](../../releases)** · **[Report a bug](../../issues/new/choose)**

---

## What it does

**Chat** — Conversations with a local language model. Answers appear as they're written rather than after a silent wait.

**Knowledge Vault** — Upload PDFs, Word, Excel, PowerPoint and text files, then ask questions about them in plain language. CONFIA cites which document it used.

**Voice dictation** — Speak, get text, export it. Add your own vocabulary so names and technical terms come out right.

**Meeting summaries** — Record or upload a meeting, get the full transcript and a summary covering all of it. Supply an attendee list and the names are transcribed correctly.

**Translator** — Between languages, offline.

**Tasks** — A list CONFIA reads and updates by conversation.

**Image generation** — Local image generation from a text description. Needs an optional download; CONFIA tells you what and how big.

**Coding agent** — An offline assistant that reads and edits files in a folder you choose. Describe a change, review the diff, approve it. Your code never leaves the machine, which is more than any cloud coding assistant can say. Needs a 9 GB coding model — we tested smaller ones and they couldn't do the job.

---

## What it does not do

Being clear up front saves everyone time.

- **No scanned documents.** A PDF that's a photograph of a page produces no text. Real-text PDFs are fine.
- **No weather, no web search, no news.** It has no internet access by design, so it can't know anything that isn't on your machine.
- **Single user.** One account per installation. Messaging other people needs CONFIA Pro.
- **No sync, no backup to anywhere.** Your data lives in one folder on one computer. If that disk dies, it's gone. Back it up yourself.
- **macOS on Apple Silicon only.** Intel Macs are untested. Windows and Linux are not supported.
- **Not encrypted at rest.** Your documents and database are stored unencrypted in CONFIA's folder. Use FileVault — macOS does disk encryption better than we would.

---

## The offline claim, precisely

CONFIA Lite makes **no outbound network connection** once it's installed.

That isn't a promise, it's a test. The source includes an automated check that starts the real backend, blocks every socket, DNS lookup and subprocess with a non-local address, and fails if anything tries. It runs against the release archive itself — not a development build — and passes with zero attempts, including a full streamed chat exchange.

CONFIA also shows a **Local** indicator in its top bar. It isn't a label; it's a live check. In Lite it should always read Local, because nothing in the app ever reaches out. If it ever said otherwise, something happened that shouldn't have.

Two honest caveats:

- **Setup uses the internet** — downloading CONFIA, Homebrew, Ollama and the model. After that you can turn your wifi off and everything above still works.
- **Optional extras are downloaded by you**, with a command CONFIA shows you. Your terminal does the downloading; CONFIA never makes the connection itself.

---

## Requirements

- macOS 14 or later, Apple Silicon
- About 25 GB free disk space
- 16 GB RAM recommended; 8 GB works
- [Homebrew](https://brew.sh) and [Ollama](https://ollama.com)

A standard, non-administrator account is fine.

**Download sizes:** the archive is about 430 MB. Setup then downloads a 5.4 GB language model. Optional extras are larger and clearly labelled before you commit to them.

---

## Install

See **[INSTALL.md](INSTALL.md)**. The short version:

```
shasum -a 256 -c confia-lite-7.2.0-*.tar.gz.sha256
tar -xzf confia-lite-7.2.0-*.tar.gz
cd confia-lite-7.2.0
./install_lite.sh
```

Then open **CONFIA Lite** from your Dock.

**To stop it:** Quit CONFIA in the menu under your name, or Quit from its Dock icon.

---

## Reporting a bug

[Open an issue](../../issues/new/choose). The template asks for your macOS version, what you did and what happened.

**Don't paste anything private into an issue.** CONFIA exists so your documents stay on your machine; a bug report is a public web page. Describe the problem rather than pasting the content.

**Known rough edges in this release:**

- Document search doesn't always find an answer that's in your file, particularly facts inside tables. We're working on it and it's the thing we most want reports about.
- Dictation gets unfamiliar names wrong unless you add them to the vocabulary list.
- The first response after launch is slow while the model loads.
- Your browser shows a certificate warning until you trust CONFIA's certificate. [The install guide explains why and how.](INSTALL.md)

---

## Licence

CONFIA Lite is **free for personal use.** Commercial use requires a licence — [confiaai.us](https://confiaai.us).

See [LICENSE.txt](LICENSE.txt) for the full agreement.

---

## About

CONFIA is built by one person, Dale R. Childress II, at CONFIA AI LLC in Colorado.

Pro, Medical and Tax editions are planned for 2027.

[confiaai.us](https://confiaai.us) · mail@confiaai.us
