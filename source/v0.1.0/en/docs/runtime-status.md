---
title: Runtime
---

# GET /api/v1/runtime

> Draft endpoint. This read-only snapshot describes the running process, active
> configuration generation, eBPF datapath summary, and traffic visible to the
> engine. Detailed eBPF state is available from [`GET /api/v1/datapath`](datapath.html),
> and the independently pollable memory snapshot is available from
> [`GET /api/v1/runtime/memory`](runtime-memory.html).

Runtime values describe traffic visible to the engine, not every packet on the
host. Unavailable nullable measurements are `null`; state fields use their
documented values, including `unknown`. A measured zero is numeric `0` for
bounded counts and decimal string `"0"` for `uint64` quantities.

## Request

{% api_request getRuntime %}

`detail=summary` is the default and omits `process.pid`. `detail=full` includes
it when the engine can observe it.

## Response

### Success (200 OK)

{% api_example getRuntime 200 snapshot %}

### Fields

| Field | Type | Description |
|-------|------|-------------|
| observed_at | string | Snapshot timestamp (RFC3339). |
| instance_id | string | Unique engine process incarnation; changes on restart. |
| lifecycle.state | string | `starting`, `running`, `reloading`, `suspended`, `draining`, `degraded`, or `failed`. |
| lifecycle.started_at | string or null | Process start time, when known. |
| lifecycle.uptime_seconds | decimal uint64 string or null | Process uptime. |
| generation.active_id | string | Opaque active runtime generation. |
| generation.config_revision | opaque string or null | Configuration revision used by the active generation; preserve it without numeric parsing. |
| generation.state | string | `active` or `reloading`. A pending generation is not active. |
| datapath.kind | string | `ebpf`, `userspace`, `mock`, or `unknown`. |
| datapath.state | string | `active`, `degraded`, `detached`, `failed`, `disabled`, or `unknown`. |
| datapath.visibility | string | `full`, `partial`, or `none` for traffic visible to the datapath. |
| datapath.ebpf | object or null | eBPF state summary when the datapath uses eBPF. |
| traffic.scope | string | Scope of the counters, normally `visible`. |
| traffic.observed_by | string | `userspace`, `ebpf`, or `mixed`. |
| traffic.counter_since | string or null | Start time of the reported cumulative counters. |
| traffic.sampled_at | string or null | Traffic sample timestamp (RFC3339), or null when unavailable. Never substitute the HTTP snapshot timestamp. |
| traffic.connections | object | Currently visible TCP, UDP, and total connection counts. Each count is a bounded JSON integer or `null` when unobservable. |
| traffic.bytes | object | Cumulative visible bytes. Each value is a decimal uint64 string or `null` when unobservable. |
| traffic.rates | object or null | Current rates. `null` when unavailable; `window_seconds` stays numeric and byte rates are decimal uint64 strings or `null`. |
| process.pid | uint32 or null, optional | Engine process ID with `detail=full`. |
| process.cpu_percent | number or null | CPU time the engine process used over the engine's latest sampling interval, as a percentage of one CPU. 100 means one core fully busy; the value may exceed 100 on multi-core hosts. Null until two samples exist or when unmeasurable. |
| last_reload | object or null | Most recent reload operation and its result. |
| degradations | array, optional | Features running reduced after a recovered failure; see below. |

`traffic.rates.window_seconds` is the duration of the sampling interval
ending at `traffic.sampled_at`. A cached sample retains its original
timestamp; `counter_since` instead marks the cumulative counter reset
boundary. A null sample timestamp does not establish freshness.

`degradations` lists features the engine keeps running in a reduced mode
after a failure it recovered from, such as a state database that could not be
opened. Each entry is a [SafeError](errors.html) with an engine-defined `code`,
`message` and optional `details`, plus `component`, an engine-defined feature
identifier that stays stable across releases and appears at most once, and
`since`, the time (RFC3339) the feature started running reduced. The list holds
at most 64 entries. An absent or empty list means no degradation is known.
Adding, changing or clearing an entry emits `runtime.updated`.

