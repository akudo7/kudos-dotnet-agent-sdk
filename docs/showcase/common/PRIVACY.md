# Kudos Agent — Privacy Policy

**Effective date:** December 30, 2026

This policy covers the Kudos Agent add-ins for Autodesk® Revit®, Autodesk® Inventor®,
Autodesk® AutoCAD®, Autodesk® Civil 3D®, Autodesk® Fusion®, Autodesk® Navisworks® and
Autodesk® 3ds Max® ("the add-in") and the licensing and purchases that go with them. The add-in is published by
Akira Kudo ("we"). Contact: akirakudo911@gmail.com.

## 1. In short

- The add-in collects no telemetry, no usage analytics and no crash reports, and it does not
  check for updates in the background.
- Your drawings, models and conversations leave your PC only to the AI model services and
  servers that you configure yourself.
- For licensing we receive your e-mail address and an identifier of your PC
  (section 4). Payments are processed by Stripe; we never see your card details.
- If you get the add-in from the Autodesk Marketplace, Autodesk may give us your name and
  e-mail address (section 4.6).

## 2. What the add-in does not send

The add-in contains no telemetry, analytics, crash reporting, advertising identifiers or
automatic update checks. It does not send anything to us while you work.

## 3. What leaves your PC, and only where you choose

3.1 AI models. The add-in works with a language model that you add on the Models tab:
  - a model file that runs on your own PC (nothing is sent; not in the Fusion add-in);
  - a llama.cpp server at an address you enter (for example on your own network);
  - an AI service that you add with your own API key (Anthropic, OpenAI or
    Google Gemini).
  When you ask a question, the add-in sends to that model: your request and the
  conversation so far, the add-in's instructions and skills, the definitions of its tools,
  the results of the tools — which include data the agent read from the open drawing,
  model or document — and images you attach or views the agent captures. These services
  process the data under their own terms and privacy policies, which you accept with them.
  If you send a request with "Two models" on, the add-in sends these to both models: the one
  in use, which plans and helps, and the one you marked with "Use for work".
  When you refresh the list of models on the Models tab, the add-in asks the service you chose
  for its list and sends it your API key. Until you add a model, no model is contacted.

3.2 Scripts the agent writes. The agent writes code and runs it inside the Autodesk product
  after you approve it (or automatically, if you turn on "bypass"). When you approve a plan of
  several steps, its steps run without asking again, except a step that changes what was in the
  document before the plan or whose code uses files or the network. A script can do what
  the product's API and .NET (in Fusion: Python) allow, including network access. Review the
  code before you approve it.

3.3 MCP servers. If you add a Model Context Protocol server that is a program, the add-in
  starts it on your PC and passes it the arguments of the tool calls the agent makes. What
  that program sends elsewhere is up to it. If you add a server at a web address, the add-in
  connects to that address and sends it the headers you set up (for example with your token) and
  the arguments of the tool calls; these can contain content from your document. What the
  service does with them is governed by its own terms and privacy policy.

3.4 Evaluation version from GitHub. The evaluation version that you download from our GitHub
  releases shows an advertisement the first time you open its pane after each start of the
  Autodesk product, until you install a license you bought. At most once a day it downloads
  the list of advertisements and their images from our public GitHub repository
  (raw.githubusercontent.com) with a plain HTTP GET: nothing about you, your PC or your
  work is sent, beyond what any web request carries (your IP address and standard request
  headers, which GitHub receives under its own privacy policy). The version on the Autodesk
  Design and Make Marketplace does not contain this feature.

3.5 Things you open. "User manual", "Buy a license…" and links you click open in your web browser
  (the manual is hosted on GitHub, the payment page by Stripe — section 4.2). In the AutoCAD
  and Civil 3D add-ins, "Get…" on the About tab downloads the product's API documentation packages
  from nuget.org.

3.6 Other agents (A2A). If you turn on the A2A server on the A2A tab (it is off by default), other
  agents on your PC can ask Kudos Agent questions. It accepts connections from your PC only. The
  answers, which can contain content from your document, go to the agent that asked. What that
  agent does with them is governed by its own terms and privacy policy.

## 4. Licensing

4.1 Evaluation. To start the 14-day evaluation you send us an e-mail with a registration
  code; the add-in prepares the message and you send it. We receive your e-mail address, the
  message and the code. The code contains a
  salted hash of your PC's TPM endorsement public key and the public part of a key the
  add-in creates for your Windows user. We use them only to deliver the evaluation license
  by e-mail and to refuse a second evaluation on the same PC. The hash cannot be turned
  back into the key. By itself it identifies only the PC; we keep it together with your e-mail
  address.

