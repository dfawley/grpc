> [!WARNING]
> This document is part of a new, experimental
> [gRPC specification](../README.md). It was generated primarily by AI and has not
> yet been fully reviewed.

# 4. Client Channel

<!-- Sources: doc/load-balancing.md, doc/naming.md, doc/service_config.md, A31, A61 -->

This section specifies the client channel's architecture, its public API, and
the internal plugin APIs between the channel and its components: target URI
parsing and name resolution, service configuration, per-call dispatch, load
balancing and the standard LB policies, subchannels, client transports, HTTP
CONNECT proxies, client-side health checking, backend metrics (ORCA), and
retries and hedging.

## Contents

- [4.1 Client Channel Architecture](architecture.md): components, architecture, connection establishment walkthrough
- [4.2 Channel](channel.md): creation, targets, authority, connectivity state, idleness, shutdown
- [4.3 Name Resolution](name-resolution.md): resolver registry, resolver API, resolver results, built-in resolvers
- [4.4 Service Config](service-config.md): format, delivery, validation, field reference
- [4.5 Per-call Configuration and Call Flow](call-dispatch.md): ConfigSelector, RPC dispatch
- [4.6 Load Balancing](load-balancing.md): LB policy, helper, picker, and subchannel APIs; state aggregation; policy switching; backend metrics consumption
  - [`pick_first`](lb-policies/pick_first.md)
  - [`round_robin`](lb-policies/round_robin.md)
  - [`weighted_round_robin`](lb-policies/weighted_round_robin.md)
  - [`least_request`](lb-policies/least_request.md)
  - [`ring_hash`](lb-policies/ring_hash.md)
  - [`random_subsetting`](lb-policies/random_subsetting.md)
  - [`outlier_detection`](lb-policies/outlier_detection.md)
  - [`priority`](lb-policies/priority.md)
  - [`weighted_target`](lb-policies/weighted_target.md)
  - [`rls`](lb-policies/rls.md)
- [4.7 Subchannels and Connections](subchannels.md): connection backoff, MAX_CONCURRENT_STREAMS connection scaling, connection-scoped watchers and streams
- [4.8 Client Transports](transports.md): what any client transport provides to the subchannel
  - [HTTP/2 Client Transport](transports/http2.md): settings, stream limits, flow control, keepalive, GOAWAY handling
  - [HTTP/3 Client Transport](transports/http3.md)
  - [In-Process Client Transport](transports/in-process.md)
- [4.9 HTTP CONNECT Proxy Support](proxy.md): proxy mapping and the CONNECT handshake
- [4.10 Client-Side Health Checking](health-checking.md): health checking using the health service
- [4.11 Client-Side Backend Metrics (ORCA)](backend-metrics.md): per-call and out-of-band backend metric reports
- [4.12 Retries and Hedging](retries.md): retry and hedging policies, throttling, transparent retries
