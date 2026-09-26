<!--
  This file is the GitHub PROFILE README. It renders at https://github.com/Fazulsden
  Source of truth for every claim: the private hub at ~/Desktop/Projects/Portfolio
  (02-research/findings.md for findings + disclosure level, 01-identity/ for links).
  Responsible disclosure: name a target only if its Public level is `named`; otherwise
  describe by sector. Never add reproduction detail here.
-->

<h1 align="center">Fazul Al Rehman</h1>
<p align="center"><code>~/</code> Offensive Security Researcher &nbsp;·&nbsp; Bug Bounty Hunter</p>

<p align="center">
  <a href="https://fazulsden.github.io"><img alt="Portfolio" src="https://img.shields.io/badge/portfolio-fazulsden.github.io-3DF08A?style=flat-square&labelColor=0D0F14"></a>
  <a href="https://www.linkedin.com/in/fazulrehmannizamani/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-fazulrehmannizamani-23D0C8?style=flat-square&labelColor=0D0F14"></a>
  <a href="mailto:Fazulrehmannizamanin@gmail.com"><img alt="Email" src="https://img.shields.io/badge/email-contact-58A6FF?style=flat-square&labelColor=0D0F14"></a>
</p>

---

```console
$ whoami
fazul_al_rehman

$ cat profile.json
{
  "role":  "offensive security researcher · full-time bug bounty",
  "focus": ["web", "cloud", "access control", "auth", "web3", "low-level"],
  "edu":   "BS Computer Science, IBA Karachi",
  "based": "Pakistan · works across time zones",
  "status":"open to security roles & engagements"
}
```

I hunt where authentication, access control and trust boundaries break down: the leaked
credential accepted as an insider, the parameter nobody re-checked, the recovery flow that
trusts the wrong answer. I also go lower: confidential-VM attacks, kernel cryptography, and
smart-contract auditing.

### Selected findings

Disclosed responsibly. Targets under active or coordinated disclosure are shown by sector
and severity only; full detail is shared with the vendor and, on request, under NDA.

| Target | Class | Severity | Outcome |
|---|---|---|---|
| **Samsung Pass** | Exposed CI/CD credential → broken auth | `Critical` | **$10k** bounty (Bugcrowd) |
| A Fortune 500 retailer's seller platform | Broken access control (IDOR) → payment redirection | `Critical` | Disclosure in progress |
| Large-scale secret-exposure research | Sensitive data exposure (20k+ secrets, 1,600+ repos) | `High` | Coordinated disclosure |
| A major game publisher | Account-recovery auth bypass | `High` | Reported |
| A global hardware vendor | Broken access control (document authorization) | `Medium` | Reported |
| **IBA Karachi** university portals | Data exposure + auth bypass | `Critical` | Fixed — portal rebuilt |

### Research

- **Confidential VMs** — testbed on AMD EPYC reproducing HECKLER-class hypervisor
  interrupt-injection against SEV-SNP / TDX, plus a guest-side mitigation.
- **Kernel cryptography** — SHA-256 across a kernel module, user space and a custom syscall;
  benchmarked the boundary-crossing cost and the ring-0 attack surface.
- **Web3** — smart-contract auditing on Cantina and Immunefi, with Foundry PoCs.

### Toolkit

![Python](https://img.shields.io/badge/-Python-3DF08A?style=flat-square&labelColor=0D0F14&logo=python&logoColor=3DF08A)
![C](https://img.shields.io/badge/-C%2FC%2B%2B-23D0C8?style=flat-square&labelColor=0D0F14&logo=c&logoColor=23D0C8)
![Solidity](https://img.shields.io/badge/-Solidity-AEB4C0?style=flat-square&labelColor=0D0F14&logo=solidity&logoColor=AEB4C0)
![Linux](https://img.shields.io/badge/-Linux-FFD24D?style=flat-square&labelColor=0D0F14&logo=linux&logoColor=FFD24D)
![Burp](https://img.shields.io/badge/-Web%20pentesting-FF9F43?style=flat-square&labelColor=0D0F14)
![Foundry](https://img.shields.io/badge/-Foundry-FF4D5E?style=flat-square&labelColor=0D0F14)
![QEMU](https://img.shields.io/badge/-QEMU%20%2F%20RE-58A6FF?style=flat-square&labelColor=0D0F14)

`Access control` · `Auth bypass` · `Recon & dorking` · `Reverse engineering` ·
`Binary analysis` · `TEEs (SEV-SNP / TDX)` · `Solidity auditing` · `Applied cryptography`

### Beyond security

CS background with real depth outside security: AI/ML in PyTorch (a bank-facing credit
scoring platform), streaming data pipelines (Spark, Kafka, Airflow), and full-stack builds
(React, Node, Django). It makes me faster at reading unfamiliar codebases for their bugs.

<p align="center"><sub><a href="https://fazulsden.github.io">Full portfolio and CV → fazulsden.github.io</a></sub></p>
