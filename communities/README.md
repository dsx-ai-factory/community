# DSX AI Factory Communities

This page lists the open communities for DSX AI Factory projects, with the coordinates you need to take part: Slack channel, mailing list, meetings, meeting notes, and a public Drive folder for notes, recordings, and slides.

Everyone is welcome. You do not need to work at NVIDIA, be a customer, or have contributed before. Participation is governed by the [Code of Conduct](../CODE_OF_CONDUCT.md).

## How to join

1. **Slack:** request an invite to the DSX AI Factory Slack workspace at [inviter.co/dsx-ai-factory](https://inviter.co/dsx-ai-factory), then join the community's channel listed below.
2. **Mailing list:** join the community's mailing list listed below to receive meeting invites and announcements.
3. **Calendar:** follow the [DSX AI Factory Community calendar](https://calendar.google.com/calendar/embed?src=c_d83d62cba35a7b67c739c701dd77122feefff93389c4cc83b5c2b1d224c07c75%40group.calendar.google.com) for meetings across communities.

To learn how meetings run, see [community-meetings.md](community-meetings.md).

## Communities

| Community | Slack | Mailing list | Meetings | Notes | Drive folder |
| --- | --- | --- | --- | --- | --- |
| [NVIDIA GPU Operator](#nvidia-gpu-operator) | `#gpu-operator` | [gpu-operator@dsxaifactory.com](https://groups.google.com/a/dsxaifactory.com/g/gpu-operator) | [Monthly, second Tuesday, 9:00 AM PT](https://meet.google.com/qss-pkjd-biw) | [Notes](https://docs.google.com/document/d/1rHtnDgfv1IRiFmGpOrc7v1MGVfeCo2ASzWZOmKscyyg/edit) | [Folder](https://drive.google.com/drive/folders/1o7_A5w-Hq1jNgnwOj8Q415LLxlmLwNla) |
| [NVIDIA DSX K8s Cluster Management](#nvidia-dsx-k8s-cluster-management) | `#nvidia-dsx-k8s-cluster-management` | To be announced | To be announced | [Notes](https://docs.google.com/document/d/1l5jWUBUG5ZkuZTFFT55T1qpoIN7VCXoU0dAZu0LE4UQ/edit) | [Folder](https://drive.google.com/drive/folders/1U-MwG5p1apImw8tsuwCRoT-h3rl5XADP) |
| [NVIDIA DSX K8s Cluster Health & Configuration](#nvidia-dsx-k8s-cluster-health--configuration) | `#nvidia-dsx-k8s-cluster-health-configuration` | To be announced | To be announced | [Notes](https://docs.google.com/document/d/1NE8SSWKVj17VJ_Cae186yf5xse2NpfW8t0633JKtZpk/edit) | [Folder](https://drive.google.com/drive/folders/1lF6WQo1kmeond1C3nKf2pSfBiZkpcPqV) |
| [NVIDIA Run:ai](#nvidia-runai) | `#run-ai` | [run-ai@dsxaifactory.com](https://groups.google.com/a/dsxaifactory.com/g/run-ai) | To be announced | [Notes](https://docs.google.com/document/d/1JbbBnGL-E0OS0pH0bjf7OSCYNRJyyMpzSkg2s12qHcc/edit) | [Folder](https://drive.google.com/drive/folders/18fJnJw4c9mTwq3IOvEL8zDqkxq_pullC) |
| [NVIDIA AIStore](#nvidia-aistore) | [#nvidia-aistore](https://dsx-ai-factory.slack.com/archives/C0CQC8Z5H18) | To be announced | To be announced | [Notes](https://docs.google.com/document/d/1BLdz0JlbccOJ4TuEYgotv6lIIdA28_AFLU7Jbh4PPbw/edit) | [Folder](https://drive.google.com/drive/folders/1ng_wpnZ2weatWuGy9mCqXC4bgSNwA1Pm) |

### NVIDIA GPU Operator

Creates, configures, and manages GPUs in Kubernetes.

- **Repositories:** [NVIDIA/gpu-operator](https://github.com/NVIDIA/gpu-operator)
- **Slack:** `#gpu-operator`
- **Mailing list:** [gpu-operator@dsxaifactory.com](https://groups.google.com/a/dsxaifactory.com/g/gpu-operator)
- **Meetings:** monthly on the second Tuesday at 9:00 AM PT; invites go to the mailing list
- **Join:** [Google Meet](https://meet.google.com/qss-pkjd-biw)
- **Calendar:** [DSX AI Factory public calendar](https://calendar.google.com/calendar/embed?src=c_d83d62cba35a7b67c739c701dd77122feefff93389c4cc83b5c2b1d224c07c75%40group.calendar.google.com)
- **First meeting:** in person at the [DSX OS Contributor Workshop](https://events.nvidia.com/dsx-os-inference-workshop), Monday, November 9, 2026, 4:45 to 5:45 PM MT, Salt Lake City
- **Meeting notes:** [Google Doc](https://docs.google.com/document/d/1rHtnDgfv1IRiFmGpOrc7v1MGVfeCo2ASzWZOmKscyyg/edit)
- **Meeting recordings:** [Recordings folder](https://drive.google.com/drive/folders/1w1JYjq4u5csDa24IGCoZfIdgAFoREAKT)
- **Drive folder:** [notes, recordings, and slides](https://drive.google.com/drive/folders/1o7_A5w-Hq1jNgnwOj8Q415LLxlmLwNla)

### NVIDIA DSX K8s Cluster Management

Building and running Kubernetes clusters on NVIDIA GPU infrastructure: NVKE, NVKR, and the NICo CAPI Provider.

- **Repositories:** [dsx-ai-factory/nvke](https://github.com/dsx-ai-factory/nvke) (NVKE), [dsx-ai-factory/nvkr](https://github.com/dsx-ai-factory/nvkr) (NVKR), [dsx-ai-factory/cluster-api-provider-nico](https://github.com/dsx-ai-factory/cluster-api-provider-nico) (NICo CAPI Provider)
- **Slack:** `#nvidia-dsx-k8s-cluster-management`
- **Mailing list:** to be announced
- **Meetings:** to be announced
- **Meeting notes:** [Google Doc](https://docs.google.com/document/d/1l5jWUBUG5ZkuZTFFT55T1qpoIN7VCXoU0dAZu0LE4UQ/edit)
- **Drive folder:** [notes, recordings, and slides](https://drive.google.com/drive/folders/1U-MwG5p1apImw8tsuwCRoT-h3rl5XADP)

### NVIDIA DSX K8s Cluster Health & Configuration

Configuring Kubernetes clusters and keeping them healthy: NVCRE, AICR, NVSentinel, NKTP, Nodewright, and Topograph.

- **Repositories:** [NVIDIA/cluster-readiness-engine](https://github.com/NVIDIA/cluster-readiness-engine) (NVCRE), [NVIDIA/aicr](https://github.com/NVIDIA/aicr) (AICR), [NVIDIA/NVSentinel](https://github.com/NVIDIA/NVSentinel) (NVSentinel), [dsx-ai-factory/nvke-telemetry-pipeline](https://github.com/dsx-ai-factory/nvke-telemetry-pipeline) (NKTP), [NVIDIA/nodewright](https://github.com/NVIDIA/nodewright) (Nodewright), [dsx-ai-factory/topograph](https://github.com/dsx-ai-factory/topograph) (Topograph)
- **Slack:** `#nvidia-dsx-k8s-cluster-health-configuration`
- **Mailing list:** to be announced
- **Meetings:** to be announced
- **Meeting notes:** [Google Doc](https://docs.google.com/document/d/1NE8SSWKVj17VJ_Cae186yf5xse2NpfW8t0633JKtZpk/edit)
- **Drive folder:** [notes, recordings, and slides](https://drive.google.com/drive/folders/1lF6WQo1kmeond1C3nKf2pSfBiZkpcPqV)

### NVIDIA Run:ai

The AI workload orchestration platform for Kubernetes.

- **Repositories:** [dsx-ai-factory/run-ai](https://github.com/dsx-ai-factory/run-ai)
- **Slack:** `#run-ai`
- **Mailing list:** [run-ai@dsxaifactory.com](https://groups.google.com/a/dsxaifactory.com/g/run-ai)
- **Meetings:** to be announced on the mailing list
- **First meeting:** in person at the [DSX OS Contributor Workshop](https://events.nvidia.com/dsx-os-inference-workshop), Monday, November 9, 2026, 4:45 to 5:45 PM MT, Salt Lake City
- **Meeting notes:** [Google Doc](https://docs.google.com/document/d/1JbbBnGL-E0OS0pH0bjf7OSCYNRJyyMpzSkg2s12qHcc/edit)
- **Drive folder:** [notes, recordings, and slides](https://drive.google.com/drive/folders/18fJnJw4c9mTwq3IOvEL8zDqkxq_pullC)

### NVIDIA AIStore

Distributed object storage for AI workloads.

- **Repositories:** [NVIDIA/aistore](https://github.com/NVIDIA/aistore) (AIStore), [NVIDIA/ais-k8s](https://github.com/NVIDIA/ais-k8s) (Kubernetes operator and Helm charts), [NVIDIA/ais-etl](https://github.com/NVIDIA/ais-etl) (AIStore ETL Subsystem)
- **Slack:** [#nvidia-aistore](https://dsx-ai-factory.slack.com/archives/C0CQC8Z5H18)
- **Mailing list:** to be announced
- **Meetings:** to be announced
- **Meeting notes:** [Google Doc](https://docs.google.com/document/d/1BLdz0JlbccOJ4TuEYgotv6lIIdA28_AFLU7Jbh4PPbw/edit)
- **Meeting recordings:** [Recordings folder](https://drive.google.com/drive/folders/1vvZEzoVLvNgW8WL6bjXhG4_JrxDDN1fn)
- **Drive folder:** [notes, recordings, and slides](https://drive.google.com/drive/folders/1ng_wpnZ2weatWuGy9mCqXC4bgSNwA1Pm)

## How this page is maintained

[`communities.yaml`](communities.yaml) is the source of truth for every community's coordinates. This page shows the same information in a readable form.

A community can cover one project or several related projects. Each entry lists the repositories it covers.

To add or change a community:

1. Edit `communities.yaml`, using the fields described at the top of the file.
2. Update the table and the community's section on this page to match.
3. Open a pull request. A new community needs agreement from its product manager and technical lead before it is merged.

---

Unless otherwise noted, documentation and assets are licensed under CC-BY-4.0, and source code under Apache-2.0. Contributors retain copyright in their contributions. Trademarks and logos remain the property of their respective owners; no trademark rights are granted.
