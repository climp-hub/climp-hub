<!-- Hero Cover -->
<p align="center">
  <img src="assets/s3n5e-banner.png" alt="S3N5E — Cybersecurity Researcher & Engineer" width="100%" />
</p>

<h1 align="center">Hi, I'm Kanishq — online as <code>S3N5E</code></h1>

<p align="center">
  <b>Cybersecurity Researcher &amp; Engineer</b> · M.Tech Cyber Security at NFSU, Gandhinagar<br>
  <sub>Offensive Security · AI Security · Digital Forensics</sub>
</p>

<!-- Terminal Session -->
<p align="center">
  <img src="assets/terminal-boot.svg" width="100%" alt="kanishq@s3n5e terminal session" />
</p>

<div align="center">
  <img src="assets/headings/filesystem.svg" alt="~/s3n5e / field-notes" width="100%" align="top" />
</div>

<!-- whoami -->
<details open>
<summary><img src="assets/headings/whoami.svg" alt="whoami.yml" width="96%" align="middle" /></summary>

<br>

Most of my work happens late at night at a desk a lot like the banner above — one screen running packet captures or flight logs, the other open in a terminal, a mug of coffee nearby, and a half-finished hypothesis I'm trying to prove wrong.

I got into cybersecurity because breaking things was fun. I stayed because understanding *why* they break — and how to prove it cleanly — turned out to be the real puzzle. Currently pursuing my **M.Tech in Cyber Security** at **National Forensic Sciences University (NFSU), Gandhinagar**, spending most of my time where **Offensive Security**, **AI Security**, and **Digital Forensics** overlap.

> *Not chasing exploits. Chasing understanding.*
>
> *Curious enough to break it. Patient enough to understand it. Responsible enough to fix it.*

