# Telegram notification setup

## 1. Create a bot

Open [BotFather](https://t.me/BotFather) in Telegram. Send `/newbot`, choose a display name (LegiMail) and a unique username ending in `bot`.

Copy the resulting access token into a new Telegram API credential in n8n named LegiMail Telegram. Treat the token like a password; anyone holding it may be able to control the bot.

## 2. Find your personal chat ID

Create a temporary n8n workflow with a Telegram Trigger node connected to your bot credential. Select the message event and listen in test mode. Open a private chat with the bot, press Start and send a test message.

In the trigger output, locate:

```json
{"message":{"chat":{"id":123456789}}}
```

Use your actual message.chat.id, not the illustrative number above. Remove or deactivate the temporary trigger after retrieving the ID. Telegram bots usually need the user to initiate a private chat first. The n8n trigger requires an accessible HTTPS webhook; if it is unavailable, fix the n8n public webhook configuration before testing.

## 3. Configure the Send Message node

- Credential: LegiMail Telegram
- Resource: Message
- Operation: Send Message
- Chat ID: your own chat ID
- Text: the template below
- Disable preview/formatting as appropriate.

```text
LegiMail Alert

A message in your Gmail spam folder may be legitimate.
Please review the original message in Gmail.

Classification: NOT_SPAM
Your original email has not been modified.
```

A link to the spam folder is optional: https://mail.google.com/mail/u/0/#spam (opens the default signed-in account; select the correct account if necessary).

For privacy, do not send original email bodies, attachments, authentication headers or live secrets through Telegram. Never set the destination from email text or model output.

## 4. Test delivery

Execute the node manually with the generic template. Verify receipt in your own chat. When successful, connect it to the TELEGRAM branch of the dispatcher and update only telegram_status and telegram_sent_at in the sheet.

If the API returns an error or times out, record UNKNOWN for ambiguous delivery, check the chat before retrying, and avoid blind resends.

### References

- [n8n Telegram credentials](https://docs.n8n.io/integrations/builtin/credentials/telegram/)
- [Telegram Bot API](https://core.telegram.org/bots/api)
