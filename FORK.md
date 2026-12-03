# FORK.md — why this fork exists

This is Chanse Arrington's fork of
[arthur-sommer-etc/cliproxyapi-copilot-plugin](https://github.com/arthur-sommer-etc/cliproxyapi-copilot-plugin),
used by the agent-os fleet, where CLIProxyAPI Home distributes it to macOS arm64 CPA nodes.

- `main` mirrors upstream; never commit here. Fleet changes live on `fleet`.
- Releases (`v0.3.4` onward) are tagged from `fleet` and publish three assets:
  `linux_amd64` (loaded inside Home on the Ark), `darwin_arm64` (the Mac nodes) and
  `linux_arm64` (the Linux node Hyper's RTX, from the next release on), plus `checksums.txt`.
  A CPA node whose platform has no asset in Home's plugin manifest exits at startup, so every
  release must keep all three. v0.3.7's `linux_arm64` zip was built natively on the RTX on
  2026-12-03 (`make package LINUX_ARCH=arm64 VERSION=0.3.7`, sha256 `5e6e680c…e57487`) and
  added to the existing release; its `checksums.txt` was not rewritten. The macOS library is built on a GitHub `macos-15` runner, because a cgo
  shared library cannot be cross-compiled from Linux.

Patches carried on `fleet`, one commit each, offered upstream where general:

1. Declare registration schema 1 so Home's older embedded plugin host loads the plugin.
2. Stamp every credential with the prefix `copilot`, so models are `copilot/<id>` and
   (with the host's `force-model-prefix`) never pool with native providers.
3. Report GitHub's 402 (AI credits exhausted) to the host as 429 (quota cooldown).
4. Prefer Copilot's `/v1/messages` endpoint for Claude models (keeps thinking and caching).
5. `darwin/arm64` build, CI and release jobs, and a load test of every packaged library.
6. Accept the OpenAI chat format natively, bridge chat to Copilot's Responses-only models, and
   raise Responses `max_output_tokens` to Copilot's minimum of 16 (v0.3.5).
7. Render Claude answers for every other client format, and normalise a Responses string
   `input` (v0.3.6).
8. Real token usage at the end of bridged streams, and Claude citations kept for Responses
   clients (v0.3.7).

Workstream record: `docs/fleet/ws-0002-copilot-provider.md` in the fleet fork of
CLIProxyAPIHome.
