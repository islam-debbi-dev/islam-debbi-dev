# Hi, I'm Islam Debbi 👋

### Software Engineer · AI-Native Full-Stack Developer · Founder of Debvora ERP · University Lecturer in AI

I'm **Islam Debbi**, a full-stack **software engineer** from Algeria. I build web, mobile and enterprise systems, I founded and run **Debvora** (Debvora ERP), and I teach **Artificial Intelligence** at University Mohamed Boudiaf of M'Sila.

🌐 **Portfolio:** [portfolio-8fc28.web.app](https://portfolio-8fc28.web.app)

---

## 🧠 How I work: AI-native, multi-agent engineering

I don't only write code line by line. I design and supervise a **team of AI agents** built on **Claude Code** that work in parallel to build, test and audit full-stack products, while I stay the architect who decides what ships.

My setup runs in split terminal panes (tmux), with five agents and two live monitoring panes:

| Agent | Role |
|---|---|
| **manager** (orchestrator) | Splits the work, tracks the other agents, writes bug reports, and only asks me when a human decision is needed. |
| **w-admin** (UI testing) | Drives a real browser with **Playwright** and uses the product like a real user in **Arabic and English**, catching 404s and data inconsistencies. |
| **w-perf** (database performance) | Spins up throwaway **PostgreSQL** databases, benchmarks queries at **p95 / p99** latency, and finds slow Arabic search, without touching the real database. |
| **w-mobile** (mobile testing) | Connects to the **iOS Simulator** through the Dart VM service and tests the **Flutter** app UI without modifying source code. |
| **w-api** (backend quality) | Runs lint and type checks, guards the **API contract** between backend and mobile app, and inspects the database through **Prisma**. |
| **dev-server / mobile-run** | Stream backend and iOS app logs in real time. |

**Why it matters**
- **From coder to system architect:** five AI agents test the product at the same time and find issues before launch, instead of days of manual testing.
- **Skills and context engineering:** custom agent skills (such as an iOS simulator skill), shared reference files like `STATE.md`, and strict rules that keep agents away from production data.
- **Engineering detail:** Arabic and RTL support, non-breaking spaces (U+00A0), query latency budgets, and backend/mobile contract compatibility.

---

## 🚀 Projects

- **[Debvora ERP](https://portfolio-8fc28.web.app)** · ERP and business systems for wholesalers and large industrial companies. Founder, software architect and lead engineer.
- **[Jibli](https://portfolio-8fc28.web.app)** · Built by me. See the portfolio for details.
- **[Himmob](https://portfolio-8fc28.web.app)** · Property marketplace app with 100K+ downloads.
- **[Er7i](https://portfolio-8fc28.web.app)** · Built by me. See the portfolio for details.

---

## 🛠️ Tech stack

**AI & agents:** Claude Code · multi-agent orchestration · agent skills & context engineering  
**Mobile:** Flutter · Dart · iOS Simulator  
**Backend & data:** TypeScript · Node.js · PostgreSQL · Prisma  
**Testing & tooling:** Playwright · tmux · Firebase

---

## 💼 Roles

- 🏢 **Founder & Owner, Debvora** · ERP systems for big industries
- 🎓 **University Lecturer in Artificial Intelligence** · University Mohamed Boudiaf of M'Sila, Algeria
- 💻 **Full-Stack & AI-Native Software Engineer**

---

## 🌐 Find me

[![Portfolio](https://img.shields.io/badge/Portfolio-Islam%20Debbi-0A66C2?logo=firebase&logoColor=white)](https://portfolio-8fc28.web.app) [![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white)](https://linkedin.com/in/islamdebbi) [![Instagram](https://img.shields.io/badge/Instagram-%23E4405F.svg?logo=Instagram&logoColor=white)](https://www.instagram.com/islam_debbi/) [![Discord](https://img.shields.io/badge/Discord-%237289DA.svg?logo=discord&logoColor=white)](https://discord.gg/islam_debbi)

### ✍️ Random Dev Quote
![](https://quotes-github-readme.vercel.app/api?type=horizontal&theme=radical)
