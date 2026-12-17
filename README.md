<div align="center">

# Stevanta

**AI agent teams for incidents and engineering work — on your own servers.**

[Latest release](#latest-release) · [Release list](releases.json) · [Update check](#update-check) · [Privacy](#privacy)

</div>

---

Stevanta gives each department its own team of AI agents. When an alert fires or a task arrives, the team
collects the evidence — logs, traces, metrics and the code that changed — weighs the likely causes and writes a
short report with the cause cited from the evidence. People stay in charge: they approve, correct and teach the
team with a verdict.

| | |
|---|---|
| **Runs where your data lives** | One Docker command on your server. Your code, logs and alerts never leave it. |
| **Your models** | Cloud models with your own key, or local models through Ollama. |
| **Teams per department** | Incidents, development tasks, triage — each with its own board, memory and budget. |
| **Evidence first** | Every answer cites what it is based on; a reviewer step checks it before you see it. |
| **Measured** | Each team version is compared with the one in use before it goes live. |

## Latest release

The newest version, its date and what changed are in [`releases.json`](releases.json). Each install shows the same
list on its **Settings → System** page, with the command to upgrade.

## Update check

This repository holds only the public list of releases. It has no product code.

An install can check it once a day. The check is **off by default**; an administrator turns it on with:

```
AIOPS_RELEASES_URL=https://raw.githubusercontent.com/stevanta-ai/releases/main/releases.json
```

## Privacy

The update check is one plain `GET` over HTTPS: no cookie, no install identifier, no version, nothing about your
data. The server that hosts this file sees only the IP address of the server that asks.

## Format

```json
{
  "schema": 1,
  "releases": [
    { "version": "0.1.9", "date": "2026-12-18", "summary": "…", "notes": ["…"], "needs_step": false }
  ]
}
```

Newest first. `needs_step` is `true` when an upgrade to that version needs a manual step, written in its notes.

---

<div align="center"><sub>© 2026 Stevanta</sub></div>
