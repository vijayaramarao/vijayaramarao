<div align="center">

# Hi, I'm Vijaya Ramarao Bandla 👋

### Independent Developer · IT Professional · Open Source Enthusiast

🇦🇺 Brisbane, Australia

I build software for two kinds of independence: keeping browsing contexts separate
and keeping local services useful when the internet goes down.

[**Last Human**](https://lasthuman.co) · [**Roomtrail Browser**](https://roomtrail.org)

</div>

---

## 📡 Last Human

**When the internet goes dark, stay connected.**

[![Release](https://img.shields.io/badge/Release-v0.2.0-ED7136?style=for-the-badge)](https://github.com/vijayaramarao/lasthuman/releases/tag/v0.2.0)
[![Demo](https://img.shields.io/badge/Interactive_Demo-Last_Human-182624?style=for-the-badge)](https://lasthuman.co/#demo)
[![Code](https://img.shields.io/badge/Source-GitHub-181717?style=for-the-badge&logo=github)](https://github.com/vijayaramarao/lasthuman)

**31 December 2026 · Brisbane** — I released Last Human v0.2.0 with ten experimental modules.

The question behind it was simple: **if my internet connection disappeared, what could my phone still do with the computer sitting in my house?**

I started with a single message. I typed `/ping` into Sideband on Android, and my Linux server replied: **Last Human online.** That same conversation now lets me fetch a file, search field notes, ask a local AI a question or retrieve a Git update.

### How it works

**Android · Sideband → signed LXMF messages over Reticulum → Linux home server**

The phone and server communicate over local Wi-Fi. The basic setup needs neither a dedicated radio nor an AI model. I run optional local inference with Llama 3.2 3B in a container with networking disabled.

### Beyond Wi-Fi: mesh, LoRa and packet radio

A two-word check-in and a Git repository have very different bandwidth needs. That’s why I’m exploring several ways to move information when a conventional connection isn’t available.

- **Reticulum over Wi-Fi and Ethernet · Tested.** My Android phone and wired Linux server exchanged signed messages and files over the home LAN.
- **Meshtastic and LoRa · Monitoring.** I connected an M5Stack Unit-C6L over USB. I can check its radio status from Sideband and simulate a three-node mesh, but Last Human doesn’t forward messages onto Meshtastic.
- **APRS · Research.** The Automatic Packet Reporting System carries short messages, positions and telemetry over amateur radio. I’m interested in uses like local weather reports. APRS traffic can be public, and v0.2.0 has no APRS gateway.
- **RNode and HF radio · Future tests.** I want to test native Reticulum links over LoRa and explore longer-distance HF paths. I haven’t measured over-the-air range yet.

**[Visit lasthuman.co](https://lasthuman.co)** · [Try ten commands](https://lasthuman.co/#demo) · [Compare network options](https://lasthuman.co/#links) · [Set up your first node](https://lasthuman.co/#setup)

### Three moments from the first field test

- **A six-second answer.** I asked why the sky is blue. The model on my home server explained Rayleigh scattering in about six seconds in that trial.
- **A photo that exposed a bug.** My first picture got a help message instead of a receipt. Sideband handles inline images differently from ordinary files. After fixing that, I saved a 2,674-byte WebP on the server and retrieved it on Android.
- **Git without a remote server.** My phone received a demo repository and an incremental update. A separate automated test cloned the first bundle, applied the second and verified that both copies reached the same commit.

<details>
<summary><strong>Explore all ten modules and example commands</strong></summary>

| Module | What it does | Try it |
| --- | --- | --- |
| Core | Checks the signed messaging link | `/ping` |
| Watch | Reports interfaces and known paths | `/network` |
| Intelligence | Answers questions using a local model | `/ask Why is the sky blue?` |
| Drop | Stores and retrieves small files per sender | `/files` |
| Library | Searches local field notes | `/find power` |
| Bridge | Reads Meshtastic radio telemetry over USB | `/radio` |
| Lab | Simulates outages, retries and expiry | `/lab recover 30` |
| Rescue | Lists voluntary check-ins that expire after an hour | `/rescue list` |
| Home | Reads Linux host power and battery status | `/home power` |
| Git | Lists Git bundles staged for offline retrieval | `/git list` |

</details>

**What’s tested:** Android and Linux on a home LAN, plus a separate installation and messaging test with networking disabled. The home router still had internet during the phone tests. The M5Stack Unit-C6L integration reads telemetry only. Two-radio delivery remains untested, and check-ins do not dispatch emergency alerts.

[Installation guide](https://github.com/vijayaramarao/lasthuman/blob/v0.2.0/INSTALL.md) · [Release notes](https://github.com/vijayaramarao/lasthuman/releases/tag/v0.2.0) · [Licensing](https://github.com/vijayaramarao/lasthuman/blob/v0.2.0/LICENSING.md) · [Report a field test](https://github.com/vijayaramarao/lasthuman/issues)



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
