# Hi, I'm Juan Llamazares 👋

Aerospace engineer turned builder, based in Madrid. I went to Shanghai to build a startup, founded a 500+ member entrepreneurship community, and now I'm a **Founding Forward Deployed Engineer at [Seaya Catalyst](https://seayacatalyst.com/)**, where we're leading the next phase of how companies transform in the agentic era. I work hand in hand with companies to design and deploy AI solutions end to end.

I build the way I think startups should be built: small humans, many agents. Most of my projects run on **Claude Code** with specs as the source of truth, agents that implement and review each other, and humans who approve what ships. Away from work I'm into personal finance and markets, so I end up building tools for them.

---

## 🚧 Building now

### 🧩 [Small business automation](https://github.com/jllamazareslara/small-business-ontology): AI agents on top of the tools a business already uses
**A project to automate the everyday decisions of small businesses without replacing their systems.**

It connects the ERP, spreadsheets and email through an ontology: one shared model of products, orders, stock and suppliers, with clear rules and a memory. Agents prepare the work, such as checking if a promotion can be covered or reacting to a late supplier. The owner or the team approves it, and each decision improves the next one.

[![Demo: two everyday decisions of a small business, prepared by agents and approved by people](https://raw.githubusercontent.com/jllamazareslara/small-business-ontology/main/docs/demo.gif)](https://jllamazareslara.github.io/small-business-ontology/demo/)

**[▶ Open the interactive demo](https://jllamazareslara.github.io/small-business-ontology/demo/)** (invented company, simulated agents)

`Ontology` · `AI agents` · `Human approval`

### 💸 [Walled](https://walledapp.com): the social finance platform 🔒
**I'm building Walled to become the place where Spain manages, plans and grows its money.**

Today a person's wealth is scattered across banks, brokers, pension plans, deposits and crypto. Banks show transactions, brokers show isolated returns, aggregators show the past. Nobody connects where you are today with where you are heading. Walled does:

1. **One view of everything you own and owe**: accounts, investments, real estate, crypto and debts, unified through open banking.
2. **A plan, not just a chart**: projections of your future wealth and concrete action plans for the goals that actually drive your decisions (a home, an emergency fund, early retirement).
3. **A social layer, Strava for money**: share goals, compare strategies and keep each other consistent. Nothing like it exists in Spain yet.

Born in a YC-style incubator in Shanghai (Xiji), shaped by 30+ discovery conversations across Spain, with the business model already designed: subscription, marketplace and score-based commissions. **Now building the MVP.**

`Next.js` · `TypeScript` · `Supabase` · `Open banking`

### 📸 [Vivory](https://vivory.es): from photo library to printed album 🔒
Turns a photo library into **print-ready physical albums**: it detects trips, years and events, picks the best photos, lays out spreads with real design rules and exports the exact file each print shop expects. Swift on Linux with no Mac anywhere in the loop, the print PDF written by hand, preflight against Prodigi, Saal and Blurb profiles, and **184 tests green**. **You can already try it in the browser at [vivory.es](https://vivory.es).** Developed by an autonomous loop: an engineer agent picks a ready issue, a reviewer agent challenges it, and a PR lands for me to approve.

`Swift` · `WSL2` · `xtool` · `Claude Code agents`

---

## 📂 Projects

### 🤖 AI & Agents
| Project | Description | Stack |
|---|---|---|
| [Small business automation](https://github.com/jllamazareslara/small-business-ontology) | Agents that prepare everyday decisions on top of the tools a business already uses, and people who approve them. Interactive demo with a promotion and a late supplier. | JavaScript, SVG |
| [Vivory](https://vivory.es) 🔒 | Photo library → print-ready albums. Event detection, photo ranking with diversity, a 28-template spread engine, hand-written print PDF and a preflight that catches what the printer would reject. Built by engineer + reviewer agents working from GitHub issues. | Swift, Linux, Claude Code |

### 💰 Fintech
| Project | Description | Stack |
|---|---|---|
| [Walled](https://walledapp.com) 🔒 | The social finance platform I'm building for Spain (see above): every asset in one place, a plan to grow it and a community to stay on track. | Next.js, TypeScript, Supabase |
| Portfolio Dashboard 🔒 | Equity portfolio tracker with a real calculation engine: **FIFO lots, TWR and XIRR**, not average cost or hand-filled cells. Google Sheets as the database, a typed data contract for the engine, deployed on Vercel. | Vanilla JS, Google Sheets, Vercel |

### 🏆 Hackathons
| Project | Event | What we built | Stack |
|---|---|---|---|
| [HappyRobot · Team 07](https://github.com/jllamazareslara/Happy_Robot_Team_7) | Claude Community × HappyRobot · Madrid · Nov 2026 | A **coach on Claude Code** that improves a live outbound sales voice agent: it collects test calls, scores them in EUR, finds where sales are lost, edits the agent on a branch and ships or discards the change with a statistical gate. 1,200+ test conversations collected across 27 branches. Team of three. | Claude Code, subagents, Python, HappyRobot |
| [Bazaar · Team 7](https://github.com/jllamazareslara/Team-7-Causa-Prima) | Causa Prima · *The Bazaar, Cromos de Madrid* · 2026 | Agents that haggle, trade and collect cards against other teams' agents in a live, ticking market over a weekend. One-file Python SDK, standard library only. | Python |

### 🌐 Web
| Project | Description | Stack |
|---|---|---|
| [Personal site](https://personal-blog-coral-phi.vercel.app) | Bilingual (EN/ES) site with my projects, path and live investing section fed by the Portfolio Dashboard API. | Next.js, TypeScript, Vercel |

### 🚀 Before code
| Project | Description |
|---|---|
| **Level** | Founded an entrepreneurship community at UPM from zero to **500+ members**, with partnerships with Google, Airbus, ESA and Iberia. *2022–2025.* |
| **LEO Space** | Space tourism + small-satellite launch concept. **Best Marketing Project** at Student Aerospace 2050 Challenge (Binter, CRISALION). |
| **Global Management Challenge** | National semifinalist in the world's largest strategy and management competition. |

🔒 = private repository. Happy to walk you through any of them.

---

## 🛠️ Tech stack

**Languages & frameworks**
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Swift](https://img.shields.io/badge/Swift-F05138?style=flat&logo=swift&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

**AI**
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat&logo=claude&logoColor=white)
![Claude API](https://img.shields.io/badge/Claude_API-D97757?style=flat&logo=anthropic&logoColor=white)
![OpenAI API](https://img.shields.io/badge/OpenAI_API-412991?style=flat&logo=openai&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-000000?style=flat&logo=modelcontextprotocol&logoColor=white)

**Cloud, data & tooling**
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat&logo=supabase&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat&logo=googlecloud&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat&logo=vercel&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

---

## 🧭 Path

`2021–25` Aerospace Engineering @ UPM · `2022–25` Founded Level · `2025` Arquimea Space · `2025` Shanghai, Xiji incubator · `2025–26` Management Solutions · `2026–now` **[Seaya Catalyst](https://seayacatalyst.com/)**

---

## 📫 Let's connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/juan-llamazares-lara/)
[![Website](https://img.shields.io/badge/Website-000000?style=flat&logo=vercel&logoColor=white)](https://personal-blog-coral-phi.vercel.app)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:jllamazareslara@gmail.com)
