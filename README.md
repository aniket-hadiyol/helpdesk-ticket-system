# 🎫 Help Desk Ticket System

> A full-stack IT ticketing system built to simulate real-world Help Desk operations — ticket intake, triage, priority assignment, SLA tracking, and resolution workflow.

![Python](https://img.shields.io/badge/Python-3.10-3776AB?style=flat-square&logo=python)
![Flask](https://img.shields.io/badge/Flask-2.3-000000?style=flat-square&logo=flask)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite)
![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=flat-square)

## 📌 Overview
Built to demonstrate practical ITSM knowledge, this system mirrors the ticket lifecycle used in enterprise environments with tools like Zendesk and ServiceNow.

## ✨ Features
- ✅ Ticket Creation with title, description, category, and priority
- ✅ Priority Levels — P1 (Critical), P2 (High), P3 (Medium), P4 (Low)
- ✅ Status Tracking — Open → In Progress → Pending → Resolved → Closed
- ✅ SLA Timers — automatic breach flags based on priority
- ✅ Assignment — assign tickets to technicians
- ✅ Dashboard — overview by status and priority
- ✅ Audit Log — all changes logged with timestamp

## 🖥️ Tech Stack
| Layer | Technology |
|---|---|
| Backend | Python 3.10, Flask |
| Database | SQLite via SQLAlchemy |
| Frontend | HTML5, Bootstrap 5, Jinja2 |
| Testing | pytest |

## 🚀 Quick Start
```bash
git clone https://github.com/aniket-hadiyol/helpdesk-ticket-system.git
cd helpdesk-ticket-system
pip install -r requirements.txt
python app/__init__.py
```

## 📋 SLA Matrix
| Priority | Response Time | Resolution Time | Example |
|---|---|---|---|
| 🔴 P1 Critical | 15 min | 4 hours | Server down |
| 🟠 P2 High | 1 hour | 8 hours | VPN not working |
| 🟡 P3 Medium | 4 hours | 24 hours | Printer issue |
| 🟢 P4 Low | 8 hours | 72 hours | Password reset |

## 💼 Resume Impact
- Demonstrates ITSM workflow knowledge
- Shows SLA concepts used in enterprise environments
- Highlights Python and Flask development skills

*Built by [Aniket Hadiyol](https://github.com/aniket-hadiyol) · Toronto, ON*
