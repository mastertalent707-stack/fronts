# @fronts/core

## 2.0.0-next.1

### Minor Changes

- 7522487: Add context-aware per-instance service providers with revocation and deterministic async disposal.
- 84bc146: Add asynchronous resolution-aware container planning, pass resolved deployments into container preparation, and expose planners through the React and Vue host adapters.
- 1a41921: Expose cleanup failures in instance snapshots and host audits, and reject host disposal when
  runtime resources could not be released completely.
- 623c1d5: Require one-time iframe capability negotiation and enforce the resulting grant on every RPC call.
- 8877f6d: Add correlated host operation contexts to resolver, loader, and container extension boundaries.

### Patch Changes

- e06b8da: Advance Host transactions to the mount phase before invoking applications so cancellation and observability are attributed correctly.
- bcd3df0: Attribute typed nested failures to the active Host lifecycle phase while retaining their original code, details, and cause.
- c3fe275: Retain ownership metadata for containers acquired after cancellation so disposal contract
  violations remain visible to host audits.
- bc80dfb: Make iframe agent shutdown await cleanup for application handles that arrive after mount cancellation.
- 221f1e5: Make asynchronous capability authorization abort-aware and expose the instance signal to policies.
- a74c397: Cancel pending iframe update, activate, and deactivate RPC calls when the application lifetime ends.
- f48a1c8: Track and clean container and application handles that resolve after a mount is cancelled.
- 44457b0: Stop iframe agent sessions when an application failure notification cannot be delivered.
- 2069f8c: Unmount iframe application handles that expose cleanup but fail the remaining runtime contract validation.
- 5a57541: Stop awaiting cancelled service providers and dispose any provider result that arrives later.
- 2ca3604: Close iframe RPC peers when a fire-and-forget request response cannot be delivered.
- a0ed61f: Release replacement transaction markers and clean partial staging slots when slot creation fails.
- 9aa4fac: Delay linking caller abort signals until mount identifiers and transaction inputs have been
  validated.
- b0f28b5: Snapshot and freeze iframe agent identity, resolution, operation, and mount context envelopes.
- d641651: Snapshot and freeze host-issued references, operations, identities, resolution policy, and resolved
  deployment envelopes before exposing them to runtime extensions.
- cdb3121: Freeze service provider and capability policy context envelopes before invoking host extensions.
- b2ec9e4: Reject generic iframe attributes that could override Fronts security options, protocol state, or
  inline event handlers.
- 93189ef: Honor resolver cancellation after every asynchronous policy, cache, fallback, and registry boundary.
- 71d3bc6: Route custom container types through explicitly configured own loader properties instead of inherited object prototype members.
- 08db35a: Ignore unrelated window messaging protocols without closing their transferred MessagePorts.
- be3ab20: Snapshot container requests into null-prototype envelopes so data fields cannot alter adapter inheritance.
- 7f8372b: Isolate iframe RPC notification listeners so one observer cannot block later listeners or escape the MessagePort event loop.
- e399e31: Keep host lifecycle and cleanup operations running when a custom observability clock throws or returns a non-finite timestamp.
- a13a774: Treat configured iframe capabilities as an optional negotiation maximum while preserving strict
  capability requirements for ordinary applications and the real child application.
- 61243c1: Report malformed iframe agent origin allowlists as stable iframe protocol errors.
- 0b09d48: Notify the remote iframe RPC peer before closing a MessagePort so pending requests reject immediately and both peers release their state.
- 79a9f8e: Scope each host event subscription to its own unsubscribe function so stale cleanup cannot remove later subscriptions that reuse a listener.
- 51312fb: Scope iframe RPC disposer functions to the handler or listener registration that created them so stale cleanup cannot remove later registrations.
- 23f1c69: Attach the requested operation phase to errors returned by disposed Hosts so callers and telemetry can route them consistently.
- 501bca0: Preserve resolved source types through container registries and inline host container adapters.
- 91ef583: Preserve typed capability and iframe validation errors for values that cannot be stringified.
- 928aca2: Preserve service provider validation errors while reporting failures from rolling back an invalid
  provider result as incomplete host cleanup.
