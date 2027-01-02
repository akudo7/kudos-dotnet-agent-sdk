# 3. License

[Manual](README.md) · Previous: [Installation](02-install.md) · Next: [Models](04-models.md)

Every conversation needs a license. Until one is installed, the pane's header says **No valid license**, and the gear (⚙) opens the settings, where you install the license.

![The header of the pane without a license](images/license-none.png)

There are two kinds:

| | Evaluation license | Commercial license |
|---|---|---|
| How long | 14 days from the day it is issued | one year |
| Edition | every feature (Unlimited — see [Editions](08-editions.md)) | Basic, Pro or Unlimited, as bought |
| Products | Kudos Agent for Revit, Inventor, AutoCAD, Civil 3D, Fusion and Navisworks | the products they were bought for |
| Conversations at the same time | one | one per license bought |
| Where it works | the PC whose registration code you sent | the PC it was bought for |

**Coming soon:** commercial licenses for Navisworks are not on sale yet. Until then, use the evaluation license.

## The registration code

Licenses are issued for one PC, which the PC's **registration code** names. For an evaluation you send the code by e-mail.

![About this extension without a license](images/about-no-key.png)

1. The **About this extension** tab (⚙ → **About this extension**).
2. **Evaluation** — the registration code of this PC. **Request by e-mail** opens a message that asks for the evaluation license; **Copy code** copies the code.
3. **Buy a license…** — opens the payment page in your browser.

**Install key…** and **Remove key** are further down the tab: the first installs the license file you received, the second removes the installed one (it asks first).

The code is made with the PC's TPM (the security chip of the PC) for your Windows user. A PC without a usable TPM shows "This PC has no usable TPM, so it cannot be registered for an evaluation" and an address to write to instead of the code.

## Evaluate for 14 days

1. Open ⚙ → **About this extension** and click **Request by e-mail**. A message with this PC's registration code opens in your mail program.
2. Send it without changing it. The evaluation license comes back to the address you sent it from, as an attached file. If it does not arrive, look in your spam folder.
3. Save the file, click **Install key…** and choose it in the dialog that opens (**Install a License Key**).

Without a mail program on this PC, click **Copy code** and send the code from any mailbox to the address shown under the code, with the subject shown there.

A PC and an e-mail address can have one evaluation. If you lose the file, send the same message again from the same address: you get the same license. The evaluation license is kept in the Windows Credential Manager of your Windows user (`kudos-dotnet-agent/license-evaluation`) — never in the add-in's folder. An evaluation license you already have for another Kudos Agent product works in Navisworks too, if it was issued after Navisworks became one of its products; an older one says "This License Key is not for Navisworks." — request it again.

## Buy a license

**Buy a license…** opens the payment page (Stripe) for this PC. Navisworks is not one of the add-ins on that page yet; prices, editions and the terms of sale are the same as for the other Kudos Agent products — [Commerce disclosure (特定商取引法に基づく表記)](../../common/COMMERCE-DISCLOSURE.md). Questions before you buy? Write to us ([Contact](README.md#contact)).

## After installing

![About this extension with an evaluation license](images/about-evaluation.png)

1. The header shows the edition and the licensee.
2. **Valid through** — the license's last day and the days left.
3. **Edition** — what the license includes is listed under **Includes** (see [Editions](08-editions.md)).
4. **From** — where the license is kept: "the Windows Credential Manager (kudos-dotnet-agent/license-evaluation)" for an evaluation license.

## The last day

**Valid through** shows the last day as a date in UTC. The days left go down at 00:00 UTC — 09:00 in Japan — and the license ends at the end of its last day in UTC: a license valid through December 14 can be used until December 15, 09:00 in Japan.

When the license is close to its last day, the header shows a warning — in the last 7 days for an evaluation license, from 30 days before for a commercial license.

> **Built with the SDK** — licenses, editions (license levels), the last day and the registration code's machine binding come from the SDK's licensing: the add-in shows them and stores the license. See [Licensing](../../../LICENSING.md).
