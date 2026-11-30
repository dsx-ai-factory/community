# Building DSX OS together: 30 days after our first contributor workshop

Our goal was to help partners become lasting contributors and to make it easier to build integrations between their platforms and [DSX OS](https://docs.nvidia.com/dsx#dsx-os). Thirty days later, more than 60% of the external contributors at our [September 30 contributor workshop](https://www.linkedin.com/feed/update/urn:li:activity:7514479530074509312/) had contributed again.

The people who deploy and operate AI factories bring experience that should help shape the software behind them. Our goal is to make contributing that experience to [NVIDIA DSX OS](https://docs.nvidia.com/dsx#dsx-os) a practical, ongoing collaboration.

That was the purpose of our first contributor workshop. We brought partner engineers and NVIDIA maintainers together to work on real issues, review changes and build the relationships that make it easier to keep contributing.

Thirty days later, that collaboration was continuing. 20 of the 33 external contributors had contributed again, and 13 of the 21 pull requests opened during the workshop had been merged. These are early results, but they give us a concrete reason to keep investing in this format and to invite more companies to take part.

## Why a workshop?

NVIDIA DSX is a platform for designing and running AI factories. DSX OS is its open-source layer, spanning cluster setup, GPU management, health checks, recovery and scheduling.

Partners working with this software see opportunities for improvement through their own deployments, integrations and operational requirements. A workshop creates dedicated time to turn those insights into contributions, with maintainers available to answer questions and review work as it happens.

We designed the session around that interaction. Each participating project prepared starter issues in advance, giving engineers a clear place to begin. Maintainers worked alongside participants to help them understand the code and move changes forward.

The goal extended beyond the afternoon: help contributors build the familiarity and connections to continue working with these projects.

## What we built together

Engineers from more than a dozen companies joined NVIDIA maintainers at our headquarters and online, working across 13 projects, including GPU Operator, Container Toolkit, NVSentinel, Topograph and AI Cluster Runtime (AICR).

The work during and after the workshop reflected the different environments and needs partners bring to the community:

- SUSE made GPU Operator [report which operands block readiness](https://github.com/NVIDIA/gpu-operator/pull/2988), then added a [Rancher Fleet deployer](https://github.com/NVIDIA/aicr/pull/3043) to AICR and wrote guides for running on [SUSE Linux Enterprise and RKE2](https://github.com/NVIDIA/aicr/pull/3040) ([NVSentinel guide](https://github.com/NVIDIA/NVSentinel/pull/1958)).
- Red Hat started a [Terraform provider generator](https://github.com/dsx-ai-factory/infra-controller/pull/7218) and an [Ansible collection](https://github.com/dsx-ai-factory/infra-controller/pull/7049) for NVIDIA Infra Controller, while also fixing a [database connection setting](https://github.com/dsx-ai-factory/nv-rms/pull/30).
- HPE improved GPU Operator [diagnostics](https://github.com/NVIDIA/gpu-operator/pull/2985) and [monitoring](https://github.com/NVIDIA/gpu-operator/pull/2987).
- SAP contributed to Topograph.
- Lambda proposed a [CI workflow and test suite](https://github.com/dsx-ai-factory/exemplar-performance/pull/64) for Exemplar Performance.

Partners also offered to help validate Topograph changes on real InfiniBand hardware and shared feedback on roadmaps, releases and governance.

By the end of the day, 33 external contributors had opened 21 pull requests. Activity across the participating repositories including pull requests, issues and comments was approximately 2.9 times the prior daily average.

The activity didn't stop when the day ended. In the 30 days after the workshop, contributors outside NVIDIA opened 217 pull requests across the participating projects, up from 165 in the 30 days before, and the pace has kept rising since.

![Outside contributions and pull requests in the 30 days before the workshop and the two periods after it](images/dsx-os-workshop-30-days-baseline.png)

## What makes this worth repeating

The first workshop gave us a practical model to build on: prepare manageable issues, make maintainers available and follow through after participants leave.

We have already repeated it. On November 9, we ran the same format at KubeCon North America in Salt Lake City, with a contribution sprint, live maintainer review and a Show and Tell ([event article](kubecon-2026-dsx-os-contributor-workshop.md)). On December 16, we are bringing it to NVIDIA Run:ai and its related projects, in person at NVIDIA headquarters in Santa Clara and online ([registration and agenda](run-ai-contributor-workshop.md)). Each event has a different focus and set of projects, but the core stays the same: real issues, maintainers in the room and time for partners to share what they learn, bring their integration requests, and do hands-on integrations during and after the workshop.

It also showed us where we need to improve. Some pull requests still await review, and closing those gaps is part of sustaining the relationships we started. Partner feedback is also helping shape clearer release and governance processes.

These first 30 days give us confidence that the format works as a starting point for continued contribution. The next step is to make that experience available to more teams.

## Join a future workshop or get involved now

We invite more companies to bring their engineers, deployment experience and ideas to future DSX OS contributor workshops. Whether your team has a specific integration to improve or is looking for its first contribution, working directly with maintainers creates a practical place to start.

Explore the [DSX AI Factory projects](https://github.com/dsx-ai-factory), look for newcomer issues and let us know in the [community repository](https://github.com/dsx-ai-factory/community) if your company would like to participate in a future workshop.

Help shape the software your team depends on and build the relationships to keep improving it together.

Join the [DSX-ai-factory](https://inviter.co/dsx-ai-factory) Slack org, then reach out to the core team in our [Slack channel](https://dsx-ai-factory.slack.com/archives/C0CN3DSP7E2).

---

© 2026 NVIDIA Corporation. All rights reserved. NVIDIA, the NVIDIA logo, and other NVIDIA product and service names are trademarks and/or registered trademarks of NVIDIA Corporation in the U.S. and other countries and regions. Other company, product, and service names may be trademarks of their respective owners.
