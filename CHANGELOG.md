# Changelog

Notable changes to the `Kudos.Agent.Sdk` packages.
Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versions follow SemVer; in 0.x a minor version may break.

## [Unreleased]

### Added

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
- SDK dependencies updated: Anthropic 13.17.0, Google.GenAI 2.3.0, Microsoft.Extensions.AI.OpenAI 11.0.1 (with Microsoft.Extensions.AI.Abstractions 11.0.1), ModelContextProtocol 2.4.1

- In-process models use the number of physical CPU cores, at most 8, as their CPU threads by default — before, half the logical processors (the same on CPUs with two threads per core, fewer threads on CPUs with more than 8 cores)
- `LlamaSharpChatClientOptions.ReasoningEffort` is `string?` and null by default (= the template's default — still `medium` for Qwen3-style templates); an effort the loaded model's template does not take is now refused when the client is created instead of running at `medium`
- The EULA ([LICENSE](LICENSE)) says that third-party API documentation the agent sends to a language model (e.g. an Autodesk product's API documentation) is sent at the user's own responsibility under its owner's terms (user instruction 2026-12-04)
- **Breaking:** in-process models (`LlamaCpp`) reason at `medium` by default instead of `xhigh`, which thought far longer and could use up `maxTokens` with no answer; `config.effort` picks `low`, `medium` or `xhigh` (`high` runs at `medium`) — [MODELS.md](docs/MODELS.md)
- License levels: MCP servers and image / PDF input (attachments, `view_image`) need no more than `development` — `professional` adds the model vendors' APIs, `enterprise` adds A2A; keys only gain features
- Licensing guide: a License Key is valid for at most one year from the day it is issued — ask for a renewed key before its `exp` date
- License agreement: the Software includes the applications Licensor distributes (such as Kudos Agent for Revit); a new section on the advertisement their evaluation version shows (when, what is downloaded, that nothing about you is sent, third-party ads).

### Fixed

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

- Version 1.0.0: the public API follows semantic versioning from here on (a breaking change only with a new major version).
- License levels: an OpenAI-compatible server needs only `development`, wherever it runs; `professional` is for the model vendors' APIs (`Anthropic`, `OpenAI`, `AzureOpenAI`, `Bedrock`, `Gemini`). Evaluation keys are `enterprise` for 30 days ([licensing](docs/LICENSING.md)).
- `RunTurnEventsAsync` with the in-process model: its reasoning block streams as `AgentReasoningDelta` instead of inside `AgentTextDelta` (as remote models' reasoning); the history and the cache are unchanged ([API](docs/API.md#agentevent)).

### Fixed

- Docs (`LICENSING.md`): on Windows a License Key cannot be stored with `cmdkey` (quotes and spaces are lost) — use `Host.Cli license set` or the application's own installer; the Credential Manager is written from the desktop session, not over SSH.
- In-process model, streaming: every call after a tool result re-processed the whole conversation (the history holds the raw reply, the cache check compared it with the parsed one); now only the new messages are decoded ([KV cache](docs/KV-CACHE.md)).
- The in-process model did not reason: the prompt ended with an extra newline after the reasoning block's opening tag (how the non-thinking prompt starts), so the model closed the block at once. The prompt now ends as the model's own template renders it ([KV cache](docs/KV-CACHE.md)).
- `AgentTurnCompleted.FinalText` is the visible text, as the rollout's `model-item`: with the in-process model it could start with a reasoning block's closing tag (also in A2A answers) ([API](docs/API.md)).
- A2A server: a task cancelled while an operation waited for the local approval kept waiting (up to `approvalTimeoutMinutes`, the cancel request up to 30 s); the operation is now denied and the turn ends at once ([A2A](docs/A2A.md)).

## [0.7.0] - 2026-11-28

### Added

- `guard.retryOnCutoff` (default `true`): `false` returns an answer cut off at the output limit as it is instead of retrying once — for hosts that prefer a partial long answer ([config](docs/CONFIGURATION.md)).
- The `safety-decision` rollout event carries the operation's `detail` (e.g. the code of an `execute_code` call), written before it runs, so the code survives a host crash while it runs ([events](docs/SESSIONS.md)).
- `CodingAgentSession.CompactAsync(instructions?)` summarizes everything before the latest turn, now (`trigger: "manual"`, tokens before / after), also when automatic compaction is off, never by a reset; the CLI REPL has `/compact [focus]` ([manual compaction](docs/SESSIONS.md#manual-compaction)).
- Docs: on Windows, local models need the Visual C++ 2015-2022 x64 runtime; `contextSize` must be 32,768 or more; plug-ins point LLaMASharp at their folder ([requirements](docs/QUICK-START.md#requirements), [troubleshooting](docs/TROUBLESHOOTING.md#the-native-library-cannot-be-correctly-loaded)).

### Changed

- The repeat breakers and the persistent repeat counter count per user turn, not per session: a loop stopped in one question no longer aborts every later question of the session; `guard.maxToolCalls` stays per session ([guards](docs/SESSIONS.md#what-each-guard-detects-and-does)).

### Fixed

- `LlamaCpp` models end a runaway repetition early (`stopAfterRepeatedLines`, default 12; opt-in `stopAfterSameShapeToolCallLines`), and an answer cut off at `maxTokens` is no longer the answer: one retry without it, then a short notice (`cutoff-guard` — [guards](docs/SESSIONS.md#loop-guards)).
- A turn stopped by its cancellation token is recorded only as `turn-interrupted`: no `verify-fail` guard event for the empty answer a stopped local model returns, no `error` event; `RunTurnStreamingAsync` records the interruption itself ([API](docs/API.md#codingagentsession)).

## [0.6.0] - 2026-11-26

### Added

- `Kudos.Agent.Licensing`: `KudosLicensing` (Resolve / Parse / UseLicense / Require), `KudosLicense`, `LicenseException`, and `AgentSessionBuilder.UseLicense` ([guide](docs/LICENSING.md)).
- License levels: remote models and MCP need `professional`, A2A and image / PDF input need `enterprise`; `maxConcurrent` limits open sessions per OS user ([guide](docs/LICENSING.md#levels)).
- The SDK checks its assemblies against a signed hash manifest recorded when the packages were built; single-file publishing is not supported ([guide](docs/LICENSING.md#integrity-check)).
- `Host.Cli license status|set|remove` stores a verified License Key in the OS secret store; `KUDOS_LICENSE` gives one key for a single run.
- Samples `MinimalHost` / `MultiAgentHost`: `--license <file>`; exit code 3 when there is no valid License Key ([examples](docs/EXAMPLES.md)).

### Changed

- **Breaking:** every session needs a valid License Key (Evaluation or commercial): `BuildAsync` and `CodingAgentSession.CreateAsync` throw `LicenseException` before creating anything ([guide](docs/LICENSING.md)).

## [0.5.0] - 2026-11-26

### Added

- `THIRD-PARTY-NOTICES.txt` in every package: attribution and the Apache License 2.0 for the prompts derived from OpenAI Codex.

### Changed

- `LICENSE` covers the `Kudos.Agent.Sdk.*` NuGet packages; the old list of three omitted `Kudos.Agent.Sdk.Workflows` (shipped since 0.2.0).
- `LICENSE` is about the SDK packages only: the Autodesk Plugin definition, clauses and trademark names are removed (an Autodesk plugin that embeds the SDK is still a commercial use).
- **Breaking (license):** `LICENSE` no longer names kudosflow2: free use is Evaluation only, every other use needs a commercial License Key; `samples/` code may be copied and modified.
- **Breaking (license):** Evaluation is limited to 30 days (prototypes allowed); governing law is Japan (Tokyo District Court).
- `LICENSE`: you keep your applications and the agent's outputs; AI agent and data section; decompiling as permitted by law; configuring is not modifying.
- `LICENSE`: new HIGH-RISK USE section (not for safety-critical systems) and INDEMNIFICATION section (you cover third-party claims arising from your use).
- NuGet package tags no longer include `autodesk` (the SDK is not specific to Autodesk products).

## [0.4.1] - 2026-11-25

### Changed

- Embedded base prompt and `output-format` skill: the 20-row cap applies to every table in an answer, including extra or derived tables.

## [0.4.0] - 2026-11-25

### Removed

- **Breaking:** the `net8.0` target. All packages target `net10.0` only; LLaMASharp cannot load local models on .NET 8.

## [0.3.0] - 2026-11-25

### Added

- In-process multiple sequences (`models[].config.seqMax`): agents sharing one local model keep their own KV state and run in parallel.
- In-process MTP speculative decoding (`models[].config.mtp`), on by default for a model with an MTP head; output unchanged.
- Image and PDF attachments, the `view_image` tool, and images for the in-process model (`mmproj`) with incremental KV.
- API keys missing from the environment are read from the OS secret store (Keychain / libsecret / Credential Manager).
- `a2a` configuration, A2A rollout events and `AgentSessionBuilder.UseMcpConnection` (shared MCP servers); client / server in the unpackaged `Kudos.Agent.Sdk.A2A`.

### Changed

- The packages ship obfuscated (public API kept); hosts must not rely on internal names or anonymous-type JSON.
- Default Gemini model in the sample config and docs: `gemini-3.6-flash` (was `gemini-3.8-flash`).

### Fixed

- In-process responses use unique tool-call ids, so compaction can remove old tool-call pairs; the audit chain stays intact when several agents record at once.

## [0.2.0] - 2026-11-24

### Added

- Sub-agents: `AddSubAgent` / `agent_<name>` tools, `subAgents[]` config, `spawn_agent`, parallel sub-agents.
- `Kudos.Agent.Sdk.Workflows` package: concurrent (fan-out / fan-in) and sequential workflows over sessions; sample `samples/MultiAgentHost`.
- English SDK documentation under [docs/](docs/README.md); the proprietary EULA ships in every package.

### Changed

- **Breaking:** `CodexAgentConfig` renamed to `KudosAgentConfig`, config files `json/codex-agent*.json` to `json/kudos-agent*.json` (JSON schema unchanged).

## [0.1.0] - 2026-11-23

### Added

- First packages `Kudos.Agent.Sdk`, `.LlamaSharp`, `.Providers` (net8.0 + net10.0): `AgentSessionBuilder`, tool plug-in, approvals, typed events, cancellation, embedded prompts.
- Models: in-process LLaMASharp, Anthropic, OpenAI, Azure OpenAI, Amazon Bedrock, Google Gemini; MCP client; skills; sample `samples/MinimalHost`.
