# 部署指南

LinguaHaru 既可作为原生桌面应用运行，也可作为 Web 应用运行。Web 应用可从单个本地用户扩展到共享的局域网主机或公共服务器。

| 模式 | 方法 |
|---|---|
| 桌面 | `Start-Desktop.bat`（便携版）或 `python app_qt.py` |
| 本地 Web | `Start-Web.bat`（便携版）或 `python -m webapp.server` —— 从 8080 起自动挑选一个空闲端口 |
| 局域网共享 | 在 Web 设置中开启 **LAN 模式**；网络中的每台设备共享同一台主机 |
| 公共服务器 | **服务器模式**对访客隐藏密钥/模型管理，并使用主机的密钥提供服务 |
| Docker | `docker compose up -d` —— 参见 `Dockerfile` / `docker-compose.yml`；支持 `HOST` / `PORT` / `ADMIN_PASSWORD` |

## 桌面

运行 `Start-Desktop.bat`（便携版）或 `python app_qt.py`。单用户、仅本地，配备原生 Fluent UI、悬浮实时字幕和拖放功能。

## 本地 Web

运行 `Start-Web.bat` 或 `python -m webapp.server`。它会从 8080 端口向上探测一个空闲端口（部署时会原样遵循 `PORT` 环境变量），并打开你的浏览器。

## 局域网共享

在 Web **设置**中启用 **LAN 模式**并重启。服务器会绑定到 `0.0.0.0`，因此网络中的其他设备可以访问 `http://<host-ip>:<port>`。每个浏览器都会获得一个隔离的会话（拥有各自的临时/结果文件夹和历史记录）。

## 公共服务器模式

**服务器模式**用于将一个共享实例公开对外：

* 隐藏密钥、模型和设置界面，并屏蔽管理端点。
* 使用主机的密钥（来自本地密钥或 `LINGUAHARU_API_KEY` 环境变量）。
* 绑定到 `0.0.0.0`。

通过 `server_mode` 配置项或 `RENDER` 环境变量启用它。多用户隔离（每会话独立的临时/结果/历史）可让访客彼此分开。

## Docker

项目已包含 `Dockerfile` 和 `docker-compose.yml`。`docker compose up -d` 会启动 Web 应用；可通过 `HOST`、`PORT` 和 `ADMIN_PASSWORD` 进行配置。

## 说明

* 模型和设置会保存在可执行文件旁边（位于 `data/` 中），因此便携版在重启和更新之间都能保留你的模型和配置。
* 在共享的局域网主机上，可用**管理员密码**来限制管理操作。
