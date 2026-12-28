# rstream

**The connectivity stack for private environments**

rstream connects applications, machines and AI agents to services running on private networks. The rstream client opens an outbound connection to the edge, where an access policy determines who can reach each service. A public endpoint gives clients an address on the internet. A private tunnel keeps the service accessible by name to authorized clients.

The CLI forwards traffic to an existing listener. Applications that [embed rstream tunnels](https://rstream.io/docs/sdks) can accept connections in process without opening a local listening port.

## What do you want to connect?

- **A service to its clients.** [Publish a local service](https://rstream.io/docs/getting-started/quickstart-guide) for a webhook, or let an application dial a [private service by name](https://rstream.io/docs/tunnels/private-tunnels). You can also declare tunnels alongside [Kubernetes Services](https://rstream.io/docs/tunnels/declarative-tunnels/kubernetes).
- **An AI agent to a device.** When an agent only needs a status reading, give it access to [a diagnostic tool on the device](https://rstream.io/docs/integrations/agent-native#work-with-a-remote-device) and keep shell access separate. The device application controls which operations are available. The [Codex walkthrough](https://rstream.io/guides/use-rstream-as-an-agent-native-network-layer-for-codex#bridge-remote-mcp-servers) shows how to call the tool over MCP.
- **Robots to each other and to private compute.** Explore [fleet coordination](https://rstream.io/physical-ai) and [run vision inference on private workers](https://rstream.io/guides/run-edge-vision-inference-on-your-own-machines-with-rstream). For teleoperation, the [adaptive real-time video producer](https://rstream.io/guides/build-device-to-browser-webrtc-streaming-with-rstream) can adjust the encoder bitrate in response to congestion. Stream directly to a browser or [share a single uplink through MediaMTX](https://rstream.io/guides/distribute-webrtc-video-with-mediamtx-and-rstream).
- **Operators to machines in the field.** Open a [WebTTY session](https://rstream.io/docs/webtty/quickstart) to investigate a fault and [share the terminal](https://rstream.io/docs/webtty/live-collaboration) with another operator. For automation, [WebTTY can run a command](https://rstream.io/docs/webtty/mcp) with the permissions of the selected operating system account.

## Build with rstream

| SDK | How it fits the application |
| --- | --- |
| [Go](https://github.com/rstreamlabs/rstream-go) | Use the Go SDK to serve HTTP on a [private tunnel listener](https://github.com/rstreamlabs/rstream-go/tree/main/examples#connect-privately) or exchange datagrams. The CLI uses the same runtime. |
| [JavaScript and TypeScript](https://github.com/rstreamlabs/rstream-js) | The Node.js runtime [opens a duplex stream to a private service](https://github.com/rstreamlabs/rstream-js/blob/main/docs/runtime/001-private-services.md#run-an-origin-and-tunnel-owner). Browser and React clients provide terminal access. |
| [C++](https://github.com/rstreamlabs/rstream-cpp) | Use Boost.Asio completion handlers, futures or [coroutines for private streams](https://github.com/rstreamlabs/rstream-cpp/blob/main/example/io-rstrm/private-echo.cpp). |
| [Python](https://github.com/rstreamlabs/rstream-python) | Use an ASGI or WSGI adapter to serve requests in process, as in the [private FastAPI example](https://rstream.io/guides/serve-a-fastapi-app-through-rstream-tunnels#dial-the-private-variant-from-python). |
| [Java](https://github.com/rstreamlabs/rstream-java) | [Dial a private service](https://github.com/rstreamlabs/rstream-java/blob/main/docs/tunnels/001-private-and-tcp.md#dial-a-private-http-service) and read the response with a JDK `InputStream`. Framework examples include Spring Boot, Quarkus and Micronaut. |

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
