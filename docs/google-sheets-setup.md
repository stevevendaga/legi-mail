# Google Sheets setup

Google Sheets stores the classification history and notification state for a personal deployment.

## 1. Create the spreadsheet

Create a private spreadsheet named **LegiMail** and add two tabs: `Classification_History` and `Execution_Log`.

Paste each tab-separated line below into cell A1 of its respective sheet.

### Classification_History

```tsv
message_id	thread_id	sender	subject	received_at	classification	reason	classified_at	email_status	telegram_status	email_sent_at	telegram_sent_at	reviewed	user_feedback
```

### Execution_Log

```tsv
execution_id	executed_at	total_scanned	newly_classified	not_spam	spam	uncertain	status	error_message
```

Freeze the first row. Set message ID, thread ID, sender and subject columns to plain text. Use literal-value writes (RAW where supported); test that inputs beginning with =, +, - or @ do not execute as formulas.

## 2. Connect Google Sheets to n8n

In n8n, create a **Google Sheets OAuth2 API** credential named LegiMail Google Sheets. Use the Client ID and Client Secret from your Google Cloud project. Connect your own Google account and review the scopes. Your project needs Sheets and Drive APIs enabled.

Test the credential using Get Row(s) on Classification_History.

## 3. Read and write nodes

| Node purpose | Operation | Configuration |
| --- | --- | --- |
| Read Classification History | Get Row(s) | Classification_History; no filter; Always Output Data enabled |
| Save Classification | Append or Update Row | Match on message_id; manually map metadata and classification |
| Read Notification History | Get Row(s) | Same tab; no filter |
| Mark delivery in progress | Update Row | Match message_id; map only relevant channel status |
| Update delivery result | Update Row | Match message_id; map only relevant channel status and sent time |

Do not overwrite a previously successful channel's status when updating the other channel. Avoid automatic mapping of email bodies or arbitrary input fields.

## 4. State definitions

| Field | Values |
| --- | --- |
| classification | NOT_SPAM, SPAM, UNCERTAIN |
| email_status / telegram_status | PENDING, SENDING, SENT, UNKNOWN, NOT_REQUIRED |
| reviewed | NO or YES |
| user_feedback | Optional corrected label |

An unmatched Other output is not a successful classification. Use Execution_Log or a separate retry log to track unmatched attempts without adding them to the completed history.

## 5. Test row

For dispatcher testing, create a synthetic row with:

| Column | Value |
| --- | --- |
| message_id | TEST_001 |
| thread_id | TEST_001 |
| sender | careers@example.com |
| subject | Test interview invitation |
| classification | NOT_SPAM |
| reason | Synthetic test |
| email_status | PENDING |
| telegram_status | PENDING |
| reviewed | NO |

Run the dispatcher once. Confirm each channel updates to SENT after successful provider acceptance. Run it again and verify no new jobs are generated. Delete or archive the synthetic test row after testing.

## 6. Operational safeguards

Google Sheets is not a transactional database and does not enforce uniqueness. Serialize workflow runs, limit batches and avoid simultaneous manual and scheduled executions. A confirmed send may still fail to be recorded because of network or storage errors. Do not automatically retry SENDING or UNKNOWN; verify provider delivery and reset to PENDING only if you establish it was not sent.

Keep the spreadsheet private, retain only necessary metadata and never store full email bodies, credentials or tokens. Removing historical IDs can cause a still-present spam message to be processed again.

### References

- [n8n Google Sheets operations](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.googlesheets/sheet-operations/)
