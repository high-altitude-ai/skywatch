# SkyWatch 👁️

> **Lightweight real-time monitoring dashboard for Python bots and processes**
> 🚧 **Concept / design document** — the code for this project is not published yet. This README describes the target design.

[![Python](https://img.shields.io/badge/Python-3.12-3572A5?style=flat-square)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.111-009688?style=flat-square)](https://fastapi.tiangolo.com)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Design_stage-yellow?style=flat-square)]()

SkyWatch is a minimal process supervision tool for Python bots running in production. Real-time dashboard via WebSocket: per-process CPU/RAM, live structured logs, configurable alerts, auto-restart on crash. Designed to run on a 512MB VPS. Zero frontend dependencies.

---

## ✨ Features

- **Real-time metrics** — CPU, RAM, uptime per process via WebSocket
- **Live log viewer** — structured logs with level filtering
- **Auto-restart** — respawn process on crash via systemd integration
- **Alerts** — webhook notification on crash or resource threshold
- **Zero deps frontend** — vanilla JS, no Node, no npm
- **Low footprint** — runs comfortably on 512MB RAM

---

## 🚀 Quickstart

```bash
git clone https://github.com/high-altitude-ai/skywatch
cd skywatch
pip install -r requirements.txt

# Configure processes to watch
cp skywatch.example.toml skywatch.toml

python -m skywatch.main
# Dashboard: http://localhost:9000
```

---

## ⚙️ Configuration

```toml
[server]
host = "0.0.0.0"
port = 9000

[[process]]
name = "trading-bot"
command = "python -m src.main"
workdir = "/home/user/bot"
restart_on_crash = true

[[process]]
name = "dashboard"
command = "uvicorn api:app --port 8000"
workdir = "/home/user/dashboard"
restart_on_crash = true

[alerts]
webhook_url = ""
cpu_threshold_pct = 90
ram_threshold_mb = 400
```

---

## 📁 Structure

```
skywatch/
├── skywatch/
│   ├── main.py
│   ├── monitor.py       # psutil process tracking
│   ├── ws_server.py     # WebSocket broadcast
│   ├── log_parser.py    # Structured log ingestion
│   ├── alerts.py        # Webhook alerts
│   └── static/
│       ├── index.html
│       └── app.js
└── skywatch.example.toml
```

---

## 📸 Dashboard

```
┌─────────────────────────────────────────────┐
│  SkyWatch                    ● 3 processes  │
├─────────────┬─────────────┬─────────────────┤
│ trading-bot │ dashboard   │ log-parser      │
│ ● running   │ ● running   │ ● running       │
│ CPU: 2.1%   │ CPU: 0.8%   │ CPU: 0.3%       │
│ RAM: 124MB  │ RAM: 87MB   │ RAM: 42MB       │
│ uptime: 14h │ uptime: 14h │ uptime: 14h     │
└─────────────┴─────────────┴─────────────────┘
│ LOGS [trading-bot] ▼                        │
│ 14:32:01 INFO  trade_executed slug=nba-...  │
│ 14:32:00 INFO  llm_approved slug=nba-...    │
│ 14:31:58 INFO  signal_detected wallet=0x.. │
└─────────────────────────────────────────────┘
```

---

## 📄 License

MIT — Guillaume Marty · [high-altitude-ai](https://github.com/high-altitude-ai)