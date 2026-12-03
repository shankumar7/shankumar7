<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="header-dark.svg?v=2">
    <img alt="Shan Kumar" src="header-light.svg?v=2" width="1000">
  </picture>

  <p>
    <a href="https://shankumar.is-a.dev">Portfolio</a> &nbsp;·&nbsp;
    <a href="https://blog.shankumar.is-a.dev/">Blog</a> &nbsp;·&nbsp;
    <a href="https://www.linkedin.com/in/shankumar7">LinkedIn</a> &nbsp;·&nbsp;
    <a href="https://www.kaggle.com/pittashankumar">Kaggle</a> &nbsp;·&nbsp;
    <a href="https://x.com/shankumar_7">X</a> &nbsp;·&nbsp;
    <a href="mailto:shankumarpitta714@gmail.com">Email</a>
  </p>
</div>

<br>

<img align="right" src="about.webp" alt="Shan Kumar" width="170" />

I'm Shankumar, a Computer Science (Data Science) undergraduate at CMR College of Engineering & Technology, Hyderabad.

I founded **ClassCom**, an academic platform used by more than 2,100 students, and recently completed an AR/VR development internship at the Simulator Development Division, MCEME (Ministry of Defence). I also lead the Board of IT on the 2026–27 Student Council.

Most of what I build sits between products and security: mobile apps, self-hosted tools, and IoT systems that have to be trustworthy by default.

<br clear="right">

### Selected work

<details>
<summary><b>SignNet II</b> &nbsp; Real-time, two-way translation between sign language and English</summary>
<br>
<img src="https://shankumar.is-a.dev/projects/signnet-ii/app.webp" width="420" alt="SignNet II recognising a sign and building a sentence">
<p>Reads American Sign Language from a webcam and writes it as English, and turns typed English back into signs. It tracks both hands and the upper body, so it knows where a sign is made, not just the hand shape. 89% accuracy under grouped cross-validation, on an ordinary laptop CPU, with tests in CI.</p>
<p><sub>Python, MediaPipe, scikit-learn, OpenCV</sub> &nbsp;·&nbsp; <a href="https://github.com/shankumar7/signnet-ii">Repository</a> &nbsp;·&nbsp; <a href="https://shankumar.is-a.dev/projects/signnet-ii">Project page</a></p>
</details>

<details>
<summary><b>Reva</b> &nbsp; Encrypted chat for two people, hidden inside a working calculator</summary>
<br>
<img src="https://raw.githubusercontent.com/shankumar7/Reva/main/docs/screenshots/overview.png" width="340" alt="Reva">
<p>Enter a code and press equals to open a private space for two: messages, photos, voice notes and voice calls. Encryption happens on the phones, and the self-hosted server only relays sealed messages. No accounts, no phone numbers, no analytics.</p>
<p><sub>React Native, TypeScript, WebRTC, Docker</sub> &nbsp;·&nbsp; <a href="https://github.com/shankumar7/Reva">Repository</a> &nbsp;·&nbsp; <a href="https://shankumar.is-a.dev/projects/reva">Project page</a></p>
</details>

<details>
<summary><b>DigiPiClock</b> &nbsp; A Raspberry Pi desk clock that also runs a NAS and the room</summary>
<br>
<img src="https://raw.githubusercontent.com/shankumar7/DigiPiClock/main/docs/screenshots/clock.png" width="300" alt="DigiPiClock">
<p>A touchscreen clock with timers and Google Tasks that also shares USB drives over the network and controls a smart fan, a TV and a desk monitor. A companion Android app handles files and remote control from anywhere.</p>
<p><sub>Java, Python, Raspberry Pi</sub> &nbsp;·&nbsp; <a href="https://github.com/shankumar7/DigiPiClock">Repository</a> &nbsp;·&nbsp; <a href="https://shankumar7.github.io/DigiPiClock/">Website</a> &nbsp;·&nbsp; <a href="https://shankumar.is-a.dev/projects/digipiclock">Project page</a></p>
</details>

<details>
<summary><b>Army Leave Management</b> &nbsp; LAN-based leave approval system with a four-stage officer workflow</summary>
<p>A single host on the local network serves the whole system, so other devices only need a browser. Personnel apply for leave, unit staff verify it, and it moves through four approving officers before a leave certificate is issued as a PDF. Includes role-based access, JWT authentication and an audit log. Built with Manaswini Tanniru as a prototype with fictional data.</p>
<p><sub>React, Node.js, Express, MySQL, Tailwind CSS</sub> &nbsp;·&nbsp; <a href="https://github.com/mnsvi9/army-leave-management">Repository</a> &nbsp;·&nbsp; <a href="https://shankumar.is-a.dev/projects/army-leave-management">Project page</a></p>
</details>

<details>
<summary><b>Swan</b> &nbsp; Android app for saving Instagram posts, reels and stories</summary>
<br>
<img src="https://raw.githubusercontent.com/shankumar7/Swan/main/screenshots/home.png" width="120" alt="Swan">
<img src="https://raw.githubusercontent.com/shankumar7/Swan/main/screenshots/results_dark.png" width="120" alt="Swan, dark theme">
<p>Share a link from Instagram and save every photo and video at full resolution. Runs entirely on the phone, with light and dark themes and in-app updates.</p>
<p><sub>Kotlin, Jetpack Compose</sub> &nbsp;·&nbsp; <a href="https://github.com/shankumar7/Swan">Repository</a> &nbsp;·&nbsp; <a href="https://shankumar.is-a.dev/projects/swan">Project page</a></p>
</details>

