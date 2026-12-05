# rstream

**The connectivity stack for private environments.**

Teams use rstream to publish services to the internet and connect people,
applications and machines across private networks.

rstream gives AI agents the means to act on physical systems. It connects
them to private models and to the machines they are authorized to operate,
so they can coordinate work across fleets and industrial sites.

A tunnel agent inside the network opens an encrypted outbound connection, so the service
needs no inbound firewall rule. Teams enforce access policy at the edge, where
people can sign in and machines can authenticate with scoped tokens or mutual
TLS. Connection logs show how the edge handled each connection.

Applications keep their native protocols. The tunnel runtime supports HTTP,
WebSocket, TCP, TLS, DTLS, QUIC and WebTransport.

## Get started

Publish your first local service with the [CLI quickstart](https://rstream.io/docs/getting-started/quickstart-guide).
To give a coding agent access, [connect it through MCP](https://rstream.io/docs/integrations/agent-native)
with permissions scoped to the work it needs to do.

## Build with rstream

| SDK | What it brings to your application |
| --- | --- |
| [Go](https://github.com/rstreamlabs/rstream-go) | The reference SDK and CLI, with broad protocol coverage and Go-native networking APIs. |
| [JavaScript and TypeScript](https://github.com/rstreamlabs/rstream-js) | Node.js tunnel runtimes, API clients and browser or React integrations. |
| [C++](https://github.com/rstreamlabs/rstream-cpp) | Native Boost.Asio integration with completion handlers, futures and coroutines. |
| [Python](https://github.com/rstreamlabs/rstream-python) | Async Python integrations and adapters for ASGI and WSGI services. |
| [Java](https://github.com/rstreamlabs/rstream-java) | JVM integrations using JDK streams, futures and framework adapters. |

Check supported protocols when [choosing an SDK](https://rstream.io/sdks).
The [Examples repository](https://github.com/rstreamlabs/rstream-examples)
contains complete applications. For Kubernetes workloads, the
[operator](https://github.com/rstreamlabs/rstream-operator) lets you declare
tunnels alongside Services.

Explore [tunnels and access policies](https://rstream.io/docs) in the product documentation.

## Contribute and report issues

Follow the owning repository’s development guide for contributions and use
its issue tracker for reproducible bugs. Report vulnerabilities privately
through the [security policy](../SECURITY.md).
