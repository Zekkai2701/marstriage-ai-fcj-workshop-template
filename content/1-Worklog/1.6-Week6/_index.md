---
title: "Week 6 Worklog"
date: 2026-11-16
weight: 6
chapter: false
pre: "<b>1.6.</b> "
---

**Period:** 16/11/2026 – 20/11/2026

### Week 6 Objectives:

- Design non-blocking inference execution using containers and queued worker dispatch.
- Align IAM scoping and Terraform boundaries across ECR, ECS, SQS, and frontend polling flows.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :---: | :--- | :---: | :---: | :--- |
| 2 | **Registry & image lifecycle:** <br>&emsp; - Audit container build tags and ECR image scanning/retention rules <br>&emsp; - Check immutable digests for reproducible deployments | 16/11/2026 | 16/11/2026 | [ECR Docs](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html) |
| 3 | **Worker compute trade-offs:** <br>&emsp; - Contrast ECS Fargate serverless tasks against EC2-backed clusters for CPU inference <br>&emsp; - Review task sizing, startup latency, and cost predictability | 17/11/2026 | 17/11/2026 | [ECS Fargate Docs](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html) |
| 4 | **Queue resilience & DLQ:** <br>&emsp; - Tune SQS visibility timeouts relative to inference runtime <br>&emsp; - Route poison-pill messages to a Dead-Letter Queue for inspection | 18/11/2026 | 18/11/2026 | [SQS DLQ Docs](https://docs.aws.amazon.com/AWSSQueue/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html) |
| 5 | **Async triage orchestration:** <br>&emsp; - Trace upload -> enqueue -> worker execution -> S3 mask output -> UI status polling <br>&emsp; - Define idempotent job keys to prevent duplicate runs | 19/11/2026 | 19/11/2026 | [MARSTRIAGE AI Repo](https://github.com/LUONGDUCTHINH/marstriage-ai) |
| 6 | **IaC & least-privilege roles:** <br>&emsp; - Separate task execution roles, task roles, and queue/bucket policies in Terraform <br>&emsp; - Verify cross-module outputs before E0 integration | 20/11/2026 | 20/11/2026 | [AWS IAM Guide](https://youtu.be/9Pk2J_5qnlk) <br> [Terraform Course Repo](https://github.com/sidpalas/devops-directive-terraform-course) |

### Week 6 Achievements:

- Clarified how ECR digests, ECS task definitions, and SQS retries keep client requests responsive.
- Documented failure-handling and idempotency rules for asynchronous segmentation jobs.
- Prepared IAM and Terraform boundaries ahead of next week's E0 integration checks.

### Learning video

**Learn AWS IAM in less than 10 minutes (AWS Developers)** — Roles, least-privilege boundaries, and avoiding over-broad service permissions.

{{< youtube 9Pk2J_5qnlk >}}
