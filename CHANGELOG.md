# Changelog

Notable changes to the `Kudos.Agent.Sdk` packages.
Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versions follow SemVer; in 0.x a minor version may break.

## [Unreleased]

### Added

- Add-ins (Revit, Inventor, AutoCAD): **Share with other PCs…** on the About tab lends this PC's licenses to other PCs from a Windows service, also with nobody signed in; **Stop sharing** undoes it
- Add-ins (Revit, Inventor, AutoCAD): **Buy a license…** on the About tab opens the payment page for this PC, where the products, editions, numbers and the start date are chosen
- Add-ins (Revit, Inventor, AutoCAD): one license server lends licenses of several editions — the About tab lists them and **Edition to use** picks one, or Automatic for the highest with a free license; one license file holds them all
- The add-ins' [commerce disclosure](docs/showcase/common/COMMERCE-DISCLOSURE.md) (Japanese and English): seller, prices, payment, delivery, refunds; the manuals' prices are the total you pay
- Add-ins (Revit, Inventor, AutoCAD): the MCP tab takes a **web address** with headers (a token) as well as a program — no Node.js or mcp-remote needed unless the service signs you in through the browser; Test says what to correct
- Add-ins (Revit, Inventor, AutoCAD): tokens of MCP servers are kept like API keys — Headers and Environment name them as `${NAME}`, the value is in the Windows Credential Manager or an environment variable; the MCP tab shows its state and the command, and refuses a token written out
- `mcpServers[].url` connects to a remote MCP server over HTTP (Streamable HTTP, or the older HTTP+SSE) instead of starting a `command`; `headers` carries the token (`${VAR}`), `transport` picks one of the two; redirects are not followed ([CONFIGURATION.md](docs/CONFIGURATION.md#servers-over-http))
- `mcpServers[].toolTimeoutSeconds` (default: no limit) ends a tool call whose server does not answer: the call is cancelled and the model gets an error result ([CONFIGURATION.md](docs/CONFIGURATION.md#7-mcpservers))
- `mcpServers[].inheritEnvironment` (default `true`): `false` gives an MCP server only the variables a process needs to start plus its `env`, not the host process's whole environment with its API keys ([CONFIGURATION.md](docs/CONFIGURATION.md#7-mcpservers))
- Add-ins (Revit, Inventor, AutoCAD): an MCP tool call that gets no answer ends after 3 minutes (`toolTimeoutSeconds` in the server's entry changes it) and the agent says so — before, the question ended after 5 minutes without an answer
- Add-ins (Revit, Inventor, AutoCAD): **Test** on the MCP tab waits up to 3 minutes while a server waits for a sign-in in the browser and says so; the manual shows how to add a server with a web address (through mcp-remote)
- Add-ins (Revit, Inventor, AutoCAD): the MCP tab chooses the **MCP version** per server — Auto, 2026-07-28 or 2025-11-25 — and Test shows the one in use; editing a server keeps the settings written in the file by hand
- `mcpServers[].protocolVersion` sets the MCP protocol revision per server: `auto` (default — `2026-07-28`, falling back to the earlier ones), `2026-07-28` only, or an earlier revision; the log line shows the one in use ([CONFIGURATION.md](docs/CONFIGURATION.md#7-mcpservers))
- `Kudos.Agent.Sdk.A2A`: `A2AServerHostOptions.RunTurn` lets the host run a served turn its own way (e.g. stop at a failed step and ask again) and `PrepareAnswerText` changes the answer before the requester gets it; both off by default ([A2A.md](docs/A2A.md))
- Add-ins (Revit, Inventor, AutoCAD): release builds come with one local model, Qwen3.5-0.8B on the CPU, set up without its file — the footer says "· file missing" and asking says where to download it and the folder to put it in; local model paths expand environment variables (`%LOCALAPPDATA%`)
- Add-ins (Revit, Inventor, AutoCAD): a bundled license server counts a server license's seats — Install key… takes the file; the add-in starts the server as a user process on this PC and proves the PC with its TPM key
- Add-ins: with no model set, the footer under the input says **No model** (in the accent colour, with a tooltip pointing to Settings › Models), so it shows before a question is asked
- Add-ins: with a license server that does not answer, the product no longer stands still — a 3 s timeout, an unanswered server is not asked again for 30 s, and the license check, the session build and New chat's seat release run off the UI thread; New chat keeps the seat until the next conversation
- Add-ins: `Install-LicenseServer.ps1 -License` checks the license before it registers the service and the firewall rule; a refused license (for another PC, say) undoes what the run added
- Add-ins: an organization's license server — `Install-LicenseServer.ps1` runs the bundled server as a Windows service on the LAN with the PC's TPM key; clients set its address on the About tab or in `%ProgramData%\Kudos\license-server.json`
- Licensing: release builds trust the Licensor's production key for server licenses — a server license issued by the Licensor is accepted by the packages and the add-ins' bundled license server (before, a release build accepted none)
- Licensing: `KudosLicensing.UseLicenseServer` has a license server count the seats: the license comes from the server, signed by the Licensor; each session leases a seat proven with the client key, renews it and fails its next turn with `ServerUnavailable` once the lease ran out
- Licensing: `KudosLicensing.UseSeatScope(LicenseSeatScope.Process)` counts one `maxConcurrent` seat per process — every session of the process runs in the seat the first one took, until the last is disposed; the default stays one seat per session.
- License Keys: optional signed fields `products`, `evaluation` and `machine` (`KudosLicense.Products` / `IsEvaluation` / `Machine`); `KudosLicensing.UseProduct` and `UseMachineCheck` accept only keys for the application's product and PC (off by default); withdrawn key ids are refused (`Revoked`)
- Add-ins: local models run Qwen4 35B-A3B in-process — the Models tab takes a split GGUF by its first file, reads the reasoning-effort choices from the model file and has Advanced fields for KV cache types, Flash attention, Ubatch size, Tensor placement, Threads and Batch threads
- In-process models (`LlamaCpp`): `config.threads` / `config.batchThreads` (and `LlamaSharpChatClientOptions.Threads` / `BatchThreads`) set the CPU threads for generation and for reading the prompt — llama-server's `-t` / `-tb` ([CONFIGURATION.md](docs/CONFIGURATION.md#3-models))
- `Kudos.Agent.Sdk.LlamaSharp`: `LlamaCppLibraries.FindFolder` / `Use` run the in-process model on a llama.cpp build of your choice (e.g. an official llama.cpp release) — loads its run-time backends (CUDA, the best CPU backend) and lists the devices ([API.md](docs/API.md#provider-registration))
- In-process models: prompts follow the loaded model's chat template — templates with their own effort line and inline reasoning (e.g. Qwen4) get their format, byte-identical with llama.cpp; `effort` takes their values ([MODELS.md](docs/MODELS.md#chat-templates-and-reasoning-effort))
- In-process models: `config.cacheTypeK` / `cacheTypeV` / `flashAttention` / `overrideTensors` / `ubatchSize` (also on `LlamaSharpChatClientOptions`) = llama-server's `-ctk` / `-ctv` / `-fa` / `-ot` / `-ub`; `LlamaSharpChatClient.ReasoningEfforts` ([CONFIGURATION.md](docs/CONFIGURATION.md))
- In-process models with inline-reasoning templates write the reasoning and tool-call tags their vocabulary marks as control tokens (e.g. Qwen4) as text, as llama-server does — the reasoning, the calls and the answer are told apart ([MODELS.md](docs/MODELS.md#chat-templates-and-reasoning-effort))
- In-process MTP works with models whose hidden state is wider than the embedding (several residual streams, e.g. Qwen4 — read from llama.cpp's NextN output); the MTP draft uses the model's `cacheTypeK` / `cacheTypeV` / `flashAttention` ([MODELS.md](docs/MODELS.md#mtp-speculative-decoding))
- In-process models: a model split into several GGUF files is given by its first part; a missing part, or another part named, is reported by name ([MODELS.md](docs/MODELS.md))
- `LlamaSharpChatClient.ReadReasoningEfforts(modelPath)` returns the reasoning efforts a model file's chat template takes and its default without loading the model (only the GGUF header is read) — for settings screens ([MODELS.md](docs/MODELS.md#chat-templates-and-reasoning-effort))
- `Kudos.Agent.Sdk.A2A`: `A2AServerHostOptions.PrepareTurnText` — the host can change the text a served session gets (e.g. append a reply-language note); the task record and observers keep the requester's text.

### Changed
- Add-ins' support: problems and questions go to GitHub Issues, licenses, purchases and anything private by e-mail; the [privacy policy](docs/showcase/common/PRIVACY.md) says that Issues are public and what never to post there (section 4.7)
- License agreement ([LICENSE](LICENSE)): Evaluation ends with the evaluation license when that is earlier than 30 days; one evaluation per computer and e-mail address; the bundled prompts, skills and tool definitions may not be used for a competing product; testing and comparing stay allowed
- Add-ins (Revit, Inventor, AutoCAD): the evaluation key that came with the downloads (`kudos-evaluation.license`) is no longer accepted — the About tab says so and how to request an evaluation license for the PC
- Add-ins (Revit, Inventor, AutoCAD): the Models tab no longer offers **Azure OpenAI** and **Amazon Bedrock** — they are not supported; an entry saved before stays in the list as "Not supported" and can only be deleted (the SDK keeps both providers)
- Add-ins (Revit, Inventor, AutoCAD): MCP servers need a Pro or Unlimited license — with Basic the MCP tab is disabled and servers added before are kept but not started
- Add-ins (Revit, Inventor, AutoCAD): the evaluation is requested by e-mail — **Request by e-mail** on the About tab opens the message with this PC's registration code, and the license comes back as an attached file
- Add-ins (Revit, Inventor, AutoCAD): About this extension has a **Privacy policy** button that opens the policy in the browser (the Autodesk Marketplace asks for the link within the app)
- Add-ins (Revit, Inventor, AutoCAD): a second built-in model, **Qwen4-35B-A3B** on the GPU (file not shipped — download it into `%LOCALAPPDATA%\Kudos\models\`); Qwen3.5-0.8B on the CPU stays the one in use at first
- Add-ins (Revit, Inventor, AutoCAD): the line under the input shows where a local model runs (`· CPU`, `· GPU (<name>)`, `· CPU — <reason>`); the Models tab chooses **Run on** CPU or GPU, and GPU layers and Main GPU show only for the GPU
- MCP: a tool result is cut at 100,000 characters and an MCP tool's or A2A agent's description at 8,000 — a server can no longer fill the model's context ([TOOLS.md](docs/TOOLS.md#mcp-integration))
- MCP: cancelling a session's creation while its MCP servers connect throws `OperationCanceledException` — before, the server was skipped and the creation went on
- Add-ins: a local model's context size is at least 65,536 tokens (a smaller value is raised) — below 64k tool calling does not work
- Add-ins: `/clear-learned-skill` (and the agent's clear) keeps the learned rules that come with the add-in and clears only the rules learned on this computer
- SDK dependencies updated: Anthropic 13.22.0, Google.GenAI 2.6.0, Microsoft.Extensions.AI.OpenAI 11.0.1 (with Microsoft.Extensions.AI.Abstractions 11.0.1), ModelContextProtocol 2.4.1; Microsoft.Agents.AI stays at 1.28.0 (1.29.0 needs .NET 11 runtime assemblies)
- AutoCAD add-in: the Coding Agent panel comes from a partial CUIX in the bundle and AutoCAD loads the add-in at the first kudos click or `KUDOSAGENT`, not at start-up (Autodesk's publisher guideline) — the security question moves to that click
- Add-ins (Revit, Inventor, AutoCAD): License Keys are kept per kind — this product's commercial key, keys from before (moved at first start), then an evaluation license bound to this PC; About shows the PC's registration code
- Inventor add-in: the Coding Agent panel is on the Add-Ins tab (was the Tools tab) and the add-in loads with the first document, not at start-up; a hidden Add-Ins tab is shown once per ribbon
- Add-in bundles (Revit, Inventor, AutoCAD): an icon (App Manager) and a support email in `PackageContents.xml`
- Add-ins (Revit, Inventor, AutoCAD): help — F1 on the ribbon button opens the user manual (AutoCAD: the bundled install guide, which links it) and About this extension has a User manual button; the install guides link the manual

- In-process models use the number of physical CPU cores, at most 8, as their CPU threads by default — before, half the logical processors (the same on CPUs with two threads per core, fewer threads on CPUs with more than 8 cores)
- `LlamaSharpChatClientOptions.ReasoningEffort` is `string?` and null by default (= the template's default — still `medium` for Qwen3-style templates); an effort the loaded model's template does not take is now refused when the client is created instead of running at `medium`
- The EULA ([LICENSE](LICENSE)) says that third-party API documentation the agent sends to a language model (e.g. an Autodesk product's API documentation) is sent at the user's own responsibility under its owner's terms (user instruction 2026-12-04)
- **Breaking:** in-process models (`LlamaCpp`) reason at `medium` by default instead of `xhigh`, which thought far longer and could use up `maxTokens` with no answer; `config.effort` picks `low`, `medium` or `xhigh` (`high` runs at `medium`) — [MODELS.md](docs/MODELS.md)
- License levels: MCP servers and image / PDF input (attachments, `view_image`) need no more than `development` — `professional` adds the model vendors' APIs, `enterprise` adds A2A; keys only gain features
- Licensing guide: a License Key is valid for at most one year from the day it is issued — ask for a renewed key before its `exp` date
- License agreement: the Software includes the applications Licensor distributes (such as Kudos Agent for Revit); a new section on the advertisement their evaluation version shows (when, what is downloaded, that nothing about you is sent, third-party ads).

### Fixed
- Add-ins (Revit, Inventor, AutoCAD): a license file the license server refuses shows its reason (replaced by a newer file, for another PC, …) — before, every refusal said the key was changed or not issued by the licensor
- Add-ins: **Install key…** checks a license file before it changes anything — a file without a license for the product used to remove the licenses already installed; the file dialog now shows `.lic` files too
- Add-ins: Settings → Models accepts a model file path with an environment variable (`%LOCALAPPDATA%\Kudos\models\…`, as the manual writes it); it said the file was not found
- Add-ins: a local model gives its GPU memory back when another model is chosen — at New chat, or when the settings close between chats — not only at the next question
- Add-ins: the line under the input shows `· GPU` (the GPU's name is in its tooltip); the long name was cut off next to the context bar
- `Kudos.Agent.Sdk.Providers`: a Gemini conversation goes on after a context compaction — the request gets a user turn before the first function call, which Gemini requires
- `Anthropic` models: a conversation goes on after compaction — before, the next request could be refused (400, "Invalid `signature` in `thinking` block") because the kept thinking was signed with the replaced messages; the API now drops it ([MODELS.md](docs/MODELS.md#anthropic))
- `OpenAI` models use the Responses API: `gpt-6-astra` refused every request with tools on Chat Completions (400); nothing is stored at OpenAI; a `serverUrl` proxy must support `/v1/responses`; `AzureOpenAI` and `OpenAICompatible` stay on Chat Completions ([MODELS.md](docs/MODELS.md#openai))
- Add-ins (Revit, Inventor, AutoCAD): **Test** on the MCP tab says in plain words that a server does not support the MCP version chosen for it, and what to set instead
- Add-ins (Revit, Inventor, AutoCAD): New chat stops the conversation's MCP servers at once — before, they ran until the next question and could keep the new conversation from starting its own
- Add-ins (Revit, Inventor, AutoCAD): an A2A question runs like the pane's own — a failed script stops the attempt, its changes are undone, Fix the skill looks for a rule and the question is asked again; the requester gets one answer, or why there is none
- Add-ins (Revit, Inventor, AutoCAD): Stop while Fix the skill's card waits no longer opens a second card
- Add-ins (Revit, Inventor, AutoCAD): rejecting a script's card no longer counts as a failed script — the attempt stopped, Fix the skill looked for a rule and the same question came again; now the agent answers that nothing ran
- Add-ins (Revit, Inventor, AutoCAD): `execute_code` compiles with the add-in's own C# compiler in a load context of its own — in AutoCAD it failed to start in the first session because AutoCAD's older compiler was already loaded
- Add-ins (Revit, Inventor, AutoCAD): a tool given a name that does not exist suggests the closest names, and three failed calls of one tool in a row stop the question ("■ Stopped: … failed 3 times in a row") instead of up to 40 ✗ rows
- Add-ins: a tool argument the local model writes in the wrong type (a word where true / false or a number belongs) gets a failed tool result that says what the parameter takes, instead of ending the turn after three such calls
- Add-ins: `Install.cmd` ends with the first-start steps the products show for an unsigned add-in (Revit and AutoCAD: Always Load; Inventor: Add-in Manager Security Alert → unblock), the Add-Ins ribbon location, the License Key and the built-in Qwen3.5-0.8B model file
- A2A server: a message with a file, file URL or data part is refused with `ContentTypeNotSupportedError`, as the specification requires — before, the part was ignored and the rest answered as a success ([A2A.md](docs/A2A.md#limits))
- Security, A2A server without a token (an add-in's A2A server too): requests a web page could send to this computer are refused — another `Host` name, any `Origin` header, a body that is not JSON ([A2A.md](docs/A2A.md#how-a-request-is-served))
- Security, A2A server: a `token` whose environment variable is missing keeps the server from starting — before, it ran on loopback without authentication
- Security, A2A client: an agent configured with `https://` whose card names an `http://` address is skipped — before, requests and the configured headers (a token) went out unencrypted; a refused certificate is named in the message ([A2A.md](docs/A2A.md#client-remote-agents-as-tools))
- Security, A2A client: redirects are not followed — a custom header such as an API key went to the new address
- Security, MCP: the approval shows the arguments of the call (`SafetyOperation.Detail`), also in the add-ins' approval card and the CLI — before, only the tool's name
- MCP: a server that answers the handshake but never lists its tools is stopped and skipped after 60 s — before, the session never started and could not be cancelled
- An MCP server that refuses the connection, speaks another protocol revision or never answers is skipped with a warning — before, `McpException` and `TimeoutException` stopped the whole session from starting
- `gpuLayers: 0` keeps all of the in-process model's work on the CPU, also when a GPU backend (a CUDA build) is loaded: op offload and KV cache offload are turned off — before, reading the prompt could still use the GPU
- Add-ins: a model call the add-in stopped waiting for gives the model back when it ends — no product restart; the message says that without a graphics card the model may still be reading a long question
- In-process models: a stop (cancellation) now takes effect while a long prompt is read — the prompt is read in batches of the context's batch size, the same batches as before, and the stop is checked between them; before, a prompt read on a CPU could not be stopped until it ended (minutes)
- Concurrent sessions are counted across every process of the OS user again: seats are named mutexes on Windows (no files) and lock files in the local application data elsewhere — not the temporary folder, which a host may give each process ([Licensing](docs/LICENSING.md#concurrent-sessions))
- An OpenAI-compatible server in `models[0]` stays at `development` when the host passes its own client for it (`UseChatClient` with the server's non-loopback address) — it was refused as a vendor API
- Inventor add-in: the pane stays shown when the add-in is loaded after Inventor's start (Add-In Manager at the Home screen) — Inventor hid it right after it was made
- Inventor add-in: when Inventor refuses the pane while a modal window is up (the trial screen at start-up), the pane is handed over again once a second instead of an error, a pane over Inventor's window and no ribbon button.
- Add-ins (Revit, Inventor, AutoCAD): a llama.cpp server model no longer sends `medium` by default — Qwen4 servers answered 400; effort starts at Default (the server's own), Read from server lists the template's levels, and a saved level the template rejects is not sent.
- Inventor add-in guide and manual: the first start shows Add-in Manager Security Alert (signed or not) with Launch Add-in Manager to unblock; later starts block silently until unblocked

- Add-in guides, manuals and release notes (Revit, Inventor, AutoCAD): switching to another local model frees the previous one as the next one loads — no restart needed; restart only if the GPU memory stays full
- Add-ins: a new local model starts at a 1,048,576-token context with the q4_0 KV cache (was 248,000 and f16 — 1M with f16 does not fit two 24 GB GPUs); a new llama-server model also starts at 1,048,576 until Read from server
- Add-ins: Fix the skill writes its rules in English, like the built-in skill, whatever language the question was in (the request ends with a language note; a copied note is not saved in the rule)
- Add-ins: the pane no longer shows a language note (e.g. "[Reply in English.]") that the model copied into its answer; the conversation keeps the model's text unchanged
- Add-ins (Revit, Inventor, AutoCAD): the agent may use values, names and data the user writes in the message — before, it could refuse them as unverified general knowledge (e.g. a table of values the user listed)
- `Kudos.Agent.Sdk.LlamaSharp` uses a LLaMASharp 1.0.0 build whose dependencies stay on the .NET 10 line (10.0.13, M.E.AI 10.11.1): with 11.0 dependencies, a .NET 10 host that also loaded the A2A packages failed with a FileLoadException for Microsoft.Extensions.Logging.Abstractions
- `LlamaSharpChatClient.Dispose()` frees what `CreateAsync` loaded — the context (with the MTP draft), the image projector and the weights — so a host that switches in-process models gets the GPU memory back; it freed nothing before. A client on the host's own executor still frees nothing
- Tools made with `ToolFunction` (every built-in tool): a call without a required argument gets an `ok: false` result naming it and the tool's parameters, instead of M.E.AI's bare `Error: Function failed.` that gave the model nothing to correct ([TOOLS.md](docs/TOOLS.md))
- `Kudos.Agent.Sdk.A2A`: the A2A server failed to start in a process whose `AppContext.BaseDirectory` is empty (an assembly loaded into its own load context by a host application) — the web host now gets an absolute content root and its address through the configuration.
- `Kudos.Agent.Sdk.A2A`: the `a2a_<name>` tools could not be built from the obfuscated package ("Parameter is missing a name") — the tool now comes from a named method that keeps its parameter names; the schema the model sees is unchanged.

## [1.0.0] - 2026-11-28

### Added

- `Kudos.Agent.Sdk.A2A` is a package (a release candidate, `1.0.0-rc.1`: its A2A dependencies are previews), obfuscated and integrity-stamped like the other packages ([package README](docs/packages/Kudos.Agent.Sdk.A2A.md)).
- `Steering.TakePending()` returns and removes the steers not yet sent, and every steer is recorded as a `steer-input` rollout event (audit channel `intent`) when the model receives it — steers were missing from the record ([events](docs/SESSIONS.md), [API](docs/API.md)).
- A2A server: `LocalApprovalWithCancellation` (the task's cancellation withdraws the host's prompt); a docs section on hosting the server inside a desktop application ([A2A](docs/A2A.md#hosting-the-server-inside-a-desktop-application)).
- `StreamedText`: a model client marks reasoning (and its closing tag) in its streamed text without changing it; `RunTurnEventsAsync` streams marked reasoning as `AgentReasoningDelta` ([API](docs/API.md#agentevent)).
- A2A server (`Kudos.Agent.Sdk.A2A`): optional `A2AServerHostOptions.AcquireTurnAsync` (served turns wait for the host's lease) and `TurnObserver` (turn started / events / ended) for hosts that share one model with a UI ([A2A](docs/A2A.md#how-a-request-is-served)).

### Changed

- `Kudos.Agent.Sdk.Providers`: the package description names the supported providers — Anthropic Claude, OpenAI, OpenAI-compatible servers and Google Gemini
- `LICENSE`: a section for applications obtained through the Autodesk Marketplace (Licensor, not Autodesk, is responsible; age 18; Autodesk as third-party beneficiary; contact); the terms of the SDK and of downloads from GitHub do not change
- `McpServerConfig.Command` is no longer a required member: an entry has either `command` or `url`. An entry with neither is refused with `InvalidOperationException` (before, a missing `command` was a `JsonException`)
- Version 1.0.0: the public API follows semantic versioning from here on (a breaking change only with a new major version).
- License levels: an OpenAI-compatible server needs only `development`, wherever it runs; `professional` is for the model vendors' APIs (`Anthropic`, `OpenAI`, `AzureOpenAI`, `Bedrock`, `Gemini`). Evaluation keys are `enterprise` for 30 days ([licensing](docs/LICENSING.md)).
- `RunTurnEventsAsync` with the in-process model: its reasoning block streams as `AgentReasoningDelta` instead of inside `AgentTextDelta` (as remote models' reasoning); the history and the cache are unchanged ([API](docs/API.md#agentevent)).

### Fixed
- Inventor add-in guide and manual: the first start shows Add-in Manager Security Alert (signed or not) with Launch Add-in Manager to unblock; later starts block silently until unblocked

- Docs (`LICENSING.md`): on Windows a License Key cannot be stored with `cmdkey` (quotes and spaces are lost) — use `Host.Cli license set` or the application's own installer; the Credential Manager is written from the desktop session, not over SSH.
- In-process model, streaming: every call after a tool result re-processed the whole conversation (the history holds the raw reply, the cache check compared it with the parsed one); now only the new messages are decoded ([KV cache](docs/KV-CACHE.md)).
- The in-process model did not reason: the prompt ended with an extra newline after the reasoning block's opening tag (how the non-thinking prompt starts), so the model closed the block at once. The prompt now ends as the model's own template renders it ([KV cache](docs/KV-CACHE.md)).
- `AgentTurnCompleted.FinalText` is the visible text, as the rollout's `model-item`: with the in-process model it could start with a reasoning block's closing tag (also in A2A answers) ([API](docs/API.md)).
- A2A server: a task cancelled while an operation waited for the local approval kept waiting (up to `approvalTimeoutMinutes`, the cancel request up to 30 s); the operation is now denied and the turn ends at once ([A2A](docs/A2A.md)).

