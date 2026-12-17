# Deck the Halls with Pull Requests: Recap of the Run:ai Contributor Workshop

Building on the momentum from our [first contributor workshop in September](https://github.com/dsx-ai-factory/community/blob/main/articles/dsx-os-contributor-workshop-30-days-later.md) and our [KubeCon North America workshop in Salt Lake City](https://github.com/dsx-ai-factory/community/blob/main/articles/kubecon-2026-dsx-os-contributor-workshop.md), we wrapped up the third DSX OSS Contributor Workshop on December 16 at NVIDIA headquarters in Santa Clara, with partners joining both in person and online. This workshop centered on [NVIDIA Run:ai](https://github.com/dsx-ai-factory/run-ai) and its ecosystem of related open-source projects. The [registration and agenda](https://github.com/dsx-ai-factory/community/blob/main/articles/run-ai-contributor-workshop.md) describe how the day was planned.

## The day in numbers

The workshop helped grow awareness of, and build momentum around, the Run:ai open-source projects. During the day, 52 contributors opened 79 pull requests and 20 issues, and left 152 comments. Compared with a 30-day baseline, the overall activity for the day was up 8x (251 vs. 30).

| | Workshop day | 30-day baseline | Change |
| --- | --- | --- | --- |
| Pull requests | 79 | 7 | up 10x |
| Issues | 20 | 5 | up 4x |
| Comments on pull requests and issues | 152 | 18 | up 8.5x |
| All activity | 251 | 30 | up 8x |
| First-time contributors | 29 | 1.4 | up about 21x |

Contributors joined from 30 companies, including Nirmata, PayPal, Fireworks AI, HPE, Spectro Cloud, SUSE, Lambda, Mirantis, Salesforce, Upbound, Broadcom, Cisco, Dell, Nutanix and Red Hat.

## What we heard

A first-time contributor to KAI Scheduler told us, "everyone was very friendly, approachable and helped clarify issues." Several people who have been contributing to these projects for a while were excited to meet the maintainers in person. Open source is as much about people as it is about technology, and building together with the community is how these projects get better. It was great to see partners helping shape the Run:ai roadmap.

## What contributors worked on

Each project ran its own sprint and shared what happened in a Show and Tell at the end of the day.

- **[NVIDIA Run:ai](https://github.com/dsx-ai-factory/run-ai):** About 45 contributors opened 9 pull requests and shaped the roadmap with feedback from partners and ISVs who build on Run:ai. The maintainers had conversations with partners who embed Run:ai in their own solutions and saw real use cases. Broadcom (VMware) contributed private-registry image pulls, Cisco is running training and inference on one cluster with time-sliced compute fractions, and Mirantis would like to develop a generic k0rdent recipe that installs Run:ai as a bundle.
- **[KAI Scheduler](https://github.com/kai-scheduler/KAI-Scheduler), [KAI Resource Management](https://github.com/kai-scheduler/kai-resource-management) and [GPU Fractioning Operator](https://github.com/kai-scheduler/gpu-fractioning):** 23 pull requests were opened, and one has already merged. About 20 issues were claimed, each with a written plan. Roadmap input prioritized the multi-cluster use case, which pushes the Reservation API forward. Network connectivity and failure detection is a hot topic, and there was a lot of interest in GPU sharing and in how the KAI Scheduler interacts with Snapshot.
- **[Workload Map](https://github.com/dsx-ai-factory/workload-map):** Contributors opened 3 pull requests and started collaboration discussions with Nirmata (Kyverno) and the Open Compute Project.
- **[Model Streamer](https://github.com/dsx-ai-factory/model-streamer):** Eight new contributors opened 24 pull requests that improve setup, documentation and object-storage downloads.
- **[Snapshot](https://github.com/ai-dynamo/snapshot):** 16 contributions came in: 6 pull requests, 6 issues and 4 issue comments. An S3 permission fix and improved error handling and observability have already shipped.
- **[Grove](https://github.com/ai-dynamo/grove):** Four contributors shaped the design of the next workload API for AI, with follow-up on Kubernetes platform integrations.

## Thank you

Thank you to all of our engineering and product partners, who showed up with their expertise, energy and commitment and made the day a success. Thank you also to the NVIDIA maintainers, product managers and event team who made it run smoothly.

## Join the next one

If you would like to build and grow an open-source community around a DSX project, or bring your company to a future workshop, join the [dsx-ai-factory](https://inviter.co/dsx-ai-factory) Slack org, then reach out to the core team in our [Slack channel](https://dsx-ai-factory.slack.com/archives/C0CN3DSP7E2). You can also explore the [DSX AI Factory projects](https://github.com/dsx-ai-factory) and look for newcomer issues any time.

Happy holidays!

---

Unless otherwise noted, documentation and assets are licensed under CC-BY-4.0, and source code under Apache-2.0. Contributors retain copyright in their contributions. Trademarks and logos remain the property of their respective owners; no trademark rights are granted.
