# Kudos.Agent.Sdk.A2A v1.0.0-rc.1

**Agent2Agent (A2A) for the Kudos Agent SDK — remote agents as tools, and a coding-agent session served over A2A**

[Features](#features) · [Installation](#installation) · [Quick Start](#quick-start) · [Documentation](#documentation) · [License](#license)

---

## Overview

**Kudos.Agent.Sdk.A2A** connects [Kudos.Agent.Sdk](Kudos.Agent.Sdk.md) sessions to other agents over the [A2A protocol](https://a2a-protocol.org) (v1.0), in both directions.

**A release candidate.** Its dependencies are preview releases — `Microsoft.Agents.AI.A2A` / `Microsoft.Agents.AI.Hosting.A2A.AspNetCore` `1.28.0-preview.261106.1` and `A2A` `1.0.0-preview4` — so the package is a prerelease of the SDK's version. It becomes a stable release when they do.

---

## Features

- **Client** — every agent in the `a2a.agents` config section becomes a tool of the session, `a2a_<name>`: one string argument, approval of kind `a2a` showing exactly what leaves the machine, one remote conversation per agent, remote questions (`input-required`) answered by the next call
- **Server** — `A2AServerHost` serves a coding-agent session over A2A (HTTP+JSON and JSON-RPC): approvals stay with the host (`local`) or go to the requester; it refuses to start unless approvals are on
- **Records** — every remote call is an `a2a-call` rollout event; served turns are ordinary session records
- Off by default: nothing is sent or served unless the `a2a` config section says so

---

## Installation

```bash
dotnet add package Kudos.Agent.Sdk.A2A --version 1.0.0-rc.1
```

**Requirements:** .NET SDK 10 (target `net10.0`). The server needs the ASP.NET Core shared framework (`Microsoft.AspNetCore.App`). A2A needs an `enterprise` or `unlimited` License Key ([LICENSING.md](../LICENSING.md)).

---

## Quick Start

```csharp
using Kudos.Agent.A2A;

// client: one a2a_<name> tool per configured agent
using var a2a = await A2AToolSource.ConnectAsync(config.A2A.Agents, logger);
await using var session = await a2a.AddTo(new AgentSessionBuilder().UseConfig(config).UseChatClient(client)).BuildAsync();

// server: serve a coding-agent session
await using var server = await A2AServerHost.StartAsync(new A2AServerHostOptions
{
    Config = config,
    ResultsDirectory = Path.Combine(workDir, "results"),
    LocalApproval = AskTheUserAsync,
    CreateSessionBuilder = request => new AgentSessionBuilder().UseConfig(config).UseChatClient(client),
});
```

---

## Documentation

- **[A2A.md](../A2A.md)** — the client and the server: tools, approvals, serving safely, hosting inside a desktop application
- **[CONFIGURATION.md](../CONFIGURATION.md#10-a2a)** — the `a2a` config section
- **[README.md](../README.md)** — every SDK document

---

## License

Kudos.Agent.Sdk.A2A is distributed under the End User License Agreement (the LICENSE file included in this package, also at the repository root):

- **Evaluation** — free for up to 30 days; prototypes allowed, not in production, not distributed
- **Commercial license** — every other use (embedding the SDK in your own applications, production, commercial products, standalone CLI use) requires a commercial license and License Key from the Licensor

Prompts derived from OpenAI Codex are under the Apache License 2.0 — see the THIRD-PARTY-NOTICES.txt file included in this package.

---

## Author

**Hand-crafted by [Akira Kudo](https://www.linkedin.com/in/akira-kudo-4b04163/) in Tokyo, Japan**

Copyright © 2026 Akira Kudo
