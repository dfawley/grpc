> [!WARNING]
> This document is part of a new, experimental
> [gRPC specification](../README.md). It was generated primarily by AI and has not
> yet been fully reviewed.

# 3. Wire Protocol

<!-- Sources: doc/PROTOCOL-HTTP2.md, doc/http-grpc-status-mapping.md, doc/compression.md, doc/statuscodes.md, A6, A8, A9, A41, G1, G2, L44 -->

This section specifies how the abstract RPC model of
[Core RPC Semantics](../rpc-semantics/README.md) is carried over HTTP/2
(including the true-binary-metadata extension) and HTTP/3, together with the
Protocol Buffers wire mapping.

## Contents

- [3.1 gRPC over HTTP/2](http2.md): request/response grammar, headers, metadata encoding (including true binary metadata), message framing, status and error mapping, non-gRPC responses, RST_STREAM/GOAWAY/PING, TLS
- [3.2 gRPC over HTTP/3](http3.md): HTTP/3 mapping: stream identification, error codes, stream reset, deadlines and cancellation
- [3.3 Protocol Buffers Mapping](protobuf.md): services, methods, and messages on the wire; content-subtypes; rich status details

## Related Sections

- Deadline, cancellation, metadata, and status semantics:
  [Core RPC Semantics](../rpc-semantics/README.md).
- How the client chooses the `:authority` value:
  [Channel](../client-channel/channel.md).
- Connections and their lifecycle inside the client:
  [Subchannels](../client-channel/subchannels.md).
- Transparent retries and the retry-related headers:
  [Retries](../client-channel/retries.md).
- Connection-level behavior of each transport (settings, stream limits, flow
  control, keepalive, connection management): [Client Transports](../client-channel/transports.md)
  and [Server Transports](../server/transports.md).
- HTTP CONNECT proxies: [Proxy support](../client-channel/proxy.md).
- Transport security: [Security](../security/README.md) and
  [TLS](../security/tls.md).
- Server-side behavior, including graceful shutdown: [Server](../server/README.md).
