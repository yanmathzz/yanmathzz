<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:1a1b26,50:414868,100:7aa2f7&height=180&section=header&text=Yan%20Matheus&fontSize=48&fontColor=c0caf5&animation=fadeIn&fontAlignY=34&desc=Full%20Stack%20Software%20Engineer%20%C2%B7%20Computer%20Engineer&descAlignY=56&descSize=16" alt="Yan Matheus — Full Stack Software Engineer and Computer Engineer" />

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&duration=3000&pause=1000&color=7AA2F7&center=true&vCenter=true&width=640&lines=Sole+developer+behind+a+platform+in+production;Web+%C2%B7+Mobile+%C2%B7+Desktop;From+database+design+to+deployment" alt="Sole developer behind a platform in production — web, mobile, desktop — from database design to deployment" />
</p>

<p align="center">
  <a href="https://portfolio-yanmatheus.vercel.app/">
    <img src="https://img.shields.io/badge/Portfolio-0d1117?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" />
  </a>
  <a href="https://www.linkedin.com/in/yan-matheus-361b6b235">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:ymatheus706@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <img src="https://komarev.com/ghpvc/?username=yanmathzz&style=for-the-badge&color=7aa2f7&label=PROFILE+VIEWS" alt="Profile views" />
</p>

<p align="center">
  📍 Belém, Pará – Brazil · 🌎 Open to remote · 🗣️ Portuguese (native) · English · French (learning)
</p>

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:1a1b26,50:7aa2f7,100:1a1b26&height=2" alt="" />

## 👨‍💻 About Me

I'm a **Full Stack Software Engineer** with a **Computer Engineering degree** (CESUPA). I ship web, mobile and desktop applications end to end: requirements, data modeling, architecture, code, CI and production support.

Today I'm the **sole developer at Eletro Transol Tecnologia**, a logistics company in Belém, where I built the company's whole digital ecosystem from scratch.

<table>
  <tr>
    <td align="center"><h3>53</h3><sub>screens in production</sub></td>
    <td align="center"><h3>126</h3><sub>database tables</sub></td>
    <td align="center"><h3>400+</h3><sub>API routes</sub></td>
    <td align="center"><h3>1,000+</h3><sub>orders / month via my app</sub></td>
    <td align="center"><h3>🥉</h3><sub>Amazon Hacking 2025</sub></td>
  </tr>
</table>

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:1a1b26,50:7aa2f7,100:1a1b26&height=2" alt="" />

## 🏗️ What I've Built

### At work · Eletro Transol Tecnologia <sub>(private repositories)</sub>

**🧩 Omnichannel Platform** — `React` `Node.js` `Fastify` `Socket.io` `PostgreSQL` `Docker`
<br>Corporate platform in production since Sept 2026, unifying customer service (email, WhatsApp-ready), internal chat with WebRTC calls and Sales, Finance, HR and Logistics workflows in one system.
- ERP sync (17 Firebird views → PostgreSQL), **SEFAZ over mutual TLS** with an A1 certificate, NF-e/CT-e via Qive, AWS SES/SNS with signature-validated webhooks
- Job queues and email rate limiting **built on PostgreSQL** (`FOR UPDATE SKIP LOCKED`, 14 emails/s sliding window): multi-instance safe, no Redis
- Passwordless auth (magic link + JWT) with **instant session revocation over WebSocket**, 19 per-screen permissions, multi-company isolation, AES-256-GCM secrets
- CI on GitHub Actions with **160 automated tests**; Docker Compose + Caddy in production

**📱 Eletro Transol Online** — `React Native` `TypeScript`
<br>B2B ordering app on the **App Store and Google Play**, handling 1,000+ orders a month straight into the ERP. I took it over from another vendor as a static frontend, finished the product and negotiated its adoption, which led to my hiring.

**🛡️ Employee Reporting Channel** — `Next.js` `Prisma` `PostgreSQL`
<br>Anonymous or identified reports with non-sequential protocols, HR dashboard, severity triage, conflict-of-interest filter and quarterly psychosocial-risk reports required by Brazil's NR-01.

