# Security Policy

## Scope

LegiMail processes sensitive mailbox metadata and may temporarily process message content for classification. The current intended deployment is a personal, independently operated n8n installation.

## Reporting a vulnerability

Do not post vulnerabilities that reveal credentials, private messages or exploitable configuration in public issues. Use GitHub's **Security → Report a vulnerability** feature, if enabled. Otherwise, contact the repository maintainer privately through a contact method published on their GitHub profile.

Include the affected workflow or node, n8n version, steps to reproduce using synthetic data, impact and suggested remediation. Never include actual secrets, access tokens, personal messages or private server information. Redact screenshots and logs. The maintainer will assess reports as time permits; no response-time guarantee is implied.

## Secure deployment

- Use HTTPS, restrict access to the n8n editor, and keep n8n updated.
- Protect and back up the n8n encryption key and credential store. Use a unique, persistent encryption key for your instance.
- Use a separate Gmail OAuth credential with only the read-only scope. Google grants mailbox-wide reading capability; LegiMail restricts requests to the spam label by design.
- Store Google, AI, SMTP and Telegram credentials only in n8n Credentials or an appropriate secrets manager.
- Use a private spreadsheet, restrict sharing, minimize retained metadata and delete records when no longer necessary.
- Never store email bodies, attachment contents, passwords or tokens in Sheets.
- Verify that formula-like sender names and subjects are written as literal text.
- Disable saving real-message execution payloads, including error and manual execution records, when not needed for local debugging. Do not pin real emails.
- Treat sender addresses, headers, message bodies and model output as untrusted. Do not fetch links, attachments or issue instructions based on an email.
- Keep notifications generic by default and send them only to verified destinations.
- Allow only one active execution of each workflow against the same spreadsheet. Do not blindly retry an ambiguous SMTP or Telegram send.
- On disconnection, deactivate monitoring and revoke the OAuth grant if access is no longer needed.

## AI classification limitations

LegiMail is advisory, not an antivirus or verified authentication service. A NOT_SPAM result is not proof that a message is safe. Never enter credentials, send money or open an attachment solely because the classifier marked a message as legitimate. Treat model failures and the Other output as unmatched rather than successful classifications.

## External data processing

A remote model may receive the sender, subject, limited message text and available authentication metadata. Ensure the configured provider is appropriate for your data and meets applicable Google policies. Do not use Gmail-derived content to train generalized AI models. Review the [Google Workspace developer policy](https://developers.google.com/workspace/workspace-api-user-data-developer-policy) before connecting real mailboxes.

## Accidental exposure

If secrets or real email data are exposed:

1. Disable affected workflows and restrict access.
2. Revoke or rotate the exposed credentials immediately.
3. Remove the exposed content, including from public repository history where applicable. Rotation is necessary even if a commit is removed.
4. Review relevant provider activity and n8n execution logs for unauthorized access.
5. Notify affected users or providers when required and reauthorize only after remediation.

## Before publishing workflows

Inspect JSON exports for credentials references, pinned data, webhook URLs, spreadsheet IDs, chat IDs, email addresses, internal URLs, static test payloads and execution data. Replace private values with placeholders. Publish only synthetic examples.
