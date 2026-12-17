# 3. License

[Manual](README.md) · Previous: [Installation](02-install.md) · Next: [Models](04-models.md)

Every conversation needs a license. Until one is installed, the pane's header says **No valid license**.

![The pane without a license](images/license-none.png)

1. **No valid license** — no license is installed for this Windows user.
2. The gear opens the settings, where you install the license.

There are two kinds:

| | Evaluation license | Commercial license |
|---|---|---|
| How long | 14 days from the day it is issued | one year |
| Edition | every feature (Unlimited — see [Editions](08-editions.md)) | Basic, Pro or Unlimited, as bought |
| Products | Kudos Agent for Revit, Inventor and AutoCAD | the product it was bought for |
| Conversations at the same time | one | one per license bought ([Conversations at the same time](08-editions.md#conversations-at-the-same-time)) |
| Where it works | the PC whose registration code you sent | the PC whose registration code you sent |

## The registration code

Both kinds are issued for one PC: you send the PC's **registration code**, and the license you receive works only on that PC.

![About this extension without a license](images/about-no-key.png)

1. The **About this extension** tab (⚙ → **About this extension**).
2. **Evaluation** — the registration code of this PC. **Request by e-mail** opens a message that asks for the evaluation license; **Copy code** copies the code.
3. **Install key…** — choose the license file you received. **Remove key** removes the installed one.

The code is made with the PC's TPM (the security chip of the PC) for your Windows user. A PC without a usable TPM shows "This PC has no usable TPM, so it cannot be registered for an evaluation" and an address to write to instead of the code.

## Evaluate for 14 days

1. Open ⚙ → **About this extension** and click **Request by e-mail**. A message with this PC's registration code opens in your mail program.
2. Send it without changing it. The evaluation license comes back to the address you sent it from, as an attached file. If it does not arrive, look in your spam folder.
3. Save the file, click **Install key…** and choose it.

Without a mail program on this PC, click **Copy code** and send the code from any mailbox to the address shown under the code, with the subject shown there.

A PC and an e-mail address can have one evaluation. If you lose the file, send the same message again from the same address: you get the same license. The evaluation license is kept in the Windows Credential Manager of your Windows user (`kudos-dotnet-agent/license-evaluation`) — never in the add-in's folder.

## Buy a license

Prices for one license for one year, in US dollars. This is the total we invoice; we do not add Japanese consumption tax:

| Edition | Price |
|---|---|
| Basic | $250 |
| Pro | $350 |
| Unlimited | $450 |

You can cancel an order and get a full refund until the license is sent to you; after that there are no refunds. The terms of sale: [Commerce disclosure (特定商取引法に基づく表記)](../../common/COMMERCE-DISCLOSURE.md).

A license is for one product: Kudos Agent for Revit, for Inventor or for AutoCAD. Buy a license for each product you want to use. The licenses of one PC come in one file, so all products on that PC have the same edition, start date and last day. [Editions](08-editions.md) lists what each edition includes. For licenses that a server lends to several people ([A license for your organization](#a-license-for-your-organization)), ask us for the price.

1. Copy the registration code of the PC you will work on (⚙ → **About this extension** → **Copy code**).
2. Write to us ([Contact](README.md#contact)) with the code, the product or products, the edition, the number of licenses and the [start date](#choose-the-start-date). You receive an invoice in US dollars from Stripe; after you pay it, the license file is sent to you by e-mail on the start date or the day before.
3. Click **Install key…** and choose the file.

The add-in keeps the license in `%LOCALAPPDATA%\Kudos\LicenseServer` and starts **Kudos Agent's license server** on this PC, which lends your licenses to the products you open. You do not start or stop it: it runs as your Windows user without a window or administrator rights, answers only on this PC, and stops about 3 minutes after you close the last product. **About this extension** then shows **From** "the license server on this PC". With a commercial license installed, the evaluation section and the advertisement no longer show.

### Choose the start date

A license lasts one year from the start date you choose: one that starts on January 1 ends on December 31. An order covers every product you use on that PC, each for the full year.

The start date is a date in UTC, like the last day, and cannot be in the past. In the Americas the UTC date is already tomorrow's in the evening (from 4 p.m. in Los Angeles and 7 p.m. in New York, one hour later in summer): to start at once, choose tomorrow's date then. If your payment arrives after the start date, the license starts on the day (UTC) we receive the payment.

| When you | Choose as the start date |
|---|---|
| buy during an evaluation | the day after the evaluation's last day — you keep the rest of the evaluation |
| renew | the day after the last day of your license |
| add a product to a PC that has a license | the day after the last day of your license — you lose nothing, and the new product works from that day. To use it sooner, choose an earlier date: the new year starts then for all products, and the time left on your current license is not credited |

**About this extension** shows the last day of the license in use (**Valid through**).

The license file works only on the PC whose code you sent. To move to another PC, write to us ([Contact](README.md#contact)) with the new PC's registration code.

## A license for your organization

When several people work with Kudos Agent, one PC of your organization can lend the licenses to everyone's PCs. **Kudos Agent's license server** runs on that PC as a Windows service; each PC asks it for a license when someone asks the first question in Inventor, and gives it back when that Inventor is closed. The server PC does not need Inventor.

On the server PC, as an administrator:

1. Extract the zip on that PC. The PC needs the .NET 10 Runtime — a PC with Revit, Inventor or AutoCAD 2027 has it; otherwise install .NET Runtime 10 from Microsoft.
2. Open PowerShell as administrator and run the script in the extracted folder:
   `powershell -ExecutionPolicy Bypass -File "<extracted folder>\KudosAgentInventor.bundle\Contents\Kudos.Inventor.Addin\LicenseServer\Install-LicenseServer.ps1"`
   It installs the server in `C:\Program Files\Kudos\LicenseServer`, makes the PC's key in its TPM, registers the service (it starts with Windows), opens TCP port 47800 for domain and private networks, and shows this PC's **registration code**.
3. Write to us ([Contact](README.md#contact)) with that registration code and the [start date](#choose-the-start-date) to buy the licenses. The number of licenses is how many Inventor windows can work with the agent at the same time, on all PCs together.
4. Run the script again with the file you receive: add `-License "<the file>"`. It shows the licenses and the address the other PCs use — the PC's name with port 47800. A file that is refused (for example one issued for another PC) installs nothing: the script says why and leaves the PC as it was.

On each PC that works with Kudos Agent: ⚙ → **About this extension** → **License server** — type the server PC's name (`server01`, or `server01:47800`) and click **Apply**. The address is kept for your Windows user and used by Kudos Agent for Revit, Inventor and AutoCAD alike; **From** then shows "your organization's license server (server01)". An administrator can set it for every user of a PC instead, in `%ProgramData%\Kudos\license-server.json` — a text file with `{"address": "server01"}`; a value typed in the field replaces it for that user. Clear the field and click **Apply** to stop using the server.

A PC that uses your organization's license server takes no license file: **Install key…** there says the license is installed on the server PC.

The server's log is `C:\ProgramData\Kudos\LicenseServer\server.log` on the server PC. To remove the server, run `Uninstall-LicenseServer.ps1` from the same folder as an administrator (`-RemoveData` also deletes the license file and the server's records).

## After installing

![About this extension with a license](images/about-evaluation.png)

1. The header shows the edition and the licensee.
2. **Valid through** — the license's last day and the days left.
3. **Edition** — what the license includes is listed under **Includes** (see [Editions](08-editions.md)).

## The last day

**Valid through** shows the last day as a date in UTC. The days left go down at 00:00 UTC — 09:00 in Japan — and the license ends at the end of its last day in UTC: a license valid through December 14 can be used until December 15, 09:00 in Japan.

When the license is close to its last day, the header shows a warning — from 30 days before for a commercial license, in the last 7 days for an evaluation license. When a commercial license's last day has passed, **About this extension** asks you to renew it; install the new license file with **Install key…**.

A License Key from an earlier version of the add-in keeps working until its last day.

> **Built with the SDK** — licenses, editions (license levels), the last day, the registration code's machine binding and the license server's leases come from the SDK's licensing: the add-in shows them, stores the license and runs the server. See [Licensing](../../../LICENSING.md).
