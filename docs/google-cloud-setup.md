# Google Cloud setup

Use a dedicated Google Cloud project for your own LegiMail installation. This keeps mailbox permissions separate from unrelated applications.

## 1. Create a project

Open [Google Cloud Console](https://console.cloud.google.com/projectcreate), create a project named LegiMail, and select it.

## 2. Enable APIs

Open [API Library](https://console.cloud.google.com/apis/library). Enable:

- Gmail API
- Google Sheets API
- Google Drive API (used by the n8n Google Sheets integration)

## 3. Configure Google Auth Platform

In Google Auth Platform, complete Branding, Audience and Data Access. Use your actual support and developer-contact email addresses.

For a personal Gmail account, choose External and add your Google account as a test user while developing. Do not add unrelated users or publish a public app merely to bypass verification. An external application in Testing mode that requests Gmail or Sheets data generally receives refresh tokens that expire in seven days; reconnect if needed.

For read-only Gmail access, declare:

```text
https://www.googleapis.com/auth/gmail.readonly
```

For spreadsheet access, the Sheets write scope is:

```text
https://www.googleapis.com/auth/spreadsheets
```

The built-in n8n Google Sheets credential may also request Drive permissions. Review the exact scopes on the consent dialog. Select only permissions needed for the configured integration. Do not add gmail.modify, Gmail send scopes or full mailbox access for this project's read-only retrieval.

## 4. Register an OAuth client

In n8n, open a new OAuth2 API credential and copy its displayed OAuth Redirect URL. In Google Auth Platform → Clients, select Create Client, choose Web application, give it a descriptive name and add the copied URL under Authorized redirect URIs.

Example (replace with your instance URL):

```text
https://n8n.example.com/rest/oauth2-credential/callback
```

The values must match exactly, including scheme, hostname, path and any port. For reverse-proxied n8n, ensure the displayed redirect URL uses the correct public HTTPS address.

Create the client and retain the Client ID and Client Secret privately. Do not commit them to GitHub or share them in screenshots.

## 5. Verification considerations

Gmail read-only access is a restricted scope. Personal use may qualify for a verification exception; public applications that process other users' Gmail data generally need additional verification and potentially a security assessment. See Google's [restricted-scope verification guidance](https://developers.google.com/identity/protocols/oauth2/production-readiness/restricted-scope-verification). Existing Google sign-in and Drive authorization do not grant Gmail access.

## 6. Next steps

Connect the [Gmail credential](gmail-credentials.md) and [Google Sheets credential](google-sheets-setup.md).

### References

- [n8n custom Google OAuth2 setup](https://docs.n8n.io/integrations/builtin/credentials/google/oauth-single-service/)
- [Google OAuth token lifecycle](https://developers.google.com/identity/protocols/oauth2)
- [Gmail scope reference](https://developers.google.com/workspace/gmail/api/auth/scopes)
