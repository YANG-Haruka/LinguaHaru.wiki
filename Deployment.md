# Deployment Guide

LinguaHaru runs as a native desktop app or a web app. The web app scales from a single local user to a shared LAN host or a public server.

| Mode | How |
|---|---|
| Desktop | `Start-Desktop.bat` (portable) or `python app_qt.py` |
| Local web | `Start-Web.bat` (portable) or `python -m webapp.server` — auto-picks a free port from 8080 |
| LAN share | Turn on **LAN mode** in the web Settings; every device on the network shares one host |
| Public server | **Server mode** hides key/model management from visitors and serves with the host's key |
| Docker | `docker compose up -d` — see `Dockerfile` / `docker-compose.yml`; honors `HOST` / `PORT` / `ADMIN_PASSWORD` |

## Desktop

Run `Start-Desktop.bat` (portable) or `python app_qt.py`. Single-user, local-only, with the native Fluent UI, floating live captions and drag-and-drop.

## Local web

Run `Start-Web.bat` or `python -m webapp.server`. It probes upward from port 8080 for a free port (honors a `PORT` env var verbatim for deploys) and opens your browser.

## LAN share

In the web **Settings**, enable **LAN mode** and restart. The server binds to `0.0.0.0` so other devices on your network can use `http://<host-ip>:<port>`. Each browser gets an isolated session (its own temp/result folders and history).

## Public server mode

**Server mode** is for exposing a shared instance publicly:

* Hides the key, model and settings UI, and blocks admin endpoints.
* Uses the host's key (from local keys or a `LINGUAHARU_API_KEY` env var).
* Binds to `0.0.0.0`.

Enable it via the `server_mode` config or the `RENDER` environment variable. Multi-user isolation (per-session temp/result/history) keeps visitors separated.

## Docker

A `Dockerfile` and `docker-compose.yml` are included. `docker compose up -d` starts the web app; configure with `HOST`, `PORT` and `ADMIN_PASSWORD`.

## Notes

* Models and settings persist next to the executable (in `data/`), so a portable build keeps your models and config across restarts and updates.
* An **admin password** can gate management actions on a shared LAN host.
