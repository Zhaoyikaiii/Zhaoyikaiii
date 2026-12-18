# Zhaoyikaiii

Building local-first desktop utilities, AI agent tooling, and observability systems with **Go**, **TypeScript**, and **Rust**.

### Desktop Utilities

| Project | Stack | Description |
| :--- | :--- | :--- |
| [**seam**](https://github.com/Zhaoyikaiii/seam) | Go · MyGo · React | Cross-platform peripheral routing and sharing for mouse, keyboard, and LAN audio |
| [**goaway**](https://github.com/Zhaoyikaiii/goaway) | Go · MyGo · React | Lightweight cross-platform desktop app uninstaller for Windows and macOS |
| [**voca**](https://github.com/Zhaoyikaiii/voca) | TypeScript · Desktop | Keyboard-driven vocabulary trainer with Anki import and FSRS spaced repetition |
| [**sip**](https://github.com/Zhaoyikaiii/sip) | TypeScript · Desktop | Quiet Pomodoro timer and hydration tracker for the macOS menu bar and Windows tray |
| [**xboxpipe**](https://github.com/Zhaoyikaiii/xboxpipe) | Pure Go | Low-latency Xbox Remote Play audio, microphone, and native KBM tray bridge for Windows |

### AI Agent & Developer Tooling

| Project | Stack | Description |
| :--- | :--- | :--- |
| [**leaf**](https://github.com/Zhaoyikaiii/leaf) | Go · SQLite · MCP | Local Markdown vault indexer with full-text/semantic search, link graphs, HTTP, and MCP |
| [**dot**](https://github.com/Zhaoyikaiii/dot) | Go · Cobra · Viper | Cross-platform workstation CLI (`dots`) for dotfiles, dev toolchains, LSPs, linters, and workspace setup |
| [**herdr-codex-mcp**](https://github.com/Zhaoyikaiii/herdr-codex-mcp) | JavaScript · MCP | Stdio MCP bridge for launching, observing, and continuing interactive Codex sessions in Herdr |
| [**agent-sandbox-handbook**](https://github.com/Zhaoyikaiii/agent-sandbox-handbook) | Markdown | Technical handbook on AI agent sandboxes, Linux isolation primitives, and container/microVM runtimes |

### Systems & Observability

| Project | Stack | Description |
| :--- | :--- | :--- |
| [**my-tiny-tsdb**](https://github.com/Zhaoyikaiii/my-tiny-tsdb) | Go | Minimal time-series database with LSM mergeset, columnar storage, and a PromQL query engine |
| [**homelab-net-exporter**](https://github.com/Zhaoyikaiii/homelab-net-exporter) | Go · Prometheus | HomeLab network metrics exporter, VictoriaMetrics pusher, and Grafana dashboards |

### Workstation Bootstrap

```powershell
# Windows (PowerShell)
irm https://raw.githubusercontent.com/Zhaoyikaiii/dot/main/scripts/bootstrap.ps1 | iex
```

```sh
# macOS / Linux
curl -fsSL https://raw.githubusercontent.com/Zhaoyikaiii/dot/main/scripts/bootstrap.sh | sh
```
