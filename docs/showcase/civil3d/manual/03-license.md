# 3. License

[Manual](README.md) · Previous: [Installation](02-install.md) · Next: [Models](04-models.md)

Every conversation needs a license. Until one is installed, the pane's header says **No valid license**.

![The header of the pane without a license](images/license-none.png)

1. **No valid license** — no license is installed for this Windows user.
2. The gear opens the settings, where you install the license.

There are two kinds:

| | Evaluation license | Commercial license |
|---|---|---|
| How long | 14 days from the day it is issued | one year |
| Edition | every feature (Unlimited — see [Editions](08-editions.md)) | Basic, Pro or Unlimited, as bought — several on one PC if you like |
| Products | Kudos Agent for Revit, Inventor, AutoCAD and Civil 3D | the products they were bought for |
| Conversations at the same time | one | one per license bought ([Conversations at the same time](08-editions.md#conversations-at-the-same-time)) |
| Where it works | the PC whose registration code you sent | the PC it was bought for, and the PCs that one [lends to](#licenses-for-several-pcs) |

## The registration code

Both kinds are issued for one PC, which the PC's **registration code** names. For an evaluation you send the code by e-mail; when you buy, **Buy a license…** passes it to the payment page.

![About this extension without a license](images/about-no-key.png)

1. The **About this extension** tab (⚙ → **About this extension**).
2. **Evaluation** — the registration code of this PC. **Request by e-mail** opens a message that asks for the evaluation license; **Copy code** copies the code.
3. **Buy a license…** — opens the payment page in your browser.

**Install key…** and **Remove key** are further down the tab: the first installs the license file you received, the second removes the installed one.

The code is made with the PC's TPM (the security chip of the PC) for your Windows user. A PC without a usable TPM shows "This PC has no usable TPM, so it cannot be registered for an evaluation" and an address to write to instead of the code.

## Evaluate for 14 days

1. Open ⚙ → **About this extension** and click **Request by e-mail**. A message with this PC's registration code opens in your mail program.
2. Send it without changing it. The evaluation license comes back to the address you sent it from, as an attached file. If it does not arrive, look in your spam folder.
3. Save the file, click **Install key…** and choose it.

Without a mail program on this PC, click **Copy code** and send the code from any mailbox to the address shown under the code, with the subject shown there.

A PC and an e-mail address can have one evaluation. If you lose the file, send the same message again from the same address: you get the same license. The evaluation license is kept in the Windows Credential Manager of your Windows user (`kudos-dotnet-agent/license-evaluation`) — never in the add-in's folder.

## Buy a license

Prices for one license for one year, in US dollars. This is the total you pay; we do not add Japanese consumption tax:

| Edition | Price |
|---|---|
| Basic | $250 |
| Pro | $350 |
| Unlimited | $450 |

A license is for one product and one edition ([Editions](08-editions.md) lists what each edition includes). One order is for one product and can hold several editions, for example one Civil 3D Basic and two Civil 3D Pro. The number of licenses is how many conversations can run at the same time in that product and edition ([Conversations at the same time](08-editions.md#conversations-at-the-same-time)).

You can cancel an order and get a full refund until the license is sent to you; after that there are no refunds. The terms of sale: [Commerce disclosure (特定商取引法に基づく表記)](../../common/COMMERCE-DISCLOSURE.md). Questions before you buy? Write to us ([Contact](README.md#contact)).

### First choose the PC that keeps the licenses

Licenses are bound to the PC you buy them for, so decide this first:

| Who works with the agent | Buy for |
|---|---|
| You, on one PC | that PC |
| Several people, and a PC with Revit, Inventor, AutoCAD or Civil 3D can stay on | that PC. It then lends the licenses to the others: [Share with other PCs](#share-with-other-pcs) |
| Several people, with a server PC that has none of these products | the server PC: [A dedicated server PC](#a-dedicated-server-pc) |

### Order

1. On the PC that keeps the licenses, open ⚙ → **About this extension** and click **Buy a license…**. The payment page (Stripe) opens in your browser. Its address carries the registration code of this PC, so you do not copy the code yourself. If someone else pays, send them the address of the page that opened.
2. On the payment page, choose the add-in, enter the licensee (the company or person the licenses are for) and, if the license should start later, the [start date](#choose-the-start-date). Add each edition you need, and set its quantity. One order is for one add-in: for licenses of two add-ins, order once for each.

   ![The payment page before anything is added: the editions on the left, the licensee and the start date on the right](../../revit/manual/images/payment-page.png)

   - 1: an edition of an add-in. "Add" puts it in the order, where you set its quantity; the arrows and "View all" show the others.
   - 2: the licensee.
   - 3: the start date. Leave it empty to start on the day you pay.
   - 4: completes the order.

3. Pay by credit card (Visa or Mastercard; JCB, Diners Club and Discover are not accepted).
4. The license file (`kudos-agent.license`) comes by e-mail to the address you entered on the page: soon after the payment when the license starts that day, otherwise the day before the start date. If it does not arrive, look in your spam folder, then write to us ([Contact](README.md#contact)).
5. On the PC you bought for, click **Install key…** and choose the file.

   ![Install key… in About this extension](../../revit/manual/images/install-key.png)

If no license can be made for an order — the page was opened without the registration code, say, or the start date is not a date — your card is not charged, and an e-mail tells you why. Your bank may show the amount as pending for a few days.

The add-in keeps the license in `%LOCALAPPDATA%\Kudos\LicenseServer` and starts **Kudos Agent's license server** on this PC, which lends your licenses to the products you open. You do not start or stop it: it runs as your Windows user without a window or administrator rights, answers only on this PC, and stops about 3 minutes after you close the last product. **About this extension** then shows **From** "the license server on this PC". With a commercial license installed, the evaluation section and the advertisement no longer show.

### Choose the start date

A license lasts one year from its start date: one that starts on January 1 ends on December 31. On the payment page, write the start date as eight digits — year, month, day: `20270115` is January 15, 2027. It is a date in UTC, like the last day, and at most one year ahead. Leave it empty to start on the day you pay; a date in the past counts as that day too.

| When you | Choose as the start date |
|---|---|
| start now | leave it empty |
| buy during an evaluation | the day after the evaluation's last day — you keep the rest of the evaluation |
| renew | the day after the last day of the license you renew |
| add licenses to a PC that has some | leave it empty: the new licenses get their own full year, and the ones you have keep their last day |

**About this extension** shows the last day of every license under **Licenses**.

### Add licenses or renew

Nothing renews by itself. To add licenses or to renew, click **Buy a license…** on the same PC again. The file you then receive holds every license of that PC that is still valid, the new ones and the earlier ones, each with its own number and last day. Install it with **Install key…**: it replaces the file before.

![The licenses of this PC, each with its last day](../../autocad/manual/images/about-licenses.png)

1. Every license of this PC, with its last day.
2. Which edition a conversation uses ([Several editions on one PC](08-editions.md#several-editions-on-one-pc)).

Keep only the newest file. Once a newer file is installed, the PC refuses the earlier ones: "This license file was replaced by a newer one. Install the newest file you received."

### Move to another PC

The license file works only on the PC it was bought for. To move to another PC, write to us ([Contact](README.md#contact)) with the new PC's registration code (**Copy code** in its **About this extension**).

## Licenses for several PCs

One PC can lend the licenses bought for it to other PCs. The number you bought is shared by all of them: a PC borrows a license when someone asks the first question in Civil 3D, and gives it back when that Civil 3D is closed. The PC that lends must be on, and the other PCs must reach it on your network (TCP port 47800).

| The PC that lends | How |
|---|---|
| has Revit, Inventor, AutoCAD or Civil 3D with Kudos Agent | **Share with other PCs…** in the add-in |
| has none of them (a server) | a script sets up the license server |

### Share with other PCs

On the PC the licenses were bought for:

1. Install the license file (**Install key…**), if you have not yet.
2. In ⚙ → **About this extension**, under **Sharing the licenses of this PC**, click **Share with other PCs…**. Windows asks for an administrator's permission once.
3. The tab then shows the name of this PC. Enter it on the other PCs ([On the other PCs](#on-the-other-pcs)).

![Sharing the licenses of this PC](../../revit/manual/images/about-sharing.png)

1. The name to enter on the other PCs.
2. **Stop sharing** ends it.

The licenses keep working on this PC too, and **Install key…** and **Remove key** work as before — **Remove key** takes the licenses from the other PCs as well. The license server now runs as a Windows service: it starts with Windows, lends also while nobody is signed in, and takes connections on domain and private networks only. If Windows treats this PC's network as public, the tab says so: set the network to Private in Windows Settings → Network & internet.

**Set up again** appears when the service does not answer or is older than the add-in, for example after an update: click it. **Stop sharing** removes the service, its program and the firewall rule; the licenses then work on this PC only. Click it before you remove the add-in from this PC.

### A dedicated server PC

Use this for a PC without Revit, Inventor, AutoCAD and Civil 3D. On that PC, as an administrator:

1. Extract the zip. Only its `LicenseServer` folder is needed: `<extracted folder>\KudosAgentCivil3D.bundle\Contents\LicenseServer`. The PC needs the .NET 10 Runtime (x64) from Microsoft; the script says so when it is missing.
2. Open PowerShell as administrator and run the script in that folder:
   `powershell -ExecutionPolicy Bypass -File "<extracted folder>\KudosAgentCivil3D.bundle\Contents\LicenseServer\Install-LicenseServer.ps1"`
   It installs the server in `C:\Program Files\Kudos\LicenseServer`, makes the PC's key in its TPM, registers the service (it starts with Windows), opens TCP port 47800 for domain and private networks, and shows the address of the payment page for this PC.

   ![What the script shows on the server PC](../../revit/manual/images/server-install.png)

   1. The address of the payment page for this PC. It carries the PC's registration code: `<code>` in the picture.

3. Open that address in a browser, on any PC, and buy the licenses as in [Order](#order).
4. Run the script again with the file you receive: add `-License "<the file>"`. It lists the licenses and shows the name the other PCs enter. A file that is refused (for example one issued for another PC) installs nothing: the script says why and leaves the PC as it was.

   ![What the script shows with the license file](../../revit/manual/images/server-licenses.png)

   1. The licenses of this server: how many of each edition, and their last day.
   2. What the other PCs enter as their license server.

To add licenses — another product, more of the same, or a renewal — run the script without `-License` to see the address again and buy (one order per product: for two products, order twice). Then run it with `-License` and the newest file you received: it holds every license of this PC that is still valid, the earlier ones too, and replaces the file before. You never install two files side by side, and a file older than the installed one is refused.

The server's log is `C:\ProgramData\Kudos\LicenseServer\server.log`. To remove the server, run `Uninstall-LicenseServer.ps1` from the same folder as an administrator (`-RemoveData` also deletes the license file and the server's records).

### On the other PCs

In ⚙ → **About this extension** → **License server**, type the name of the PC that lends (`server01`, or `server01:47800`) and click **Apply**. The name is kept for your Windows user and used by Kudos Agent for Revit, Inventor, AutoCAD and Civil 3D alike; **From** then shows "your organization's license server (server01)". An administrator can set it for every user of a PC instead, in `%ProgramData%\Kudos\license-server.json` — a text file with `{"address": "server01"}`; a value typed in the field replaces it for that user. Clear the field and click **Apply** to stop using that PC's licenses.

![The name of the PC that lends, typed under License server](../../revit/manual/images/license-server.png)

1. The name of the PC that lends the licenses.
2. **Apply** keeps it.

A PC that uses the licenses of another PC takes no license file: **Install key…** there says the license is installed on that PC.

## After installing

![About this extension with a license](images/about-evaluation.png)

1. The header shows the edition and the licensee.
2. **Valid through** — the license's last day and the days left.
3. **Edition** — what the license includes is listed under **Includes** (see [Editions](08-editions.md)).

With a commercial license, **Licenses** lists every license of this PC for Civil 3D — see [Several editions on one PC](08-editions.md#several-editions-on-one-pc).

## The last day

**Valid through** shows the last day as a date in UTC. The days left go down at 00:00 UTC — 09:00 in Japan — and the license ends at the end of its last day in UTC: a license valid through December 14 can be used until December 15, 09:00 in Japan.

When the license is close to its last day, the header shows a warning — from 30 days before for a commercial license, in the last 7 days for an evaluation license. When a commercial license's last day has passed, **About this extension** asks you to renew it; buy again ([Add licenses or renew](#add-licenses-or-renew)) and install the new license file with **Install key…**.

A License Key from an earlier version of the add-in keeps working until its last day.

> **Built with the SDK** — licenses, editions (license levels), the last day, the registration code's machine binding and the license server's leases come from the SDK's licensing: the add-in shows them, stores the license and runs the server. See [Licensing](../../../LICENSING.md).
