---
title: "Week 7 Worklog"
date: 2026-11-23
weight: 7
chapter: false
pre: "<b>1.7.</b> "
---

**Period:** 23/11/2026 – 27/11/2026

### Week 7 Objectives:

- Connect and test the browser demo against the E0 endpoints and storage outputs.
- Improve frontend loading states, error handling, and deployment checks for the web app.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :---: | :--- | :---: | :---: | :--- |
| 2 | **Frontend build & environment config:** <br>&emsp; - Update web demo environment variables and verify the latest E0 commit builds cleanly | 23/11/2026 | 23/11/2026 | [E0 Integration Commit](https://github.com/LUONGDUCTHINH/marstriage-ai/commit/37d01566a6c90ab70e6598415fbea9839dc07951) |
| 3 | **Auth token & API wiring:** <br>&emsp; - Test login flow and attach authorization headers when submitting jobs from the UI | 24/11/2026 | 24/11/2026 | [AWS IAM Guide](https://youtu.be/9Pk2J_5qnlk) <br> [API Gateway Docs](https://docs.aws.amazon.com/apigateway/latest/developerguide/welcome.html) |
| 4 | **Browser upload UX & error states:** <br>&emsp; - Handle direct S3 presigned uploads in the UI with progress indicators and clear messages for expired links or failed requests | 25/11/2026 | 25/11/2026 | [S3 Presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/PresignedUrlUploadObject.html) |
| 5 | **Result viewer & artifact layout:** <br>&emsp; - Render the seven E0 output artifacts cleanly in the web demo and test status polling until completion | 26/11/2026 | 26/11/2026 | [E0 Integration Commit](https://github.com/LUONGDUCTHINH/marstriage-ai/commit/37d01566a6c90ab70e6598415fbea9839dc07951) |
| 6 | **UI responsiveness & Git push:** <br>&emsp; - Measure perceived wait time from upload to rendered result and push finalized frontend updates to GitHub | 27/11/2026 | 27/11/2026 | [MARSTRIAGE AI Repo](https://github.com/LUONGDUCTHINH/marstriage-ai) |

### Week 7 Achievements:

I wired the E0 web demo to the upload and result flows, added clear loading and error states in the browser, and pushed the verified frontend updates to GitHub.

### Learning video

**Learn AWS IAM in less than 10 minutes (AWS Developers)** — Roles, tokens, and least-privilege checks when connecting frontend apps to AWS services.

{{< youtube 9Pk2J_5qnlk >}}
