# hacking-apis-lab
# Hacking APIs — Study Notes & Lab Writeups

A personal study repository containing chapter notes, practical lab writeups, custom scripts, and testing checklists based on ***Hacking APIs: Breaking Web Application Programming Interfaces*** by Corey J. Ball (No Starch Press).

> **Note:** This repository does **not** contain any copyrighted text, scans, or direct excerpts from the book. All notes, scripts, and walkthroughs are written in my own words based on hands-on practice.

---

## Tech Stack & Lab Environment

* **Proxy & Interception:** Burp Suite Community / OWASP ZAP
* **API Client:** Postman
* **Fuzzing & Recon:** `ffuf`, `wfuzz`, `gobuster`, `nmap`, `kiterunner`
* **Vulnerable Targets:** OWASP crAPI, vAPI, OWASP Juice Shop (running locally via Docker)
* **Scripting:** Python / Bash / JavaScript

---

## Repository Structure

```text
hacking-apis-lab/
├── notes/              # Chapter-by-chapter summaries and key concepts
├── labs/               # Step-by-step vulnerability writeups and screenshots
├── postman/            # Exported Postman collections (sanitized, no secrets)
├── scripts/            # Automation scripts for API testing (JWT, BOLA, rate limiting)
└── checklists/         # Practical API security testing checklists