### Open source

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/yanmathzz/inkpad">🖊️ Inkpad</a></h4>
      Markdown notes editor for Windows. Your notes are plain <code>.md</code> files, and the installer is <b>under 10 MB</b> thanks to Tauri + native WebView2.
      <br><br>
      <img src="https://img.shields.io/badge/Tauri-24C8D8?style=flat-square&logo=tauri&logoColor=white" alt="Tauri" />
      <img src="https://img.shields.io/badge/Rust-CE412B?style=flat-square&logo=rust&logoColor=white" alt="Rust" />
      <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
      <a href="https://github.com/yanmathzz/inkpad/releases/latest"><img src="https://img.shields.io/github/v/release/yanmathzz/inkpad?style=flat-square&label=download&color=7C3AED" alt="Download" /></a>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/yanmathzz/tep-token-vista">🌳 TEP · Tokenização Empresarial Paraense</a></h4>
      🥉 <b>3rd place at Amazon Hacking 2025</b> (backed by Vale, Accenture and Wipro). Blockchain platform that tokenizes Amazon bioeconomy products for small-business financial inclusion. I was Lead Developer.
      <br><br>
      <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
      <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
      <img src="https://img.shields.io/badge/Blockchain-121D33?style=flat-square&logo=ethereum&logoColor=white" alt="Blockchain" />
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/yanmathzz/FinTrack">💰 FinTrack</a></h4>
      Full-stack personal finance app: income and expenses, color-coded categories, month-by-month navigation and a dashboard with a monthly summary. JWT auth with per-user data isolation.
      <br><br>
      <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
      <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
      <img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" alt="Express" />
      <img src="https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white" alt="Prisma" />
      <img src="https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
    </td>
    <td width="50%" valign="top"></td>
  </tr>
</table>

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:1a1b26,50:7aa2f7,100:1a1b26&height=2" alt="" />

## 🛠️ Tech Stack

<div align="center">
  <img src="https://skillicons.dev/icons?i=ts,js,react,nextjs,nodejs,postgres,prisma,docker&theme=dark" alt="TypeScript, JavaScript, React, Next.js, Node.js, PostgreSQL, Prisma, Docker" />
  <br />
  <img src="https://skillicons.dev/icons?i=python,rust,tailwind,tauri,electron,githubactions,aws,linux&theme=dark" alt="Python, Rust, Tailwind CSS, Tauri, Electron, GitHub Actions, AWS, Linux" />
</div>

<table align="center">
  <tr>
    <td align="right"><b>Frontend</b></td>
    <td>React · Next.js · Vite · Tailwind CSS · Framer Motion</td>
  </tr>
  <tr>
    <td align="right"><b>Backend</b></td>
    <td>Node.js · Fastify · REST · WebSockets (Socket.io) · Zod · Prisma</td>
  </tr>
  <tr>
    <td align="right"><b>Data</b></td>
    <td>PostgreSQL · Firebird (ERP) · SQLite</td>
  </tr>
  <tr>
    <td align="right"><b>Mobile &amp; Desktop</b></td>
    <td>React Native · Tauri · Electron</td>
  </tr>
  <tr>
    <td align="right"><b>DevOps</b></td>
    <td>Docker Compose · GitHub Actions · Caddy · Nginx · Linux/VPS</td>
  </tr>
  <tr>
    <td align="right"><b>Integrations</b></td>
    <td>SEFAZ (NF-e, CT-e, MDF-e) · ERP WinSAC/ENSIS · AWS SES/SNS · WebRTC</td>
  </tr>
  <tr>
    <td align="right"><b>Automation</b></td>
    <td>Python · RPA (AutoIt) · web scraping</td>
  </tr>
</table>

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:1a1b26,50:7aa2f7,100:1a1b26&height=2" alt="" />

## 📊 GitHub Activity

<!-- Grafico proprio: conta os commits de todos os repositorios acessiveis,
     inclusive os privados, entao reflete o volume real de trabalho.
     Regerado todo dia por .github/workflows/update-contributions.yml -->

<div align="center">
  <img width="98%" src="./contributions.svg" alt="Contribution graph over the last year, refreshed daily" />
</div>

<p align="center">
  <sub>The contribution graph counts commits across every repository I work in, including private ones.</sub>
</p>

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=0:1a1b26,50:7aa2f7,100:1a1b26&height=2" alt="" />

## 🎓 Education & Certifications

- 🎓 **B.S. in Computer Engineering** — CESUPA, 2024
- 📜 **MD-102: Microsoft 365 Endpoint Administrator** — Microsoft, 2025
- 📜 Data Analysis & Visualization with Python · SQL Foundations — Microsoft, 2026

<p align="center">
  <br>
  <b>Looking for someone who can own a product from database to deploy?</b><br>
  <a href="https://www.linkedin.com/in/yan-matheus-361b6b235">Let's talk on LinkedIn</a> · <a href="mailto:ymatheus706@gmail.com">send me an email</a>
</p>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:7aa2f7,50:414868,100:1a1b26&height=120&section=footer" alt="" />
