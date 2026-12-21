# Model Status

Monitor availability, time to first token (TTFT) and ping of models on up to
three OpenAI-compatible API providers directly from a home-screen tile and its
full-screen view.

## Setup

Open the widget and tap **SET UP** (or tap the **gear** on the full-screen
view) for a slot. Each of the three slots has its own:

- **Label** — shown on the tab and in the status card;
- **Base URL** — for example `https://api.example.com/v1`; a bare host gets
  `/v1` appended automatically;
- **API key** — optional, stored only as a secret widget state on the phone;
- **Threads** — how many models are probed at once (1–16).

A slot is enabled as soon as it has a Base URL. Providers that need no key can
leave the key field empty.

## What it shows

- **Availability** — successful probes out of all listed models, with a donut
  gauge and trend across the last 48 runs.
- **TTFT** — measured from sending a streamed chat completion until the first
  non-empty SSE `data:` chunk (or the full JSON reply when the provider
  rejects streaming). SSE keepalive comments do not count.
- **Ping** — time until the provider returns response headers.
- **Per-model list** — status, TTFT and ping next to each model, with filters
  for OK, problems and untested models, plus one-tap copy of the summary.

The latency card, the tile footer and the model list all use TTFT; the model
list shows ping beside it.

## Requirements and privacy

The widget declares `python` and `openssl` in `requires`. Each CHECK or LIST
action runs a short-lived local helper that listens only on `127.0.0.1` on
port 18766, 18767 or 18768 and uses a loopback certificate generated in
`~/.cache/omalauncher-model-status`. The helper publishes its SHA-256
certificate pin, accepts one pinned HTTPS request from the widget carrying
the provider configuration, closes the listener before contacting the
provider, writes results to `~/.cache/omalauncher-model-status-p1.json` …
`p3.json`, and exits. Nothing stays running or listening between checks; STOP
terminates the helper and removes its temporary files.

API keys stay in secret widget states and are sent only in the handshake to
the local helper, which forwards them as `Authorization` headers to the
provider you configured. No provider URL, key or credential is hardcoded in
the widget, and the helper does not write keys to disk or logs.

## Themes

Tap the theme button on the tile header or the full-screen header to cycle
through the launcher's Standard theme, **Paper** (warm and light) and **Amber**
(amber on black). Animation runs only in the open full-screen view; the home
tile stays static.

## Changelog

### 1.1.1

- Renamed the themes to Paper and Amber, and gave the status plates plain
  labels: status, available, last check and slot.

### 1.1

- Added switchable Standard, light and dark themes.
- Added status plates, a waveform, connectors, an animated system map, a radar
  sweep, pulses and scanlines to the full-screen view.
- Compacted the full-screen header and status plates so the availability,
  latency and model sections sit higher on screen.
- Kept the three slots, English/Russian localization, helper protocol, cache
  paths and state keys unchanged.

## Languages

The interface is localized in English and Russian.
