# Seal

![The Seal logo](assets/seal-app-icon-128.png)

Seal is a private memory for your own conversations, chats, notes and mail.
Your vault is encrypted on your device before it is stored, and Seal's servers
store it only as encrypted copies that they cannot open. This plugin connects
Claude to your Seal, so Claude can look things up in it and save a
conversation to it when you ask.

Seal is made by Asion.

## What you need

- A Seal account at [app.myseal.ai](https://app.myseal.ai). Seal is in early
  access: a new account needs a tester code, or approval from Seal, before it
  can connect an assistant.
- Seal open in your browser while Claude reads from it. Claude reads nothing
  until you approve each read there.

## Connect Seal in Claude

1. Add the Seal plugin to Claude from the plugin directory.
2. Open the plugin's Connectors tab and connect Seal. Claude opens Seal's
   sign-in page. Sign in with your Seal account.
3. Open [app.myseal.ai](https://app.myseal.ai) and unlock your vault.

In Claude Code the Seal connector loads with the plugin. Run /mcp there to sign
in.

## What happens on each read

1. Claude asks Seal something, for example a search for "standing desk".
2. Your open Seal page shows you exactly the text that would be sent to
   Claude.
3. You press Send, or Don't send.
4. Claude gets the answer only after you press Send. If you press Don't send,
   or no Seal page is open, unlocked and on screen, Claude is told only that
   Seal did not answer.

A read waits for you for up to about 25 seconds. If it runs out, open
[app.myseal.ai](https://app.myseal.ai), keep it on screen, and ask Claude
again.

## Saving to Seal

When you ask Claude to save or remember something, Claude sends the
conversation to Seal's gateway, which seals it to your vault's inbox key when
it arrives. Seal files it the next time you open Seal on a device, and keeps it
as Claude's account of the conversation, marked as coming from Claude. Saving
works while Seal is closed. If Claude says Seal cannot save yet, open Seal once
on a device and ask again.

## Try it

- "What did I decide about the venue for the team offsite? Check my Seal."
- "Search Seal for what I wrote about switching to a standing desk."
- "What have I been working on lately? Look at my recent conversations in
  Seal."
- "Save this conversation to Seal."

## What this plugin contains and sends

The plugin runs no code on your computer. It holds one skill, which tells
Claude when to use Seal and how reads work, and the address of Seal's
connector, https://mcp.myseal.ai/mcp. That address is Seal's gateway, which
Asion runs on Amazon Web Services. What passes through it:

- When Claude reads: the question Claude asks, and then the text you approved,
  on its way to Claude.
- When Claude saves: the conversation Claude sends.

Seal's gateway reads what Claude asks and what you approve for it while it
passes them on, and keeps neither in a form anything but your vault can open.
Claude receives what you approve as plain text, as it does from any connector.
Once text has reached Claude, it is part of your Claude conversation, and Seal
cannot take it back.

Seal's servers never hold the key to your memory. Seal's page holds it while
the page is open.

Read the full privacy policy at
[myseal.ai/privacy](https://myseal.ai/privacy).

## Support

Support: see [myseal.ai](https://myseal.ai).

Privacy questions: privacy@asion.ai, as given in the privacy policy.

## Copyright

Copyright (c) 2026 Asion. All rights reserved. The Seal name and logo may not
be reused.
