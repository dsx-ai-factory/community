# Chaining GPU Health Windows Across a Reset

You reset a GPU to clear a fault, then run a health check to decide whether the node can go back to work. The check fails. Did the reset not work, or is the check still looking at the error that made you reset?

If the old error and the reset happened in the same second, a check that counts time in whole seconds cannot tell you. This article shows how that happens, and how [NVIDIA Health Validation](https://github.com/dsx-ai-factory/health-validation) separates the two cases. It is for engineers who connect GPU health checks to automated remediation.

> **Version note:** Health Validation v0.4.0 uses whole-second windows. Microsecond bounds were merged to `main` after that release, in [#380](https://github.com/dsx-ai-factory/health-validation/pull/380). To use them before the next release, build from `main`.

## One second, two Xids

An Xid is an error report that the NVIDIA driver writes to the kernel log. Health Validation reads Xids from the systemd journal and turns them into a verdict with recommended actions, such as `reset_gpu`.

Suppose a GPU reports Xid 119, a GSP RPC timeout. Health Validation recommends a reset, so your automation drains the node and resets the GPU. The times below are illustrative:

| Time (UTC) | Event |
| --- | --- |
| 16:26:40.212345 | Xid 119 is logged as the old workload shuts down |
| 16:26:40.400000 | The reset finishes |
| 16:26:40.731902 | Xid 119 is logged again: the fault has come back |

The first Xid is old news. The last one is exactly what the post-reset check exists to find. Now try to choose a whole-second start time that separates them:

| Start the window after | Old Xid (.212345) | New Xid (.731902) | Result |
| --- | --- | --- | --- |
| 16:26:40 | Included | Included | The check can fail on an old error, even if the reset worked |
| 16:26:41 | Excluded | Excluded | The check can pass a GPU that is still failing |

Neither choice is right. The first can trigger a second, unnecessary reset. The second can return a bad GPU to service.

## Two rules that make windows chain

Health Validation keeps no state between runs, so the caller chooses which Xids each run considers. Two rules make those windows safe to place back to back.

**The start is excluded and the end is included.** A window covers everything strictly after `--xid-from`, up to and including `--xid-to`. When one window's end becomes the next window's start, an Xid logged exactly on that edge is counted once, in the first window.

**Edges can fall inside a second.** The journal stamps each entry in microseconds, and the bounds accept the same precision, up to six decimal places. An edge at 16:26:40.4 puts the old Xid in the first window and the new one in the second.

Behind the second rule, Health Validation passes whole-second limits to `journalctl`, rounding the start down and the end up, then applies the exact bounds to each entry itself. `journalctl` may return a few extra entries, but none inside the window are lost. A bound finer than a microsecond is rejected rather than rounded, because rounding could move it to the other side of an Xid.

## Using it from the command line

Record the time as soon as the reset succeeds, then use that value as the edge. This example uses GNU `date`. Edit the GPU address first, and make sure that nothing is using the GPU:

```shell
GPU=0008:06:00.0

if sudo nvidia-smi --gpu-reset -i "$GPU"; then
  RESET_DONE=$(date +%s.%6N)
  ./health-validation run --xid-from "$GPU=$RESET_DONE"
fi
```

The `PCI_ADDRESS=SECONDS` form moves the start for that GPU only. The other GPUs keep their full history for the current boot, so resetting one GPU does not hide a fault on another.

To split the history of the whole node, use the same edge twice. In the example, 16:26:40.4 is `1792600000.4` in Unix seconds:

```shell
# Everything in this boot up to the end of the reset
./health-validation run --xid-to 1792600000.4

# Everything after it
./health-validation run --xid-from 1792600000.4
```

The first run reports the old Xid and the second reports the new one. These options limit only the Xid history. Other checks still describe the node at the moment you run them.

## Using it from the verdict API

If you run Health Validation as a local service with `serve`, you can set the window on each request. Over HTTP, the bounds are RFC 3339 times:

```shell
curl 'http://127.0.0.1:8080/verdict?xid_from=2026-10-21T16:26:40.4Z'
```

Before you automate this, note two things:

- **HTTP 200 is not a healthy node.** The API returns 200 for every verdict, including `CRITICAL`. Read `overall_severity` in the response.
- **Request bounds apply to the whole node.** Per-GPU bounds can be set only when the service starts, and they take precedence over a request's `xid_from`.

## What the edge cannot tell you

The split is only as exact as the timestamps. The journal records when it *received* a message, which can be slightly after the kernel logged it. So an Xid from just before the reset finished can be stamped just after it, and counted as new.

Chaining limits the damage: because the two windows share an edge, that Xid appears in one of them and is never lost. If a post-reset check fails on an Xid very close to the edge, look at its timestamp before you reset again.

## Upgrading from v0.4

On the command line, decimal Unix seconds still work. `--xid-to` no longer accepts hexadecimal, octal or underscore-separated values. The verdict API, which is still experimental, has a breaking change:

| | v0.4 | After #380 |
| --- | --- | --- |
| HTTP | Whole Unix seconds | RFC 3339 times |
| gRPC | `int64` fields 4 and 5 | `google.protobuf.Timestamp` fields 6 and 7 |

**Upgrade servers before gRPC clients.** A new server rejects the old fields with an error. A v0.4 server silently ignores the new fields and evaluates its default window, so a new client could get a verdict for the wrong period.

## The takeaway

When a health check decides whether to reset hardware or return it to service, *when* an error happened matters as much as *what* it was. Record the edge when the reset finishes, keep it at full precision, and use the same value to close one window and open the next.

## Learn more

- [Health Validation on GitHub](https://github.com/dsx-ai-factory/health-validation), including the [agent mode guide](https://github.com/dsx-ai-factory/health-validation/blob/main/docs/agent-mode.md) and [remediation actions](https://github.com/dsx-ai-factory/health-validation/blob/main/docs/remediation.md)
- The changes behind this article: [#301](https://github.com/dsx-ai-factory/health-validation/pull/301) (inclusive end) and [#380](https://github.com/dsx-ai-factory/health-validation/pull/380) (microsecond bounds)
- Join the conversation in the [DSX AI Factory Slack](https://inviter.co/dsx-ai-factory).

*Selvanayaki Gurusamy contributed both changes to Health Validation.*

---

Unless otherwise noted, documentation and assets are licensed under CC-BY-4.0, and source code under Apache-2.0. Contributors retain copyright in their contributions. Trademarks and logos remain the property of their respective owners; no trademark rights are granted.
