### Hi, I'm Arpit Raj (p0ptr0n)

I'm a CS (AI/ML) student at Polaris School of Technology in Bengaluru. I work on open-source security for cloud-native tooling, mostly CI gates that fail open, GitHub Actions that trust too much, and supply-chain hardening in CNCF projects.

**Where I contribute:**
- **[kubescape](https://github.com/kubescape/kubescape/pulls?q=is%3Apr+state%3Amerged+author%3A1PoPTRoN)** (CNCF): 28 merged PRs across kubescape and kubevuln. These include keyless cosign signing for release assets, Argon2id key derivation for encrypted reports, fail-closed scanning on unknown-severity findings, and blocking shell injection in a composite GitHub Action.
- **[krkn-chaos](https://github.com/krkn-chaos/krkn/pulls?q=is%3Apr+state%3Amerged+author%3A1PoPTRoN)** (CNCF): 10 merged PRs, plus 2 in krkn-ai. These include a GitHub Actions script-injection fix, tempfile security, HTTP connection pooling for health checks, and Prometheus alert validation.
- **[NVIDIA/NemoClaw](https://github.com/NVIDIA/NemoClaw/pulls?q=is%3Apr+state%3Amerged+author%3A1PoPTRoN)**: 6+ merged PRs, credited in the v0.0.57 release. They cover sandbox name validation and egress/proxy hardening.

**Currently working with:** Python, Go, Bash, C, Rust, TypeScript, FastAPI, React, Docker, Kubernetes, GitHub Actions, Prometheus.

**Some things I've built:**
- **pdfaudit**: finds what survives a "redacted" PDF, such as text under black boxes, hidden fonts, old incremental revisions and leaky metadata. It has six detectors, a CI-ready CLI with `--fail-on` severity, and a revision-history recovery algorithm (Python, FastAPI, React/TypeScript).
- **Page Pulse**: a web security and SEO audit service that gives A–F grades. The SSRF guard checks the actual socket connection instead of the URL string, with DNS pinning and re-checks on every redirect (FastAPI, pytest).
- **CloudVault**: a full-stack note-taking app with JWT auth and S3 storage, built with a teammate (FastAPI, MongoDB Atlas, React).
- **Website Looker MCP**: a custom MCP server built with FastMCP.

**Now building:** Trace, a local orchestrator that drives Claude Code on a schedule to fix the bugs I pick, test the fixes, and raise issues and PRs.

Outside of that: Arch Linux daily driver, too many VMs on an M4 Mac, OverTheWire, and bug bounty.

Reach me on [LinkedIn](https://linkedin.com/in/arp1traj) or at [arpitraj.runs-on.dev](https://arpitraj.runs-on.dev).

*If it breaks, I'll learn from it.*

<a href="https://gitroll.io/profile/uIlFvOyGfcmcsT0IaGZS6Eqti7JB3" target="_blank">
  <img src="https://gitroll.io/api/badges/profiles/v1/uIlFvOyGfcmcsT0IaGZS6Eqti7JB3?theme=dark" alt="GitRoll Profile Badge"/>
</a>
