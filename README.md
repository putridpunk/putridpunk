<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:050807,50:0F3D24,100:2DFC6F&height=190&section=header&text=Pedro%20Simas%20Santos&fontSize=52&fontColor=ffffff&fontAlignY=38&desc=Informatics%20and%20Computing%20Engineering%20%C2%B7%20FEUP&descAlignY=58&descSize=18" alt="Pedro Simas Santos" />

### Hi, I'm Pedro 👋

**Final-year Informatics and Computing Engineering (L.EIC) student at FEUP** · Porto, Portugal

Low-level networking in C, functional programming in Haskell, and full-stack and desktop apps in Python and JavaScript. **Looking for an internship or junior role in backend, networking or security.**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Pedro%20Santos-0A2416?style=for-the-badge&logo=linkedin&logoColor=2DFC6F)](https://www.linkedin.com/in/pedro-simas-santos-30a105280/)
[![GitHub](https://img.shields.io/badge/GitHub-putridpunk-0A2416?style=for-the-badge&logo=github&logoColor=2DFC6F)](https://github.com/putridpunk)
[![FEUP](https://img.shields.io/badge/FEUP-L.EIC-0A2416?style=for-the-badge)](https://sigarra.up.pt/feup/en/CUR_GERAL.CUR_VIEW?pv_curso_id=22841)
[![Location](https://img.shields.io/badge/Porto-Portugal-0A2416?style=for-the-badge&logo=googlemaps&logoColor=2DFC6F)](#)

</div>

---

## About me

I'm in my final year of the **Bachelor in Informatics and Computing Engineering (L.EIC)** at the **Faculty of Engineering of the University of Porto (FEUP)**. I'm interested in the layers that make software work: protocols, operating systems, databases and the interfaces people actually use.

This page collects my coursework. Some projects are public on GitHub; others are still in progress and live in my faculty GitLab until they are ready to show.

- 🎓 **Education:** Bachelor in Informatics and Computing Engineering (L.EIC), FEUP — 2026/2027
- 💼 **Open to:** internships and junior software engineering roles
- 🧠 **Currently deepening:** backend engineering, computer networks and application security
- 📍 **Based in:** Vila Nova de Gaia / Porto, Portugal

---

## Featured projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/putridpunk/RCOM"><img src="assets/projects/rcom.svg" width="100%" alt="RCOM project cover"></a>
      <br/><br/>
      <strong>RCOM — Reliable serial transfer + FTP client</strong><br/>
      <em>C · POSIX · termios</em><br/><br/>
      <strong>Lab 1:</strong> file transfer over a serial link. A link layer with framing, byte stuffing, BCC error control and timeout-based retransmission (<code>alarm</code>/<code>SIGALRM</code>), plus an application protocol of START/DATA/END packets. Includes self-tests for the framing helpers.<br/>
      <strong>Lab 2:</strong> an FTP download client and network configuration experiments.
      <br/><br/>
      <a href="https://github.com/putridpunk/RCOM">Code →</a> · <a href="https://github.com/putridpunk/RCOM/blob/HEAD/lab1/relatorio/Lab1_Report.pdf">Lab 1 report (PDF) →</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/putridpunk/PFL-project-1"><img src="assets/projects/pfl.svg" width="100%" alt="PFL project cover"></a>
      <br/><br/>
      <strong>PFL — Logical calculator</strong><br/>
      <em>Haskell · parser combinators</em><br/><br/>
      Parser and evaluator for propositional logic expressions, built from a small set of parser combinators, with additional local test cases (including whitespace handling).
      <br/><br/>
      <a href="https://github.com/putridpunk/PFL-project-1">Project 1 →</a> · <a href="https://github.com/putridpunk/PFL-project-2">Project 2 →</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/putridpunk/JurisIndex"><img src="assets/projects/jurisindex.svg" width="100%" alt="JurisIndex project cover"></a>
      <br/><br/>
      <strong>JurisIndex — Private legal document library</strong><br/>
      <em>JavaScript · Node.js · Express · Electron · OCR</em><br/><br/>
      Windows desktop app to store, index and search legal documents (PDF, Word, e-mails, scans), including full-text search with the matching page, OCR, annotated excerpts, deadline calculation and PDF/Word export. Fully offline, with automatic backups, an installer and CI. README in Portuguese.
      <br/><br/>
      <a href="https://github.com/putridpunk/JurisIndex">View project →</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/putridpunk/Horizon-Events"><img src="assets/projects/horizon.svg" width="100%" alt="Horizon Events project cover"></a>
      <br/><br/>
      <strong>Horizon Events — Lightweight SIEM</strong><br/>
      <em>Python · FastAPI · SQLAlchemy · React · Docker</em><br/><br/>
      Imports Linux and Windows logs, normalises them into one event format and runs rule-based detections (plus an anomaly model) mapped to MITRE ATT&amp;CK. Alerts and incidents are tracked with a full history and shown in a dashboard. CI on GitHub Actions; all bundled data is synthetic.
      <br/><br/>
      <a href="https://github.com/putridpunk/Horizon-Events">View project →</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/putridpunk/CipherCheck"><img src="assets/projects/cipher.svg" width="100%" alt="CipherCheck project cover"></a>
      <br/><br/>
      <strong>CipherCheck — Password security auditor</strong><br/>
      <em>Python · tkinter · CLI</em><br/><br/>
      Rates password strength with pattern-aware entropy estimation, dictionary and leetspeak detection, and identifies hash formats. Runs fully offline, exports TXT/JSON/HTML reports, ships as a Windows app in 9 languages and has automated tests.
      <br/><br/>
      <a href="https://github.com/putridpunk/CipherCheck">View project →</a>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/putridpunk/Assembly-Calculator"><img src="assets/projects/asm.svg" width="100%" alt="Assembly Calculator project cover"></a>
      <br/><br/>
      <strong>Assembly Calculator</strong><br/>
      <em>x86-64 assembly · Win32 API · GNU assembler</em><br/><br/>
      Scientific calculator written entirely in assembly: expression parser, math engine, number formatter and native Windows GUI, with no C runtime. Supports powers, roots, logarithms, trigonometry (DEG/RAD) and factorials, and includes engine tests.
      <br/><br/>
      <a href="https://github.com/putridpunk/Assembly-Calculator">View project →</a>
    </td>
  </tr>
  <tr>
    <td width="100%" valign="top" colspan="2" align="center">
      <a href="https://github.com/putridpunk?tab=repositories"><img src="assets/projects/more.svg" width="50%" alt="More repositories on GitHub"></a>
      <br/><br/>
      <strong>More on GitHub</strong> · Browse all my public repositories.
      <br/><br/>
      <a href="https://github.com/putridpunk?tab=repositories">Browse repositories →</a>
    </td>
  </tr>
</table>

---

## Tech stack

**Where I've built real projects**

![C](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-47848F?style=flat-square&logo=electron&logoColor=white)
![Assembly](https://img.shields.io/badge/Assembly%20x86--64-6E4C13?style=flat-square)
![Haskell](https://img.shields.io/badge/Haskell-5D4F85?style=flat-square&logo=haskell&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

**Also used in coursework and smaller exercises**

![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel%2012-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![Blade](https://img.shields.io/badge/Blade-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL%2016-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![React Native](https://img.shields.io/badge/React%20Native-61DAFB?style=flat-square&logo=react&logoColor=black)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![WSL](https://img.shields.io/badge/WSL-4D4D4D?style=flat-square&logo=windows&logoColor=white)

**Concepts:** `Computer networks` · `Protocol design` · `Operating systems` · `Application security` · `Relational databases & SQL` · `Web application architecture` · `Human–computer interaction` · `Functional programming` · `Parsing` · `Technical writing`

---

## GitHub in numbers

<div align="center">

<img height="165" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=putridpunk&theme=dark" alt="Pedro's GitHub stats" />
<img height="165" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=putridpunk&theme=dark" alt="Repositories per language" />

<br/>

<img src="https://streak-stats.demolab.com?user=putridpunk&background=151515&border=1E5C38&stroke=2DFC6F&ring=2DFC6F&fire=2DFC6F&currStreakNum=E8FFF0&sideNums=E8FFF0&currStreakLabel=2DFC6F&sideLabels=2DFC6F&dates=9DBFAA" alt="GitHub streak" />

</div>

---

## Education

**Faculty of Engineering, University of Porto (FEUP)** — Porto, Portugal<br/>
**Bachelor in Informatics and Computing Engineering (L.EIC)** · 2026/2027 (final year)

A 3-year, 180-ECTS first-cycle degree offered jointly by **FEUP** and the **Faculty of Sciences of the University of Porto (FCUP)**.

**Coursework (3rd year, 1st semester)**

- **Redes de Computadores (RC)** — Computer Networks → [RCOM](https://github.com/putridpunk/RCOM)
- **Laboratório de Bases de Dados e Aplicações Web (LBAW)** — Databases and Web Applications Laboratory
- **Fundamentos de Segurança Informática (FSI)** — Foundations of Computer Security
- **Programação Funcional e em Lógica (PFL)** — Functional and Logic Programming → [Project 1](https://github.com/putridpunk/PFL-project-1), [Project 2](https://github.com/putridpunk/PFL-project-2)
- **Interação Pessoa-Computador (IPC)** — Human–Computer Interaction

Earlier coursework includes programming fundamentals, discrete mathematics, computer systems fundamentals, algorithms and data structures.

---

## Let's talk

I'm looking for an internship or junior role where I can work on backend systems, networking or security, and keep learning from people who care about doing it properly.

[![LinkedIn](https://img.shields.io/badge/Connect%20on-LinkedIn-0A2416?style=for-the-badge&logo=linkedin&logoColor=2DFC6F)](https://www.linkedin.com/in/pedro-simas-santos-30a105280/)
[![GitHub](https://img.shields.io/badge/Follow-putridpunk-0A2416?style=for-the-badge&logo=github&logoColor=2DFC6F)](https://github.com/putridpunk)

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:050807,50:0F3D24,100:2DFC6F&height=110&section=footer" alt="" />

</div>