4.2 Purchase. "Buy a license…" opens Stripe's payment page in your web browser. The address of
  the page carries the registration code of the PC that will keep the licenses (section 4.1), and
  nothing else about you or your PC. Stripe processes your payment details under its own privacy
  policy; we receive your name, the licensee's name, your e-mail address, your billing address and
  the details of your purchase, but never your card details. We need them, and the code that ties
  the licenses to the PC, to issue licenses and refunds, to send you the license file by e-mail
  and to meet tax and accounting rules.

4.3 License checks. The add-in checks its license on your PC with a digital signature; it
  does not contact us to do so. If you share the licenses of a PC with other PCs, or run
  the optional license server for your office, it runs on your own network and talks only to the
  add-ins on that network.

4.4 How long we keep it. We keep the records of an evaluation (e-mail, registration code,
  license issued) for 3 years after it ends, and the records of a purchase for 7 years after the
  end of the year in which the license ends, because tax law requires us to keep the records of
  sales. Then we delete them. We delete them earlier if you ask us to (section 7).

4.5 Who else receives it. We share this data only with the services that do the work for us:
  Google (Gmail — the mailbox that receives your request and sends the license) and Stripe
  (the payment page and payments). We use a service only if its terms protect the data to the same
  standard as this policy: for Google its privacy policy (https://policies.google.com/privacy),
  for Stripe its data processing agreement (https://stripe.com/legal/dpa). We name a new
  service here before we use it. We do not sell the data and do not use it for advertising.

4.6 Data from the Autodesk Marketplace. If you get the add-in from the Autodesk Design and Make
  Marketplace, Autodesk may give us personal data about you, such as your name, your e-mail
  address and the details of your download or of a question you asked there. Autodesk collects
  it under its own privacy statement
  (https://www.autodesk.com/company/legal-notices-trademarks/privacy-statement); for what we do
  with it, this policy applies. We use it only to support you, to answer your questions, to
  handle licenses and to meet our legal duties. We do not try to find out who you are from the
  statistics Autodesk gives us. We keep this data for at most 1 year after we receive it and
  then delete it; what belongs to a purchase is kept with the records of the purchase
  (section 4.4).

4.7 Support. Report problems and ask questions on GitHub Issues
  (https://github.com/akudo7/kudos-dotnet-agent-sdk/issues). What you post there is public, and
  GitHub processes it under its own privacy statement
  (https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement): never post
  a license file, a registration code, an API key, personal data or content from your work that you
  may not share. Questions about licenses and purchases, and anything you do not want to make
  public, go to the contact address at the top. We use such a message only to answer it and keep it
  for at most 1 year; a message about an evaluation or a purchase is kept with its records
  (section 4.4).

## 5. What the add-in keeps on your PC

In `%LocalAppData%\Kudos\RevitAgent\`, `InventorAgent\`, `AutoCADAgent\`, `Civil3DAgent\`,
`FusionAgent\`, `NavisworksAgent\` or `3dsMaxAgent\`: the conversation records with attachments and captured
views (`results\`), a log file that includes your
requests (`addin.log`), the history of your inputs, the skills the agent learned and your
settings (MCP server settings may contain values you entered, in plain text).
The evaluation license, API keys and the tokens of MCP servers are kept in the Windows
Credential Manager (API keys and tokens can also be in environment variables that you set); a
license you bought is kept in `%LocalAppData%\Kudos\LicenseServer\`. A PC that lends licenses also keeps
a record of the sharing or the server's license, the licenses being lent and a log in
`%ProgramData%\Kudos\LicenseServer\`.
You can delete these files at any time; uninstalling the add-in does not delete them.

## 6. Children

The add-in and our pages are meant for professional use and are not directed at children.

## 7. Your rights: copy, correction, deletion, withdrawing consent

You can ask us for a copy of the personal data we hold about you (section 4), to correct it,
or to delete it, by writing to the contact address at the top. You can also withdraw your consent at
any time in the same way: we then delete your registration, and an evaluation or license tied
to it cannot be renewed. After such a request we
keep only what tax and accounting law requires, and delete it when that period ends.

To stop data going to an AI service or a server, remove it on the Models or MCP tab, or turn off the
A2A server (section 3); what it already received is handled under its own privacy policy.

The laws of the place where you live may give you further rights, such as a complaint to your
data protection authority.

## 8. Changes

We will post changes to this policy at https://github.com/akudo7/kudos-dotnet-agent-sdk/blob/main/docs/showcase/common/PRIVACY.md with a new effective date.
The add-in from the Autodesk Marketplace also contains a copy of this policy, at the end of its
`LICENSE.txt` (Settings → About this extension → License agreement). The version at the address above is
the current one.
