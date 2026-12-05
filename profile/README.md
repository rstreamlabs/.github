# rstream

**rstream is a European connectivity platform for applications and AI agents.**

Share a preview from your laptop, connect an application to a private API in
Kubernetes, or let an AI agent read logs from a device in the field. The
connection starts inside the network where the service runs. You choose which
services get a public address, which stay private, and who can reach them.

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
