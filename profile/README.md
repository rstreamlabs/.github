# rstream

**The connectivity stack for private environments.**

With rstream, you can publish a web preview over HTTPS, connect an application
to a private database over TCP, or carry live telemetry from a robot over QUIC.
The service connects outbound from its own network. At the edge, rstream
enforces access policies for people and machines and logs connection decisions.

AI agents can use the Model Context Protocol (MCP) to reach these systems with
scoped permissions. For example, an agent can use WebTTY to read a device’s
logs and verify that an update fixed the problem. Developers can embed
connectivity directly in their applications with the rstream SDKs.

## Get started

Follow the [CLI quickstart](https://rstream.io/docs/getting-started/quickstart-guide)
to install rstream, forward a local service and verify its public address.
Use the [Kubernetes Operator](https://github.com/rstreamlabs/rstream-operator)
when your platform declares tunnels alongside Kubernetes Services.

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
contains complete applications. The [product documentation](https://rstream.io/docs)
covers tunnels, WebTTY and access policies, and the
[guides](https://rstream.io/guides) show them in use.

## Contribute and report issues

Follow the owning repository’s development guide for contributions and use
its issue tracker for reproducible bugs. Report vulnerabilities privately
through the [security policy](../SECURITY.md).
