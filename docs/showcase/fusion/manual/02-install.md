# 2. Installation

[Manual](README.md) · Previous: [Overview](01-overview.md) · Next: [License](03-license.md)

**Coming soon:** the Fusion add-in is not available for download yet. This chapter describes the first start after installing.

## Requirements

- Windows 10 or 11 (64-bit) with Autodesk Fusion. The add-in is for Fusion on Windows only for now; a version for the Mac is under consideration.
- A TPM (the PC's security chip) for the evaluation license's registration code ([License](03-license.md#the-registration-code)).
- A model: a llama.cpp server ([how to install one](04-models.md#installing-llamacpp-on-windows)) or a vendor's service (Claude, OpenAI, Gemini) ([Models](04-models.md)).

## First start

1. Start Fusion. The add-in starts with Fusion; it only adds its command, so Fusion starts as fast as before.
2. Open a design, and click **Kudos Agent** in the **ADD-INS** menu of the **UTILITIES** tab. The palette opens on the right edge of the window, and the add-in starts its agent process in the background (no window).

   ![The ADD-INS menu with the Kudos Agent command](images/ribbon-addins.png)

3. In the evaluation version the pane first shows an advertisement: close it after 5 seconds.

Fusion removes palettes when you move between the Home screen and a design; the add-in opens the pane again by itself, and the conversation goes on.

Without a license the pane says **No valid license** — continue with [License](03-license.md).

## The add-in's files

The add-in keeps your settings, conversations and logs in `%LocalAppData%\Kudos\FusionAgent` — type that path in File Explorer's address bar. `addin.log` is the log of the add-in inside Fusion, `host.log` the log of its agent process.

> **Built with the SDK** — the add-in is a Fusion add-in in Python that starts a .NET process with the SDK inside and connects the HTML pane to it over this computer only (`127.0.0.1`, with a token). The SDK packages ship inside it as DLLs; nothing is installed system-wide.
