# ThinkFirst — Web Development Project (AY2026 S2)

**Helping persons with intellectual disabilities (PWIDs) pause, check, and get help before a scam does harm.**

Built for **Nanyang Polytechnic · School of Information Technology** (Dell InnovateDash, in partnership with **MINDS**) using **Python Flask, Jinja2, OOP classes, SQLite, and a Telegram bot**.

---

## Team & Features

| Member | Feature | Use Case | Primary Persona | AI Usage Log | Peer Review (Written By) |
| --- | --- | --- | --- | --- | --- |
| **Jovan** | UC-01 · Link & message safety check | [UseCase_Jovan.md](UseCase_Jovan.md) | Darren, 19 (Guided) | [AI_Usage_Log_Jovan.md](AI_Usage_Log_Jovan.md) | [PeerReview_Jovan.md](PeerReview_Jovan.md) *(reviewed UC-03)* |
| **Nicole** | UC-02 · Trusted supporters, roles & consent | [UseCase_Nicole.md](UseCase_Nicole.md) | Nurul, 31 (Guided) | [AI_Usage_Log_Nicole.md](AI_Usage_Log_Nicole.md) | [PeerReview_Nicole.md](PeerReview_Nicole.md) *(reviewed UC-04)* |
| **Manas** | UC-03 · Ask for help & supporter alerts | [UseCase_Manas.md](UseCase_Manas.md) | Mdm Lim, 45 (Learning) | [AI_Usage_Log_Manas.md](AI_Usage_Log_Manas.md) | [PeerReview_Manas.md](PeerReview_Manas.md) *(reviewed UC-01)* |
| **Angeline** | UC-04 · Profile, shared login & support level | [UseCase_Angeline.md](UseCase_Angeline.md) | Wei Ming, 24 (Independent) | [AI_Usage_Log_Angeline.md](AI_Usage_Log_Angeline.md) | [PeerReview_Angeline.md](PeerReview_Angeline.md) *(reviewed UC-02)* |

---

## Support Levels

Users always choose their own support level (supporters can only suggest a change; guardians can adjust settings directly only for **Learning** users):

| Level | Personas | Explanation Style | On a Stop Result |
| --- | --- | --- | --- |
| **Learning** | Mdm Lim (45) | Picture + voice | No Continue button; asked to contact first helper automatically |
| **Guided** | Darren (19), Nurul (31) | Picture + one plain sentence | 5-second pause, then "Are you sure?" once |
| **Independent** | Wei Ming (24) | Picture + short reasons list | No forced pause; asks "Are you sure?" once |

---

## Architecture & Free-Tier Stack

- **Web App:** Python Flask, Jinja2 templates, SQLite, OOP service/model classes, APScheduler background jobs
- **Safety Checks (UC-01):** Telegram Bot API, Gmail API (read-only OAuth), Tesseract OCR, Google Safe Browsing API, VirusTotal API (free tier, 24-hour cache)
- **Supporters & Alerts (UC-02 / UC-03):** Opt-in consent (every alert starts off; private chats, photos, and location are never shared), Telegram alerts + Gmail SMTP backup, 10-minute escalation / 30-minute ScamShield `1799` fallback
- **Auth & Accessibility (UC-04):** Shared `User` login (password + 6-digit picture PIN), 4 languages (EN / ZH / MS / TA), text size, voice read-aloud, high contrast

---

## Project Links

- **Figma Wireframes & Prototype:** [ThinkFirst – Web App Wireframes (Flask)](https://www.figma.com/design/CAWY2MHB1mmsapGQyOZK2T/ThinkFirst-%E2%80%93-Web-App-Wireframes--Flask-?node-id=0-1)
- **Team Google Doc (Business Needs & User Journey Maps):** [ThinkFirst Project Doc](https://docs.google.com/document/d/1j6D2s_AJDrx_CMBG4Uzi3BZHorURvvFVX5tPCExrCZE/edit)
