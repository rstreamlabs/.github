# rstream

**The connectivity stack for private environments**

rstream connects people, applications and AI agents to private services over encrypted outbound tunnels. Teams choose which services to publish on the internet and which to keep private. In both cases, the rstream edge enforces the service’s access policy and logs each connection.

That connectivity gives AI agents the means to act on physical systems. An agent can draw on private models to coordinate work across a fleet, using each machine’s native APIs or the tools it exposes through MCP. When a task calls for a shell, WebTTY gives the agent a way to run code on the host and gives operators an interactive terminal through the CLI, a browser or an SDK.

Applications keep their native protocols. The tunnel runtime supports HTTP, WebSocket, WebTransport, TCP, TLS, DTLS and QUIC, alongside private streams and datagrams. WebRTC applications can also use managed STUN/TURN for peer connectivity.

## Get started

Follow the [CLI quickstart](https://rstream.io/docs/getting-started/quickstart-guide)
to install rstream, forward a local service and verify its public address.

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

Use the [Kubernetes Operator](https://github.com/rstreamlabs/rstream-operator)
when your platform declares tunnels alongside Kubernetes Services.

## Contribute and report issues

Follow the owning repository’s development guide for contributions and use
its issue tracker for reproducible bugs. Report vulnerabilities privately
through the [security policy](../SECURITY.md).
