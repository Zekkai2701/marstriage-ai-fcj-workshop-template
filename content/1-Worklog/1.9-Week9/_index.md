---
title: "Week 9 Worklog"
date: 2026-12-21
weight: 9
chapter: false
pre: "<b>1.9.</b> "
---

**Period:** 21/12/2026 – 27/12/2026

### Week 9 Objectives:

- Align frontend integration, environment boundaries, and CI checks with the E1 release updates.
- Keep deployment verification and GitHub Pages publishing clean using fresh, role-accurate references.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :---: | :--- | :---: | :---: | :--- |
| 2 | **RC6 & UI security checks:** <br>&emsp; - Review RC6 security remediation notes and check frontend config/secrets handling | 21/12/2026 | 21/12/2026 | [AWS IAM Least Privilege](http://www.youtube.com/watch?v=oe2Cj6hMJUg) |
| 3 | **Multi-env & build parity:** <br>&emsp; - Compare staging vs. production environment separation for web builds and deployment gates | 22/12/2026 | 22/12/2026 | [Terraform Multiple Environments](http://www.youtube.com/watch?v=J3xmsC5gWnA) |
| 4 | **Review UI & API contract check:** <br>&emsp; - Verify client-side handling for E1 review states, error fallbacks, and artifact payloads | 23/12/2026 | 23/12/2026 | [GitHub Actions CI/CD](http://www.youtube.com/watch?v=R8_veQiYBjI) |
| 5 | **CI/CD & container checks:** <br>&emsp; - Review automated build/security checks and image-hardening concepts alongside E1 packaging notes | 24/12/2026 | 24/12/2026 | [Docker Multi-Stage Builds](http://www.youtube.com/watch?v=YXdvT02AYqE) |
| 6 | **Release readiness & Git sync:** <br>&emsp; - Summarize remaining E1 frontend/integration gaps and push finalized worklog updates to GitHub | 25/12/2026 | 25/12/2026 | [GitHub Actions CI/CD](http://www.youtube.com/watch?v=R8_veQiYBjI) |

### Week 9 Achievements:

I aligned the frontend config, CI/CD checks, and E1 review-state notes with the latest updates while separating verified UI/build steps from pending E1 rollout gates.

### Learning videos

**AWS least privilege explained: build a least-privilege IAM role with Access Analyzer** — Scoped access checks for app and CI boundaries.

{{< youtube oe2Cj6hMJUg >}}

**GitHub Actions Tutorial - Basic Concepts and CI/CD Pipeline with Docker** — Automated checks and release pipelines.

{{< youtube R8_veQiYBjI >}}

**Optimize Docker Images with Multi-Stage Builds | Hands-On Tutorial** — Leaner builds and smaller attack surfaces.

{{< youtube YXdvT02AYqE >}}

**Terraform Multiple Environments: My Dev, Staging, Prod Setup** — Safe separation across environments.

{{< youtube J3xmsC5gWnA >}}
