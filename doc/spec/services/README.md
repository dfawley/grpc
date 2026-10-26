> [!WARNING]
> This document is part of a new, experimental
> [gRPC specification](../README.md). It was generated primarily by AI and has not
> yet been fully reviewed.

# 7. Standard Services and Admin Interface

<!-- Sources: doc/health-checking.md, doc/server-reflection.md, A15, A17, A38, A51, A90 -->

gRPC defines a set of standard services and load-reporting mechanisms that
applications can enable on their servers. Each service is an ordinary gRPC
service defined in protobuf, served by an implementation that gRPC provides, and
called like any other RPC; per-request ORCA load reporting attaches metrics to
response trailers through a server-side interceptor or call hook. None of these
facilities is registered or exposed unless the application asks for it.

Applications protect these services the same way they protect any other
service on the server: with credentials on the listening address
([Security](../security/README.md)), authorization
([Authorization](../security/authorization.md)), and interceptors.

## Contents

- [7.1 Health Service](health.md): `grpc.health.v1.Health`: per-service and overall serving status
- [7.2 Server Reflection](reflection.md): `grpc.reflection.v1.ServerReflection`: services and protobuf descriptors at runtime
- [7.3 Backend Metrics (ORCA)](orca.md): per-request trailer load reports (`endpoint-load-metrics-bin`) and out-of-band `xds.service.orca.v3.OpenRcaService` streaming reports
- [7.4 Admin Interface](admin.md): a single call that adds the admin services (channelz, CSDS) to a server