`datapath.ebpf` is the eBPF summary, or null when inapplicable.
[Datapath](datapath.html) defines its states and the readiness rules for eBPF,
userspace, and mock datapaths. Loaded programs alone do not establish an active datapath.

> **Note:** Per-connection details and byte counters are available from
> [`GET /api/v1/connections`](connections.html). They carry the same visibility limits.

Per-outbound cumulative counters and bounded traffic history are separate
resources below. Summing live connection bytes by `outbound` omits closed,
truncated, and unobserved connections; it is not a usage total.

During reload, the old active generation remains reported until the new
generation has passed configuration validation and datapath publication. A
reload that fails before publication therefore leaves `generation.active_id`
unchanged and is exposed through `last_reload`. A failure after publication can
leave the new generation active; see
[activation outcomes](errors.html#Activation-outcomes).

Generation identifiers are engine-owned, instance-scoped opaque references
with distinct namespaces for runtime commits and kernel policy publications.
DNS cache epochs, outbound-registry generations, diagnostic generations and
eBPF double-buffer slot numbers are not interchangeable configuration
revisions. A reload that reuses an unchanged kernel policy can promote a new
runtime generation while retaining the old datapath generation ID. The
engine must retain that relationship, not forge equal strings.

Runtime fields are a coherent control-plane snapshot; independently sampled
kernel/traffic counters retain their own timestamps. Reads of two separate
HTTP resources are not an atomic transaction. Flow steps capture their
actual producer generation and may legitimately span multiple generations.

## Example

```bash
curl "http://localhost:9527/api/v1/runtime?detail=full"
```

## GET /api/v1/runtime/outbounds

Requires `observe` and `resources.runtime_outbounds.available`. This snapshot
reports cumulative per-outbound counters kept by the engine since
`counter_since`, including closed connections, not a sum of the current
`/connections` page.

{% api_request getRuntimeOutbounds %}

{% api_example getRuntimeOutbounds 200 snapshot %}

| Field | Type | Description |
|-------|------|-------------|
| observed_at | string | Counter snapshot timestamp (RFC3339). |
| counter_since | string | Shared start/reset boundary for all cumulative counters (RFC3339). |
| outbounds | array | Counters attributed to engine-visible outbounds. |
| outbounds[].name | string | Outbound name retained with the counters, not a stable node/group ID. |
| outbounds[].kind | string | `group`: configured group; `node`: leaf node; `builtin`: engine builtin such as direct/block. |
| outbounds[].active_connections | safe unsigned integer | Currently active connections attributed to this outbound. |
| outbounds[].total_connections | decimal uint64 string | Cumulative connections attributed to this outbound since `counter_since`. |
| outbounds[].upload_bytes | decimal uint64 string | Cumulative visible uploaded bytes since `counter_since`. |
| outbounds[].download_bytes | decimal uint64 string | Cumulative visible downloaded bytes since `counter_since`. |
| outbounds[].errors | decimal uint64 string | Cumulative outbound failures since `counter_since`; policy blocks are not errors. |

Restart or counter reset changes `counter_since`; clients must not compute
deltas across that boundary. A reload changes it only if the counters reset.
Closed connections remain in cumulative totals. Newly observed outbounds
start at zero within the same interval; retain old names and kinds with
their counters rather than relabelling them from today's registry.
Rows reflect the producer's attribution, not every group and node on a
selection path; do not duplicate counters across `chain` entries.
These counters cover visible traffic only, not all kernel-direct or blocked
traffic. Zero denotes a measured zero, never unsupported accounting.

## GET /api/v1/runtime/traffic/history

Requires `observe` and `resources.traffic_history.available`. The producer
samples visible runtime rates and active connection counts into a bounded
in-memory ring independently of HTTP reads.

### Request

{% api_request getTrafficHistory %}

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| window_seconds | positive safe integer | Advertised `max_window_seconds` | Look-back window ending at `observed_at`. |
| max_points | positive safe integer | Advertised `max_points` | Maximum returned sample count. |

Both limits are under `resources.traffic_history`. Invalid, zero, negative,
or non-integer values and requests above either advertised limit return
`400 invalid_request`; the server must not silently clamp them.

{% api_example getTrafficHistory 400 window_too_large %}

{% api_example getTrafficHistory 400 too_many_points %}

### Response

{% api_example getTrafficHistory 200 recent %}

The engine computes each peak rate before thinning the requested window.
A null peak means no sample reported that rate.

`GET /api/v1/x-honk/runtime/usage` retains 90 days of hourly byte totals.
It includes pending samples and omits empty buckets. Daily totals assign
whole UTC hours to the local date on which each hour starts.

| Field | Type | Description |
|-------|------|-------------|
| observed_at | string | History snapshot timestamp (RFC3339), not a replacement for sample timestamps. |
| window_seconds | positive safe integer | Requested look-back window, even when retention is shorter. |
| sampled_every_seconds | positive number | Nominal interval between returned samples after thinning; recorder interval for an empty result. |
| samples | array | At most `max_points` samples, oldest first, in `(observed_at - window_seconds, observed_at]`. |
| samples[].sampled_at | string | Original sample timestamp (RFC3339). |
| samples[].upload_bytes_per_second | decimal uint64 string or null | Sampled visible upload rate, or null when unavailable. |
| samples[].download_bytes_per_second | decimal uint64 string or null | Sampled visible download rate, or null when unavailable. |
| samples[].connections | safe unsigned integer or null | Visible active TCP and UDP connections at the sample, or null when unavailable. |

When the window holds too many points, select every Nth stored sample
backwards from the newest to fit `max_points`, then return them oldest
first. Choose the smallest positive N that fits the limit. Preserve original
timestamps and rates; `sampled_every_seconds` describes the resulting
cadence, not a new rate averaging interval.
Missed intervals remain timestamp gaps; unavailable measurements are null,
not zero. A cumulative counter reset makes the spanning rate sample null,
not a negative rate or a fabricated spike.

The ring is bounded by age and capacity and is cleared on process restart.
It may return fewer samples than requested, or an empty array before
sampling; a requested window is not a retention guarantee.
This ring and [memory history](runtime-memory.html#GET-api-v1-runtime-memory-history)
hold short-term samples; usage totals come from `GET /api/v1/x-honk/runtime/usage`.
Flow traces and operation results are separate records. SSE does not
replay traffic history, even with `Last-Event-ID`; fetch this resource on
first open or reconnect rather than treating invalidations as samples.

## GET /api/v1/runtime/settings

Requires `observe` and `resources.runtime_settings.available`. Reports the
values the running engine uses for what a panel may tune without a reload:
the log level and replay ring, the DNS log ring, flow retention and the
recorders.

{% api_example getRuntimeSettings 200 current %}

Only `observed_at` and `source` are always present. Values listed in
`resources.runtime_settings.fields` appear in GET; the engine may also report
read-only values. Within `log`, `level` and `buffered_records` are
independent, so an engine whose only setting is the log level reports
`log.level` alone:

{% api_example getRuntimeSettings 200 level_only %}

| Field | Bounds | Meaning |
|-------|--------|---------|
| log.level | `logs.levels` | Minimum severity the engine emits. |
| log.buffered_records | `logs.min_buffered_records` to `logs.max_buffered_records` | Log replay ring capacity. |
| dns_log.max_records | `dns_log.min_records` to `dns_log.max_records` | DNS log ring capacity. |
| flows.max_flows | `flows.min_flows` to `flows.max_flows` | Retained flows. |
| flows.retention_seconds | 1 to `flows.retention_seconds` | Maximum age after termination; capacity pressure may evict a flow sooner. |
| source | | `config` while every value comes from the activated configuration, `runtime` once a PATCH overrode one. |
| geodata | | Geodata download URLs, download route, automatic updates and checksum verification, with their own read-only `source` for the URLs; URLs are returned as written, with only listener-secret values masked. Present when `resources.geodata.configurable_sources` is true. See [Geodata](geodata.html#Configure-the-sources). |
| auth.session_lifetime_seconds | 3600 to 7776000 | Lifetime of the password sessions issued from now on. Present in password mode. |
| recording | | Read-only recorder state. `flows`, `logs` and `dns_log` each report `allowed`, `mode` (`auto`, `on`, `off`) and `active`, and appear when `record_flows`, `record_logs` and `record_dns_log` are listed in `fields`. `events.active` reports event capture. `grace_remaining_seconds`, when present, counts the engine's attachment grace after the last client left; which recorders follow it is engine-defined, and an engine without such a grace omits it. |

The capability bounds are the engine's own limits, not the current values.
An absent minimum means 1.

In `auto` mode, a recorder captures according to client demand. The requests
and streams that create demand, and any grace period after clients leave, are
engine-defined. Recording starts on demand, so the first history a panel reads
may be empty. honk's rules are in the
[honk notes](honk-notes.html#Runtime-settings-in-honk).

`resources.flows.recording` reports the flow recorder's policy, and
`recording.flows.active` reports whether it is capturing now. The policy is
`off` when the configuration does not permit the recorder or its mode is `off`.
Otherwise it reports `on` or `auto` according to the mode, or `sampled` when the
engine records a subset.

## PATCH /api/v1/runtime/settings

Requires `control`. Only the fields listed in `resources.runtime_settings.fields`
may appear; the body merges, an absent field keeps its value. `record_flows`,
`record_logs` and `record_dns_log` take `"on"` (keep the recorder on without
clients), `"off"` (force it off) or `"auto"` (the startup default: record on
demand). GET reports the same value in `recording.*.mode`. Pinning a recorder the configuration forbids rejects the whole patch.
`{"log": {"level": "info"}}` is a complete request.

{% api_request patchRuntimeSettings debug %}

{% api_example patchRuntimeSettings 200 changed %}

Every value is checked before anything changes, and a rejected patch changes
nothing. A value outside its schema range or advertised bounds returns
`400 invalid_request`; a field not in `resources.runtime_settings.fields`, an
unadvertised level, or pinning a recorder whose `allowed` is false returns
`422 unsupported_value` (see [errors](errors.html#Choosing-the-status)). Shrinking a ring drops its
oldest records and expires cursors older than the new floor. The change
applies immediately, is not written to the configuration file, and lasts
until the process restarts or the next configuration activation resets it.

{% api_example patchRuntimeSettings 400 above_ceiling %}

`geodata` differs: it is an override whose lifetime
`resources.geodata.lifecycle` advertises. `file_values` says when configuration
file values replace it, `overrides_persist` whether it lasts across restarts, and
the transition table in [Geodata](geodata.html#Effective-value-and-lifetime)
gives each case. A `geodata` patch leaves the top-level `source` unchanged and
needs `control` and a credential.

`auth.session_lifetime_seconds`, listed only in password mode, sets how long
the sessions issued by later setup or login requests last, from 3600 (1 hour)
to 7776000 (90 days). A live session keeps its `expires_at`. The change needs a
credential and survives a restart.

{% api_request patchRuntimeSettings session_lifetime %}

## honk mode and subscription updates

`GET /api/v1/x-honk/runtime/mode` reports the published mode and pinned target.
`PUT` publishes both together. Omit `target` or send null to keep the pin.
An explicit target updates it even in `rule` or `direct` mode. Without a pin,
`global` selects the first available group, or the first node if no groups exist.

Patching `subscriptions.auto_update` takes effect immediately and survives a
restart. Anonymous loopback callers receive `403`. Authenticated callers
without a state database receive `404`. Disabling automatic fetches still
allows manual refresh and offline cache restoration.
