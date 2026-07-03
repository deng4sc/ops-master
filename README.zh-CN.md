<a href="https://github.com/your-org/opsmaster">
  <img width="1500" alt="opsmaster-banner" src="./docs/assets/banner.svg" />
</a>

<br/>
<br/>

<div align="center">
  <strong>面向中小型技术团队的统一运维平台——数据库 IDE、Redis 浏览器与 SSH 终端，一站式安全 Web 应用。</strong>
  <br />
  <br />
</div>

<div align="center">

[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](./LICENSE)
[![Docker](https://img.shields.io/badge/docker-ready-green.svg)](./docker-compose.yml)
[![Python](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/)
[![React](https://img.shields.io/badge/react-18+-61DAFB.svg)](https://react.dev/)
[![Last Update](https://img.shields.io/github/last-commit/deng4sc/ops-master?label=Last%20update&style=classic)](https://github.com/deng4sc/ops-master)
[![English](https://img.shields.io/badge/Language-English-blue.svg)](./README.md)

</div>

---

## 🎯 为什么需要 OpsMaster？

中小型技术团队每天都在不同工具之间来回切换——数据库客户端、Redis 桌面工具、SSH 终端、权限管理表格。OpsMaster 将它们统一到一个安全的 Web 平台中。

| 痛点 | OpsMaster 的解决方案 |
|------|---------------------|
| 🔍 **数据查询工具分散** | 统一的 MySQL + Redis 查询 IDE，支持库表浏览与结果导出 |
| 🖥️ **服务器管理黑盒化** | 浏览器内嵌 SSH 终端（xterm.js），无需安装本地客户端 |
| 🔐 **敏感操作无审计** | 内置 RBAC 权限体系 + 操作日志追踪 |
| 🏗️ **新人上手成本高** | 单点登录、统一界面、零本地环境配置 |

---

## ✨ 核心功能

| 模块 | 能力说明 |
|------|---------|
| **🗄️ 数据库 IDE** | MySQL 库表浏览、SQL 编辑器（语法高亮）、结果导出（CSV/JSON） |
| **🔑 缓存管理** | Redis 键值浏览、TTL 查看、格式化展示（JSON/Hash/List） |
| **🖥️ Web 终端** | 浏览器内嵌 SSH 终端（xterm.js）、会话记录、多主机支持 |
| **🛡️ 权限控制** | 基于角色的访问控制：谁能查询哪个数据源、SSH 登录哪台服务器 |
| **📊 运维大盘** | 活跃会话、查询历史、系统健康度一览 |

---

## 🏗️ 技术架构

```
┌─────────────────┐      ┌──────────────────┐      ┌─────────────┐
│   React 18      │◄────►│   FastAPI        │◄────►│   MySQL 8   │
│   (Vite + AntD) │      │   (SQLAlchemy 2) │      │   (元数据)   │
└─────────────────┘      └──────────────────┘      └─────────────┘
                                │
                                ▼
                         ┌─────────────┐
                         │   Redis     │
                         │   (缓存)     │
                         └─────────────┘
                                │
                                ▼
                         ┌─────────────┐
                         │  asyncssh   │
                         │  (终端)      │
                         └─────────────┘
```

---

## 🗺️ 路线图

| 版本 | 状态 | 重点功能 |
|------|------|---------|
| **v0.1.0** | 🚧 进行中 | MVP：数据库查询、Redis 浏览、SSH 终端、RBAC |
| **v0.1.1** | 📋 已规划 | 完整中文国际化、深色模式、查询收藏 |
| **v0.2.0** | 📋 已规划 | PostgreSQL 支持、SQL 审计日志、只读强制模式 |

---

## 🆓 开源版 vs 付费版

| | **开源版** | **付费版** |
|---|---|---|
| **交付方式** | 源代码 + Docker Compose | Docker 镜像 + 许可证密钥 |
| **数据库查询** | ✅ 完整 MySQL IDE | ✅ 完整 MySQL IDE |
| **缓存查询** | ✅ Redis 浏览器 | ✅ Redis 浏览器 + **树形视图** |
| **SSH 终端** | ✅ Web 终端 | ✅ Web 终端 + **命令历史** |
| **权限控制** | ✅ 基于角色的访问 | ✅ RBAC + **审计日志** |
| **强制策略** | — | ✅ 数据源**只读模式** |

---

## 📄 许可证

[Apache-2.0](./LICENSE) © OpsMaster 贡献者

---

<div align="center">

**为值得更好工具的运维团队而打造 ❤️**

</div>
