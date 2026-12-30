# Gmail read-only credentials

LegiMail reads Gmail through HTTP Request nodes using a dedicated generic OAuth2 credential. This avoids requiring Gmail permissions for modifying or sending messages.

## 1. Create the credential

Complete [Google Cloud setup](google-cloud-setup.md). In your n8n instance, create an **OAuth2 API** credential and name it `LegiMail Gmail Read Only`.

| Field | Value |
| --- | --- |
| Grant Type | Authorization Code |
| Authorization URL | https://accounts.google.com/o/oauth2/v2/auth |
| Access Token URL | https://oauth2.googleapis.com/token |
| Client ID | Your Google client ID |
| Client Secret | Your Google client secret |
| Scope | https://www.googleapis.com/auth/gmail.readonly |
| Auth URI Query Parameters | access_type=offline&prompt=consent |
| Authentication | Body |

Copy the exact OAuth Redirect URL into your Google OAuth client's authorized redirect URIs. Click Connect my account and grant access to your own mailbox. Review the requested permission before approving.

## 2. Test spam retrieval

Create a Manual Trigger and an HTTP Request node.

- Method: GET
- URL: `https://gmail.googleapis.com/gmail/v1/users/me/messages`
- Authentication: Generic Credential Type → OAuth2 API
- Credential: LegiMail Gmail Read Only
- Send Query Parameters: enabled

| Parameter | Value |
| --- | --- |
| labelIds | SPAM |
| includeSpamTrash | true |
| maxResults | 100 |

A successful response contains message IDs and thread IDs (and a next page token when applicable). The SPAM label restricts the list to spam rather than all messages.

## 3. Pagination and individual messages

Use HTTP Request pagination with the Query parameter `pageToken`, value `{{ $response.body.nextPageToken }}`, and completion expression `{{ !$response.body.nextPageToken }}`. Select Update a Parameter in Each Request. Test with a one-page response first.

After filtering already classified IDs, retrieve a message as follows:

```text
GET https://gmail.googleapis.com/gmail/v1/users/me/messages/{message_id}?format=full
```

Use this n8n expression for the URL:

```javascript
{{ 'https://gmail.googleapis.com/gmail/v1/users/me/messages/' + encodeURIComponent($json.message_id) }}
```

Check the returned `labelIds` still contains SPAM. Read MIME text from the immediate message only; do not download attachments or follow links. Authentication headers may not be trustworthy on their own.

## 4. Troubleshooting

| Symptom | Check |
| --- | --- |
| redirect_uri_mismatch | Match n8n's exact redirect URL in Google Cloud. |
| access_denied | Verify the correct test user, consent status and project. |
| 401 or invalid_grant | Reconnect OAuth; verify the grant has not been revoked or expired. |
| 403 | Confirm Gmail API is enabled and the authorization includes gmail.readonly. |
| Empty results | Verify the correct mailbox, SPAM label, includeSpamTrash and whether spam actually exists. |

Do not substitute a Gmail password for OAuth. Do not include tokens in a URL, workflow export or screenshot.

### References

- [Gmail list endpoint](https://developers.google.com/workspace/gmail/api/reference/rest/v1/users.messages/list)
- [Gmail get endpoint](https://developers.google.com/workspace/gmail/api/reference/rest/v1/users.messages/get)
- [n8n generic HTTP authentication](https://docs.n8n.io/integrations/builtin/credentials/httprequest/)
