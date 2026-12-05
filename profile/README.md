# rstream

**The connectivity stack for private environments.**

rstream gives people, applications, and AI agents access to services and
machines on private networks. The same stack that lets a developer share a
local preview gives AI agents a way to act in the physical world. On a solar
farm, an agent can send a survey robot’s images to a private vision model,
then use the fleet’s control API to dispatch a second robot for a closer look.

An agent inside the network opens an encrypted outbound tunnel, so the service
needs no inbound firewall rule. Teams enforce access policy at the edge, where
people can sign in and machines can authenticate with scoped tokens or mutual
TLS. Connection logs show how the edge handled each connection.

An HTTP API, a WebSocket feed and an SSH server over TCP can all keep their
existing clients. The same runtime routes TLS, DTLS and QUIC traffic and
supports WebTransport for browser applications that use streams and datagrams.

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
