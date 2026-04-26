# ASKA Finance ERP

> Production-grade ERP system built from scratch for a cigarette manufacturing company in Indonesia.
> Live at: **[askafinance.id](https://askafinance.id)**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

---

## 🏭 Overview

ASKA is a full ERP platform managing the end-to-end operations of a manufacturing company — from daily production input to financial reporting for management. Built solo from scratch and deployed on a live VPS.

**Users:** Factory division heads, admin, finance, director, owner

---

## ✨ Features

### 📱 Mobile App (Division Input)
- Daily attendance & production logging per division (SKT, SKM, TSG)
- Outgoing carton confirmation & reporting
- Raw material (TSG) stock in/out tracking
- Excise stamp (pita cukai) management & return flow
- Sales order submission with Telegram approval flow

### 🖥️ Web Dashboard (Management & Finance)
- **Double-entry bookkeeping** — auto journal on every transaction
- General Ledger, AP/AR, Trial Balance, P&L, Balance Sheet
- Payroll management (per-piece & hourly workers)
- Inventory & carton stock tracking
- PDF invoice generation & Excel daily recap export
- Real-time SSE broadcast — all actions update instantly across users
- Daily production targets with live progress tracking

### 🤖 Integrations
- **Telegram Bot** — sales approval notifications sent to owner in real-time
- **SSE (Server-Sent Events)** — live data sync across all connected users
- **PDF & Excel export** — financial reports downloadable on demand

---

## 🏗️ Architecture

```
Mobile Input (mobile.html)
        ↓
   REST API (Node.js + Express)
        ↓
   MySQL Database
        ↓
Web Dashboard (index.html) — Reports, Ledger, Management View
```

- **Frontend:** Single-file HTML (vanilla JS, no framework)
- **Backend:** Node.js + Express
- **Database:** MySQL
- **Deployment:** Docker + Nginx on VPS (Linux)
- **Domain:** askafinance.id

---

## 📊 Modules

| Module | Users | Description |
|--------|-------|-------------|
| SKT Division | Kepala SKT | Attendance, production, carton output |
| SKM Division | Kepala SKM | Attendance, hourly production |
| TSG / Warehouse | Kepala Gudang | Raw material stock, approval gate |
| Admin | Admin | Excise stamps, sales, payroll |
| Finance Dashboard | Owner, Direktur | P&L, Balance Sheet, Ledger, Stock |

---

## 🚀 Deployment

- Hosted on VPS `43.157.205.88`
- Containerized with **Docker Compose**
- Reverse proxied via **Nginx**
- Domain: [askafinance.id](https://askafinance.id)

---

## 👨‍💻 Author

**Satrya Yoga Pratama** — ERP Developer & Head of Finance
- 🌐 [askafinance.id](https://askafinance.id)
- 💼 [LinkedIn](www.linkedin.com/in/satryayp)
- 📧 satryayogapratama@gmail.com
