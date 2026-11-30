<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:071321,50:0077B5,100:00BFFF&height=180&section=header&text=João%20Pedro&fontSize=48&fontColor=ffffff&fontAlignY=36&desc=I%20find%20the%20root%20cause.%20Then%20I%20prove%20the%20fix.&descSize=16&descAlignY=58" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=2800&pause=900&color=36D9FF&center=true&vCenter=true&width=720&lines=Software+Developer+shipping+to+production;Elixir+%C2%B7+Phoenix+LiveView+%C2%B7+PostgreSQL;Bug+%E2%86%92+failing+test+%E2%86%92+fix+%E2%86%92+proof;AI-assisted+development%2C+human-owned+code" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/joao-pedro-56153b44b"><img src="https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
  <a href="mailto:joao.costa@aluno.ifce.edu.br"><img src="https://img.shields.io/badge/Email-Get_in_touch-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/></a>
  <img src="https://img.shields.io/badge/Fortaleza-Brazil-0D1117?style=for-the-badge&logo=googlemaps&logoColor=36D9FF"/>
  <img src="https://img.shields.io/badge/Open_to-opportunities-0D1117?style=for-the-badge&logo=rocket&logoColor=36D9FF"/>
</p>

---

## ⚡ In 20 seconds

I'm a **Software Developer working on a production inventory system** used by supermarkets: a Phoenix web app plus Android and Windows CE handheld collectors that count tens of thousands of products.

I don't stop at "it works now". I find **why** it broke, reproduce it with a **failing test**, fix the cause, and check the result in a real browser before opening the PR.

<table>
  <tr>
    <td align="center"><h2>27</h2>pull requests opened<br/><sub>since Nov 2026</sub></td>
    <td align="center"><h2>24</h2>merged to production<br/><sub>after code review</sub></td>
    <td align="center"><h2>40k+</h2>products per import<br/><sub>+44k barcodes</sub></td>
    <td align="center"><h2>🧪</h2>test-first bug fixing<br/><sub>reproduce → fix → prove</sub></td>
  </tr>
</table>

---

## 🔎 Bug stories (my favorite part of the job)

> Real issues reported by real users, in a private codebase. Each one: **symptom → root cause → fix → proof.**

<details open>
<summary><b>🪤 "Confirm" opened the "Discard" dialog</b> · Phoenix LiveView · Preline UI</summary>
<br/>

- **Symptom:** after uploading a 65k-line file, clicking **Confirm import** opened **Discard import**.
- **Root cause:** when the analysis finished, LiveView inserted the Confirm button **in the same DOM position** as the old Cancel button. Morphdom reused that element, and the UI library's click handler was still bound to the Discard dialog.
- **Fix:** stable `id`s on both buttons, 5 lines.
- **Proof:** a headless Chrome script reproduced the bug before the fix (wrong dialog opened) and confirmed it after (right dialog opened).
</details>

<details>
<summary><b>🕒 Count times were 3 hours in the future</b> · PostgreSQL · timezones</summary>
<br/>

- **Symptom:** scans showed 13:00 for products counted at 10:00.
- **Root cause:** two timestamp sources mixed in one screen. One was stored in local time, the other in true UTC.
- **Fix:** a single SQL conversion (`AT TIME ZONE 'UTC' AT TIME ZONE 'America/Sao_Paulo'`), reused in the screen, the audit view and the export.
- **Proof:** tests that pin 10:00 local = 13:00 UTC on every output.
</details>

<details>
<summary><b>🔍 A search that found <i>everyone</i></b> · Ecto · SQL</summary>
<br/>

- **Symptom:** typing the first letter of a user's name to add them to an inventory didn't find them.
- **Root cause:** the search also matched the full e-mail, and **every** e-mail ends in the same company domain (which contains a "c"). Every user matched, and only the first 15 alphabetically were shown.
- **Fix:** match name and login (e-mail without the domain), and show prefix matches first.
- **Proof:** a test with 20 users ahead of the target in alphabetical order. Before the fix the target was missing; after, it comes first.
</details>

<details>
<summary><b>📦 "Can't finish a count without products", with products in it</b> · API · data modeling</summary>
<br/>

- **Symptom:** the Android collector refused to finish a count that had scanned items.
- **Root cause:** an address code is built from type + module only, so two addresses can share it. The **finish** check looked the address up by store only, while **start** used store + inventory, and it picked the never-counted duplicate, which has 0 products.
- **Proof:** reproduced through the real API (start → scan → status) in a local environment, then cleaned up.
</details>

---

## 🛠️ What I've built

| Feature | What it does |
|---|---|
| **Hourly productivity report** | One row per user per hour, computed from raw counts (no snapshot table needed). Advanced filters for users and date/time range, plus export to CSV, XLSX and PDF. |
| **Date + time range filters** | Standardized calendars across the whole app (pt-BR, light/dark theme). Lets you filter work shifts such as "25/11 10:00 → 25/11 18:00". |
| **Smarter filters** | Accent-insensitive matching (`"gondola"` finds `Gôndola`), multi-value filters, suggestions as you type. |
| **Dashboard KPI** | Replaced a KPI with "not counted addresses": percentage of the inventory, a last-hour sparkline and a drill-down link. |
| **Safer routing** | Unknown URLs redirect to the dashboard instead of showing the framework's debug page with the full route list. |
| **High-volume import** | CSV/XML product import handling **40k+ products and 44k+ barcodes**. |

---

## 🧠 How I work

```text
1. Reproduce   → a failing test (or a script) shows the bug happening
2. Understand  → read the code path until the root cause is clear
3. Fix small   → the smallest change that fixes the cause, not the symptom
4. Prove it    → tests pass, and I check it in a real browser
5. Ship clean  → small PR, plain-language description, acceptance criteria, changelog
```

I use **AI coding assistants (Claude Code)** every day, for exploring code, writing tests and checking my reasoning. **I own every line I ship:** I can explain why each change is there and what would break without it.

---

## 🧰 Stack

**Daily**

<p>
  <img src="https://img.shields.io/badge/Elixir-4B275F?style=for-the-badge&logo=elixir&logoColor=white"/>
  <img src="https://img.shields.io/badge/Phoenix_LiveView-FD4F00?style=for-the-badge&logo=phoenixframework&logoColor=white"/>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black"/>
  <img src="https://img.shields.io/badge/Git_&_GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/>
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black"/>
</p>

**Also comfortable with**

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white"/>
  <img src="https://img.shields.io/badge/REST_APIs-005571?style=for-the-badge&logo=swagger&logoColor=white"/>
  <img src="https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=anthropic&logoColor=white"/>
</p>

---

## 🎓 Background

- **Systems Analysis and Development** · Universidade de Fortaleza (UNIFOR), in progress
- **IT Technician** · Federal Institute of Ceará (IFCE)

## 📈 Now learning

Machine Learning fundamentals with Python · software architecture and design patterns · getting better at AI-assisted development

---

<p align="center">
  <b>Have a bug nobody can explain? I'd love to hear about it.</b><br/>
  <a href="https://www.linkedin.com/in/joao-pedro-56153b44b">LinkedIn</a> · <a href="mailto:joao.costa@aluno.ifce.edu.br">Email</a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:071321,50:0077B5,100:00BFFF&height=110&section=footer"/>
</p>