- 7d2037c: Insert registry resolution query parameters before URL fragments so they reach the server.
- 378a834: Ignore duplicate in-flight iframe RPC request identifiers so they cannot replace cancellation state or dispatch twice.
- a47bf1e: Require remote application modules to provide their default application as an own export.
- 25b86ce: Reject inherited application reference fields so prototype state cannot alter resolution requests.
- 1c62868: Reject container requests whose routing type would be lost while snapshotting inherited fields.
- e50dc9b: Only honor the internal iframe capability-negotiation marker when it belongs to the proxy app.
- 6d837e4: Reject inherited resolution contract fields that would be lost from the host deployment snapshot.
- 912f0a8: Report malformed or duplicate iframe connections without throwing from the window message handler
  or retaining transferred message ports.
- 49c3290: Release terminal application records after complete cleanup so instance identities can be reused.
- 1f8d692: Report iframe application cleanup failures from agent stop after closing every session resource.
- aa725ec: Emit host error events when an application does not implement a requested update lifecycle.
- 9ffd0d5: Require iframe agents to preserve a dedicated cross-origin identity so exact-origin connection messages are deliverable without a wildcard target.
- 7983536: Keep terminal application records auditable until every abandoned acquisition cleanup settles.
- 35a067b: Remove a partially appended iframe agent root when the target reports an insertion failure.
- 65b8c89: Close both iframe proxy message ports when RPC peer construction fails.
- 284d964: Remove built-in container elements when a target append fails after partially inserting them.
- e1f2cda: Roll back a ready replacement if committing its staging container fails before the previous application is unmounted.
- 82fb033: Serialize arbitrary iframe errors safely even when values cannot be stringified or expose throwing property getters.
- e89650d: Settle local iframe RPC requests even when their best-effort cancellation frame cannot be sent.
- d881ac8: Abort iframe proxy readiness when the handle is unmounted before frame loading or agent handshake completes.
- 2848fac: Make concurrent iframe agent stop calls await the same in-progress session cleanup.
- 6554730: Share one application cleanup operation between iframe lifecycle unmount requests and agent shutdown, including mounts that finish after cancellation.
- d41af74: Snapshot mount props, target, timeout, resolution policy, and container configuration before
  asynchronous resolution begins.
- 1d21b4e: Publish the first complete Fronts 2.0 application runtime alpha, including the framework-neutral
  protocol and host, Module Federation 2 adapter, React and Vue 3 adapters, isolation containers,
  production replacement controls, observability, and examples.
- ec6d921: Track and abort direct resolve, load, and preload operations as part of host disposal and audit.
- f6d88ed: Reject application handles whose optional lifecycle members are not functions.
- 31585fa: Reject malformed application reference objects and non-string fields with stable resolution
  errors.
- fb05f23: Reject malformed container adapters when they are registered instead of deferring configuration errors until mount.
- ac27826: Validate container requests before starting a host mount transaction and map unreadable request objects to container failures.
- d44288b: Normalize iframe agent host identifiers and reject empty or non-string runtime values.
- 48147e0: Reject invalid iframe RPC methods, callbacks, channels, and registrations made after a peer is closed.
- 1a0758a: Validate iframe RPC request, response, notification, cancellation, and serialized error fields before dispatch.
- c519dde: Validate iframe session identities and require their name, expose, and version to match the resolved application before loading it.
- 23c2584: Validate custom prepared container results and roll back invalid results before handing them to the
  host lifecycle.
- ea3277c: Validate host and per-mount readiness timeouts before resolving, loading, or mounting an
  application.
- e2275e4: Validate resolution policy strings and metadata objects before invoking deployment resolvers.
- 2d69442: Reject resolution decisions with mismatched references, invalid versions, or non-record metadata.
- 3d47d4b: Validate explicit and generated runtime identifiers and report invalid detached operation IDs in
  their matching resolve or load phase.
- fc5086a: Require branded applications to pass the same protocol name and version checks as structural
  remote applications.
- 2afdec0: Wait for complete replacement transaction rollback and staging cleanup before host disposal audits
  the runtime as idle.
