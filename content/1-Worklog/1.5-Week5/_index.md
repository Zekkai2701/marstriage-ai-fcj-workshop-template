---
title: "Week 5 Worklog"
date: 2026-11-09
weight: 5
chapter: false
pre: "<b>1.5.</b> "
---

**Period:** 09/11/2026 – 13/11/2026

### Week 5 Objectives:

- Map AI4MARS inference constraints onto AWS compute, storage, and state boundaries.
- Structure modular Terraform definitions and frontend-friendly artifact contracts.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :---: | :--- | :---: | :---: | :--- |
| 2 | **Input pipeline & classes:** <br>&emsp; - Audit preprocessing steps for the four Martian terrain labels <br>&emsp; - Standardize tensor shapes and normalization rules to prevent train/serve skew | 09/11/2026 | 09/11/2026 | [MARSTRIAGE AI Repo](https://github.com/LUONGDUCTHINH/marstriage-ai) |
| 3 | **Inference vs. training sizing:** <br>&emsp; - Contrast batch training workloads with latency-sensitive inference endpoints <br>&emsp; - Estimate vCPU, RAM, and model weight packaging needs | 10/11/2026 | 10/11/2026 | [AWS IAM Guide](https://youtu.be/9Pk2J_5qnlk) <br> [MARSTRIAGE AI Repo](https://github.com/LUONGDUCTHINH/marstriage-ai) |
| 4 | **Object storage guardrails:** <br>&emsp; - Design S3 prefix conventions for raw uploads, weights, and mask outputs <br>&emsp; - Review encryption, lifecycle rules, and least-privilege bucket access | 11/11/2026 | 11/11/2026 | [S3 Docs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) |
| 5 | **Job tracking & metadata:** <br>&emsp; - Model DynamoDB partition/sort keys for async triage jobs <br>&emsp; - Keep large imagery in S3 while storing status, timestamps, and versions in DB | 12/11/2026 | 12/11/2026 | [DynamoDB Docs](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Introduction.html) |
| 6 | **IaC modules & outputs:** <br>&emsp; - Group Terraform resources with explicit dependencies and clean outputs <br>&emsp; - Align exported IDs/ARNs with frontend and CI/CD environment wiring | 13/11/2026 | 13/11/2026 | [Terraform Course Repo](https://github.com/sidpalas/devops-directive-terraform-course) |

### Week 5 Achievements:

I outlined S3 prefix conventions, job-state separation for UI polling, and clean Terraform outputs to wire environment configs into the web app.

### Learning video

**Learn AWS IAM in less than 10 minutes (AWS Developers)** — Identity boundaries and least-privilege access for service-to-service calls.

{{< youtube 9Pk2J_5qnlk >}}
