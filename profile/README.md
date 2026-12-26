# rstream

**The connectivity stack for private environments**

rstream connects people, applications and AI agents to private services over encrypted outbound tunnels. Teams choose which services to publish on the internet and which to keep private. In both cases, the rstream edge enforces the service’s access policy and logs each connection.

That connectivity gives AI agents the means to act on physical systems. An agent can draw on private models to coordinate work across a fleet, using each machine’s native APIs or the tools it exposes through MCP. When a task calls for a shell, WebTTY gives the agent a way to run code on the host and gives operators an interactive terminal through the CLI, a browser or an SDK.

Applications keep their native protocols. The tunnel runtime supports HTTP, WebSocket, WebTransport, TCP, TLS, DTLS and QUIC, alongside private streams and datagrams. WebRTC applications can also use managed STUN/TURN for peer connectivity.

## What do you want to connect?

- **A service to its clients.** [Publish a local service](https://rstream.io/docs/getting-started/quickstart-guide) for a webhook, or let an application dial a [private service by name](https://rstream.io/docs/tunnels/private-tunnels). You can also declare tunnels alongside [Kubernetes Services](https://rstream.io/docs/tunnels/declarative-tunnels/kubernetes).
- **An AI agent to a remote machine.** Use [rstream MCP](https://rstream.io/docs/integrations/agent-native) to reach tools on a device. The [Codex walkthrough](https://rstream.io/guides/use-rstream-as-an-agent-native-network-layer-for-codex) shows how to open a private tunnel, call a tool that reports the device’s status and close the tunnel.
- **Robots to each other and to private compute.** Explore [fleet coordination for physical AI](https://rstream.io/physical-ai) or run the [vision example](https://rstream.io/guides/run-edge-vision-inference-on-your-own-machines-with-rstream) to send camera frames to your own inference workers and see detections in a browser.
- **Operators to machines in the field.** Open a [WebTTY session](https://rstream.io/docs/webtty/quickstart) to investigate a fault and [share the terminal](https://rstream.io/docs/webtty/live-collaboration) with another operator.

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
