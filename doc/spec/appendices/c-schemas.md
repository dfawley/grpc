> [!WARNING]
> This document is part of a new, experimental
> [gRPC specification](../README.md). It was generated primarily by AI and has not
> yet been fully reviewed.

# Appendix C. Protocol Buffer and JSON Schema Index

<!-- Sources: doc/spec/** (all sections, by grep of proto/type references), grpc-proto grpc/**, Envoy API (envoyproxy/envoy api/), cncf/xds API -->

This appendix lists every protocol buffer file, message, and JSON schema that
this specification refers to, and links each one to the section that defines
how gRPC uses it. The linked sections are normative. This index is not.

Paths are repository-relative:

- **grpc-proto**: `grpc/...` files in the
  [`grpc/grpc-proto`](https://github.com/grpc/grpc-proto) repository.
- **Envoy API**: `envoy/...` files under `api/` in the `envoyproxy/envoy`
  repository (also mirrored as `envoyproxy/data-plane-api`).
- **cncf/xds**: `xds/...` and `udpa/...` files in the `cncf/xds` repository.
- **googleapis**: `google/rpc/...` files in the `googleapis/googleapis`
  repository. `google/protobuf/...` well-known types ship with Protocol
  Buffers.

## C.1 gRPC Protocol Buffer Definitions (grpc-proto)

| File | Messages / services | Used for | Defined in |
| --- | --- | --- | --- |
| [`grpc/lookup/v1/rls_config.proto`](https://github.com/grpc/grpc-proto/blob/master/grpc/lookup/v1/rls_config.proto) | `RouteLookupClusterSpecifier`, `RouteLookupConfig`, `GrpcKeyBuilder`, `NameMatcher`, `HttpKeyBuilder` (ignored) | xDS RLS cluster specifier plugin wire configuration | [RouteConfiguration](../xds/resources/route-configuration.md) ([RLS Cluster Specifier Plugin](../xds/resources/route-configuration.md#53-rls-cluster-specifier-plugin)) |
| [`grpc/lookup/v1/rls.proto`](https://github.com/grpc/grpc-proto/blob/master/grpc/lookup/v1/rls.proto) | `grpc.lookup.v1.RouteLookupService` (`RouteLookup`), `RouteLookupRequest`, `RouteLookupResponse` | Lookups sent by the `rls` policy to its lookup server | [`rls`](../client-channel/lb-policies/rls.md) ([`RouteLookup` RPC](../client-channel/lb-policies/rls.md#routelookup-rpc)) |
| [`grpc/health/v1/health.proto`](https://github.com/grpc/grpc-proto/blob/master/grpc/health/v1/health.proto) | `grpc.health.v1.Health` (`Check`, `Watch`, `List`), `HealthCheckRequest`, `HealthCheckResponse`, `HealthListRequest`, `HealthListResponse` | Health service and client-side health checking | [Health Service](../services/health.md); [Client-Side Health Checking](../client-channel/health-checking.md) |
| [`grpc/reflection/v1/reflection.proto`](https://github.com/grpc/grpc-proto/blob/master/grpc/reflection/v1/reflection.proto) | `grpc.reflection.v1.ServerReflection` (`ServerReflectionInfo`) and its request/response messages | Server reflection | [Server Reflection](../services/reflection.md) |
| [`grpc/reflection/v1alpha/reflection.proto`](https://github.com/grpc/grpc-proto/blob/master/grpc/reflection/v1alpha/reflection.proto) | `grpc.reflection.v1alpha.ServerReflection` | Deprecated reflection version, wire-identical to v1. Servers SHOULD still serve it. | [Server Reflection](../services/reflection.md) ([Server Reflection: Versions](../services/reflection.md#6-versions)) |
| [`grpc/channelz/v1/channelz.proto`](https://github.com/grpc/grpc-proto/blob/master/grpc/channelz/v1/channelz.proto) | `grpc.channelz.v1.Channelz`, `Channel`, `Subchannel`, `Server`, `Socket`, `ChannelTrace`, `SocketData`, `Security`, and others | Channelz service and data model | [Channelz](../observability/channelz.md); [Admin Interface](../services/admin.md) |
| [`grpc/binlog/v1/binarylog.proto`](https://github.com/grpc/grpc-proto/blob/master/grpc/binlog/v1/binarylog.proto) | `GrpcLogEntry`, `ClientHeader`, `ServerHeader`, `Trailer`, `Message`, `Metadata`, `MetadataEntry`, `Address` | Binary log record format | [Binary Logging](../observability/binary-logging.md) |
| [`grpc/gcp/handshaker.proto`](https://github.com/grpc/grpc-proto/blob/master/grpc/gcp/handshaker.proto) | `grpc.gcp.HandshakerService` (`DoHandshake`), `HandshakerReq`, `HandshakerResp`, `HandshakerResult`, `StartClientHandshakeReq`, `StartServerHandshakeReq`, `NextHandshakeMessageReq`, `Identity`, and others | ALTS handshake with the handshaker service | [ALTS](../security/alts.md) ([Handshaker Service](../security/alts.md#2-handshaker-service), [Handshake](../security/alts.md#3-handshake)) |
| [`grpc/gcp/transport_security_common.proto`](https://github.com/grpc/grpc-proto/blob/master/grpc/gcp/transport_security_common.proto) | `RpcProtocolVersions`, `SecurityLevel` | ALTS RPC protocol version negotiation | [ALTS](../security/alts.md) ([RPC Protocol Versions](../security/alts.md#4-rpc-protocol-versions)) |
| [`grpc/gcp/altscontext.proto`](https://github.com/grpc/grpc-proto/blob/master/grpc/gcp/altscontext.proto) | `grpc.gcp.AltsContext` | ALTS peer context exposed in the `AuthContext` | [ALTS](../security/alts.md) ([AuthContext](../security/alts.md#7-authcontext)) |
| [`grpc/testing/test.proto`](https://github.com/grpc/grpc-proto/blob/master/grpc/testing/test.proto), [`grpc/testing/messages.proto`](https://github.com/grpc/grpc-proto/blob/master/grpc/testing/messages.proto), [`grpc/testing/empty.proto`](https://github.com/grpc/grpc-proto/blob/master/grpc/testing/empty.proto) | `grpc.testing.TestService`, `UnimplementedService`, `ReconnectService`, `LoadBalancerStatsService`, `XdsUpdateClientConfigureService`, and request/response messages | Interop and xDS conformance test services | [Appendix F](f-conformance.md) |

## C.2 Other Protocol Buffer Definitions Used by the Core Protocol

| File | Messages | Used for | Defined in |
| --- | --- | --- | --- |
| `google/rpc/status.proto` (googleapis) | `google.rpc.Status` | Value of `grpc-status-details-bin` (rich error details) | [Protocol Buffers Mapping](../wire-protocol/protobuf.md) ([Protocol Buffers Mapping: Rich Error Details](../wire-protocol/protobuf.md#4-rich-error-details)); [Core RPC Semantics](../rpc-semantics/README.md) ([Core RPC Semantics: Rich Error Details](../rpc-semantics/README.md#105-rich-error-details)) |
| `google/rpc/code.proto` (googleapis) | `google.rpc.Code` | Status code numbering in `google.rpc.Status`, matching gRPC status codes | [Core RPC Semantics](../rpc-semantics/README.md) ([Core RPC Semantics: Status Codes](../rpc-semantics/README.md#101-status-codes)); [Protocol Buffers Mapping](../wire-protocol/protobuf.md) ([Protocol Buffers Mapping: Rich Error Details](../wire-protocol/protobuf.md#4-rich-error-details)) |
| `google/rpc/error_details.proto` (googleapis) | Standard error detail messages (including `ErrorInfo`) | Recommended payloads for `google.rpc.Status.details` | [Core RPC Semantics](../rpc-semantics/README.md) ([Core RPC Semantics: Rich Error Details](../rpc-semantics/README.md#105-rich-error-details)); [Protocol Buffers Mapping](../wire-protocol/protobuf.md) ([Protocol Buffers Mapping: Rich Error Details](../wire-protocol/protobuf.md#4-rich-error-details)) |
| `google/protobuf/descriptor.proto` | `FileDescriptorProto` | Payload of reflection responses | [Server Reflection](../services/reflection.md) |
| `google/protobuf/duration.proto`, `timestamp.proto`, `struct.proto`, `wrappers.proto`, `any.proto` | `Duration`, `Timestamp`, `Struct`, `BoolValue`, `UInt32Value`, `UInt64Value`, `Int64Value`, `FloatValue`, `StringValue`, `Any` | Used in observability records and xDS resources | [Common Types](../xds/resources/common-types.md); [Channelz](../observability/channelz.md); [Binary Logging](../observability/binary-logging.md); [Client Status Discovery Service (CSDS)](../xds/csds.md) |

## C.3 Backend Metrics (ORCA, cncf/xds)

| File | Messages / services | Used for | Defined in |
| --- | --- | --- | --- |
| `xds/data/orca/v3/orca_load_report.proto` | `xds.data.orca.v3.OrcaLoadReport` | Per-request reports (`endpoint-load-metrics-bin` trailer) and OOB reports | [Backend Metrics (ORCA)](../services/orca.md); [Load Balancing](../client-channel/load-balancing.md) ([Load Balancing: Consuming Backend Metrics](../client-channel/load-balancing.md#13-consuming-backend-metrics)) |
| `xds/service/orca/v3/orca.proto` | `xds.service.orca.v3.OpenRcaService` (`StreamCoreMetrics`), `OrcaLoadReportRequest` | Out-of-band backend metric reporting | [Backend Metrics (ORCA)](../services/orca.md) ([Backend Metrics (ORCA): Out-of-Band Reporting](../services/orca.md#4-out-of-band-reporting)); [`weighted_round_robin`](../client-channel/lb-policies/weighted_round_robin.md) |

## C.4 xDS Transport Protocols

| File | Messages / services | Used for | Defined in |
| --- | --- | --- | --- |
| `envoy/service/discovery/v3/ads.proto`, `envoy/service/discovery/v3/discovery.proto` | `envoy.service.discovery.v3.AggregatedDiscoveryService` (`StreamAggregatedResources`), `DiscoveryRequest`, `DiscoveryResponse`, `Resource`, `ResourceError`, `ResourceName` | ADS (state-of-the-world variant) | [XdsClient](../xds/xds-client.md) ([XdsClient: ADS Stream](../xds/xds-client.md#4-ads-stream), [Server-reported resource errors](../xds/xds-client.md#45-server-reported-resource-errors)) |
| `envoy/service/load_stats/v3/lrs.proto` | `envoy.service.load_stats.v3.LoadReportingService` (`StreamLoadStats`), `LoadStatsRequest`, `LoadStatsResponse` | LRS | [Load Reporting (LRS)](../xds/load-reporting.md) |
| `envoy/config/endpoint/v3/load_report.proto` | `ClusterStats`, `UpstreamLocalityStats`, `EndpointLoadMetricStats`, `UnnamedEndpointLoadMetricStats` | LRS report contents | [Load Reporting (LRS)](../xds/load-reporting.md) ([Load Reporting (LRS): LRS Stream Protocol](../xds/load-reporting.md#3-lrs-stream-protocol), [Load Reporting (LRS): Backend Metrics from ORCA](../xds/load-reporting.md#4-backend-metrics-from-orca)) |
| `envoy/service/status/v3/csds.proto` | `envoy.service.status.v3.ClientStatusDiscoveryService` (`FetchClientStatus`, `StreamClientStatus`), `ClientStatusRequest`, `ClientStatusResponse`, `ClientConfig`, `ClientConfig.GenericXdsConfig` | CSDS | [CSDS](../xds/csds.md); [Admin Interface](../services/admin.md) |
| `envoy/admin/v3/config_dump_shared.proto` | `envoy.admin.v3.ClientResourceStatus`, `UpdateFailureState` | Per-resource status in CSDS | [Client Status Discovery Service (CSDS)](../xds/csds.md) ([Client Status Discovery Service (CSDS): Response Contents](../xds/csds.md#3-response-contents)) |
| `envoy/config/core/v3/base.proto` | `Node`, `Locality`, `Metadata`, `RuntimeFractionalPercent`, `TransportSocket` | Client identification (`node` in the bootstrap and in requests), localities, metadata, and transport socket wrappers | [Bootstrap](../xds/bootstrap.md) ([Node Object](../xds/bootstrap.md#42-node-object)); [Common Types](../xds/resources/common-types.md); [Cluster](../xds/resources/cluster.md) ([Transport Socket](../xds/resources/cluster.md#6-transport-socket)) |

## C.5 xDS Resources (Envoy API)

Each resource type is listed with its main files and the documents that
define its handling.

- `envoy.config.listener.v3.Listener` (client: API listener). Main files: `envoy/config/listener/v3/listener.proto`, `api_listener.proto`. Defined in: [Listener (Client Side)](../xds/resources/listener.md).
- `envoy.config.listener.v3.Listener` (server: `FilterChain`, `FilterChainMatch`). Main files: `envoy/config/listener/v3/listener.proto`, `listener_components.proto`. Defined in: [xDS-Enabled Servers](../xds/server.md).
- `envoy.extensions.filters.network.http_connection_manager.v3.HttpConnectionManager`. Main files: `envoy/extensions/filters/network/http_connection_manager/v3/http_connection_manager.proto`. Defined in: [Listener (Client Side)](../xds/resources/listener.md); [xDS HTTP Filters](../xds/http-filters.md) ([xDS HTTP Filters: Top-Level Configuration (`HttpConnectionManager.http_filters`)](../xds/http-filters.md#3-top-level-configuration-httpconnectionmanagerhttp_filters)); [xDS-Enabled Servers](../xds/server.md).
- `envoy.config.route.v3.RouteConfiguration` (`VirtualHost`, `Route`, `RouteMatch`, `RouteAction`, `WeightedCluster`, `RetryPolicy`, `HashPolicy`, `HeaderMatcher`, `FilterConfig`, `ClusterSpecifierPlugin`). Main files: `envoy/config/route/v3/route.proto`, `route_components.proto`. Defined in: [RouteConfiguration](../xds/resources/route-configuration.md); [Common Types](../xds/resources/common-types.md) ([`HeaderMatcher`](../xds/resources/common-types.md#8-headermatcher)).
- `envoy.config.cluster.v3.Cluster` (`CircuitBreakers`, `OutlierDetection`, `LoadBalancingPolicy`). Main files: `envoy/config/cluster/v3/cluster.proto`, `circuit_breaker.proto`, `outlier_detection.proto`. Defined in: [Cluster](../xds/resources/cluster.md).
- `envoy.extensions.clusters.aggregate.v3.ClusterConfig`. Main files: `envoy/extensions/clusters/aggregate/v3/cluster.proto`. Defined in: [Cluster](../xds/resources/cluster.md) ([Aggregate Clusters](../xds/resources/cluster.md#13-aggregate-clusters)); [Client Data Plane](../xds/client.md) ([Aggregate cluster graph](../xds/client.md#23-aggregate-cluster-graph)).
- `envoy.extensions.upstreams.http.v3.HttpProtocolOptions`. Main files: `envoy/extensions/upstreams/http/v3/http_protocol_options.proto`. Defined in: [Cluster](../xds/resources/cluster.md) ([Upstream Connection Options](../xds/resources/cluster.md#8-upstream-connection-options)).
- `envoy.config.endpoint.v3.ClusterLoadAssignment` (`LocalityLbEndpoints`, `LbEndpoint`, `Endpoint`, `DropOverload`, `LedsClusterLocalityConfig`). Main files: `envoy/config/endpoint/v3/endpoint.proto`, `endpoint_components.proto`. Defined in: [ClusterLoadAssignment and LbEndpointCollection](../xds/resources/endpoint.md).
- `envoy.config.endpoint.v3.LbEndpointCollection`, with entries of type `xds.core.v3.CollectionEntry`. Main files: `envoy/config/endpoint/v3/endpoint_components.proto`; `xds/core/v3/collection_entry.proto` (cncf/xds). Defined in: [ClusterLoadAssignment and LbEndpointCollection](../xds/resources/endpoint.md) ([LbEndpointCollection (LEDS List Collections)](../xds/resources/endpoint.md#7-lbendpointcollection-leds-list-collections)).

## C.6 Common xDS Types

| Type | File | Defined in |
| --- | --- | --- |
| `envoy.config.core.v3.ConfigSource` | `envoy/config/core/v3/config_source.proto` | [Common Types](../xds/resources/common-types.md) ([`ConfigSource`](../xds/resources/common-types.md#3-configsource)) |
| `envoy.config.core.v3.Address`, `SocketAddress`, `CidrRange` | `envoy/config/core/v3/address.proto` | [Common Types](../xds/resources/common-types.md) ([Addresses](../xds/resources/common-types.md#6-addresses)); [Authorization](../security/authorization.md); [xDS-Enabled Servers](../xds/server.md) |
| `envoy.config.core.v3.GrpcService` | `envoy/config/core/v3/grpc_service.proto` | [Bootstrap](../xds/bootstrap.md) ([Bootstrap: Allowed gRPC Service Object](../xds/bootstrap.md#45-allowed-grpc-service-object)) |
| `envoy.config.core.v3.HttpProtocolOptions` | `envoy/config/core/v3/protocol.proto` | [Cluster](../xds/resources/cluster.md) ([Upstream Connection Options](../xds/resources/cluster.md#8-upstream-connection-options)) |
| `envoy.config.core.v3.HealthStatus`, `HealthStatusSet` | `envoy/config/core/v3/health_check.proto` | [Common Types](../xds/resources/common-types.md) ([Health Status](../xds/resources/common-types.md#10-health-status)); [Cluster](../xds/resources/cluster.md) ([Override Host Status](../xds/resources/cluster.md#5-override-host-status)) |
| `envoy.config.core.v3.TypedExtensionConfig` | `envoy/config/core/v3/extension.proto` | [Common Types](../xds/resources/common-types.md) ([Extensions: `google.protobuf.Any` and `TypedStruct`](../xds/resources/common-types.md#2-extensions-googleprotobufany-and-typedstruct)) |
| `envoy.type.matcher.v3.StringMatcher`, `RegexMatcher`; `xds.type.matcher.v3.StringMatcher` | `envoy/type/matcher/v3/string.proto`, `regex.proto`; `xds/type/matcher/v3/string.proto` | [Common Types](../xds/resources/common-types.md) ([`StringMatcher`](../xds/resources/common-types.md#7-stringmatcher)) |
| `envoy.type.v3.FractionalPercent` | `envoy/type/v3/percent.proto` | [Common Types](../xds/resources/common-types.md) ([Fractional Percentages](../xds/resources/common-types.md#5-fractional-percentages)) |
| `envoy.type.v3.Int64Range` | `envoy/type/v3/range.proto` | [Common Types](../xds/resources/common-types.md) ([`HeaderMatcher`](../xds/resources/common-types.md#8-headermatcher)) |
| `xds.type.v3.TypedStruct`, `udpa.type.v1.TypedStruct` | `xds/type/v3/typed_struct.proto`, `udpa/type/v1/typed_struct.proto` (cncf/xds) | [Common Types](../xds/resources/common-types.md) ([Extensions: `google.protobuf.Any` and `TypedStruct`](../xds/resources/common-types.md#2-extensions-googleprotobufany-and-typedstruct)); [xDS LB Policies](../xds/lb-policies.md) ([`load_balancing_policy`](../xds/lb-policies.md#21-load_balancing_policy)) |
| Metadata types `envoy.extensions.filters.http.gcp_authn.v3.Audience` and `envoy.config.core.v3.Address`. Metadata keys `envoy.lb` (`Struct`) and `envoy.http11_proxy_transport_socket.proxy_address`. | see the respective files | [Common Types](../xds/resources/common-types.md) ([Metadata](../xds/resources/common-types.md#9-metadata)) |

## C.7 xDS Security Types

Each type is listed with its file and the documents that define its
handling.

- `envoy.extensions.transport_sockets.tls.v3.UpstreamTlsContext`. File: `envoy/extensions/transport_sockets/tls/v3/tls.proto`. Defined in: [xDS Security](../xds/security.md) ([xDS Security: Client Side: `UpstreamTlsContext`](../xds/security.md#2-client-side-upstreamtlscontext)).
- `envoy.extensions.transport_sockets.tls.v3.DownstreamTlsContext`. File: `envoy/extensions/transport_sockets/tls/v3/tls.proto`. Defined in: [xDS Security](../xds/security.md) ([xDS Security: Server Side: `DownstreamTlsContext`](../xds/security.md#7-server-side-downstreamtlscontext)).
- `CommonTlsContext`. File: `envoy/extensions/transport_sockets/tls/v3/tls.proto`. Defined in: [xDS Security](../xds/security.md) ([xDS Security: `CommonTlsContext` Validation](../xds/security.md#4-commontlscontext-validation)).
- `CertificateValidationContext` (including `match_subject_alt_names` and `system_root_certs`), `CertificateProviderPluginInstance`. File: `envoy/extensions/transport_sockets/tls/v3/common.proto`. Defined in: [xDS Security](../xds/security.md) ([xDS Security: Server Identity Verification](../xds/security.md#3-server-identity-verification), [xDS Security: `CommonTlsContext` Validation](../xds/security.md#4-commontlscontext-validation), [xDS Security: Certificate Provider Instances](../xds/security.md#5-certificate-provider-instances)).
- `envoy.extensions.transport_sockets.http_11_proxy.v3.Http11ProxyUpstreamTransport`. File: `envoy/extensions/transport_sockets/http_11_proxy/v3/upstream_http_11_connect.proto`. Defined in: [Cluster](../xds/resources/cluster.md) ([Transport Socket](../xds/resources/cluster.md#6-transport-socket)); [xDS Security](../xds/security.md) ([xDS Security: HTTP CONNECT and TLS](../xds/security.md#6-http-connect-and-tls)); [HTTP CONNECT Proxy Support](../client-channel/proxy.md) ([HTTP CONNECT Proxy Support: xDS-Configured Proxies](../client-channel/proxy.md#5-xds-configured-proxies)).

## C.8 xDS HTTP Filter Types

Each filter is listed with its types, files, and the documents that
define its handling.

- **Router.** Types: `envoy.extensions.filters.http.router.v3.Router`. File(s): `envoy/extensions/filters/http/router/v3/router.proto`. Defined in: [xDS HTTP Filters](../xds/http-filters.md) ([xDS HTTP Filters: Router](../xds/http-filters.md#7-router)).
- **Fault injection.** Types: `envoy.extensions.filters.http.fault.v3.HTTPFault`, `envoy.extensions.filters.common.fault.v3.FaultDelay`, `FaultAbort`. File(s): `envoy/extensions/filters/http/fault/v3/fault.proto`, `envoy/extensions/filters/common/fault/v3/fault.proto`. Defined in: [xDS HTTP Filters](../xds/http-filters.md) ([xDS HTTP Filters: Fault Injection](../xds/http-filters.md#8-fault-injection)).
- **RBAC.** Types: `envoy.extensions.filters.http.rbac.v3.RBAC`, `RBACPerRoute`; `envoy.config.rbac.v3.RBAC` (`Policy`, `Permission`, `Principal`, `AuditLoggingOptions`); `envoy.type.matcher.v3.PathMatcher`, `MetadataMatcher`. File(s): `envoy/extensions/filters/http/rbac/v3/rbac.proto`, `envoy/config/rbac/v3/rbac.proto`, `envoy/type/matcher/v3/path.proto`, `metadata.proto`. Defined in: [xDS HTTP Filters](../xds/http-filters.md) ([xDS HTTP Filters: RBAC](../xds/http-filters.md#9-rbac)); [Authorization](../security/authorization.md).
- **RBAC audit logger.** Types: `envoy.extensions.rbac.audit_loggers.stream.v3.StdoutAuditLog`. File(s): `envoy/extensions/rbac/audit_loggers/stream/v3/stream.proto`. Defined in: [Authorization](../security/authorization.md) ([Built-in `stdout_logger`](../security/authorization.md#36-built-in-stdout_logger)); [xDS HTTP Filters](../xds/http-filters.md) ([Audit Logging Configuration](../xds/http-filters.md#93-audit-logging-configuration)).
- **Stateful session affinity.** Types: `envoy.extensions.filters.http.stateful_session.v3.StatefulSession`, `StatefulSessionPerRoute`; `envoy.extensions.http.stateful_session.cookie.v3.CookieBasedSessionState`; `envoy.type.http.v3.Cookie`. File(s): `envoy/extensions/filters/http/stateful_session/v3/stateful_session.proto`, `envoy/extensions/http/stateful_session/cookie/v3/cookie.proto`, `envoy/type/http/v3/cookie.proto`. Defined in: [xDS HTTP Filters](../xds/http-filters.md) ([xDS HTTP Filters: Stateful Session Affinity](../xds/http-filters.md#10-stateful-session-affinity)).
- **GCP authentication.** Types: `envoy.extensions.filters.http.gcp_authn.v3.GcpAuthnFilterConfig`, `Audience`. File(s): `envoy/extensions/filters/http/gcp_authn/v3/gcp_authn.proto`. Defined in: [GCP Authentication Filter](../vendor-specific/gcp-authentication-filter.md).

## C.9 xDS LB Policy Extension Types

Each type is listed with the gRPC LB policy it is converted to and the
documents that define the conversion.

- `envoy.extensions.load_balancing_policies.round_robin.v3.RoundRobin` → `round_robin`. Defined in: [xDS LB Policies](../xds/lb-policies.md) ([`load_balancing_policy`](../xds/lb-policies.md#21-load_balancing_policy)).
- `envoy.extensions.load_balancing_policies.wrr_locality.v3.WrrLocality` → `xds_wrr_locality_experimental`. Defined in: [xDS LB Policies](../xds/lb-policies.md) ([`load_balancing_policy`](../xds/lb-policies.md#21-load_balancing_policy)); [`xds_wrr_locality`](../xds/lb-policies/xds_wrr_locality.md).
- `envoy.extensions.load_balancing_policies.ring_hash.v3.RingHash` → `ring_hash_experimental`. Defined in: [xDS LB Policies](../xds/lb-policies.md) ([`load_balancing_policy`](../xds/lb-policies.md#21-load_balancing_policy)); [`ring_hash`](../client-channel/lb-policies/ring_hash.md).
- `envoy.extensions.load_balancing_policies.least_request.v3.LeastRequest` → `least_request_experimental`. Defined in: [xDS LB Policies](../xds/lb-policies.md) ([`load_balancing_policy`](../xds/lb-policies.md#21-load_balancing_policy)); [`least_request`](../client-channel/lb-policies/least_request.md).
- `envoy.extensions.load_balancing_policies.client_side_weighted_round_robin.v3.ClientSideWeightedRoundRobin` → `weighted_round_robin`. Defined in: [xDS LB Policies](../xds/lb-policies.md) ([`load_balancing_policy`](../xds/lb-policies.md#21-load_balancing_policy)); [`weighted_round_robin`](../client-channel/lb-policies/weighted_round_robin.md).
- `envoy.extensions.load_balancing_policies.pick_first.v3.PickFirst` → `pick_first`. Defined in: [xDS LB Policies](../xds/lb-policies.md) ([`load_balancing_policy`](../xds/lb-policies.md#21-load_balancing_policy)); [`pick_first`](../client-channel/lb-policies/pick_first.md).
- `envoy.extensions.load_balancing_policies.random_subsetting.v3.RandomSubsetting` → `random_subsetting_experimental`. Defined in: [xDS LB Policies](../xds/lb-policies.md) ([`load_balancing_policy`](../xds/lb-policies.md#21-load_balancing_policy)); [`random_subsetting`](../client-channel/lb-policies/random_subsetting.md).
- `xds.type.v3.TypedStruct` / `udpa.type.v1.TypedStruct` → any policy in the gRPC LB policy registry (custom policies). Defined in: [xDS LB Policies](../xds/lb-policies.md) ([`load_balancing_policy`](../xds/lb-policies.md#21-load_balancing_policy)).

The Envoy files for these types are under
`envoy/extensions/load_balancing_policies/<name>/v3/` (except
`RandomSubsetting`, which has not yet been merged into the upstream Envoy API
repository; see [gRFC Traceability Matrix](d-traceability.md)).

## C.10 JSON Schemas

| Schema | Where it appears | Defined in |
| --- | --- | --- |
| Service config | Resolver results, DNS TXT records, application default config | [Service Config](../client-channel/service-config.md) |
| Service config choices (`clientLanguage`, `percentage`, `clientHostname`, `serviceConfig`) | DNS TXT records (`grpc_config=` prefix) | [Name Resolution](../client-channel/name-resolution.md) ([Service Config in DNS](../client-channel/name-resolution.md#72-service-config-in-dns)) |
| LB policy configs (`loadBalancingConfig` entries) | Service config, xDS LB policy registry output | [Load Balancing](../client-channel/load-balancing.md) ([Load Balancing: LB Policy Registry and Configuration](../client-channel/load-balancing.md#2-lb-policy-registry-and-configuration)); [Service Config](../client-channel/service-config.md) ([`loadBalancingConfig`](../client-channel/service-config.md#52-loadbalancingconfig)); [xDS LB Policies](../xds/lb-policies.md) |
| xDS bootstrap (top level, `XdsServer`, `Node`, `Authority`, certificate provider instances, `allowed_grpc_services` (`AllowedGrpcService`), `channel_creds` and `call_creds` types, `server_features`) | `GRPC_XDS_BOOTSTRAP` file, `GRPC_XDS_BOOTSTRAP_CONFIG`, programmatic config | [Bootstrap](../xds/bootstrap.md); [Google Default Credentials](../vendor-specific/google-default-credentials.md) ([xDS Bootstrap Channel Credentials Type `google_default`](../vendor-specific/google-default-credentials.md#4-xds-bootstrap-channel-credentials-type-google_default)) |
| `file_watcher` certificate provider config (`certificate_file`, `private_key_file`, `ca_certificate_file`, `spiffe_trust_bundle_map_file`, `refresh_interval`) | Bootstrap `certificate_providers`. The same options apply to the file-watcher provider API. | [Bootstrap](../xds/bootstrap.md) ([Certificate Provider Instances](../xds/bootstrap.md#44-certificate-provider-instances)); [xDS Security](../xds/security.md) ([`file_watcher` Plugin](../xds/security.md#51-file_watcher-plugin)); [TLS](../security/tls.md) ([File-Watcher Provider](../security/tls.md#63-file-watcher-provider)) |
| `tls` channel credentials config in the bootstrap (`ca_certificate_file`, `certificate_file`, `private_key_file`, `refresh_interval`) | Bootstrap `channel_creds` | [Bootstrap](../xds/bootstrap.md) ([XdsServer Object](../xds/bootstrap.md#41-xdsserver-object)) |
| `jwt_token_file` call credentials config | Bootstrap `call_creds` | [Bootstrap](../xds/bootstrap.md) ([XdsServer Object](../xds/bootstrap.md#41-xdsserver-object)); [Call Credentials](../security/call-credentials.md) ([Call Credentials: JWT Token File Credentials](../security/call-credentials.md#4-jwt-token-file-credentials)) |
| SPIFFE trust bundle map (`trust_domains`, `spiffe_sequence`, `keys` with `kty`, `use`, `x5c`) | File named by `spiffe_trust_bundle_map_file` | [TLS](../security/tls.md) ([Bundle Map Format](../security/tls.md#101-bundle-map-format)) |
| gRPC authorization policy (`name`, `deny_rules`, `allow_rules`, `source`, `request`, `audit_logging_options`) | Static or file-watched authorization policy | [Authorization](../security/authorization.md) ([Schema](../security/authorization.md#21-schema)) |
| Audit logger config (`audit_condition`, `audit_loggers` with `name`, `config`, `is_optional`) | Authorization policy `audit_logging_options` | [Authorization](../security/authorization.md) ([Audit Options in the gRPC Authorization Policy](../security/authorization.md#33-audit-options-in-the-grpc-authorization-policy)) |
| `stdout_logger` output line (`grpc_audit_log` object) | Standard output | [Authorization](../security/authorization.md) ([Built-in `stdout_logger`](../security/authorization.md#36-built-in-stdout_logger)) |
| xDS cookie value (`<addresses>;<cluster>`, base64) | `cookie` / `set-cookie` headers | [xDS HTTP Filters](../xds/http-filters.md) ([Cookie Value Format](../xds/http-filters.md#102-cookie-value-format)) |

## C.11 Other Text Formats

| Format | Defined in |
| --- | --- |
| HTTP/2 request and response grammar (ABNF) | [gRPC over HTTP/2](../wire-protocol/http2.md) |
| Call ABNF | [Core RPC Semantics](../rpc-semantics/README.md) ([Core RPC Semantics: Call ABNF](../rpc-semantics/README.md#19-call-abnf)) |
| Binary log filter configuration string | [Binary Logging](../observability/binary-logging.md) ([Grammar](../observability/binary-logging.md#51-grammar)) |
| `grpc-trace-bin` binary format | [Tracing](../observability/tracing.md) ([Tracing: The `grpc-trace-bin` Propagator and Format](../observability/tracing.md#7-the-grpc-trace-bin-propagator-and-format)) |
| Channel target URIs (`dns:`, `unix:`, `unix-abstract:`, `vsock:`, `ipv4:`, `ipv6:`, `xds:`, `google-c2p:`) | [Channel](../client-channel/channel.md) ([Channel: Target URI Parsing](../client-channel/channel.md#2-target-uri-parsing)); [Name Resolution](../client-channel/name-resolution.md) ([Name Resolution: Built-in Resolvers](../client-channel/name-resolution.md#7-built-in-resolvers)); [Client Data Plane](../xds/client.md) ([Target URI syntax](../xds/client.md#11-target-uri-syntax)); [Google Cloud-to-Prod (`google-c2p`) Resolver](../vendor-specific/google-c2p-resolver.md) ([Target URI](../vendor-specific/google-c2p-resolver.md#1-target-uri)) |
| xDS resource names (old-style, and `xdstp:` new-style) and Listener name templates | [XdsClient](../xds/xds-client.md) ([XdsClient: Resource Names](../xds/xds-client.md#3-resource-names)) |
