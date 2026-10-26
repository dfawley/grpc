> [!WARNING]
> This document is part of a new, experimental
> [gRPC specification](../README.md). It was generated primarily by AI and has not
> yet been fully reviewed.

# Appendix A. Reserved and Well-Known Metadata Keys

<!-- Sources: doc/spec/wire-protocol/http2.md, doc/spec/rpc-semantics/README.md, doc/spec/client-channel/retries.md, doc/spec/client-channel/proxy.md, doc/spec/client-channel/lb-policies/rls.md, doc/spec/wire-protocol/http3.md, doc/spec/security/call-credentials.md, doc/spec/services/orca.md, doc/spec/observability/tracing.md, doc/spec/observability/binary-logging.md, doc/spec/xds/http-filters.md, doc/spec/xds/resources/common-types.md, doc/spec/vendor-specific/google-c2p-resolver.md, doc/spec/vendor-specific/gcp-service-account-identity-credentials.md, doc/spec/vendor-specific/google-call-credentials.md, doc/PROTOCOL-HTTP2.md, A6, A33, A51, A55, A60, A72, A86, G2 -->

This appendix lists every metadata key and HTTP header name that this
specification gives a meaning to. It is an index. The linked sections are
normative. Where this table and a linked section disagree, the linked section
wins.

## A.1 Conventions

- **Direction** gives where the key can appear:
  - *Request headers*: the client's initial metadata (HTTP/2 `Request-Headers`).
  - *Response headers*: the server's initial metadata (HTTP/2
    `Response-Headers`).
  - *Trailers*: the server's trailing metadata (HTTP/2 `Trailers`, or the
    trailer part of `Trailers-Only`).
- **Set by** says who produces the key:
  - *gRPC*: the gRPC library. Applications MUST NOT set it as custom metadata.
  - *gRPC (plugin)*: a gRPC component that the application enables, such as
    call credentials, a tracing propagator, an ORCA recorder, or an xDS HTTP
    filter.
  - *Application*: application metadata whose meaning a gRPC feature defines.
  - *Peer*: an HTTP intermediary or a non-gRPC peer.
