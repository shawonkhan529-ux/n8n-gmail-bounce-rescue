# Bounce rescue for Gmail (n8n workflow)

A quote bounces. You notice three days later, or never.

This n8n workflow reads the bounce, finds out why the mail failed, looks for the right address, asks you once, and sends the original message again with its files. Nothing goes to anyone else until you choose.

![The workflow](pictures/1-canvas.png)

## What you see

| The mail you get | The form behind the button |
| --- | --- |
| ![Mail with the findings](pictures/2-the-mail-you-get.png) | ![Form with the choices](pictures/3-the-form.png) |

The names and addresses in the pictures are made up.

## How it decides

| Why the mail failed | What happens |
| --- | --- |
| The mailbox or the domain does not exist | It looks for another address and asks you |
| The mailbox is full, or the server did not answer | It checks again after a few days, then asks you |
| The server refused your mail (SPF, DKIM, DMARC, spam rules) | It tells you, because another address would not help |
| The message was too large | It tells you |
| The new address bounces too | It stops. There is no third try |

An address is offered only if there is a reason for it:

1. You chose it for the same person before.
2. The person wrote to you from it.
3. The domain looks like a typing mistake.
4. Someone else at the same company wrote to you.

It never guesses patterns like first.last@company. [Truzelo](https://truzelo.com) checks each address before you see it, and ruled-out ones stay in the mail with the reason.

## Try it without any account

1. Import `bounce-rescue.json` into n8n.
2. Run **Try it with sample bounces**.
3. Open **See what would happen**.

Five made-up bounces go through the same decisions as real ones. No mail is sent.

## Use it for real

1. Connect Gmail and choose it in every Gmail node.
2. Create a Bearer Auth credential with your Truzelo API key and choose it in the three check nodes.
3. Publish the workflow. The tracker table creates itself.

The limits are in the **Settings** node.

## What was tested

**With real Gmail**, on n8n Cloud 3.7.6: a test mail with a file went to an address that does not exist. The bounce came back, the workflow found the reason and the original, asked in a mail, checked the typed address with Truzelo, and resent the message. It arrived complete, with its non-English text and the file. The canvas was tidied after that test. The rules stayed the same, one step is drawn twice to keep the lines short, and the tidied version ran its sample on Cloud 3.7.6.

**With stand-ins** for Gmail and for the address check, on n8n 2.50.20, with made-up mail:

- a wrong address, a mistyped domain, a full mailbox, a refused mail, and an original that is gone
- one bounce mail with two addresses, and a delay notice that must be ignored
- a typed address that is wrong, an empty box, no answer in time, and the second bounce
- the address check being down, and Gmail refusing the resend
- a message with two files and non-English text, which arrived complete

## Limits

- Made for one-to-one mail, not for bulk campaigns.
- Anyone who opens the link in the question mail can choose for you. Keep that mailbox private.
- Pictures inside the text of the original are sent as attachments.
- Some mail servers accept every address, so a check can say "not certain".

## Who made it

Built by [Shawon Hossen](https://github.com/shawonkhan529-ux). Truzelo belongs to Saffat IT, and I built it. The workflow uses its public API.
