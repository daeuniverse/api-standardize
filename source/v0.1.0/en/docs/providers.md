---
title: Providers
---

# Providers

Reads require `observe`; refresh, create, and delete require `control`. Provider
create and delete edit the managed main source. Provider reads and refreshes do
not change the configured source.

## List providers

`GET /api/v1/providers` requires `resources.providers.available`.

{% api_request listProviders %}

`limit` defaults to the smaller of 100 and `max_page_size`; a value above `max_page_size`
returns `400 invalid_request`. `next_cursor` is null at the end of the list, and
cursors follow the [paging rule](errors.html#Page-cursors).
If the server cannot retain the snapshot within its budget, it returns
`503 snapshot_unavailable` with `Retry-After`.

{% api_example listProviders 200 providers %}

## Read one provider

{% api_request getProvider %}

{% api_example getProvider 200 subscription %}

`id` is the identity used by `Node.provider_id`, not a URL or display name.
`kind` is `subscription`, `file`, or `inline`. `node_count` is a safe integer.
Neither GET starts a subscription fetch.

`url_redacted` carries the configured URL as written, with only listener-secret
values masked, as the [visibility table](api-config.html#Visibility) describes;
the wire name is kept for compatibility. Return null for
file/inline sources. `name` is the configured tag.

`updated_at` is the last successful load or refresh; `expires_at` is the
provider-reported expiry. Both are nullable. `traffic` is null without usage
metadata; otherwise `upload_bytes`, `download_bytes`, and `total_bytes` are
nullable UInt64 decimal strings. `total_bytes` is the reported allowance,
not upload plus download; unknown or unlimited allowance is null.

`status` is `ok` for usable current data, `stale` for retained older data or a
newly created provider that has not been fetched, and `error` when a failure
leaves no usable data. `last_error` is a [SafeError](errors.html) or null.

`download` is the route the provider's fetches take, with the values of the
[geodata download route](geodata.html): `routing` follows the routing rules
like user traffic, `group` always goes through the group in `group_id`, and
`direct` connects straight to the host. `group_id` is null for `routing`,
`direct`, and a group that no longer exists. File and inline providers report
null; engines that fetch subscriptions only directly omit the field. The route
is configured in the source, not through this API.

## Refresh a provider

`POST /api/v1/providers/{provider_id}/refresh` takes no body and requires
`resources.providers.can_refresh`. An unsupported action or provider kind
returns `404 capability_not_supported`.

{% api_request refreshProvider %}

{% api_example refreshProvider 202 queued http %}

Poll `Location` using the [operation contract](operations.html), obeying
`Retry-After`. The kind is `provider_refresh`; success returns the refreshed
Provider in `result`. Failure uses SafeError and retains the last successfully
loaded nodes. Refetch providers and nodes after completion.

The fetch takes the provider's `download` route. A subscription can route
through nodes it supplies itself, for example when the rules send its URL to a
group of its own nodes; before its first fetch that group has no usable node.
The fetch then fails with `route_unavailable` and never falls back to direct;
the provider's `last_error` reports the same code. Set the subscription's route
to direct in the configuration source to fetch it outside routing.

A distinct refresh for a provider already queued or running returns
`409 state_conflict`. Replaying the same accepted `Idempotency-Key` returns
its original operation before checking that conflict. A full bounded queue
returns `503 temporarily_unavailable` with a positive `Retry-After`.

## Add a subscription

`POST /api/v1/providers` requires `resources.providers.can_manage`; otherwise
it returns `404 capability_not_supported`. Only `kind: subscription` can be
created: file and inline providers are authored in the configuration sources.

{% api_request createProvider subscription %}

{% api_example createProvider 201 created http %}

The engine writes the provider into the managed main source, advances the
configuration revision, and emits `generation.changed`. A subsequent write to
that changed source using its old `content_sha256` receives `412 stale_revision`;
a generation change alone does not invalidate an unchanged source's hash.
An engine that advertises `resources.providers.create_unfetched` creates the
provider unfetched (`node_count` 0, `updated_at` null, `status` stale); call
refresh to load it. Otherwise the engine may fetch the provider while it
activates the change, and the created provider reports its actual state. The
response returns the URL in `url_redacted` as written, apart from listener
secrets. A name already in use
returns `409 state_conflict`; a URL that is not http(s) returns
`422 unsupported_value`.

A server returns ``201`` once the change is active, or `202 Accepted` with
a ``provider_create`` [operation](operations.html) when it activates the change
asynchronously; the operation's result is the created provider.
For failed activations, see [activation outcomes](errors.html#Activation-outcomes).

{% api_request createProvider options %}

`update_interval`, `user_agent` and `cache` are optional. Each is accepted only
when `resources.providers.create_options` names it, and that object gives the
value an omitted field takes. Sending one it does not name returns
`422 unsupported_value`.

- `update_interval`: seconds between automatic refreshes, up to one year;
  `0` refreshes only on request.
- `user_agent`: the User-Agent header for fetching the URL, 1 to 256 printable
  ASCII characters.
- `cache`: whether the last fetched body is kept so the provider loads without
  the network at startup. `false` keeps none and removes one already kept. An
  engine with caching turned off globally does not list it.

## Delete a provider

`DELETE /api/v1/providers/{provider_id}` requires `resources.providers.can_manage`. An
inline provider returns `404 capability_not_supported`: it is the `node`
section itself and is edited through [nodes](nodes.html) or the
configuration sources.

{% api_request deleteProvider %}

{% api_example deleteProvider 200 deleted %}

Deletion removes the provider's line from the managed main source and its
nodes from the running groups, advances the configuration revision and emits
`generation.changed`. It is idempotent: an unknown id returns `deleted` 0. A
group whose only member source was the provider is left empty.

A server returns ``200`` once the change is active, or `202 Accepted` with
a ``provider_delete`` [operation](operations.html) when it activates the change
asynchronously; the operation's result is the same `deleted` count.
For failed activations, see [activation outcomes](errors.html#Activation-outcomes).

## Edit a subscription

`PATCH /api/v1/x-honk/providers/{provider_id}` edits the writable main source.
Use the returned ID: a change to the fetch identity can change it. A null
`user_agent` restores the default. An `update_interval` of zero disables
periodic refresh. `format` describes the last accepted body, including one
restored from cache.
