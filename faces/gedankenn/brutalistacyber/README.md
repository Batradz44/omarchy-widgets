# Brutalistacyber

Four cyberdeck home pages in Brazilian Portuguese:

1. **OPS** — clock, current weather, 24h rain radar and 5-day forecast (wttr.in and Open-Meteo), 14-day agenda, notifications, persisted 25-minute Deep Work Pomodoro timer, and steps or battery/light sensor readout.
2. **IA·ENG** — local AI token telemetry (Codex, Antigravity/Gemini, Claude Code, OpenCode and Grok), Codex and Gemini quotas, optional GitHub contribution heatmap (`gh`), ping/API latency sparkline, `pacman` updates, USD/BRL and BTC/USD.
3. **SYS·NET** — live battery power (mW/mA), dual-trace RX/TX network oscilloscope, RAM scope, storage/SoC readout, top Linux processes, and Bluetooth/compass/light sensors.
4. **DECK** — frequent apps, activity detail screen with a 24h radial clock and 14-day history, audio console with visual spectrum, quick shell launchers (bash, btop, tmux, files), and hardware switches.

Weather uses `wttr.in` and `Open-Meteo` with approximate coordinates when location is granted. The AI & engineering page reads local agent logs, runs `agy usage --json`, queries `chatgpt.com` for Codex quotas with the installing user's local session, optionally queries GitHub GraphQL via the user's authenticated `gh` CLI, and checks `1.1.1.1`, `api.github.com/zen`, `open.er-api.com` and `api.coinbase.com`. All optional integrations degrade gracefully without credentials; none are bundled.

The Codex quota request follows [glasshaus](../../hermes-os/glasshaus) by hermes-os (MIT). The [full setup](https://github.com/Gedankenn/omarchy-brutalistacyber-theme) also includes the Omarchy palette, wallpaper, tile layout, and optional Android companion app.
