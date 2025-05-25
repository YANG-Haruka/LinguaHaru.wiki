# 🌐 LAN Mode Guide | LinguaHaru

Linguaharu supports local network (LAN) sharing, allowing multiple devices to access the app via a single host.  
This feature enables remote translation access, task queuing, and multi-device usage in a home or office setting.

---

## ✅ Enable LAN Mode

1. On the main screen, check “Enable LAN Mode”
2. Restart the application to apply the setting

---

## 💡 How to Connect (Example for Windows Host)

### 📍 On the Host PC

1. Open `cmd` and run:

```
ipconfig
```

Find the following line:

```
IPv4 Address: 192.168.0.123
```

2. Launch LinguaHaru, terminal will show:

```
* Running on local URL: http://127.0.0.1:9980
```

The default port is `9980`.

---

### 📱 On Other Devices in the Same LAN

In any browser, enter:

```
http://192.168.0.123:9980
```

You can now access LinguaHaru from the host remotely.

---

## 🔁 Task Queue Support

- When multiple users access LinguaHaru, tasks are **automatically queued**
- If one task is in progress, others will see a message like:

```
Queued. There are N tasks ahead.
```

- Tasks are processed in sequence without conflict

---

## ⚠️ Notes

- Ensure all devices are connected to the **same local network (WiFi or Ethernet)**
- If access fails, check firewall settings and ensure port 9980 is open
