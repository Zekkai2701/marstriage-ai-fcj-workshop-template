---
title: "Week 4 Worklog"
date: 2026-11-02
weight: 4
chapter: false
pre: "<b>1.4.</b> "
---

**Period:** 02/11/2026 – 06/11/2026

### Week 4 Objectives:

- Organize Terraform configuration files cleanly using state management and variables.
- Define the MARSTRIAGE AI scope, terrain classification goals, and frontend/DevOps integration points.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :---: | :--- | :---: | :---: | :--- |
| 2 | **Terraform state & variables:** <br>&emsp; - Study remote state best practices, input variables, and output values <br>&emsp; - Practice keeping environment secrets out of Git | 02/11/2026 | 02/11/2026 | [Video 1](https://youtu.be/YcJ9CZgURM8) |
| 3 | **Project scope alignment:** <br>&emsp; - Break down MARSTRIAGE AI requirements around terrain segmentation and human-in-the-loop review <br>&emsp; - Clarify frontend, API, and cloud worker responsibilities | 03/11/2026 | 03/11/2026 | [Video 2](https://youtu.be/9Pk2J_5qnlk) <br> [Project repository](https://github.com/LUONGDUCTHINH/marstriage-ai) |
| 4 | **Codebase & data loader review:** <br>&emsp; - Inspect the initial repository setup and pinned AI4MARS dataset loader <br>&emsp; - Verify how local data paths map to future cloud storage | 04/11/2026 | 04/11/2026 | [Project foundation](https://github.com/LUONGDUCTHINH/marstriage-ai/commit/69ead1b7dcf894f88905be07dfef9cfc7c76af81) <br> [Pinned AI4MARS loader](https://github.com/LUONGDUCTHINH/marstriage-ai/commit/ba490880390752e7060b55bbfac5c921c3481aab) |
| 5 | **Dataset structure & UI needs:** <br>&emsp; - Review the four terrain labels and input image formats <br>&emsp; - Note how consistent dataset versions keep UI outputs reproducible | 05/11/2026 | 05/11/2026 | [Pinned AI4MARS loader](https://github.com/LUONGDUCTHINH/marstriage-ai/commit/ba490880390752e7060b55bbfac5c921c3481aab) <br> [Project repository](https://github.com/LUONGDUCTHINH/marstriage-ai) |
| 6 | **Architecture & CI checklist:** <br>&emsp; - Audit repository folder layout <br>&emsp; - Draft initial requirements for frontend hosting, API contracts, and automated checks | 06/11/2026 | 06/11/2026 | [Video 3](https://youtu.be/h970ZBgKINg) <br> [Project repository](https://github.com/LUONGDUCTHINH/marstriage-ai) |

### Week 4 Achievements:

- Aligned on the MARSTRIAGE AI repository structure and pinned AI4MARS loader setup.
- Separated input imagery, segmentation masks, and metadata clearly for frontend rendering and storage planning.
- Mapped Terraform configuration hygiene and reproducibility directly into the upcoming AWS deployment plan.

### Learning video

**Terraform Explained in 15 Mins (TechWorld with Nana)** — Core workflow, state, and configuration structure.

{{< youtube h970ZBgKINg >}}

**Learn AWS IAM in less than 10 minutes (AWS Developers)** — Roles, policies, and least-privilege access for project services.

{{< youtube 9Pk2J_5qnlk >}}