<details>
<summary><b>Skelp</b> &nbsp; Offline IPL-style player auction game for friends</summary>
<p>One phone hosts and everyone joins over Wi-Fi or a hotspot, no internet required. Real auction rules: purses, bid increments, overseas limits, retentions and right-to-match cards.</p>
<p><sub>TypeScript, React Native, Firebase</sub> &nbsp;·&nbsp; <a href="https://github.com/shankumar7/skelp">Repository</a> &nbsp;·&nbsp; <a href="https://shankumar.is-a.dev/projects/skelp">Project page</a></p>
</details>

<details>
<summary><b>ChitFlow</b> &nbsp; Mobile app for running chit fund savings groups</summary>
<p>Tracks groups, members, monthly auctions and payments, calculates dividends and commission automatically, and keeps every organiser's phone in sync in real time.</p>
<p><sub>React Native, Expo, Firestore</sub> &nbsp;·&nbsp; <a href="https://github.com/shankumar7/ChitFlow">Repository</a> &nbsp;·&nbsp; <a href="https://shankumar.is-a.dev/projects/chitflow">Project page</a></p>
</details>

<details>
<summary><b>Snippet Scanner</b> &nbsp; Static checks for the OWASP Top 10</summary>
<p>Scans code snippets, web pages and dependency files against 40+ rules covering all ten OWASP categories, and explains each finding with a fix. Backed by 98 automated tests.</p>
<p><sub>Python, Flask</sub> &nbsp;·&nbsp; <a href="https://github.com/shankumar7/Snippet-scanner">Repository</a> &nbsp;·&nbsp; <a href="https://snippet-scanner.pages.dev">Live demo</a> &nbsp;·&nbsp; <a href="https://shankumar.is-a.dev/projects/snippet-scanner">Project page</a></p>
</details>

<details>
<summary><b>SocketVault</b> &nbsp; Secure file transfer in C with raw sockets and TLS</summary>
<p>A file vault in C on POSIX sockets: its own transfer protocol with TLS, an access token and SHA-256 checks, a hand-written HTTP API and a React dashboard. 21 end-to-end tests attack it in CI under AddressSanitizer.</p>
<p><sub>C, OpenSSL, pthreads, React</sub> &nbsp;·&nbsp; <a href="https://github.com/shankumar7/SockerVault">Repository</a> &nbsp;·&nbsp; <a href="https://shankumar.is-a.dev/projects/socketvault">Project page</a></p>
</details>

<details>
<summary><b>More</b> &nbsp; LendSwift, The Folio Club, Air Quality Monitor, AuraLearn</summary>
<br>

- [**LendSwift**](https://github.com/shankumar7/Lendshift): eight-step loan application with live EMI calculation and saved progress
- [**The Folio Club**](https://github.com/shankumar7/thefolioclub): open-source gallery of developer portfolios, built and checked by CI
- [**Air Quality Monitor**](https://github.com/shankumar7/clean): ESP32 particulate sensor with a web dashboard and automatic ventilation
- [**AuraLearn**](https://github.com/shankumar7/Auralearn): study platform with quizzes, summaries and spaced repetition

</details>

<p><sub>Every project, with screenshots and details: <a href="https://shankumar.is-a.dev/projects">shankumar.is-a.dev/projects</a></sub></p>

<br>

### Experience

| Role | Organisation | Period |
|:--|:--|--:|
| **Founder & Full-Stack Developer** | [ClassCom](https://classcom.tech) | 2025 – Present |
| **Head, Board of Information Technology** | CMRCET Student Council | 2026 – Present |
| **Campus Crew Lead** | HackerRank | 2026 – Present |
| **Google Student Ambassador** | Google | 2026 – Present |
| **Lead Mentor** | Atal Tinkering Labs | 2026 – Present |
| **AR/VR Development Intern** | Simulator Development Division, MCEME | 2026 |
| **Full-Stack Engineering Intern** | SheCan Foundation | 2026 |

### Recognition

First place at CMR AVISHKAR 1.0 among 78 teams, first prize in the Agentic AI track at AI HackX MRDU, and winner of CodeStorm 2K26 and the Smart India Hackathon internal round. Seven wins across more than twenty hackathons.

### Toolkit

**Languages** &nbsp; C++, Java, Python, JavaScript, TypeScript, Kotlin<br>
**Product** &nbsp; React, Next.js, Node.js, React Native, Jetpack Compose, Firebase<br>
**Systems** &nbsp; ESP32, Raspberry Pi, MQTT, Docker, Google Cloud<br>
**Security & AI** &nbsp; OWASP, applied cryptography, TinyML, edge inference

<br>

<div align="center">
  <sub>Open to internships and collaborations · <a href="mailto:shankumarpitta714@gmail.com">shankumarpitta714@gmail.com</a></sub>
  <br><br>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="footer-dark.svg?v=1781461115">
    <img alt="Thanks for visiting" src="footer-light.svg?v=1781461115" width="1000">
  </picture>
</div>
