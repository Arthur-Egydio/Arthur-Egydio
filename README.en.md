# Hi, I'm Arthur Egydio! 👋

🇧🇷 [Versão em Português](./README.md) | 🇺🇸 English

**Administrative and Financial Analyst** at [Usicald - Manutenção Industrial](https://www.usicald.com.br) | Studying **Computer Engineering** (Univap) | Automating processes with **Python**

📍 Jacareí, São Paulo, Brazil

---

### 🧭 About me

I work in the administrative and financial area of Usicald, an industrial boilermaking, metal structures, piping, and industrial assembly company, supporting project planning and the commercial team — from proposal to delivery.

Day to day, I handle:

📅 **Planning and scheduling** — work breakdown structure (WBS), critical path, and physical progress tracking (planned vs. actual).

📊 **Client reports** — weekly site reports, contractual milestones, and recovery action plans.

💰 **Budgets and costs** — quantity takeoffs and technical-commercial proposals.

📄 **Field documentation** — equipment release packing lists for client sites.

🤖 **Process automation** — Python tools that generate reports, organize quote requests in ClickUp, and automatically check employee timesheets.

I'm combining this hands-on operational experience with studies in **Computer Engineering** and **Python**, bringing more technology and efficiency to the day-to-day of the industry.

---

### 🚀 Featured project

**🤖 [Timesheet Verification Agent](https://github.com/Arthur-Egydio/Agente-Conferencia-de-Ponto/blob/main/README.en.md)**

An automation that checks, every day on its own, the employees' timesheets: it logs into the time-tracking system, reads the PDF report, applies the work schedule and Brazilian labor law rules (tolerance, lateness, overtime, floating holidays), and sends a formatted report to the manager's Telegram.

- **No browser:** I mapped the site with a custom recorder (Puppeteer), and the agent replays only the requests it needs over plain HTTP.
- **Diagnosing an invisible block:** login kept failing in the cloud for no visible reason. I measured access from 40 servers around the world, identified an HTTP 403 block on datacenter addresses, and moved execution to a self-hosted runner on the office PC.
- **Never fails silently:** an external alarm with GitHub's schedule as backup, retries, Telegram alerts, and automatic catch-up of the days missed while the PC was off.
- **50+ automated tests** (pytest), with a fake server that mimics the real system.

Stack: Python · pytest · GitHub Actions (self-hosted runner) · HTTP/requests · Telegram Bot API · coordinate-based PDF parsing

**[→ View repository](https://github.com/Arthur-Egydio/Agente-Conferencia-de-Ponto/blob/main/README.en.md)**

---

### 🧰 Skills and tools

| Area | Technologies and practices |
|---|---|
| **Programming** | Python, PowerShell, automated testing (pytest) |
| **Project management** | WBS, scheduling, critical path, S-curve (planned vs. actual) |
| **Finance and budgeting** | Quantity takeoffs, technical-commercial proposals, cost control |
| **Productivity and automation** | ClickUp, GitHub Actions (CI and self-hosted runners), Telegram Bot API, HTTP integration / web scraping, report and document automation |
| **Tools** | Advanced Excel, Git, GitHub |

---

### 🎓 Education

🏫 Computer Engineering — **Univap** *(in progress)*

🐍 Self-taught studies in **Python** applied to administrative and financial process automation

---

### 📫 Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/arthur-egydio-2bb1b1390/)
[![Gmail](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:arthuregydioc@gmail.com)

---

![Profile views](https://komarev.com/ghpvc/?username=Arthur-Egydio&label=Profile%20views&color=0A66C2&style=flat)
