# writeups

Long-form advisories for vulnerabilities I've discovered and disclosed.
Each file reconstructs the finding from the researcher's side of the screen —
how the issue was found, the attack chain, vendor interaction, and the fix.

Portfolio and short index: **[nel-droid.github.io/Resume](https://nel-droid.github.io/Resume/)**

---

## Index

| Date | CVE | Product | Writeup |
|---|---|---|---|
| Oct 2026 | [CVE-2026-105835](https://www.cve.org/CVERecord?id=CVE-2026-105835) | Planka — MFA brute-force (9.1) | *soon* |
| Aug 2026 | [CVE-2026-71206](https://www.cve.org/CVERecord?id=CVE-2026-71206) | Shiori — stale JWT (8.3) | [`shiori-cve-2026-71206.md`](advisories/shiori-cve-2026-71206.md) |
| Oct 2026 | [CVE-2026-106056](https://www.cve.org/CVERecord?id=CVE-2026-106056) | Rundeck — command injection (7.7) | *soon* |
| Oct 2026 | [CVE-2026-105834](https://www.cve.org/CVERecord?id=CVE-2026-105834) | Rundeck — path traversal (7.1) | *soon* |
| Aug 2026 | [CVE-2026-73529](https://www.cve.org/CVERecord?id=CVE-2026-73529) | Plainpad — brute-force (6.9) | *soon* |
| Aug 2026 | [CVE-2026-72585](https://www.cve.org/CVERecord?id=CVE-2026-72585) | Grafana — authz bypass (6.5) | [`grafana-cve-2026-72585.md`](advisories/grafana-cve-2026-72585.md) |
| Aug 2026 | [CVE-2026-71205](https://www.cve.org/CVERecord?id=CVE-2026-71205) | changedetection.io — brute-force (6.5) | *soon* |
| Aug 2026 | [CVE-2026-71204](https://www.cve.org/CVERecord?id=CVE-2026-71204) | changedetection.io — mass-assignment (6.2) | *soon* |
| Dec 2026 | [CVE-2026-73525](https://www.cve.org/CVERecord?id=CVE-2026-73525) | Hi.Events — formula injection (6.1) | *soon* |
| Aug 2026 | [CVE-2026-71203](https://www.cve.org/CVERecord?id=CVE-2026-71203) | changedetection.io — schema disclosure (5.3) | *soon* |
| Dec 2026 | [CVE-2026-73528](https://www.cve.org/CVERecord?id=CVE-2026-73528) | BookLore — missing authorization (4.3) | *soon* |

Each writeup lives in [`advisories/`](advisories/), with its own PoC under
[`research/`](research/) when the exploit code is more involved than a one-liner.

---

## Disclosure

Coordinated through **[VulnCheck](https://vulncheck.com)** (primary) and
**[Turan Security](https://turansec.com)**. Vendor is always notified first;
writeups land only after a patched release.

## Author

Eldor Nabijonov · [Portfolio](https://nel-droid.github.io/Resume/) ·
[LinkedIn](https://www.linkedin.com/in/eldor-nabijonov/) · [GitHub](https://github.com/Nel-droid)
