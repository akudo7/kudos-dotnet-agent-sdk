# A2A — Agent2Agent

The agent can talk to other agents over the [A2A protocol](https://a2a-protocol.org) (v1.0), in both directions:

- **Client** — remote A2A agents become tools of a session: `a2a_<name>`.
- **Server** — a coding-agent session is exposed over A2A, so other agents can send it work.

Both live in the package `Kudos.Agent.Sdk.A2A` (namespace `Kudos.Agent.A2A`, target `net10.0` — [package README](packages/Kudos.Agent.Sdk.A2A.md)). It is a **release candidate** — a prerelease of the SDK's version (`1.0.0-rc.1`) — because its dependencies are preview releases (`Microsoft.Agents.AI.A2A` / `Microsoft.Agents.AI.Hosting.A2A.AspNetCore` `1.28.0-preview.261106.1`, `A2A` `1.0.0-preview4`), and the server needs the ASP.NET Core shared framework (`Microsoft.AspNetCore.App`). The core `Kudos.Agent.Sdk` package has no A2A dependency — it only carries the config section, the record types and the MCP connection sharing that A2A uses.

Everything is off by default: nothing is sent or served unless the `a2a` config section says so ([CONFIGURATION.md](CONFIGURATION.md#10-a2a)).

## Contents

1. [Client: Remote Agents as Tools](#client-remote-agents-as-tools)
2. [Server: Serving the Agent](#server-serving-the-agent)
3. [Limits](#limits)

---

## Client: Remote Agents as Tools

```json
"a2a": {
  "agents": [
    { "name": "estimator", "url": "http://127.0.0.1:8770", "headers": { "Authorization": "Bearer ${ESTIMATOR_TOKEN}" } }
  ]
}
```

```csharp
using Kudos.Agent.A2A;

// once per process: reads every agent's card (an agent whose card cannot be read is skipped with a warning)
Console.WriteLine(A2AToolSource.Notice(config.A2A.Agents));      // where requests may go (null when none)
using var a2a = await A2AToolSource.ConnectAsync(config.A2A.Agents, logger);

// per session: one a2a_<name> tool per agent
var builder = new AgentSessionBuilder().UseConfig(config).UseChatClient(client).UseApprovalHandler(Approve);
await using var session = await a2a.AddTo(builder).BuildAsync();
```

What the `a2a_<name>` tool does:

| Topic | Behaviour |
|---|---|
| Arguments | One string, `query` — the request. The remote agent does not see the session's conversation. |
| Description | The card's name and description plus its skills (cut at 8 000 characters), so the model knows when to use it. |
| Approval | Operation kind `a2a`, `Command` = `<name> (<url>)`, `Detail` = the full request text. With `approvalPolicy: on-request` every call asks (show `Detail` — it is exactly what leaves the machine); with `never` calls go out without asking. Denied → an error result, nothing is sent. |
| Conversation | Each session keeps one remote conversation (`contextId`) per agent, so follow-up requests see the earlier ones. |
| Remote question | When the remote task stops in `input-required` (for example it asks for an approval), the question comes back as the tool result, marked `[<name> needs input]`. The model's next call to the same tool answers it and continues the same remote task. |
| Answer | The text of the task's artifacts (else its status message), truncated to 20 000 characters. |
| Failures | Connection refused, timeout, HTTP 401/403/404, and tasks that end `failed` / `rejected` / `canceled` become error results that tell the model what to do next ("do not retry; report to the user …"). The session never stops because of a remote agent. |
| Redirects | Not followed, so the configured `headers` (an API key, a token) go to no other address; a redirect is an error result. Configure the agent's present URL. |
| HTTPS | The certificate is checked against the system's trusted roots; an expired, self-signed or wrong-host certificate means nothing is sent, and the message says why. An agent configured with `https://` whose card names an `http://` address is skipped. |
| Timeout | `timeoutSeconds` per call; on timeout or when the caller's turn is cancelled, the remote task is cancelled (best effort). |
| Records | Every call is an `a2a-call` rollout event: agent, URL, `contextId`, `taskId`, final state, request (2 000 characters), answer size, duration, error ([SESSIONS.md](SESSIONS.md)). |

The tool list is fixed when the session starts — `A2AToolSource` reads the cards once, and no tool appears or disappears between turns ([KV-CACHE.md](KV-CACHE.md)). Order: the built-in tools, host tools (`agent_*`, `a2a_*` in the order they were added), then `mcp_*`.

A skill can tell the model to delegate: name the tool in the skill body (`Call a2a_estimator with …`) — nothing else is needed.

---

## Server: Serving the Agent

```json
"safety": { "approvalPolicy": "on-request" },
"a2a": {
  "server": {
    "enabled": true,
    "listen": "http://127.0.0.1:8765",
    "approval": "local",
    "token": "${A2A_SERVER_TOKEN}"
  }
}
```

With the bundled CLI:

```bash
dotnet src/Host.Cli/bin/Release/net10.0/Host.Cli.dll serve-a2a --config json/kudos-agent.json
# A2A server: http://127.0.0.1:8765/  (card: http://127.0.0.1:8765/.well-known/agent-card.json)
#   HTTP+JSON: http://127.0.0.1:8765/a2a/agent
#   JSONRPC:   http://127.0.0.1:8765/a2a/agent-rpc
```

In your own host:

```csharp
await using var mcp = await McpClientManager.ConnectSharedAsync(config.McpServers, workDir);   // once
var skillsIndex = AgentSessionBuilder.LoadSkillsIndex(config);                                 // once

await using var server = await A2AServerHost.StartAsync(new A2AServerHostOptions
{
    Config = config,
    ResultsDirectory = Path.Combine(workDir, "results"),
    LocalApproval = AskTheUserAsync,                    // approval = local
    Skills = SkillLoader.LoadIndex(Path.GetFullPath(config.Skills.SkillsPath)),  // listed on the card
    Logger = logger,
    // the same assembly as your interactive sessions — same prompt, same tools
    CreateSessionBuilder = request => new AgentSessionBuilder()
        .UseConfig(config)
        .UseChatClient(client)
        .UseSkillsIndex(skillsIndex)
        .UseMcpConnection(mcp),
});
```

`A2AServerHost.StartAsync` refuses to start (`InvalidOperationException`) unless `a2a.server.enabled` is `true` and `safety.approvalPolicy` is `on-request` — an outside agent must never run commands without approval — or when `a2a.server.token` is set but empty (its `${VAR}` is missing). `A2AServerHost.StartupProblem(config)` returns the reason without starting.

### How a request is served

| Topic | Behaviour |
|---|---|
| Conversations | One session per A2A `contextId`, with its own `results/<session id>/` (rollout, status, work directory — conversations never see each other's files). The map `contextId → session id` is kept in `<results>/a2a-contexts.json`; after a restart a known conversation resumes from its rollout. |
| Tasks | One message = one turn = one task: `submitted → working → (input-required) → completed / failed / canceled`. The final answer is an artifact named `result` (text). |
| Streaming | `message:stream` sends a `working` update per tool call (`tool: <name>` — the arguments are not sent), then the artifact and the final state. |
| Tools | Exactly the tools of a batch / REPL session built the same way: the built-in tools (`execute_code`, `bash_command`, file tools, search, todos, `load_skill`, `compress_context`), `mcp_*` from the shared connection (one server process for all conversations; approvals and records go to each conversation's session), and `a2a_*` if you add them (see call depth). |
| Approvals | `approval` = `local`: `LocalApproval` (the CLI asks on its terminal; without a handler everything is denied), or `LocalApprovalWithCancellation` (used instead when set) whose token is cancelled when the task is cancelled — withdraw the prompt then. A cancelled task stops waiting for the local answer either way: the operation is denied and the turn ends. `requester`: the task stops in `input-required` with the question — for `execute_code` the full code — and the caller's next message on the same task answers it (`yes` / `y` / `approve` / `allow` / `ok` approve, anything else denies). `reject`: every operation that needs approval is denied (read-only and auto-allowed operations still run). An approval not answered within `approvalTimeoutMinutes` is denied; the model sees the denial and the turn goes on. |
| Cancel | `tasks/cancel` stops the turn (recorded as `turn-interrupted`) and the task ends `canceled`. A requester that disconnects while a turn is working cancels it too. |
| Concurrency | At most `maxConcurrentTasks` turns at a time (more wait as `submitted`), one turn per conversation. |
| Host turn order | Optional `AcquireTurnAsync(turn, ct)`: called before each served turn runs; the turn starts when it returns a lease, and the lease is disposed when the turn ends. Use it to run served turns one at a time with the host's own work — for example one in-process model shared with a user interface. The task stays `working` while it waits; cancelling the task stops the wait. |
| Following turns | Optional `TurnObserver` (an `A2ATurnObserver`): `TurnStarted(turn)`, `TurnEvent(turn, event)` for every `AgentEvent` of the turn, `TurnEnded(turn, state, detail)` — for example to show served conversations in the host's UI. `A2ATurn` carries the context, task, session id and request text. Called on the turn's thread; an exception is logged and ignored. |
| Preparing the request | Optional `PrepareTurnText(text)`: the text the served session gets instead of the requester's — for example a note for the model appended to each request, as the host's UI adds to its own user's questions (a reply-language note). The task record, `A2ATurn.Text` and the observers keep the requester's text. None = unchanged. |
| Preparing the answer | Optional `PrepareAnswerText(answer)`: the text the requester gets instead of the model's — for example without a note the model copied from the prepared request. The session's history and rollout keep the model's text. An empty result fails the task like a turn without an answer. None = unchanged. |
| Running the turn | Optional `RunTurn(run, ct)`: the host runs the turn itself — `run.Session`, `run.Text` (prepared), `run.Turn` — and returns its events, for example to stop at a failed step, undo it and ask the session again. The observers get each event, tool calls are progress for the requester, and the **last** `AgentTurnCompleted` / `AgentTurnFailed` / `AgentTurnCancelled` ends the task (leave out the ends of attempts you do not use). An exception or no such event fails the task. None = one session turn. |
| Call depth | Requests carry the metadata key `kudos.a2a.depth` (hops so far; `a2a_*` tools send their session's depth + 1). A request deeper than `maxCallDepth` is rejected — this stops agents calling each other in a loop. Pass `request.Depth` to `A2AToolSource.AddTo(builder, request.Depth)` when served sessions get `a2a_*` tools. |
| Authentication | With `token`, every request needs `Authorization: Bearer <token>` (fixed-time comparison, `401` otherwise); the card at `/.well-known/agent-card.json` stays public and declares the bearer scheme. Without a token the server only listens on loopback (validation) and refuses what a web page open on the same computer could send: `403` for a `Host` other than a loopback name, the listen address or the host of `card.url`, and for any request with an `Origin` header. A browser client needs a token. With or without one, a body that is not JSON (`Content-Type: application/json`) gets `415`. Other programs on the computer can still connect without a token. Plain HTTP — keep it on loopback or a trusted network. |
| Card | Name and description from `a2a.server.card`, `text` in and out, streaming, the interfaces, and the skills index as `skills`. MCP tools are not listed. |
| Records | Each state change is an `a2a-task` event in the conversation's rollout: task, context, state, how the requester authenticated (`bearer` / `none`), its address, the hop count, and a detail (the approval question, the failure reason). Tool calls and approvals are recorded as in any session, so `Host.Cli verify` / `quality` work on served sessions. |

### Safety checklist for serving

- Keep `approval: local` unless the calling agent is trusted to approve command execution on your machine (`requester` logs a warning at startup).
- Leave `safety.writableRoots` at its default (the conversation's work directory); do not add repository or product paths.
- Use `reject` for unattended servers: only read-only work and auto-allowed operations run.
- Keep `listen` on `127.0.0.1`; on a LAN, or when other users share the computer, set a `token` from an environment variable.
- The token is one identity: everyone who holds it can list, read, answer and cancel every task of this server. Run one server per party that must not see the others' tasks.
- The server speaks HTTP. For another computer put a reverse proxy with a certificate in front of it and set `a2a.server.card.url` to the proxy's `https://` address.

### Hosting the server inside a desktop application

Checked with an add-in of a .NET 10 desktop application that hosts the agent in its own process (a UI pane with an
in-process model):

- Kestrel and the A2A hosting load from the machine's ASP.NET Core shared framework (`Microsoft.AspNetCore.App` of the
  running .NET); no assembly resolver or copy of ASP.NET Core in the add-in folder was needed there. A host whose machine
  lacks that framework gets the load error from `StartAsync` — report it instead of failing silently.
- Start and stop the server on the thread pool, never by waiting on the UI thread: `DisposeAsync` waited for on a
  WinForms / WPF UI thread (`.Wait()`) never finished — its continuations need that thread.
- To share one in-process model and one turn at a time with the UI, take the host's own turn lock in `AcquireTurnAsync`
  and show the served turns through `TurnObserver`; ask approvals in the UI with `LocalApprovalWithCancellation`.

---

## Limits

- Only text is read and returned. A message with a file, file URL or data part is refused as a whole with `ContentTypeNotSupportedError` (nothing runs); a remote agent's answer is read from its text parts.
- A task waiting for an answer lives in memory: a restarted server cannot continue it (the conversation can continue with a new message).
- Push notifications, the extended agent card and gRPC are not offered.

---

## See Also

- [CONFIGURATION.md](CONFIGURATION.md#10-a2a) — the `a2a` section
- [SAFETY.md](SAFETY.md) — approvals for remote requests
- [TOOLS.md](TOOLS.md#a2a-agents-as-tools) — `a2a_<name>` tools
- [MULTI-AGENT.md](MULTI-AGENT.md) — sub-agents and workflows in the same process
- [SESSIONS.md](SESSIONS.md) — session records
