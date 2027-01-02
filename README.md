# DKX-CVR // 2026 Black Box Wrapped

A **100% offline, single-file HTML/JS** NTSB flight-data recorder for your local `~/.claude/projects` and `~/.codex/sessions` logs.

**Live demo (zero server, runs locally in your browser):** https://dikovaxi.github.io/black-box-wrapped/

- **Zero network calls, zero CDNs, zero telemetry, zero credentials touched** — single auditable ~29 KB file (`default-src 'none'; form-action 'none'; base-uri 'none'`). Nothing here sends your data, and you can read all 742 lines: turn off Wi-Fi, drop the folder, save the picture, close the tab, go back online.
- **Accurate local parsing** — ignores `tool_result` / `<system-reminder>` blocks, deduplicates streaming token usage, supports both Claude Code and Codex CLI JSONL schemas, and optionally merges local `git log` commit timestamps to reconstruct full-year 2026 late-night hours after Claude Code's 30-day `cleanupPeriodDays` purge.
- **Exports a crisp `1080×1350` (`4:5`) 32-bit RGBA PNG receipt** stamped `DKX-CVR · @dikovaxi` across 6 NTSB crash archetypes.

## Usage
1. Open https://dikovaxi.github.io/black-box-wrapped/ (or download and open `index.html` locally).
2. Disconnect Wi-Fi if you want 100% proof. *(Note: Chrome/Safari show a generic "Upload N files?" confirmation for any local folder picker — nothing is transmitted.)*
3. Select your local `~/.claude/projects` or `~/.codex/sessions` folder, or click **DEMO TAPE (1/6)** to cycle through all 6 crash archetypes.
4. Export or copy your NTSB Flight Receipt PNG.
