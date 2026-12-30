# Contributing to LegiMail

Thank you for helping improve LegiMail. Contributions to classification accuracy, workflow reliability, documentation, security and additional notification integrations are welcome.

## Getting started

1. Fork the repository and clone your fork.
2. Create a branch, for example `fix/notification-routing` or `feat/classifier-evaluation`.
3. Set up an isolated n8n instance or development workflow using the guides in [docs](docs/deployment-guide.md).
4. Use your own credentials and a test spreadsheet. Prefer synthetic email fixtures.
5. Make changes in small, focused commits.
6. Export the updated workflow JSON and sanitize private data before committing.
7. Open a pull request explaining the motivation, changes, testing and any configuration migration.

## Workflow changes

- Keep the classification and dispatch workflows separate.
- Preserve the public classification names NOT_SPAM, SPAM and UNCERTAIN unless a change is documented.
- Route Other as unmatched, not as a confirmed classification.
- Maintain independent email and Telegram statuses.
- Keep Gmail operations read-only.
- Avoid new dependencies unless they provide a clear benefit.
- Do not include proprietary or secret configuration in JSON exports.

## Testing checklist

- [ ] Synthetic legitimate interview invitation is routed appropriately.
- [ ] Explicit fraud or credential solicitation is routed to SPAM.
- [ ] Ambiguous input can reach UNCERTAIN.
- [ ] Other is handled separately and remains eligible for retry.
- [ ] Empty spam folders and empty history sheets do not fail.
- [ ] Repeated scans skip successfully classified IDs.
- [ ] A single pending email/Telegram channel triggers only that channel.
- [ ] Successful notifications are not resent on a subsequent run.
- [ ] Error and fallback branches return to the loop or stop explicitly with a useful error.
- [ ] No Gmail labels, messages or read states are modified.
- [ ] Secrets and real email contents are absent from changes.

When changing prompts, document the model, prompt revision, fixtures, expected labels and observed results. Report both legitimate-email recall and spam false positives where a labeled dataset is available. Do not use private customer email content as public fixtures.

## Pull request template

- Summary:
- Motivation:
- Workflow(s) affected:
- n8n version and model tested:
- Test results:
- Security or data-handling considerations:
- Breaking changes, if any:

## Issues

Use public issues for ordinary bugs, feature requests and documentation improvements. Include a minimal reproduction with synthetic data. For sensitive vulnerabilities, follow [SECURITY.md](SECURITY.md).

## Conduct

Be respectful, constructive and inclusive. Focus on the change and its evidence rather than the person who submitted it.
