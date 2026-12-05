# AutoRat — Bug Bounty Reconnaissance Automation

![Language](https://img.shields.io/badge/Language-Python_3-3776AB?style=flat-square&logo=python&logoColor=white)
![Shell](https://img.shields.io/badge/Installer-Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-00FF88?style=flat-square)

**AutoRat** is a Python reconnaissance automation utility designed to streamline initial attack-surface mapping during authorized bug bounty engagements and security assessments.

---

## Reconnaissance Pipeline

Given a target root domain (e.g., `example.com`), `AutoRat.py` creates an isolated target workspace directory and executes the following stages:

1. **ASN & CIDR Enumeration (`bgp.he.net`)** — Queries BGP looking-glass records to extract organization ASNs and IP ranges into `ASN_CIDR.txt`.
2. **Wayback Machine & JS Discovery** — Pulls historical URLs from the Wayback CDX API (`Waybackurls.txt`) and extracts JavaScript asset endpoints (`Js_Endpoints.txt`).
3. **Certificate Transparency (`crt.sh`)** — Queries TLS certificate logs for subdomains (`Crt.txt`).
4. **Active & Passive Subdomain Enumeration** — Orchestrates `subfinder` and `amass` (`Subfinder_output.txt`, `Amass_output.txt`).
5. **HTTP Probing & Visual Recon** — Filters live web hosts with `httprobe` (`Alive.txt`), scans common alternate web ports (`Unique_Endpoints.txt`), and captures visual screenshots via `aquatone`.

---

## Prerequisites

- Python 3.x
- Go toolchain (for `subfinder` and `httprobe`)
- External CLI tools: `subfinder`, `amass`, `httprobe`, `aquatone`

---

## Installation

```bash
git clone https://github.com/HORUS405/AutoRat.git
cd AutoRat

# Install Python dependencies
pip3 install -r requirements.txt

# Install external recon binaries (review setup.sh before running)
chmod +x setup.sh
./setup.sh
```

---

## Usage

```bash
python3 AutoRat.py <target-domain>

# Example
python3 AutoRat.py example.com
```

### Generated Output Structure

```text
<target>/
├── ASN_CIDR.txt
├── Waybackurls.txt
├── Js_Endpoints.txt
├── Crt.txt
├── Subfinder_output.txt
└── Amass_output.txt
```

---

## Disclaimer

This tool is intended strictly for **authorized security testing, bug bounty programs with explicit scope, and educational research**. Always verify target scope and rate limits before running automated reconnaissance.

## License

This project is licensed under the [MIT License](LICENSE).
