# 3. License Key

[Manual](README.md) · Previous: [Installation](02-install.md) · Next: [Models](04-models.md)

Every conversation needs a License Key. Until one is installed, the pane's header says **No valid license**.

![The pane without a License Key](images/license-none.png)

1. **No valid license** — no key is installed for this Windows user. The gear (⚙) on the right opens the settings, where you install the key.

## Install the evaluation key

1. Download the evaluation key: [kudos-evaluation.license](https://github.com/akudo7/kudos-dotnet-agent-sdk/releases/download/autocad-agent-v1.0.0/kudos-evaluation.license) (from the [release page](https://github.com/akudo7/kudos-dotnet-agent-sdk/releases/tag/autocad-agent-v1.0.0) — a new key is posted there before the current one ends).
2. Open **⚙ → About this extension** and click **Install key…**, then choose the file.

![About this extension without a key](images/about-no-key.png)

1. Why no conversation can start yet.
2. **Install key…** — choose the key file you received. **Remove key** removes the installed one.

The key is checked, then kept in the Windows Credential Manager of your Windows user (`kudos-dotnet-agent/license`) — never in the add-in's folder. Kudos Agent for Revit and for Inventor read the same key: installing or removing it in one changes the others too.

## After installing

![About this extension with the evaluation key](images/about-evaluation.png)

1. The header shows the edition (**Pro** for the evaluation key) and the licensee.
2. **Valid through** — the key's last day and the days left.
3. **Edition** — what the key includes is listed under **Includes** (see [Editions](08-editions.md)).

The header shows the edition and the licensee. When the key is close to its last day, the header shows a warning (from 30 days before for a yearly key, in the last week for the 30-day evaluation key) — ask for a new key then.

> **Built with the SDK** — keys, editions (license levels), the last day and the number of concurrent sessions come from the SDK's licensing: the add-in only shows them and stores the key. See [Licensing](../../../LICENSING.md).
