<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=800&size=26&pause=1200&color=2E9EF7&center=true&vCenter=true&width=640&lines=Breaks+it.+Fixes+it.+Ships+it.;Threat+model+first%2C+code+second.;Chess+is+just+CTF+with+a+board." alt="typing" />

# VIJAY KUMAR 

### Security  · Backend dev · Packet capture enthusiast

**I don't ship features that can't survive a pentest.**

<a href="#"><img src="https://img.shields.io/badge/Open_to-Collab-2E9EF7?style=flat-square&logo=handshake&logoColor=white" /></a>
<a href="#"><img src="https://img.shields.io/badge/Focus-AppSec_%2B_Infra-1f6feb?style=flat-square&logo=shield&logoColor=white" /></a>
<a href="#"><img src="https://img.shields.io/badge/Timezone-UTC%2B1-333?style=flat-square&logo=clockify&logoColor=white" /></a>

</div>

---

## whoami

```yaml
role:        Security / Backend Dev
does:        [threat modeling, secure SDLC, Go, Rust, Python, CI hardening]
belief:      "The exploit is always in the part nobody reviewed."
hobbies:     [chess, lockpicking, reading RFCs for fun, running]
status:      shipping > talking
```

Average dev writes code and hopes. I write the code, the test, the threat model, then the writeup about why yours failed.

Eight years split between building services and breaking them. I've sat on both sides of the report — red team finding the flaw, blue team writing the detection, dev team shipping the fix. That loop is the whole job.

I care about three things: systems that fail loudly, code that's boring to read, and reviews that catch the thing before the customer does.

---

## what i actually do

<table>
<tr>
<td width="50%" valign="top">

**Build**
- Go + Rust services, gRPC and HTTP
- Auth, sessions, crypto wiring done right
- Postgres schemas that survive scale
- CI pipelines that gate instead of decorate

</td>
<td width="50%" valign="top">

**Break & Defend**
- Threat modeling from day zero
- SAST/DAST + SBOM in the merge path
- Container and IaC hardening
- Detection rules mapped to MITRE ATT&CK

</td>
</tr>
</table>

---

## stack

<div align="center">

![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)

![Postgres](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

![Burp](https://img.shields.io/badge/Burp_Suite-FF6633?style=for-the-badge&logo=burpsuite&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=for-the-badge&logo=wireshark&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-4682B4?style=for-the-badge&logo=nmap&logoColor=white)
![Semgrep](https://img.shields.io/badge/Semgrep-1B2A4A?style=for-the-badge&logo=semgrep&logoColor=white)

![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)

</div>

---

## projects

> Actively maintained. PRs and issues open.

### 🔍 [reconkit](#)
![Rust](https://img.shields.io/badge/-Rust-000?style=flat-square&logo=rust) ![status](https://img.shields.io/badge/status-active-2ea043?style=flat-square)

One-command external recon: subdomain enumeration, TLS fingerprinting, and CVE mapping collapsed into a single JSON report. Built for pipeline use, not screenshots.

### 🍯 [honeypot-mesh](#)
![Go](https://img.shields.io/badge/-Go-00ADD8?style=flat-square&logo=go&logoColor=white) ![status](https://img.shields.io/badge/status-active-2ea043?style=flat-square)

Fleet of low-interaction honeypots that phone home over a mesh. Every hit gets tagged against ATT&CK and piped to Grafana. It exists to make attackers boring to themselves.

### 🚧 [gatekeeper](#)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![status](https://img.shields.io/badge/status-active-2ea043?style=flat-square)

GitHub Action that blocks a merge on SBOM drift, unsigned commits, or a new critical dependency. Security review as a build step instead of a meeting.

### ♟️ [blunderbot](#)
![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white) ![status](https://img.shields.io/badge/status-beta-f0a000?style=flat-square)

Feeds your PGNs to Stockfish and classifies every blunder by type — tactical, positional, time pressure. Then tells you which opening you should stop playing. It's unkind.

### 📡 [wiretap](#)
![Rust](https://img.shields.io/badge/-Rust-000?style=flat-square&logo=rust) ![status](https://img.shields.io/badge/status-active-2ea043?style=flat-square)

PCAP triage for people who don't have four hours. Streams captures, flags beacons, cleartext creds, and weird TLS, and hands you a ranked shortlist of what to look at.

---

## chess

<p align="center">
<img src="https://img.shields.io/badge/Rapid-1680-2E9EF7?style=flat-square&logo=chessdotcom&logoColor=white" />
<img src="https://img.shields.io/badge/Blitz-1455-1f6feb?style=flat-square&logo=lichess&logoColor=white" />
<img src="https://img.shields.io/badge/Opening-Sicilian_Najdorf-333?style=flat-square" />
<img src="https://img.shields.io/badge/Weakness-Endgames_%2C_allegedly-333?style=flat-square" />
</p>

Chess taught me the two habits that pay the rent: calculate before you commit, and assume the other guy sees the line you're hoping he misses.

Sicilian player. Trade into endgames I shouldn't. Blame the opening when it goes wrong. Currently grinding puzzles to fix the part where I blunder at move 31.

---

## the doctrine

1. **Threat model first.** A feature without a threat model is a liability with a UI.
2. **Boring code ships.** Clever code gets reviewed twice and understood never.
3. **Log the thing you'll want at 3am.** Future you is on call.
4. **Fail closed.** Default deny, always.
5. **Read the diff.** All of it. Especially the parts that "can't break anything."

---

## stats

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=doe&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=doe&layout=compact&theme=tokyonight&hide_border=true&langs_count=8" />

<img src="https://streak-stats.demolab.com?user=doe&theme=tokyonight&hide_border=true" />

<img src="https://github-profile-trophy.vercel.app/?username=doe&theme=tokyonight&no-frame=true&column=7&margin-w=8" />

<img src="https://github-readme-activity-graph.vercel.app/graph?username=doe&theme=tokyo-night&hide_border=true&area=true" />

</div>

---

## now

- 🔭 Building `reconkit` v2 — async rewrite, 10x faster scans
- 📚 Reading *The Web Application Hacker's Handbook* for the fourth time
- 🎯 Grinding chess puzzles to fix move 31
- 💬 Ask me about secure design review, Go concurrency, or why your CI is theater

---

<div align="center">

**Reach out: [email](#) · [LinkedIn](#) · [Blog](#)**

*"Everyone has a plan until they get pwned."*

![views](https://komarev.com/ghpvc/?username=doe&style=flat-square&color=2E9EF7)

</div>
