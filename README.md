# LegiMail

**AI-powered Gmail spam classification and notification with n8n.**


Important emails sometimes end up in spam. An interview invitation, recruitment assessment, business enquiry or official notice can be missed even when someone checks their inbox regularly. LegiMail is a self-hosted automation designed to help users notice potentially legitimate messages without replacing Gmail's security controls.

![alt text](<screenshots/LegiMail - Gmail Spam Classification.png>)

![alt text](<screenshots/LegiMail - Notification Dispatcher.png>)

## Features

- Scans the Gmail spam folder periodically using read-only access.
- Classifies emails as `NOT_SPAM`, `SPAM` or `UNCERTAIN`.
- Notifies the user via email and Telegram when a potentially legitimate message is detected.
- Records classification and notification status in Google Sheets.
- Uses Gmail message IDs to avoid reprocessing previously classified messages.
- Separates classification and notification delivery so that a delivery failure does not require a second classification.
- Leaves the original Gmail message untouched.

`NOT_SPAM` is a recommendation to review the message, not a guarantee that it is authentic or safe.

## Architecture

LegiMail uses two workflows **Gmail Spam Classification and Notification Dispatcher**:

```mermaid
flowchart TD
    A[Schedule or manual trigger] --> B[Read Google Sheets history]
    B --> C[List Gmail spam message IDs]
    C --> D[Exclude classified message IDs]
    D --> E[Loop through new messages]
    E --> F[Fetch email details]
    F --> G[Prepare email data]
    G --> H[AI Text Classifier]
    H -->|NOT_SPAM| I[Record pending alerts]
    H -->|SPAM| J[Record classification]
    H -->|UNCERTAIN| K[Record for manual review]
    H -->|Other| L[Record unmatched attempt and investigate]
    I --> M[(Google Sheets)]
    J --> M
    K --> M
    M --> N[Notification dispatcher]
    N --> O{Channel}
    O -->|EMAIL| P[SMTP]
    O -->|TELEGRAM| Q[Telegram Bot API]
    P --> R[Update email delivery status]
    Q --> S[Update Telegram delivery status]
```

The classifier's **Other** branch is not the same as the UNCERTAIN category. Do not mark an unmatched email as successfully classified.

## Technology stack

| Component | Technology |
| --- | --- |
| Workflow automation | n8n (self-hosted) |
| Mail retrieval | Gmail API / OAuth 2.0 |
| AI classification | n8n Text Classifier + OpenAI Chat Model |
| Storage | Google Sheets |
| Email alerts | SMTP |
| Instant alerts | Telegram Bot API |

An alternative compatible AI model can be configured. Review that provider's data handling and retention policies before using real email data.

## Prerequisites

- A running n8n instance accessible over HTTPS.
- A Google account and Google Cloud project with Gmail, Sheets and Drive APIs enabled.
- An OAuth client configured with the exact callback URL shown by n8n.
- A private Google spreadsheet.
- An AI API credential (OpenAI or a compatible model provider).
- SMTP credentials and an authorized sender.
- A Telegram bot and your personal chat ID.

## Getting started

1. [Configure Google Cloud](docs/google-cloud-setup.md).
2. [Connect your Gmail account](docs/gmail-credentials.md).
3. [Create the storage spreadsheet](docs/google-sheets-setup.md).
4. [Configure the Telegram bot](docs/telegram-setup.md).
5. [Build, test and activate the workflows](docs/deployment-guide.md).

Import the workflows into n8n and assign your own credentials to each node. Otherwise, follow the deployment guide to build the workflows manually. Exported workflows do not contain usable authorization for your accounts.

## Classification and routing

| Category | Meaning | Default action |
| --- | --- | --- |
| NOT_SPAM | Credible and potentially legitimate | Save result; queue email and Telegram alerts |
| SPAM | Substantial evidence of fraud, phishing or unwanted spam | Save result; no alert |
| UNCERTAIN | Insufficient or conflicting evidence | Save for manual review |
| Other | Classifier did not select a configured category | Investigate or retry; do not treat as classified |

An authenticated sender can still send malicious content. Conversely, missing authentication information alone is not proof of spam. A user should always review important messages in Gmail, not follow links or supply credentials based on an alert.

## Notification delivery

The dispatcher reads pending notification records and routes each job to email or Telegram. Each channel maintains an independent delivery status. Successful alerts are not deliberately resent. Google Sheets has no transactional uniqueness constraint; overlapping runs and ambiguous provider responses can still produce duplicate alerts. See the [deployment guide](docs/deployment-guide.md) for safe manual recovery.

## Privacy and scope

LegiMail is intended for independent, personal deployments. Each operator supplies their own Google, model, SMTP and Telegram credentials. It does not upload credentials or real email data to this repository. Keep the spreadsheet private, retain minimal metadata, disable sensitive execution logging, and avoid sending email bodies to notification services. If using a remote AI model, confirm your authorization and the model provider's permitted data handling; do not use private Gmail data to train generalized models.


## Evaluation

Test using synthetic messages first. Include legitimate recruitment emails, ordinary newsletters, explicit scams, ambiguous messages and prompt-injection attempts. Check both classification and routing, rerun the workflows to test duplicate prevention, and simulate a notification failure. Do not publish accuracy claims unless supported by a labeled evaluation dataset.

## Development status

This repository is intended as an independently deployable n8n automation. Workflow compatibility depends on the installed n8n version and the selected AI model. Follow the manual tests before enabling live schedules.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for changes, tests and contribution guidelines. Report sensitive security issues privately as described in [SECURITY.md](SECURITY.md).

## License

Refer to the repository's LICENSE file, when present. n8n and connected services remain subject to their respective licenses and terms.
