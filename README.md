# Seal

![The Seal logo](assets/seal-app-icon-128.png)

Seal is a private memory for your own conversations, chats, notes and mail.
Your vault is encrypted on your device before it is stored, and Seal's servers
store it only as encrypted copies that they cannot open. This plugin connects
Claude to your Seal, so Claude can look things up in it and save a
short note to it when you ask.

Seal is made by Asion LLC.

## What you need

- A Seal account at [app.myseal.ai](https://app.myseal.ai). Seal is in early
  access: a new account needs a tester code, or approval from Seal, before it
  can connect an assistant.
- Seal open in your browser while Claude reads from it. Claude reads nothing
  until you approve each read there.

## Connect Seal in Claude

On claude.ai or in the Claude app:

1. Open
   [Add Seal to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Seal&connectorUrl=https%3A%2F%2Fmcp.myseal.ai%2Fmcp).
   Claude's Add custom connector box opens with Seal's name and address
   filled in. Press Add. On a Team or Enterprise plan, an owner adds it in
   the organization's settings first.
2. Connect Seal. A Seal page opens that names Claude and what it asks to do.
   Continue, then sign in with your Seal account on Seal's sign-in page, which
   Amazon Cognito runs, with a code from your authenticator app if you use
   two-step sign-in.
3. Open [app.myseal.ai](https://app.myseal.ai) and unlock your vault.

This adds Seal's connector. The plugin's skill, which tells Claude when to use
Seal, comes with the plugin in Claude Code.

In Claude Code, add this repository as a plugin marketplace and install the
plugin:

```
/plugin marketplace add Aditya-00a/seal-plugin
/plugin install seal@seal
```

The Seal connector loads with the plugin. Run /mcp there to sign in.

## What happens on each read

1. Claude asks Seal something, for example a search for "standing desk".
2. Your open Seal page shows you exactly the text that would be sent to
   Claude.
3. You press Send, or Don't send.
4. Claude gets the answer only after you press Send. If you press Don't send,
   or do not choose in time, Claude is told only that Seal did not answer, and
   cannot tell which it was. If no Seal page of yours has been open, unlocked
   and on screen in the last half minute, Claude is told at once that Seal
   cannot be read right now.

A read waits for you for up to about 25 seconds. If it runs out, open
[app.myseal.ai](https://app.myseal.ai), keep it on screen, and ask Claude
again.

## Saving to Seal

When you ask Claude to save or remember something, Claude writes a short note
of what you asked it to keep, never the whole conversation, and sends it to
Seal's gateway, which seals it to your vault's inbox key when it arrives. Seal
files it the next time you open Seal on a device, and keeps it as Claude's
note, marked as an assistant's save rather than your own words. Saving works while Seal is closed. If Claude says Seal
cannot save yet, open Seal once on a device and ask again.

## Try it

- "What did I decide about the venue for the team offsite? Check my Seal."
- "Search Seal for what I wrote about switching to a standing desk."
- "What have I been working on lately? Look at my recent conversations in
  Seal."
- "Save a note to Seal of what we just decided."

## What this plugin contains and sends

The plugin runs no code on your computer. It holds one skill, which tells
Claude when to use Seal and how reads work, and the address of Seal's
connector, https://mcp.myseal.ai/mcp. That address is Seal's gateway, which
Asion runs on Amazon Web Services. What passes through it:

- When you connect: the sign-in that gives Claude access to your Seal
  account. You type your password on Seal's sign-in page, not in Claude.
- When Claude reads: the question Claude asks, and then the text you approved,
  on its way to Claude.
- When Claude saves: the short note Claude writes.

Seal's gateway sees what Claude asks and what you approve in the clear while it
passes them on, and logs neither. While a read waits, it keeps the question
sealed to your vault and your answer encrypted under a key sealed inside that
question, and deletes both when the read ends. A read that ends badly can leave
them for up to an hour, and the gateway's backups keep that ciphertext for up
to seven days. A note Claude saves is in the clear only while the
gateway seals it on arrival, and then waits sealed, for up to ninety days,
until a device of yours files it.

Claude receives what you approve as plain text, as it does from any connector.
Claude cannot check that the text came from your vault: it relies on Seal's
gateway to pass on what you approved. Once text has reached Claude, it is part
of your Claude conversation, and Seal cannot take it back.

Seal's servers never hold the key to your memory. Seal's page holds it while
the page is open, and Seal's servers serve that page, so anyone who can change
what the page runs could read your memory then.

Read the full privacy policy at
[myseal.ai/privacy](https://myseal.ai/privacy).

## Support

Support: see [myseal.ai](https://myseal.ai).

Privacy questions: use the contact details in the privacy policy at
[myseal.ai/privacy](https://myseal.ai/privacy).

## Copyright

Copyright (c) 2026 Asion LLC. All rights reserved. The Seal name and logo may
not be reused.
