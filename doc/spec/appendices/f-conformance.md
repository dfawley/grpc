> [!WARNING]
> This document is part of a new, experimental
> [gRPC specification](../README.md). It was generated primarily by AI and has not
> yet been fully reviewed.

# Appendix F. Conformance and Interoperability Tests (Informative)

<!-- Sources: doc/interop-test-descriptions.md, doc/http2-interop-test-descriptions.md, doc/xds-test-descriptions.md, doc/connection-backoff-interop-test-description.md, doc/connection-backoff.md -->

This appendix is informative. gRPC has no formal conformance certification.
Instead, implementations check that they interoperate by running shared test
suites against each other. Each suite is described in its own document in
`grpc/doc`. The descriptions there are the reference for test procedures and
assertions. This appendix summarizes what each suite covers and which parts
of this specification it exercises.

A test passing does not establish conformance with this specification, and
the suites do not cover every requirement. Where a test description and this
specification disagree, this specification describes the intended behavior.

All suites use the test service in
[`grpc/testing/test.proto`](https://github.com/grpc/grpc-proto/blob/master/grpc/testing/test.proto),
with messages in
[`grpc/testing/messages.proto`](https://github.com/grpc/grpc-proto/blob/master/grpc/testing/messages.proto)
and
[`grpc/testing/empty.proto`](https://github.com/grpc/grpc-proto/blob/master/grpc/testing/empty.proto).
The main services are
`grpc.testing.TestService` (`EmptyCall`, `UnaryCall`, `CacheableUnaryCall`,
`StreamingOutputCall`, `StreamingInputCall`, `FullDuplexCall`,
`HalfDuplexCall`, `UnimplementedCall`), `grpc.testing.UnimplementedService`,
`grpc.testing.ReconnectService`, `grpc.testing.LoadBalancerStatsService`, and
`grpc.testing.XdsUpdateClientConfigureService`.

## F.1 Core Interoperability Tests

Document: [interop-test-descriptions.md](../../interop-test-descriptions.md)

A test client and a test server, possibly from different implementations, run
named test cases over plaintext or TLS (with ALPN and certificate checking).
The client is given a test case name on the command line. The server
implements a fixed set of *server features*, which are behaviors of the test
service that clients depend on: empty calls, unary and streaming calls with
response parameters and payload sizes, compressed requests and responses,
echoing status, echoing metadata, response intervals, echoing
authentication information, backend metrics reports, filling in the peer
socket address, and a `MAX_CONCURRENT_STREAMS` limit.

| Area | Test cases | Spec sections exercised |
| --- | --- | --- |
| Basic RPC types | `empty_unary`, `large_unary`, `client_streaming`, `server_streaming`, `ping_pong`, `empty_stream` | [Core RPC Semantics](../rpc-semantics/README.md); [gRPC over HTTP/2](../wire-protocol/http2.md); [Protocol Buffers Mapping](../wire-protocol/protobuf.md) |
| Compression | `client_compressed_unary`, `server_compressed_unary`, `client_compressed_streaming`, `server_compressed_streaming` (per-message compression flags, compression with feature probing) | [Compression](../rpc-semantics/README.md); [gRPC over HTTP/2](../wire-protocol/http2.md) ([`grpc-encoding` and `grpc-accept-encoding`](../wire-protocol/http2.md#39-grpc-encoding-and-grpc-accept-encoding), [gRPC over HTTP/2: Length-Prefixed Messages](../wire-protocol/http2.md#5-length-prefixed-messages)); [Server Behavior](../server/server.md) ([Server Behavior: Compression](../server/server.md#34-compression)) |
| Call credentials | `oauth2_auth_token`, `per_rpc_creds`, `jwt_token_creds`, `compute_engine_creds` (the server echoes the authenticated user and OAuth scope) | [Call Credentials](../security/call-credentials.md); [Security](../security/README.md) |
| Metadata | `custom_metadata` (initial and trailing metadata echo, including binary values) | [Metadata](../rpc-semantics/README.md); [gRPC over HTTP/2](../wire-protocol/http2.md) ([gRPC over HTTP/2: Metadata Encoding](../wire-protocol/http2.md#4-metadata-encoding)) |
| Status | `status_code_and_message`, `special_status_message` (percent-encoding of non-ASCII and special characters in `grpc-message`), `unimplemented_method`, `unimplemented_service` | [Status](../rpc-semantics/README.md); [gRPC over HTTP/2](../wire-protocol/http2.md) ([`grpc-status`](../wire-protocol/http2.md#63-grpc-status), [`grpc-message`](../wire-protocol/http2.md#64-grpc-message)); [Server Behavior](../server/server.md) ([Server Behavior: Method Dispatch](../server/server.md#22-method-dispatch)) |
| Cancellation and deadlines | `cancel_after_begin`, `cancel_after_first_response`, `timeout_on_sleeping_server` | [Cancellation](../rpc-semantics/README.md); [Deadlines](../rpc-semantics/README.md); [gRPC over HTTP/2](../wire-protocol/http2.md) ([`grpc-timeout`](../wire-protocol/http2.md#37-grpc-timeout), [gRPC over HTTP/2: Errors, Cancellation, and RST_STREAM](../wire-protocol/http2.md#8-errors-cancellation-and-rst_stream)) |
| Stability | `rpc_soak` (many RPCs on one channel), `channel_soak` (a new channel for each RPC), with latency and failure thresholds | [Channel](../client-channel/channel.md); [Subchannels and Connections](../client-channel/subchannels.md) |
| Backend metrics (ORCA) | `orca_per_rpc` and `orca_oob`: a custom test LB policy, selected by service config, receives per-call reports (`endpoint-load-metrics-bin`) and out-of-band reports | [Backend Metrics (ORCA)](../services/orca.md); [Load Balancing](../client-channel/load-balancing.md) (backend metrics consumption) |
| Connection scaling | `max_concurrent_streams_connection_scaling`: with `connectionScaling.maxConnectionsPerSubchannel` = 2 and a server stream limit of 2, the third concurrent stream uses a new connection | [Subchannels and Connections](../client-channel/subchannels.md) ([Subchannels and Connections: MAX_CONCURRENT_STREAMS Connection Scaling](../client-channel/subchannels.md#8-max_concurrent_streams-connection-scaling)); [Service Config](../client-channel/service-config.md) ([`connectionScaling`](../client-channel/service-config.md#56-connectionscaling)) |

The `cacheable_unary` test case in the test descriptions sends requests with
`GET`, which this specification does not allow (see
[`:method`, `:scheme`, and `:path`](../wire-protocol/http2.md#33-method-scheme-and-path)).
It is not a conformance test.

Test cases for Google-specific credentials (`google_default_credentials`,
`compute_engine_channel_credentials`) are also in this document. They run
only against Google production servers and exercise vendor-specific features
that implementations MAY provide:

| Test case | What it checks | Spec sections exercised |
| --- | --- | --- |
| `google_default_credentials` | A unary call with `fill_username: true` succeeds using Google default credentials, and the response username is the expected default service account. | [Google Default Credentials](../vendor-specific/google-default-credentials.md) |
| `compute_engine_channel_credentials` | The same, using compute engine channel credentials on a GCP VM. | [Google Default Credentials](../vendor-specific/google-default-credentials.md) ([Google Default Credentials: Compute Engine Channel Credentials](../vendor-specific/google-default-credentials.md#5-compute-engine-channel-credentials)) |

The document also lists experimental and to-do tests (for example
`long_lived_channel`), which are not part of the standard interop matrix.

## F.2 HTTP/2 Transport Tests

Document: [http2-interop-test-descriptions.md](../../http2-interop-test-descriptions.md)

A purpose-built HTTP/2 test server sends deliberately unusual frame
sequences, and a regular gRPC client must handle them. The server and client
run the same named test case.

| Test case | What it checks | Spec sections exercised |
| --- | --- | --- |
| `goaway` | The client moves new RPCs to a new connection after GOAWAY, without application involvement. | [gRPC over HTTP/2](../wire-protocol/http2.md) ([GOAWAY](../wire-protocol/http2.md#92-goaway)); [HTTP/2 Client Transport](../client-channel/transports/http2.md) ([HTTP/2 Client Transport: Handling GOAWAY](../client-channel/transports/http2.md#51-handling-goaway)); [Channel](../client-channel/channel.md) |
| `rst_after_header`, `rst_during_data`, `rst_after_data` | The client fails the RPC correctly when the server resets the stream after headers, partway through data, or after all data. | [gRPC over HTTP/2](../wire-protocol/http2.md) ([RST_STREAM](../wire-protocol/http2.md#82-rst_stream)) |
| `ping` | The client acknowledges every PING. | [gRPC over HTTP/2](../wire-protocol/http2.md) ([PING](../wire-protocol/http2.md#93-ping)); [HTTP/2 Client Transport](../client-channel/transports/http2.md) ([HTTP/2 Client Transport: Liveness](../client-channel/transports/http2.md#6-liveness)) |
| `max_streams` | The client respects the server's `SETTINGS_MAX_CONCURRENT_STREAMS`, queuing RPCs beyond the limit instead of failing them. | [HTTP/2 Client Transport](../client-channel/transports/http2.md) ([HTTP/2 Client Transport: SETTINGS](../client-channel/transports/http2.md#22-settings), [HTTP/2 Client Transport: Stream Limits](../client-channel/transports/http2.md#4-stream-limits)) |
| `data_frame_padding`, `no_df_padding_sanity_test` | The client handles padded and many small DATA frames, including correct flow-control accounting for padding. | [gRPC over HTTP/2](../wire-protocol/http2.md) ([gRPC over HTTP/2: Length-Prefixed Messages](../wire-protocol/http2.md#5-length-prefixed-messages)); [HTTP/2 Client Transport](../client-channel/transports/http2.md) ([HTTP/2 Client Transport: Flow Control](../client-channel/transports/http2.md#7-flow-control)) |

## F.3 Connection Backoff Test

Document: [connection-backoff-interop-test-description.md](../../connection-backoff-interop-test-description.md)

The client calls `ReconnectService.Start` on a plaintext control port. It then
connects with TLS to a retry port where the test server closes every incoming
TCP connection. The client keeps reconnecting for about 540 seconds (roughly
13 attempts). It then calls `Stop`. The server records the time of each
reconnection attempt, compares the backoff intervals with the connection
backoff algorithm, and returns the intervals and a pass/fail verdict. The
client may also check the intervals itself.

Spec sections exercised: [Subchannels and Connections](../client-channel/subchannels.md) ([Subchannels and Connections: Connection Backoff](../client-channel/subchannels.md#7-connection-backoff), connection backoff).

## F.4 xDS Interoperability Tests

Document: [xds-test-descriptions.md](../../xds-test-descriptions.md)

These tests run real gRPC xDS clients and servers against a real xDS control
plane. Unlike the other suites, the client and server do not know which
scenario is being tested. A separate test driver configures the control plane
and the backends. It then queries the client's `LoadBalancerStatsService`
(`GetClientStats` for the next N RPCs, and `GetClientAccumulatedStats`) to
check how RPCs were distributed across peers, and what statuses they
returned. The driver can change the client's RPC types, metadata, and timeout
during a test through `XdsUpdateClientConfigureService`.

- The **test server** serves the test service on one port and runs health,
  channelz, and admin (CSDS) services on a maintenance port. In secure mode it
  uses xDS server credentials.
- The test server honors an `rpc-behavior` request header (sleep, keep the
  stream open, return an error code, succeed on a given retry attempt using
  `grpc-previous-rpc-attempts`, or apply only on a given host name). The
  test server can also report ORCA metrics in-band or out-of-band for WRR
  testing.
- The **test client** sends a constant rate of unary RPCs over one or more
  channels. In secure mode it uses xDS channel credentials.

Each test case is listed with what it checks and the spec sections it
exercises.

- `ping_pong`, `round_robin`: Every backend gets traffic. Traffic is spread evenly. Spec sections exercised: [Client Data Plane](../xds/client.md); [xDS LB Policies](../xds/lb-policies.md); [`round_robin`](../client-channel/lb-policies/round_robin.md).
- `backends_restart`: Traffic resumes after all backends stop and restart. Spec sections exercised: [Subchannels and Connections](../client-channel/subchannels.md); [`round_robin`](../client-channel/lb-policies/round_robin.md).
- `secondary_locality_gets_requests_on_primary_failure`, `secondary_locality_gets_no_requests_on_partial_primary_failure`, `gentle_failover`, `load_based_failover`: Priority and locality failover. Spec sections exercised: [`priority`](../client-channel/lb-policies/priority.md); [ClusterLoadAssignment](../xds/resources/endpoint.md); [xDS LB Policies](../xds/lb-policies.md) ([`cds`](../xds/lb-policies/cds.md)).
- `remove_instance_group`, `change_backend_service`: Endpoint and cluster changes take effect without failures. Spec sections exercised: [XdsClient](../xds/xds-client.md); [Client Data Plane](../xds/client.md) ([Client Data Plane: XdsDependencyManager](../xds/client.md#2-xdsdependencymanager), [Cluster references and two-phase removal](../xds/client.md#54-cluster-references-and-two-phase-removal)).
- `traffic_splitting`, `path_matching`, `header_matching`: Weighted clusters, and route matching on path and headers. Spec sections exercised: [RouteConfiguration](../xds/resources/route-configuration.md); [Client Data Plane](../xds/client.md) ([Client Data Plane: xDS ConfigSelector](../xds/client.md#5-xds-configselector)).
- `circuit_breaking`: Outstanding requests to a cluster are limited by `max_requests`. Spec sections exercised: [Cluster](../xds/resources/cluster.md) ([Circuit Breakers](../xds/resources/cluster.md#3-circuit-breakers)); [xDS LB Policies](../xds/lb-policies.md) ([Circuit breaking](../xds/lb-policies/xds_cluster_impl.md#circuit-breaking)).
- `timeout`: `max_stream_duration` on a route makes RPCs fail with `DEADLINE_EXCEEDED`. Spec sections exercised: [RouteConfiguration](../xds/resources/route-configuration.md) ([Max Stream Duration](../xds/resources/route-configuration.md#9-max-stream-duration)); [Client Data Plane](../xds/client.md) ([Timeout](../xds/client.md#56-timeout)).
- `api_listener`: Replacing the API listener under the same name keeps working. Spec sections exercised: [Listener](../xds/resources/listener.md); [XdsClient](../xds/xds-client.md).
- `metadata_filter`, `forwarding_rule_port_match`, `forwarding_rule_default_port`: Control-plane matching on node metadata and on the target port. Spec sections exercised: [Bootstrap](../xds/bootstrap.md) ([Node Object](../xds/bootstrap.md#42-node-object)); [Client Data Plane](../xds/client.md) ([Client Data Plane: The `xds` Resolver](../xds/client.md#1-the-xds-resolver)).
- `outlier_detection`: A failing backend is temporarily ejected. Spec sections exercised: [`outlier_detection`](../client-channel/lb-policies/outlier_detection.md); [Cluster](../xds/resources/cluster.md) ([Outlier Detection](../xds/resources/cluster.md#4-outlier-detection)).
- `custom_lb`: A custom LB policy is selected through `TypedStruct`. An unsupported policy in the list is skipped. Spec sections exercised: [xDS LB Policies](../xds/lb-policies.md) ([xDS LB Policies: xDS LB Policy Registry](../xds/lb-policies.md#2-xds-lb-policy-registry)).

Some cases (`metadata_filter` and the forwarding-rule cases) test behavior of
a particular control plane as much as of the gRPC client.

## F.5 Coverage Gaps

The suites above do not exercise many parts of this specification, for
example:

- retries and hedging beyond the `rpc-behavior` hooks;
- the service config delivered through DNS;
- keepalive enforcement;
- true binary metadata and HTTP/3;
- xDS security, RBAC, fault injection, and stateful session affinity;
- channelz, binary logging, and OpenTelemetry metrics and tracing.

Implementations are expected to test these with their own unit and
end-to-end tests.
