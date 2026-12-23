---
title: "Monitoring rqlite"
linkTitle: "Monitoring rqlite"
description: "Check node health, investigate recent activity, and send metrics to an OpenTelemetry Collector."
weight: 50
---

- **Is a node ready for traffic?** Use [readiness checks](#readiness-checks) for health probes and the [Nodes API](#nodes-api) to find the Leader and check reachability.
- **What happened in the last 30 minutes?** Open the [Monitoring tab](#monitoring-tab) on the affected node. No setup is required.
- **How do I monitor the whole cluster over time?** [Export metrics with OpenTelemetry](#export-metrics-with-opentelemetry) from every node to your monitoring system for dashboards, retention, and alerts.

> The Monitoring tab, recent metrics API, and detailed OTLP export diagnostics are new in rqlite 10.11.0.

## Monitoring tab

In the node's [web console](/docs/ui/), select **Operations → Monitoring**. You can [open the tab directly on localhost](http://localhost:4001/console/#monitoring) or run `.web` in the rqlite shell to open the connected node's console. Connect directly to the node you want to investigate. A load balancer may send successive requests to different nodes.

Each node automatically samples its own metrics **every 10 seconds** and keeps **up to 30 minutes** of history in an in-memory ring buffer. The console can show what led up to an incident even if it was closed at the time. On restart, the node restores recent samples from its data directory if the node ID is unchanged. Gaps can appear while the node is down.

Start with **rqlite** to compare request load with Raft performance. If requests slowed down, check **SQLite** for a change in database activity and **Go Runtime** for a rise in memory consumption over the same period. Choose **About this chart** from a chart's menu for details.

Choose a time range of **1, 5, 15, or 30 minutes**. Use **Pause** to hold the view while the node keeps sampling. Hover over a chart to inspect a reading, or select a series in the legend to hide or show it. A gap in a rate chart can indicate a missing sample or a counter reset.

To share a finding, open the chart menu and choose **Download CSV**, **Copy as image**, or **Download SVG**.

## Export metrics with OpenTelemetry

Each `rqlited` process can send rqlite and Go runtime metrics to an OpenTelemetry Collector over OTLP/gRPC. Export is disabled by default. [Configure the Collector](https://opentelemetry.io/docs/collector/configuration/) to accept OTLP over gRPC and include the receiver in a metrics pipeline that sends data to your monitoring system.

### Configure each node

Add `-otlp-endpoint` to each node's existing startup command before the data directory. Use the Collector's `host:port` without a URL scheme or path. This example exports over TLS every 15 seconds.

```bash
rqlited -otlp-endpoint collector.example.com:4317 -otlp-metrics-interval 15s /var/lib/rqlite
```

For a local Collector listening on a plaintext gRPC port, use `-otlp-insecure`. This example uses the default export interval of **30 seconds**.

```bash
rqlited -otlp-endpoint 127.0.0.1:4317 -otlp-insecure /var/lib/rqlite
```

Set `-otlp-metrics-interval` to any positive duration. Changing the export interval leaves the console's 10-second sampling interval unchanged.

| Collector configuration | Flags to add |
| --- | --- |
| TLS with a certificate trusted by the operating system | None. rqlite verifies the Collector's certificate by default. |
| TLS with a private certificate authority | `-otlp-ca-cert /etc/rqlite/ca.pem` |
| Mutual TLS | Supply both `-otlp-cert /etc/rqlite/client.pem` and `-otlp-key /etc/rqlite/client.key`. Add `-otlp-ca-cert` if needed. |
| Plaintext gRPC, for example a local Collector | `-otlp-insecure` disables TLS. It cannot be combined with OTLP TLS flags. |

`-otlp-no-verify` keeps the connection encrypted but skips verification of the Collector's identity. For a private CA, use `-otlp-ca-cert` to keep verification enabled.

### Verify delivery

After restarting a node with the new flags, wait at least one export interval. Check the `otlp_metrics` section of `/status` on each node.

```bash
curl -fsS 'http://localhost:4001/status?key=otlp_metrics&pretty'
```

- If the command returns `{}`, check that the node started with `-otlp-endpoint`.
- Look for an increasing `exports` count and a recent `last_success`. `running` tells you whether the exporter is active.
- If `export_errors` increases, check `last_error`, the endpoint, and the Collector's TLS settings. The last error remains visible after recovery. Compare `last_error_time` with `last_success` to see which happened most recently.

Finally, check your monitoring system for `service.name=rqlite` and group by `service.instance.id` (the node ID). Confirm that every node is reporting. If exports succeed but data is missing, check the Collector's metrics pipeline and its connection to your monitoring system.

If the Collector becomes unavailable, rqlite continues serving requests and attempts a fresh export at the next interval. It does not replay the ring buffer. Alert on missing data from each node so that a break in reporting is visible.

## Recent metrics API

Use `/metrics/samples` to save a node's history before new samples replace it. The response includes the node ID, collection interval, and a `values` array ordered from oldest to newest. This example saves the full window and uses `jq` to display the latest sample.

```bash
curl -fsS http://localhost:4001/metrics/samples > samples.json
jq '.values[-1]' samples.json
```

To poll for new samples, pass the last timestamp from the previous nonempty response as `since`. The node returns only samples **after** that timestamp. Keep the previous timestamp if the array is empty.

```bash
last=$(jq -r '.values[-1].timestamp' samples.json)
curl -fsSG http://localhost:4001/metrics/samples --data-urlencode "since=$last"
```

To inspect a point in time, use `at` in place of `since`. The node returns the most recent sample at or before that time, or HTTP 404 if none is available. Both parameters take RFC 3339 timestamps.

To see which metrics your version of rqlite collects, request `/metrics/metadata`. It lists the type, unit, and description of each metric, grouped by the same categories you see in the samples.

```bash
curl -fsS 'http://localhost:4001/metrics/metadata?pretty'
```

With [authentication](/docs/guides/security/) enabled, reading samples and metadata requires the `status` permission. Opening the console also requires `ui`.

## Readiness checks

Use `/readyz` for a load balancer's health check. HTTP 200 means the node can contact the Leader, its store is ready, and a local database query succeeded.

```bash
$ curl -fsS http://localhost:4001/readyz
[+]node ok
[+]leader ok
[+]store ok
[+]db ok
```

For a liveness probe that only checks whether the HTTP server responds, use `noleader`. This can succeed even when the cluster cannot accept writes.

```bash
curl -fsS 'http://localhost:4001/readyz?noleader'
```

A node that fails readiness may still serve reads at _None_ consistency if its local database is accessible. Those reads may be stale.

### sync flag

Use `sync` to wait for a node's commit index to reach the Leader's commit index as of the latest heartbeat received when the check starts. This example sets a 5-second timeout. The default is 30 seconds.

```bash
curl -fsS 'http://localhost:4001/readyz?sync&timeout=5s'
```

## Status API

Use `/status` or run `.status` in the rqlite shell to inspect a node's current state, including its uptime, Raft state, and database statistics. Add `pretty` to format the JSON for readability.

```bash
curl -fsS 'http://localhost:4001/status?pretty'
```

## Nodes API

Use `/nodes` or run `.nodes` in the rqlite shell to find the Leader's HTTP address and check which peers the receiving node can reach. By default, the node checks voting nodes only, with a 30-second timeout. If you suspect a network problem, compare the results from different nodes.

```bash
curl -fsS 'http://localhost:4001/nodes?pretty'

# Return a nodes array for easier parsing.
curl -fsS 'http://localhost:4001/nodes?ver=2&pretty'

# Include read replicas (non-voting nodes) and set a shorter timeout.
curl -fsS 'http://localhost:4001/nodes?nonvoters&timeout=5s&pretty'
```

## Leader API

Use a GET request to find the current Leader directly.

```bash
curl -fsS 'http://localhost:4001/leader?pretty'
```

**A POST request asks the Leader to step down.** Keep POST requests out of health checks. You can also run `.stepdown` in the rqlite shell.

```bash
# Ask the Leader to step down.
curl -X POST http://localhost:4001/leader

# Alternatively, request a leadership transfer to node1.
curl -X POST http://localhost:4001/leader -H 'Content-Type: application/json' -d '{"id":"node1"}'
```

## expvar support

Use `/debug/vars` or run `.expvar` in the rqlite shell to inspect current [expvar](https://pkg.go.dev/expvar) counters and Go runtime statistics. Use `key` to select a single section.

```bash
curl -fsS http://localhost:4001/debug/vars
curl -fsS 'http://localhost:4001/debug/vars?key=http'
```

## pprof support

For deeper investigation, start `rqlited` with `-http-pprof` to enable [Go profiling](https://pkg.go.dev/net/http/pprof). Profiling consumes resources and can expose process details. Enable it only when needed.

```bash
curl -fsS http://localhost:4001/debug/pprof/cmdline
curl -fsS http://localhost:4001/debug/pprof/profile -o cpu.pprof
curl -fsS http://localhost:4001/debug/pprof/symbol
```