You can also find my write-ups and notes over at [s3n5e.netlify.app](https://s3n5e.netlify.app), or connect on [LinkedIn](https://www.linkedin.com/in/kanishq-290154214/), [ORCID](https://orcid.org/0009-0002-8493-0725), [TryHackMe](https://tryhackme.com/p/S3N5E), and [Hack The Box](https://app.hackthebox.com/profile/1803320).

</details>

<!-- security-arsenal -->
<details>
<summary><img src="assets/headings/security-arsenal.svg" alt="security-arsenal.txt" width="96%" align="middle" /></summary>

<br>

Depending on whether I'm trying to break into a lab box, trace a rogue packet, or validate forensic evidence, this is usually what's running on my machine:

| When I'm... | What I reach for |
|---|---|
| **Testing &amp; Breaking** | `Burp Suite` · `Nmap` · `Metasploit` · `Hashcat` · `MITRE ATT&CK` · `OWASP Top 10` |
| **Investigating Traffic &amp; Logs** | `Arkime` · `Wireshark` · `PCAP analysis` · `UAV telemetry parsing` · `CesiumJS` |
| **Working on AI &amp; Detection** | `Anomaly detection` · `Explainable AI (XAI)` · `Detection rules` · `Multi-agent workflows` |
| **Writing Code &amp; Tinkering** | `Python` · `TypeScript` · `JavaScript` · `C / C++` · `Bash` · `Linux` · `ESP32` |

</details>

<!-- engineering-projects -->
<details>
<summary><img src="assets/headings/engineering-projects.svg" alt="engineering-projects" width="96%" align="middle" /></summary>

<br>

A few things I've been building behind closed doors *(private/prototype builds — architectural summaries only, no source or internal endpoints)* alongside my public repositories:

### `AgentLessSOC` · *Prototype*
Endpoint agents are noisy, fragile, and often the first thing an attacker notices. I started building `AgentLessSOC` to see how much attack behavior can be caught purely off the wire — ingesting raw traffic without touching the host, inspecting HTTP anomalies, and indexing sessions into **Arkime** for fast PCAP investigation.
```text
network tap / pcap ──▶ http & protocol parsers ──▶ detection engine ──▶ arkime & alert triage
```

### `DroneParser` (*Project Parser*) · *Forensic Prototype*
Every drone vendor writes flight logs differently, and in digital forensics a single undocumented mutation breaks chain of custody. `DroneParser` normalizes multi-vendor UAV telemetry into a canonical forensic model with integrity verification, flags flight anomalies, and reconstructs the 3D flight path in **CesiumJS**.
```text
vendor flight logs ──▶ canonical model + integrity hash ──▶ anomaly checks ──▶ cesiumjs 3d replay
```

### `AgentOnTheBeach` · *Architecture Prototype*
Single-prompt LLM agents tend to guess when they should verify. `AgentOnTheBeach` experiments with separating responsibilities across multi-tier autonomous agents — routing work to specialized department agents and forcing outputs through a supervisory review layer before anything moves forward.
```text
task ingress ──▶ orchestrator ──▶ department agents (llm) ──▶ supervisory review ──▶ output
```

### Public Repositories
| Repository | What it is | Stack |
|---|---|---|
| [`climp-hub`](https://github.com/climp-hub/climp-hub) | This profile workspace and automated Contribution City setup | `Markdown` · `SVG` · `GitHub Actions` |
| [`hash-identifier`](https://github.com/climp-hub/hash-identifier) | Small utility for identifying cryptographic and password hash formats | `Python` |
| [`CyberSecurity`](https://github.com/climp-hub/CyberSecurity) | Security scripts and utilities collected along the way | `Python` |
| [`SecurityQuizWebApp`](https://github.com/climp-hub/SecurityQuizWebApp) | Web app for practicing cybersecurity fundamentals | `JavaScript` · `Web` |

</details>

<!-- research -->
<details>
<summary><img src="assets/headings/research.svg" alt="research.bib" width="96%" align="middle" /></summary>

<br>

The engineering builds usually feed straight back into research — trying to make security decisions less opaque and hardware trust less fragile:

- **AI-Powered Vulnerability Assessment** (*ICISPD 2025*) — Exploring metadata-driven vulnerability assessment that pairs anomaly detection with **Explainable AI (XAI)** so risk scores come with human-readable reasoning instead of black-box guesses.
- **SRAM PUF Hardware Authentication** (*NFSU, Gandhinagar*) — Testing whether the natural power-up state of SRAM on off-the-shelf **ESP32** boards is unique and repeatable enough to act as a lightweight hardware fingerprint.
- **Research Record:** [ORCID 0009-0002-8493-0725](https://orcid.org/0009-0002-8493-0725)

</details>

<!-- credentials -->
<details>
<summary><img src="assets/headings/credentials.svg" alt="credentials.pem" width="96%" align="middle" /></summary>

<br>

Milestones picked up along the path from curiosity to formal security engineering:

| Certification | Issuer | Date |
|---|---|---|
| **Certified Red Team Analyst (CRTA)** | Cyberwarfare Labs | 2026-07-12 |
| **Jr Penetration Tester (PT1)** | TryHackMe | 2025-08-26 |
| **eLearnSecurity Junior Penetration Tester (eJPT)** | INE | 2025-05-22 |
| **Certified Ethical Hacker (CEH) Master** | EC-Council | 2024-12-24 |
| **Certified AppSec Practitioner (CAP)** | The SecOps Group | 2024-12-06 |
| **Certified Ethical Hacker (CEH) Practical** | EC-Council | 2024-11-15 |
| **Certified Ethical Hacker (CEH)** | EC-Council | 2024-10-15 |
| **Certified in Cybersecurity (CC)** | ISC² | 2024-02-03 |
| **MTA: Introduction to Programming Using Python** | Microsoft | 2022-01-08 |

</details>

<!-- labs -->
<details>
<summary><img src="assets/headings/labs.svg" alt="labs.ovpn" width="96%" align="middle" /></summary>

<br>

Most of my practical instincts came from getting stuck in lab environments at 2 a.m. and refusing to read the walkthrough until I understood the protocol:

| Platform | Profile | What I've worked through |
|---|---|---|
| **TryHackMe** | [`S3N5E`](https://tryhackme.com/p/S3N5E) | Web application hacking, Burp Suite, pentesting fundamentals, hash cracking, Advent of Cyber 2024 |
| **Hack The Box** | [`1803320`](https://app.hackthebox.com/profile/1803320) | Seasonal labs (Season 8 Silver, Season 6 &amp; 8 Bronze), HTB Academy Broken Authentication &amp; Server-side Attacks |

</details>

<!-- contribution-city -->
<details open>
<summary><img src="assets/headings/contribution-city.svg" alt="contribution-city.svg" width="96%" align="middle" /></summary>

<br>

Outside the window in the cover banner sits a glowing citadel; down here, every commit — public or anonymous private activity — grows its own tower.

<p align="center">
  <img src="assets/contribution-city.svg" alt="S3N5E GitHub Contribution City generated from climp-hub contribution data" width="100%" />
</p>

<p align="center">
  <sub>Built from real <code>climp-hub</code> GitHub activity via <a href="https://github.com/partialHuman/contribution-city"><code>partialHuman/contribution-city</code></a> (<code>v1.3.0</code> · <code>copper-forge</code> · <code>dense-grid</code> · <code>detailed</code> · <code>tall</code>).</sub>
</p>

<details>
<summary><b>Concept Artwork (Non-Data Illustration)</b></summary>

<br>

<p align="center">
  <img src="assets/s3n5e-city-concept.png" alt="Decorative night-city concept artwork" width="100%" />
</p>
<p align="center">
  <sub>Decorative illustration only — not generated from GitHub contribution data.</sub>
</p>

</details>

</details>

<!-- metrics -->
<details>
<summary><img src="assets/headings/metrics.svg" alt="metrics.json" width="96%" align="middle" /></summary>

<br>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=climp-hub&show_icons=true&bg_color=090d14&border_color=1e293b&title_color=38bdf8&icon_color=fbbf24&text_color=e2e8f0&ring_color=4ade80">
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api?username=climp-hub&show_icons=true&bg_color=ffffff&border_color=cbd5e1&title_color=0369a1&icon_color=b45309&text_color=0f172a&ring_color=15803d">
    <img src="https://github-readme-stats.vercel.app/api?username=climp-hub&show_icons=true&bg_color=090d14&border_color=1e293b&title_color=38bdf8&icon_color=fbbf24&text_color=e2e8f0&ring_color=4ade80" alt="GitHub statistics" height="160" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-streak-stats.herokuapp.com/?user=climp-hub&background=090d14&border=1e293b&stroke=1e293b&ring=38bdf8&fire=fbbf24&currStreakNum=e2e8f0&sideNums=4ade80&currStreakLabel=fbbf24&sideLabels=94a3b8&dates=64748b">
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-streak-stats.herokuapp.com/?user=climp-hub&background=ffffff&border=cbd5e1&stroke=cbd5e1&ring=0369a1&fire=b45309&currStreakNum=0f172a&sideNums=15803d&currStreakLabel=b45309&sideLabels=475569&dates=64748b">
    <img src="https://github-readme-streak-stats.herokuapp.com/?user=climp-hub&background=090d14&border=1e293b&stroke=1e293b&ring=38bdf8&fire=fbbf24&currStreakNum=e2e8f0&sideNums=4ade80&currStreakLabel=fbbf24&sideLabels=94a3b8&dates=64748b" alt="GitHub streak statistics" height="160" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=climp-hub&layout=compact&langs_count=8&card_width=460&bg_color=090d14&border_color=1e293b&title_color=38bdf8&icon_color=fbbf24&text_color=e2e8f0&ring_color=4ade80">
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=climp-hub&layout=compact&langs_count=8&card_width=460&bg_color=ffffff&border_color=cbd5e1&title_color=0369a1&icon_color=b45309&text_color=0f172a&ring_color=15803d">
    <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=climp-hub&layout=compact&langs_count=8&card_width=460&bg_color=090d14&border_color=1e293b&title_color=38bdf8&icon_color=fbbf24&text_color=e2e8f0&ring_color=4ade80" alt="Most used languages" />
  </picture>
</p>

</details>

<!-- contact -->
<details>
<summary><img src="assets/headings/contact.svg" alt="contact.toml" width="96%" align="middle" /></summary>

<br>

If you want to talk digital forensics, packet detection, AI security, or why a lab box refused to pop a shell at 3 a.m., I'm around:

| Where | Link |
|---|---|
| **Portfolio &amp; Write-ups** | [s3n5e.netlify.app](https://s3n5e.netlify.app) |
| **LinkedIn** | [linkedin.com/in/kanishq-290154214](https://www.linkedin.com/in/kanishq-290154214/) |
| **ORCID** | [orcid.org/0009-0002-8493-0725](https://orcid.org/0009-0002-8493-0725) |
| **TryHackMe** | [tryhackme.com/p/S3N5E](https://tryhackme.com/p/S3N5E) |
| **Hack The Box** | [app.hackthebox.com/profile/1803320](https://app.hackthebox.com/profile/1803320) |
| **GitHub** | [github.com/climp-hub](https://github.com/climp-hub) |

</details>

<div align="center">
  <img src="assets/headings/filesystem-bottom.svg" alt="~/s3n5e / field-notes" width="100%" />
</div>

<div align="center">
  <img src="assets/headings/devnote.svg" width="100%" alt="devnote.txt — Kanishq" />
</div>
