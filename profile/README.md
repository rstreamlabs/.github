# rstream

**The connectivity stack for private environments**

rstream connects applications, machines and AI agents to services running on private networks. The rstream client opens an outbound connection to the edge, where an access policy determines who can reach each service. A public endpoint gives clients an address on the internet. A private tunnel keeps the service accessible by name to authorized clients.

A tunnel can run alongside an existing service or become part of the application through an SDK. In Kubernetes, the operator manages tunnels declared alongside Services. In each case, the application keeps its native protocol.

## What do you want to connect?

- **A service to its clients.** [Publish a local service](https://rstream.io/docs/getting-started/quickstart-guide) for a webhook, or let an application dial a [private service by name](https://rstream.io/docs/tunnels/private-tunnels). You can also declare tunnels alongside [Kubernetes Services](https://rstream.io/docs/tunnels/declarative-tunnels/kubernetes).
- **An AI agent to a remote machine.** Use the [local rstream MCP server](https://rstream.io/docs/integrations/agent-native) to reach a device’s tools over a private tunnel. The [Codex walkthrough](https://rstream.io/guides/use-rstream-as-an-agent-native-network-layer-for-codex) shows how to open a private tunnel, call a tool that reports the device’s status and close the tunnel.
- **Robots to each other and to private compute.** Explore [fleet coordination](https://rstream.io/physical-ai) and [run vision inference on private workers](https://rstream.io/guides/run-edge-vision-inference-on-your-own-machines-with-rstream). For teleoperation, [stream adaptive video to a browser](https://rstream.io/guides/build-device-to-browser-webrtc-streaming-with-rstream) or [share one device uplink across multiple viewers](https://rstream.io/guides/distribute-webrtc-video-with-mediamtx-and-rstream).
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