- Names are lowercase on the wire (see [gRPC over HTTP/2](../wire-protocol/http2.md), [Header names](../wire-protocol/http2.md#41-header-names)).
  Keys ending in `-bin` carry binary values. They are base64-encoded on the
  wire unless [true binary metadata](../wire-protocol/http2.md#46-true-binary-metadata)
  is in use.
- All keys that begin with `grpc-` are reserved for gRPC, whether or not they
  appear below. Applications MUST NOT send them as custom metadata, except for
  keys that this specification explicitly allows applications to set
  (currently `grpc-retry-pushback-ms` in server trailing metadata; see
  [Core RPC Semantics](../rpc-semantics/README.md), [Core RPC Semantics: Reserved Keys](../rpc-semantics/README.md#75-reserved-keys)).

## A.2 HTTP/2 Headers

| Name | Direction | Set by | Format | Defined in |
| --- | --- | --- | --- | --- |
| `:method` | Request headers | gRPC | Always `POST`. | [gRPC over HTTP/2](../wire-protocol/http2.md) ([`:method`, `:scheme`, and `:path`](../wire-protocol/http2.md#33-method-scheme-and-path)) |
| `:scheme` | Request headers | gRPC | `https` for TLS, `http` for no security protocol; implementation-defined for other security protocols. | [gRPC over HTTP/2](../wire-protocol/http2.md) ([`:method`, `:scheme`, and `:path`](../wire-protocol/http2.md#33-method-scheme-and-path)) |
| `:path` | Request headers | gRPC | `/` + full method name (`/<service>/<method>`). Case-sensitive. | [gRPC over HTTP/2](../wire-protocol/http2.md) ([`:method`, `:scheme`, and `:path`](../wire-protocol/http2.md#33-method-scheme-and-path)); [Core RPC Semantics](../rpc-semantics/README.md) ([Core RPC Semantics: Services and Full Method Names](../rpc-semantics/README.md#22-services-and-full-method-names)); [Protocol Buffers Mapping](../wire-protocol/protobuf.md) |
| `:authority` | Request headers | gRPC | The call's authority (`host` or `host:port`): the channel default or a per-call override. Servers treat `host` as an alias (see `host` below). | [gRPC over HTTP/2](../wire-protocol/http2.md) ([`:authority` and `Host`](../wire-protocol/http2.md#34-authority-and-host)); [Core RPC Semantics](../rpc-semantics/README.md) ([Core RPC Semantics: Authority](../rpc-semantics/README.md#9-authority)); [Channel](../client-channel/channel.md) ([Channel: Authority](../client-channel/channel.md#3-authority)) |
| `:status` | Response headers (`Response-Headers` and `Trailers-Only`) | gRPC | Always `200` for a gRPC response. Other values are mapped to a gRPC status. | [gRPC over HTTP/2](../wire-protocol/http2.md) ([Grammar](../wire-protocol/http2.md#61-grammar), [gRPC over HTTP/2: Handling Non-gRPC and Broken Responses](../wire-protocol/http2.md#7-handling-non-grpc-and-broken-responses)) |
| `te` | Request headers | gRPC | Always `trailers`. | [gRPC over HTTP/2](../wire-protocol/http2.md) ([`te`](../wire-protocol/http2.md#36-te)) |
| `content-type` | Request headers; Response headers (and `Trailers-Only`) | gRPC | `application/grpc`, alone or followed by a content-subtype (`+proto` or `+<custom>`) and/or `;` media-type parameters. Bare `application/grpc` and `application/grpc+proto` mean Protocol Buffers; values with any other character right after `application/grpc` (such as `application/grpc-web`) are not gRPC content-types. | [gRPC over HTTP/2](../wire-protocol/http2.md) ([`content-type`](../wire-protocol/http2.md#38-content-type), [Content-type in responses](../wire-protocol/http2.md#67-content-type-in-responses)); [Core RPC Semantics](../rpc-semantics/README.md) ([Core RPC Semantics: Codecs and Content-Subtype](../rpc-semantics/README.md#17-codecs-and-content-subtype)); [Protocol Buffers Mapping](../wire-protocol/protobuf.md) |
| `user-agent` | Request headers | gRPC (the application may prepend its own) | Recommended form `grpc-<language>[-<variant>]/<version> [(<properties>)]`. | [gRPC over HTTP/2](../wire-protocol/http2.md) ([`user-agent`](../wire-protocol/http2.md#310-user-agent)) |
| `host` | HTTP/2 request headers | Peer | Alias of `:authority`. Servers reject duplicates, rename `host` to `:authority` when `:authority` is absent, and discard `host` when both are present. Server-side authorization (RBAC) header matching treats the two names as aliases, whereas client-side xDS `HeaderMatcher` does not. | [gRPC over HTTP/2](../wire-protocol/http2.md) ([`:authority` and `Host`](../wire-protocol/http2.md#34-authority-and-host)); [Authorization](../security/authorization.md) ([Header Matching Rules](../security/authorization.md#13-header-matching-rules)); [Common Types](../xds/resources/common-types.md) ([`HeaderMatcher`](../xds/resources/common-types.md#8-headermatcher)) |
| `Host` | HTTP/1.1 CONNECT request to a proxy | gRPC | `<host>:<port>` of the CONNECT target. | [HTTP CONNECT Proxy Support](../client-channel/proxy.md) ([HTTP CONNECT Proxy Support: CONNECT Handshake](../client-channel/proxy.md#4-connect-handshake)) |
| `Proxy-Authorization` | HTTP/1.1 CONNECT request to a proxy | gRPC | `Basic <base64(username:password)>`. Sent only when proxy credentials are configured. | [HTTP CONNECT Proxy Support](../client-channel/proxy.md) ([HTTP CONNECT Proxy Support: CONNECT Handshake](../client-channel/proxy.md#4-connect-handshake)) |
| `Metadata-Flavor` | HTTP/1.1 request to the GCE metadata server | gRPC | Always `Google`. | [Google Cloud-to-Prod (`google-c2p`) Resolver](../vendor-specific/google-c2p-resolver.md) ([Metadata Server Queries](../vendor-specific/google-c2p-resolver.md#4-metadata-server-queries)); [GCP Service Account Identity Credentials](../vendor-specific/gcp-service-account-identity-credentials.md) |
| `connection` (and other hop-by-hop headers) | HTTP/2 request headers | Peer | A request that contains `connection` is malformed (stream error `PROTOCOL_ERROR`). Hop-by-hop headers cannot be used in authorization header matching. | [gRPC over HTTP/2](../wire-protocol/http2.md) ([Hop-by-hop headers](../wire-protocol/http2.md#35-hop-by-hop-headers)); [Authorization](../security/authorization.md) |
| `alt-svc` | HTTP/2 response headers | gRPC | A server can advertise HTTP/3 (`h3`). A client configured to upgrade then switches to HTTP/3. | [HTTP/3 Client Transport](../client-channel/transports/http3.md) ([Negotiating HTTP/3](../client-channel/transports/http3.md#21-negotiating-http3)); [HTTP/3 Server Transport](../server/transports/http3.md) ([Listening and Connection Establishment](../server/transports/http3.md#2-listening-and-connection-establishment)) |
| `content-encoding`, other transport headers | — | — | Not used by gRPC. HTTP-level compression is not part of the protocol. Like pseudo-headers, these are never recorded by binary logging. | [Binary Logging](../observability/binary-logging.md) ([Metadata](../observability/binary-logging.md#33-metadata)) |

Server-side authorization (RBAC) header-matching rules treat `:method`,
`:path`, and `:authority` (and `host`) as matchable, whereas client-side xDS
`HeaderMatcher` treats pseudo-headers as absent. See
[Authorization](../security/authorization.md) ([Header Matching Rules](../security/authorization.md#13-header-matching-rules)) and
[Common Types](../xds/resources/common-types.md) ([`HeaderMatcher`](../xds/resources/common-types.md#8-headermatcher)).

## A.3 gRPC Protocol Headers

| Name | Direction | Set by | Format | Defined in |
| --- | --- | --- | --- | --- |
| `grpc-timeout` | Request headers | gRPC | `1*8DIGIT` followed by a unit: `H`, `M`, `S`, `m`, `u`, or `n`. The time left until the call's deadline. | [gRPC over HTTP/2](../wire-protocol/http2.md) ([`grpc-timeout`](../wire-protocol/http2.md#37-grpc-timeout)); [Core RPC Semantics](../rpc-semantics/README.md) ([Core RPC Semantics: Deadlines](../rpc-semantics/README.md#8-deadlines)) |
| `grpc-encoding` | Request headers; Response headers | gRPC | One content coding: `identity`, `gzip`, `deflate`, `snappy`, or a custom name. Applies to messages whose Compressed-Flag is 1. | [gRPC over HTTP/2](../wire-protocol/http2.md) ([`grpc-encoding` and `grpc-accept-encoding`](../wire-protocol/http2.md#39-grpc-encoding-and-grpc-accept-encoding), [gRPC over HTTP/2: Length-Prefixed Messages](../wire-protocol/http2.md#5-length-prefixed-messages)); [Core RPC Semantics](../rpc-semantics/README.md) ([Core RPC Semantics: Compression](../rpc-semantics/README.md#13-compression)) |
| `grpc-accept-encoding` | Request headers; Response headers (MAY also appear in an `UNIMPLEMENTED` response to an unsupported compression algorithm) | gRPC | Comma-separated list of content codings the sender can decode. | [gRPC over HTTP/2](../wire-protocol/http2.md) ([`grpc-encoding` and `grpc-accept-encoding`](../wire-protocol/http2.md#39-grpc-encoding-and-grpc-accept-encoding)); [Core RPC Semantics](../rpc-semantics/README.md) ([Core RPC Semantics: Negotiation](../rpc-semantics/README.md#132-negotiation)); [Server Behavior](../server/server.md) ([Server Behavior: Compression](../server/server.md#34-compression)) |
| `grpc-message-type` | Request headers | gRPC | Schema type name of the stream's messages (for Protocol Buffers, the fully qualified message name). Informational only. | [gRPC over HTTP/2](../wire-protocol/http2.md) ([`grpc-message-type`](../wire-protocol/http2.md#311-grpc-message-type)) |
| `grpc-status` | Trailers | gRPC | Status code as a decimal integer with no leading zeros. Always present, including for `OK`. | [gRPC over HTTP/2](../wire-protocol/http2.md) ([`grpc-status`](../wire-protocol/http2.md#63-grpc-status)); [Core RPC Semantics](../rpc-semantics/README.md) ([Core RPC Semantics: Status](../rpc-semantics/README.md#10-status)) |
| `grpc-message` | Trailers | gRPC | Status message: UTF-8, then percent-encoded (bytes outside `%x20-7E`, and `%` itself, are encoded). | [gRPC over HTTP/2](../wire-protocol/http2.md) ([`grpc-message`](../wire-protocol/http2.md#64-grpc-message)); [Core RPC Semantics](../rpc-semantics/README.md) ([Core RPC Semantics: Status Message](../rpc-semantics/README.md#104-status-message)) |
| `grpc-status-details-bin` | Trailers | gRPC (value from the application) | Binary. A serialized `google.rpc.Status` whose `code` and `message` MUST match `grpc-status` and `grpc-message`; the gRPC library MAY check this but is not required to. Applications MUST be able to read the raw value. MUST NOT be sent with `OK`. | [gRPC over HTTP/2](../wire-protocol/http2.md) ([`grpc-status-details-bin`](../wire-protocol/http2.md#65-grpc-status-details-bin)); [Protocol Buffers Mapping](../wire-protocol/protobuf.md) ([Protocol Buffers Mapping: Rich Error Details](../wire-protocol/protobuf.md#4-rich-error-details)); [Core RPC Semantics](../rpc-semantics/README.md) ([Core RPC Semantics: Rich Error Details](../rpc-semantics/README.md#105-rich-error-details)) |
| `grpc-previous-rpc-attempts` | Request headers | gRPC | Decimal integer: the number of earlier attempts of the same call. Sent on retry and hedging attempts. Absent on the first attempt. | [Retries and Hedging](../client-channel/retries.md) ([Retries and Hedging: `grpc-previous-rpc-attempts`](../client-channel/retries.md#9-grpc-previous-rpc-attempts)); [gRPC over HTTP/2](../wire-protocol/http2.md) ([Retry-related request headers](../wire-protocol/http2.md#312-retry-related-request-headers)) |
| `grpc-retry-pushback-ms` | Trailers | gRPC (value from the server application or library) | Signed 32-bit decimal integer, in milliseconds. A negative or unparseable value means "do not retry". | [Retries and Hedging](../client-channel/retries.md) ([Retries and Hedging: Server Pushback](../client-channel/retries.md#5-server-pushback)); [gRPC over HTTP/2](../wire-protocol/http2.md) ([Retry pushback](../wire-protocol/http2.md#66-retry-pushback)) |

## A.4 Keys Defined by gRPC Features

| Name | Direction | Set by | Format | Defined in |
| --- | --- | --- | --- | --- |
| `authorization` | Request headers | gRPC (plugin): call credentials, including the xDS GCP authentication, JWT, and Google call credentials | `Bearer <token>` for the built-in token credentials. Other call credentials may set other keys. Not recorded by binary logging (on the client, like every entry added by call credentials; on the server, excluded by name). | [Call Credentials](../security/call-credentials.md); [GCP Authentication Filter](../vendor-specific/gcp-authentication-filter.md); [Google Call Credentials](../vendor-specific/google-call-credentials.md); [Binary Logging](../observability/binary-logging.md) ([Metadata](../observability/binary-logging.md#33-metadata)) |
| `grpc-trace-bin` | Request headers | gRPC (plugin): the `grpc-trace-bin` tracing propagator | Binary, 29 bytes: version 0, then trace ID (field 0, 16 bytes), span ID (field 1, 8 bytes), and trace options (field 2, 1 byte). At most one per RPC. Always recorded by binary logging. | [Tracing](../observability/tracing.md) ([Tracing: Context Propagation](../observability/tracing.md#6-context-propagation), [Tracing: The `grpc-trace-bin` Propagator and Format](../observability/tracing.md#7-the-grpc-trace-bin-propagator-and-format)); [Binary Logging](../observability/binary-logging.md) ([Metadata](../observability/binary-logging.md#33-metadata)) |
| `endpoint-load-metrics-bin` | Trailers only (never Response headers) | gRPC (plugin): the server's per-call ORCA recorder | Binary. A serialized `xds.data.orca.v3.OrcaLoadReport`. Omitted when nothing was recorded. | [Backend Metrics (ORCA)](../services/orca.md) ([Wire Format](../services/orca.md#21-wire-format)); [Load Balancing](../client-channel/load-balancing.md) ([Load Balancing: Consuming Backend Metrics](../client-channel/load-balancing.md#13-consuming-backend-metrics)) |
| `cookie` | Request headers | Application | HTTP cookie list. The xDS stateful session affinity behavior reads the cookie named by its configuration. The value is base64 of `<address>[,<address>...];<cluster>`. | [xDS HTTP Filters](../xds/http-filters.md) ([Cookie Value Format](../xds/http-filters.md#102-cookie-value-format), [Request Processing](../xds/http-filters.md#103-request-processing)) |
| `set-cookie` | Response headers (Trailers, for a `Trailers-Only` response) | gRPC (plugin): xDS stateful session affinity | `<name>=<base64 value>; HttpOnly[; Path=<path>][; Max-Age=<seconds>]`. Delivered to the client application, not sent by the server. | [xDS HTTP Filters](../xds/http-filters.md) ([Response Processing](../xds/http-filters.md#104-response-processing)) |
| `x-envoy-fault-delay-request` | Request headers | Application (or an upstream proxy) | Delay in milliseconds. Honored only when the xDS fault injection config enables `header_delay`. | [xDS HTTP Filters](../xds/http-filters.md) ([Header-Controlled Faults](../xds/http-filters.md#83-header-controlled-faults)) |
| `x-envoy-fault-delay-request-percentage` | Request headers | Application | Numerator of the delay probability, capped by the configured numerator. | [xDS HTTP Filters](../xds/http-filters.md) ([Header-Controlled Faults](../xds/http-filters.md#83-header-controlled-faults)) |
| `x-envoy-fault-abort-grpc-request` | Request headers | Application | gRPC status code to abort with. Honored only when `header_abort` is enabled. Ignored when a valid `x-envoy-fault-abort-request` is present. | [xDS HTTP Filters](../xds/http-filters.md) ([Header-Controlled Faults](../xds/http-filters.md#83-header-controlled-faults)) |
| `x-envoy-fault-abort-request` | Request headers | Application | HTTP status code, mapped to a gRPC status. Honored only when `header_abort` is enabled. When valid, takes precedence over `x-envoy-fault-abort-grpc-request`. | [xDS HTTP Filters](../xds/http-filters.md) ([Header-Controlled Faults](../xds/http-filters.md#83-header-controlled-faults)) |
| `x-envoy-fault-abort-request-percentage` | Request headers | Application | Numerator of the abort probability, capped by the configured numerator. | [xDS HTTP Filters](../xds/http-filters.md) ([Header-Controlled Faults](../xds/http-filters.md#83-header-controlled-faults)) |
| `x-envoy-fault-throughput-response`, `x-envoy-fault-throughput-response-percentage` | Request headers | — | Not supported. Ignored. | [xDS HTTP Filters](../xds/http-filters.md) ([Header-Controlled Faults](../xds/http-filters.md#83-header-controlled-faults)) |
| `x-goog-iam-authorization-token`, `x-goog-iam-authority-selector` | Request headers | gRPC (plugin): Google IAM call credentials | The authorization token and authority selector that the application supplies to the credentials. | [Google Call Credentials](../vendor-specific/google-call-credentials.md) ([IAM Credentials](../vendor-specific/google-call-credentials.md#8-iam-credentials)) |
| `x-google-rls-data` | Request headers | gRPC (plugin): the `rls` LB policy | The `header_data` string from the `RouteLookupResponse`, when non-empty. Replaces any existing value on the attempt. | [`rls`](../client-channel/lb-policies/rls.md) ([`RouteLookup` RPC](../client-channel/lb-policies/rls.md#routelookup-rpc), [Picker Implementation](../client-channel/lb-policies/rls.md#4-picker-implementation)); [Load Balancing](../client-channel/load-balancing.md) ([Pick Results](../client-channel/load-balancing.md#62-pick-results)) |

Configuration can also name arbitrary application headers for gRPC to read.
These names are not reserved:

- xDS route matching on headers, and RBAC header matching. See
  [RouteConfiguration](../xds/resources/route-configuration.md) and
  [Authorization](../security/authorization.md).
- The header named by an xDS `hash_policy`, by the `ring_hash`
  `requestHashHeader` setting, or by `rls` `grpcKeybuilders[].headers[].names`. See
  [RouteConfiguration](../xds/resources/route-configuration.md) ([Hash Policy](../xds/resources/route-configuration.md#7-hash-policy)),
  [`ring_hash`](../client-channel/lb-policies/ring_hash.md), and
  [`rls`](../client-channel/lb-policies/rls.md).
