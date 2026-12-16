# License Keys

Every session the SDK creates needs a valid **License Key** — an Evaluation key (30 days) or a commercial key from the Licensor (see [../LICENSE](../LICENSE)). Without one, `AgentSessionBuilder.BuildAsync` (and `CodingAgentSession.CreateAsync`) throws `LicenseException` and creates nothing: no session directory, no model call, no MCP server.

The check is offline. A License Key is a one-line JSON document signed by the Licensor (ECDSA P-256); the SDK verifies the signature with the public key built into the package. Nothing is sent anywhere — unless the application chooses a [license server](#license-server), which then counts the seats.

## Contents

1. [What a Key Contains](#what-a-key-contains)
2. [Installing a Key](#installing-a-key)
3. [Levels](#levels)
4. [Concurrent Sessions](#concurrent-sessions)
5. [License Server](#license-server)
6. [Product and PC](#product-and-pc)
7. [Errors](#errors)
8. [Integrity Check](#integrity-check)

---

## What a Key Contains

```json
{"exp":"2027-11-25","iat":1795674871,"iss":"kudos-ai","jti":"…","level":"professional","maxConcurrent":5,"product":"…","sig":"…","sub":"Example Corp"}
```

| Field | Meaning |
|---|---|
| `sub` | The licensee |
| `exp` | The last day the key works (UTC date) |
| `level` | What it allows — see [Levels](#levels) |
| `maxConcurrent` | How many sessions may be open at the same time for one OS user (`0` = no limit) |
| `product` | Optional: the product it was issued for |
| `products` | Optional: more products it was issued for (an array of names). The application checks `product` and `products` only when it names its own product — see [Product and PC](#product-and-pc) |
| `evaluation` | Optional: `true` for a key the Licensor issued for evaluation (`KudosLicense.IsEvaluation`) |
| `machine` | Optional: the PC the key is bound to — see [Product and PC](#product-and-pc) |
| `jti`, `iat`, `iss` | Key id, issue time, issuer |
| `sig` | The signature over every other field. Changing any field — even whitespace inside a value — makes the key invalid |

A key is valid for at most one year from the day it is issued; ask for a renewed key before its `exp` date.

Keep the key on one line. Reformatting (indentation, key order) is accepted; changing a value is not.

---

## Installing a Key

The SDK looks in this order and uses the **first key that verifies** (an expired key in the store does not hide a valid one baked into the application):

1. **The OS secret store** — service `kudos-dotnet-agent`, key `license` (macOS Keychain, Linux libsecret, Windows Credential Manager target `kudos-dotnet-agent/license`). This is the key of the machine's user — for example a seat license on an end-user machine.
2. **`AgentSessionBuilder.UseLicense(text)`** — a key for one builder.
3. **`KudosLicensing.UseLicense(text)`** — a key for every session in the process. `KudosLicensing.UseLicense(assembly)` reads it from an embedded resource of a given assembly (a plug-in's own assembly — the entry assembly of a plug-in host is the host application's).
4. **An embedded resource named `kudos-agent.license`** in the application's entry assembly.

Store a key in the OS secret store with the CLI host (the key is verified before it is stored; paste it on stdin):

```bash
Host.Cli license set < my.license
Host.Cli license status      # the key sessions would use, and where it was found
Host.Cli license remove
```

or with the OS tools on macOS (`security add-generic-password -a kudos-dotnet-agent -s license -w …`) and Linux (`secret-tool store … service kudos-dotnet-agent key license`). On Windows use `Host.Cli license set` or your application's own way of installing a key (`KudosLicensing.Parse(text)`, then `SecretStores.Default.Set(KudosLicensing.SecretStoreKey, text)`): `cmdkey` cannot store a key — it is one line of JSON with quotes and spaces, which `cmdkey /pass:` does not keep. The Windows Credential Manager is written from the user's own desktop session; an SSH session cannot write it. `Host.Cli` also takes a key for one run from the environment variable `KUDOS_LICENSE`.

Bake a key into an application:

```csharp
using Kudos.Agent.Licensing;

KudosLicensing.UseLicense(File.ReadAllText("kudos-agent.license"));   // throws LicenseException if invalid or expired
// or per builder:
var session = await new AgentSessionBuilder().UseLicense(licenseText) /* … */ .BuildAsync();
```

```xml
<!-- or as an embedded resource of the application (entry assembly) -->
<ItemGroup>
  <EmbeddedResource Include="kudos-agent.license" LogicalName="kudos-agent.license" />
</ItemGroup>
```

Check a key without using it: `KudosLicensing.Parse(text)` returns a `KudosLicense` (`Subject`, `Expires`, `Level`, `MaxConcurrent`, …) or throws. `KudosLicensing.Resolve()` returns the key sessions would use now (its `Source` says where it was found).

---

## Levels

Each level includes the one before it.

| Level | Sessions (default `maxConcurrent`) | Allows |
|---|---|---|
| `development` | 1 | The in-process model (`LlamaCpp`) and OpenAI-compatible servers (`OpenAICompatible`) — on this machine, the local network or a hosted service — the built-in tools and skills, MCP servers, and image / PDF input (attachments and the `view_image` tool) |
| `professional` | 5 | + the model vendors' APIs (`Anthropic`, `OpenAI`, `AzureOpenAI`, `Bedrock`, `Gemini`) |
| `enterprise` | 20 | + A2A (the `a2a_<name>` tools and the A2A server). **Evaluation keys are this level** (30 days, 1 session) |
| `unlimited` | no limit | everything |

A model needs `professional` when `models[0]` is a vendor type (anything but `LlamaCpp` and `OpenAICompatible`), or when a client passed to `UseChatClient` reports a non-loopback endpoint through `ChatClientMetadata` (such a client does not say what it is) and `models[0]` is not `OpenAICompatible` — a host that builds the client for its configured OpenAI-compatible server itself stays at `development`. `ChatClientFactory.IsRemote` — whether prompts leave the machine, for the notice to the user — is a separate question: an OpenAI-compatible server on another machine is remote there but needs no more than `development`. A sub-agent with its own model is checked the same way.

---

## Concurrent Sessions

A key with `maxConcurrent` > 0 allows that many open sessions at the same time for one OS user, across every process. Each session takes a seat when it is created and gives it back when it is disposed (`await using`) — or when its process ends. Sub-agents run in their parent's seat. When every seat is taken, `BuildAsync` throws `LicenseException` with `Failure = ConcurrencyLimit`; it does not wait. On Windows a seat is a named mutex in the user's logon session (`Local\kudos-agent-license-…`): nothing is written to the file system, and the OS releases it when the process ends. On macOS and Linux seats are lock files under the user's local application data (`Environment.SpecialFolder.LocalApplicationData`, `kudos-agent/licenses/`) — not under the temporary folder, which a host may give each of its processes on its own.

A host whose process is one user's work — an add-in inside a desktop application, for example — can count one seat per process instead: call `KudosLicensing.UseSeatScope(LicenseSeatScope.Process)` before building sessions. The first session of the process takes a seat, every other session of the process runs in it however many are open, and the seat is free again when the last of them is disposed. `LicenseSeatScope.Session` — one seat per session — is the default.

---

## License Server

An application can have its seats counted by a license server instead of on the PC — one server lends N seats to the PCs that reach it. Call `KudosLicensing.UseLicenseServer` once at start-up, before building sessions:

```csharp
KudosLicensing.UseLicenseServer(new LicenseServerOptions(new Uri("http://<server>:<port>/"))
{
    ClientKey = clientKey,                 // optional: the ECDsa P-256 key that proves who this client is
    Timeout = TimeSpan.FromSeconds(10),    // optional: per request
});
```

- **The license** comes from the server (`GET v1/license`). It is a license file signed by the Licensor with the server-license key built into the package, and names the number of seats, the level, the products, the expiry date and the public key of the server. A build without that key accepts no license from a server. `KudosLicense.Server` is the server's address; `Source` names it.
- **A seat** is a lease the server signs with its key: for this license, this product and this client, for a few minutes. The SDK renews it while the session is open and gives it back when the session is disposed. Every request is answered to a fresh challenge from the server and signed with the client key, so a client cannot renew or give back another client's seat. Without `ClientKey` the process makes a key of its own — each process is then a client of its own.
- **When the server cannot be reached**, a session keeps its seat until the lease runs out; after that its next turn fails with `ServerUnavailable`, and works again once the seat could be renewed. If the server cannot be reached when the license is resolved, the SDK falls back to the keys on the search path ([Installing a Key](#installing-a-key)).
- Seats are counted by the server, one per seat it lent: two processes on one PC take two seats, unless the application chose `LicenseSeatScope.Process` — then the sessions of one process share one seat. A server license is not bound to a PC (`UseMachineCheck(..., requireBinding: true)` does not apply to it); `UseProduct` does.
- The protocol is HTTP with JSON (`v1/license`, `v1/challenge`, `v1/lease`, `v1/release`). The server itself is not part of the SDK.

---

## Product and PC

By default any valid key works, whatever product it names, and a key works on any PC. An application can accept less, once at start-up, before `KudosLicensing.UseLicense` and before building sessions:

```csharp
KudosLicensing.UseProduct("my-product");          // only keys whose product / products include it (ignoring case)
KudosLicensing.UseMachineCheck(
    machine => machine == ThisPcId(),               // confirms the key's machine value on this PC
    requireBinding: true);                          // optional: refuse keys that are not bound to a PC
```

- With `UseProduct`, a key for another product — or one that names no product — fails with `ProductNotLicensed`.
- A key with `machine` works only where the application's check returns true (`MachineMismatch` otherwise — also when the application set no check, or the check throws). What the value is and how to confirm it is the application's choice: for example the hash of a key that only this PC holds.
- `KudosLicensing.Parse` and `UseLicense` apply the same checks, so an application can test a key before it stores it.

---

## Errors

`LicenseException.Failure` says why:

| `Failure` | Cause | Fix |
|---|---|---|
| `Missing` | No key on any path | Install a key (above) |
| `Malformed` | Not a License Key (not JSON, a field missing or of the wrong type) | Copy the whole key, on one line |
| `InvalidSignature` | The key was changed, or was not issued for this build of the SDK | Use the key exactly as issued |
| `Expired` | Past its `exp` date | Get a renewed key |
| `FeatureNotLicensed` | The session uses a feature outside the key's level (the message names it) | A higher level, or a local model / no MCP |
| `ConcurrencyLimit` | `maxConcurrent` sessions are already open — or the license server has lent all its seats | Dispose a session first |
| `ServerUnavailable` | The license server cannot be reached, refused the request, or the session's seat ran out and could not be renewed | Check the server and the network; the next turn tries again |
| `ProductNotLicensed` | The application accepts only keys for its product, and this key is for another one or names none | A key issued for this product |
| `MachineMismatch` | The key is bound to another PC, the application could not confirm the PC, or it accepts only bound keys | The key issued for this PC |
| `Revoked` | The Licensor withdrew this key; this version of the SDK refuses it | Get a new key |
| `IntegrityFailure` | An SDK assembly differs from the one that was released | Restore the package files (see below) |

When several keys were found and none worked, the message lists each source with its reason.

---

## Integrity Check

The released packages record the SHA-256 of each `Kudos.Agent.Sdk*.dll`, signed by the Licensor. Before a session is created, the SDK compares the loaded SDK assemblies with that record and refuses to run (`IntegrityFailure`) when one has been modified. The assemblies must be loaded from files: **single-file publishing is not supported** (there is no file to compare). The check is meant to detect tampering; it does not stop someone who also rewrites the check itself — modifying the SDK or circumventing the license check is not permitted by the LICENSE.

---

## See Also

- [SECRETS.md](SECRETS.md) — the OS secret store that holds the key
- [QUICK-START.md](QUICK-START.md) — installing a key with the packages
- [API.md](API.md#kudosagentlicensing) — the `Kudos.Agent.Licensing` types
- [TROUBLESHOOTING.md](TROUBLESHOOTING.md#license-keys) — license errors
