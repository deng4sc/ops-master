<a href="https://github.com/your-org/opsmaster">
  <img width="1500" alt="opsmaster-banner" src="./docs/assets/banner.svg" />
</a>

<br/>
<br/>

<div align="center">
  <strong>Unified operations platform for small-to-medium tech teams — database IDE, Redis browser, and SSH terminal in one secure web app.</strong>
  <br />
  <br />
</div>

<div align="center">

[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](./LICENSE)
[![Docker](https://img.shields.io/badge/docker-ready-green.svg)](./docker-compose.yml)
[![Python](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/)
[![React](https://img.shields.io/badge/react-18+-61DAFB.svg)](https://react.dev/)
[![Last Update](https://img.shields.io/github/last-commit/deng4sc/ops-master?label=Last%20update&style=classic)](https://github.com/deng4sc/ops-master)
[![中文](https://img.shields.io/badge/语言-中文-red.svg)](./README.zh-CN.md)

</div>

---

## 🎯 Why OpsMaster?

Small teams waste hours every week switching between **database clients**, **Redis GUIs**, **SSH terminals**, and **access control spreadsheets**. OpsMaster unifies them into one secure web platform.

| Pain Point | OpsMaster Solution |
|------------|-------------------|
| 🔍 **Data queries scattered** across multiple tools | One IDE for MySQL + Redis with schema browser & export |
| 🖥️ **Server access is a black box** | Web-based SSH terminal via xterm.js — no local client needed |
| 🔐 **No audit trail for sensitive operations** | RBAC + action logging out of the box |
| 🏗️ **Onboarding new ops staff is slow** | Single sign-on, unified UI, zero local setup |

---

## ✨ Key Features

| Module | Capability |
|--------|-----------|
| **🗄️ Database IDE** | MySQL schema browser, SQL editor with syntax highlighting, result export (CSV/JSON) |
| **🔑 Cache Explorer** | Redis key-value browser, TTL inspection, formatted display (JSON, Hash, List) |
| **🖥️ Web Terminal** | Browser-based SSH via xterm.js, session recording, multi-host support |
| **🛡️ RBAC** | Role-based access control: who can query which data source or SSH into which server |
| **📊 Dashboard** | Overview of active sessions, query history, and system health |

---

## 🏗️ Architecture

```
┌─────────────────┐      ┌──────────────────┐      ┌─────────────┐
│   React 18      │◄────►│   FastAPI        │◄────►│   MySQL 8   │
│   (Vite + AntD) │      │   (SQLAlchemy 2) │      │   (Metadata)│
└─────────────────┘      └──────────────────┘      └─────────────┘
                                │
                                ▼
                         ┌─────────────┐
                         │   Redis     │
                         │   (Cache)   │
                         └─────────────┘
                                │
                                ▼
                         ┌─────────────┐
                         │  asyncssh   │
                         │  (Terminal) │
                         └─────────────┘
```

---

## 🗺️ Roadmap

| Version | Status | Highlights |
|---------|--------|------------|
| **v0.1.0** | 🚧 In Progress | MVP: DB query, Redis browser, SSH terminal, RBAC |
| **v0.1.1** | 📋 Planned | Full i18n (zh-CN), dark mode, query favorites |
| **v0.2.0** | 📋 Planned | PostgreSQL support, SQL audit log, read-only enforcement |

---

## 🆓 Open Source vs. Paid

| | **Open Source** | **Paid** |
|---|---|---|
| **Delivery** | Source code + Docker Compose | Docker image + License key |
| **Database Query** | ✅ Full MySQL IDE | ✅ Full MySQL IDE |
| **Cache Query** | ✅ Redis browser | ✅ Redis browser + **tree-view explorer** |
| **SSH Terminal** | ✅ Web terminal | ✅ Web terminal + **command history** |
| **RBAC** | ✅ Role-based access | ✅ Role-based access + **audit logs** |
| **Enforcement** | — | ✅ **Read-only mode** for sensitive data sources |

---

## 📄 License

[Apache-2.0](./LICENSE) © OpsMaster Contributors

---

<div align="center">

**Built with ❤️ for ops teams who deserve better tools.**

</div>
