<div align="center">

# Hi, I'm Vijaya Ramarao Bandla 👋

### Independent Developer · IT Professional · Open Source Enthusiast

🇦🇺 Brisbane, Australia

I build software for two kinds of independence: keeping browsing contexts separate
and keeping local services useful when the internet goes down.

[**Last Human**](https://lasthuman.co) · [**Roomtrail Browser**](https://roomtrail.org)

</div>

---

## 📡 [Last Human](https://lasthuman.co) · Radio Edition

**If a provider closes an account, should two people in the same room lose the ability to communicate?**

I believe communication is a right. I also think the best way to protect that right is to share the practical skills behind it. That’s why I built Last Human in Brisbane, starting with an Android phone and a Linux home server.

[**Get v0.3.0**](https://github.com/vijayaramarao/lasthuman/releases/tag/v0.3.0) · [Source](https://github.com/vijayaramarao/lasthuman) · [Interactive demo](https://lasthuman.co/#demo) · [Seven-day Reticulum guide](https://lasthuman.co/#learn)

### From one ping to a radio weather report

My first message was simply `/ping`. Sideband sent it over the local network using LXMF and Reticulum. My server answered **Last Human online.**

Later, an RTL-SDR picked up an amateur radio weather report on 145.175 MHz. A local decoder turned it into a summary I could request from my phone. The radio received the broadcast; the LAN carried my request and the reply. No internet weather API was involved.

A few things I learned along the way:

- **Test with a real phone.** Our first photo got a help message because Sideband treats pictures differently from file attachments. Fixing that let me save the photo and retrieve it again.
- **Check the result, not just the delivery receipt.** I received Git bundles on Android. In a separate automated test, two local nodes exchanged a repository and an update, and the final commits matched.
- **Be precise about “offline”.** The local AI ran with networking disabled. The phone trials used a home LAN whose router still had internet. A separate physical test without an uplink is on the roadmap.

<details>
<summary><strong>Ten modules · what you can try</strong></summary>

| Area | Examples |
|---|---|
| Core & Watch | Check delivery and inspect network paths with `/ping` and `/network`. |
| Library & Drop | Search local notes with `/find power` and retrieve files with `/files`. |
| Intelligence & Home | Ask an optional local model a question or read host power with `/home power`. |
| Rescue & Git | Check voluntary status updates or retrieve a staged Git bundle. No emergency dispatch. |
| Bridge & Lab | Read Meshtastic USB telemetry with `/radio` or simulate a broken link with `/lab recover 30`. |

**Radio Edition:** `/aprs wx` and `/aprs map 24h` show received weather and approximate reported areas. Relays are possible. This is not a range measurement. Two-radio LoRa delivery and HF paths remain future experiments.

</details>

### Help me test the part that matters

Can someone else retrieve a useful note when the usual sign-in service is unavailable? Try it on a spare network and tell me which step needed a better explanation.

[Installation](https://github.com/vijayaramarao/lasthuman/blob/main/INSTALL.md) · [Contribute](https://github.com/vijayaramarao/lasthuman/blob/main/CONTRIBUTING.md) · [Roadmap](https://github.com/vijayaramarao/lasthuman/blob/main/ROADMAP.md) · [Network options](https://lasthuman.co/#links)

Related viewing: [Bypass Your ISP — Data Slayer](https://youtu.be/9lP7bp9KE4s)

---

## 🌐 Roomtrail Browser

**Separate your spaces. Control your browsing.**

[![Website](https://img.shields.io/badge/Website-Roomtrail.org-2563EB?style=for-the-badge)](https://roomtrail.org)
[![Source](https://img.shields.io/badge/Source-GitHub-181717?style=for-the-badge&logo=github)](https://github.com/vijayaramarao/roomtrail-browser)
[![License](https://img.shields.io/badge/License-GPL--3.0--or--later-green?style=for-the-badge)](https://github.com/vijayaramarao/roomtrail-browser)

### Why Roomtrail?

Work, personal browsing, research and everyday activities often end up
mixed together in a single browser environment.

Roomtrail is my attempt to make browsing more organised, transparent
and manageable, without requiring another account or cloud service.

### ✨ Current Features

- 🗂️ Named workspaces with separate local browsing storage
- 📑 Tab management within individual workspaces
- 🛡️ Built-in, best-effort ad and tracker filtering
- ⚙️ Per-site filtering controls
- 🔐 Website permissions denied by default
- 💾 Optional workspace tab restoration, disabled by default
- 🧹 Workspace-specific browsing data cleanup
- 📦 Automated Windows packaging and testing
- 🔍 Open-source development and transparent release criteria

### Privacy by Design

- No built-in application analytics
- No mandatory user accounts
- No cloud synchronisation service
- Local workspace data management
- Bundled filtering rules

Roomtrail is not an anonymity tool. Websites and search providers
still receive normal network information.

### 🛣️ Development Roadmap

| Area | Status |
|------|--------|
| Core browser functionality | ✅ Implemented |
| Workspace storage separation | ✅ Implemented |
| Ad and tracker filtering | ✅ Implemented |
| Optional session restoration | ✅ Implemented |
| Windows packaging automation | ✅ Implemented |
| Accessibility and compatibility testing | 🟡 In progress |
| Security and privacy validation | 🟡 In progress |
| Verified publisher signing | ⚪ Planned |
| Public beta | ⚪ Planned |
| Stable release | ⚪ Future |

> **Development status:** Roomtrail is currently an experimental
> browser under active development. It is not yet recommended for
> sensitive browsing or production use.

### Get Involved

Contributions, constructive feedback and testing assistance are welcome.

- [Explore the source code](https://github.com/vijayaramarao/roomtrail-browser)
- [Report a bug or suggest a feature](https://github.com/vijayaramarao/roomtrail-browser/issues)
- [Follow development](https://github.com/vijayaramarao/roomtrail-browser/pulls)
- [View automated builds](https://github.com/vijayaramarao/roomtrail-browser/actions)
- [Visit Roomtrail.org](https://roomtrail.org)

If you find the project interesting, consider giving it a ⭐.

---

## 🛠️ Technologies & Tools

### Software Development

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-47848F?style=flat-square&logo=electron&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-663399?style=flat-square&logo=css&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square)

### Infrastructure & DevOps

![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Windows](https://img.shields.io/badge/Windows-0078D4?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=flat-square)

### Hardware & Experimentation

![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00878F?style=flat-square&logo=arduino&logoColor=white)
![Home Assistant](https://img.shields.io/badge/Home_Assistant-18BCF2?style=flat-square&logo=homeassistant&logoColor=white)
![IoT](https://img.shields.io/badge/IoT-009688?style=flat-square)
![SDR](https://img.shields.io/badge/Software_Defined_Radio-6A1B9A?style=flat-square)

---

## 🧪 What I'm Exploring

Beyond these projects, I enjoy experimenting with:

- **Artificial Intelligence:** AI agents and practical automation
- **Cybersecurity:** Defensive security and system hardening
- **Self-Hosting:** Local-first services and personal infrastructure
- **IoT:** Connected devices, sensors and embedded systems
- **Networking:** Network monitoring and infrastructure management
- **Radio Technology:** Software-defined radio and signal visualisation
- **Productivity:** Tools that reduce repetitive manual work

---

## 💡 My Development Philosophy

- Privacy should be a design principle, not a marketing feature.
- Users should remain in control of their data.
- Automation should simplify work without sacrificing accountability.
- Security requires continuous testing and improvement.
- Open-source software should be understandable and maintainable.
- Real-world evidence matters more than feature checklists.

---

## 🤝 Let's Collaborate

I'm interested in connecting with developers, security researchers,
designers and technology enthusiasts who share a passion for building
useful and responsible software.

Whether it's reporting an issue, reviewing code, improving
documentation or contributing a new idea, every contribution matters.

---

<div align="center">

### Building independently. Learning continuously. Sharing openly.

**Vijaya Ramarao Bandla**

[GitHub](https://github.com/vijayaramarao) ·
[Last Human](https://lasthuman.co) ·
[Roomtrail.org](https://roomtrail.org) ·
[Roomtrail Browser](https://github.com/vijayaramarao/roomtrail-browser)

🇦🇺 Brisbane, Australia

</div>
