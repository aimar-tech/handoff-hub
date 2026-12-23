# Privacy, Security & Data Ownership

This page summarizes how Handoff Hub handles your workspace data, access tokens, exports, and deletion. For the binding legal terms, always refer to the official policy pages on [handoff.aimar.cc](https://handoff.aimar.cc):

- [Privacy Policy](https://handoff.aimar.cc/privacy)
- [Terms & Conditions](https://handoff.aimar.cc/terms)
- [Refund Policy](https://handoff.aimar.cc/refund)

---

## What Handoff Hub Stores (and Does Not Store)

- **Only what you or your agents submit**: Handoff Hub stores your submitted checkpoints (`commit_handoff`), their source agent and timestamps, and the organized task memory, conventions, and preferences generated from them.
- **No repository scanning or IDE scraping**: Handoff Hub does not install filesystem watchers, upload your source tree, or harvest full IDE chat transcripts.
- **Do not submit secrets**: Do not send passwords, private keys, API tokens, or payment credentials in handoff content.

## Access Tokens & Security

- **Per-device tokens**: Create separate tokens for each machine or AI tool (up to 20 active tokens per workspace).
- **Hashed at rest**: Full tokens are shown once upon creation; only token hashes and short prefixes are stored on the server.
- **Instant revocation**: Revoking a token in **Setup & devices** immediately cuts off access for that device or client.

## AI Processing & Sub-processors

To operate the hosted service, Handoff Hub relies on:
- **Model processing**: Relevant submissions and selected workspace context are sent to a model provider (such as Alibaba Cloud's Qwen service) to merge updates into structured tasks and run Dream curation.
- **Cloud hosting & email**: Infrastructure hosting (Google Cloud) and transactional email delivery for sign-in codes (Resend).
- **Billing**: Pro subscriptions are processed by **Paddle.com** as Merchant of Record. Handoff Hub does not collect or store full payment card numbers.

Any MCP client you connect with a valid token can submit and retrieve memory under that client's own privacy policy.

## Exporting Your Memory

You can export your workspace memory at any time from the **Memory** tab in [handoff.aimar.cc](https://handoff.aimar.cc) (**Export memory → Download Markdown**):

- Available on both **Free** and **Pro** plans.
- Exports all published memory, including archived tasks, as plain Markdown.
- Excludes raw inbox submissions, pending uncommitted merges, and runtime logs.

## Deleting Your Account & Workspace

You can permanently delete your account from the **Account menu → Delete account** in the web console (if you have an active Pro subscription or pending checkout, cancel it and wait for the paid period to end first):

- Immediately revokes access and all device tokens.
- Permanently deletes your account and personal workspace memory.
- Limited billing, security, backup retention records, or a hashed email/usage record for the current month's quota enforcement may remain as described in the [Privacy Policy](https://handoff.aimar.cc/privacy).

## Questions

For privacy, data access, or account inquiries, contact [dev4aimar@hotmail.com](mailto:dev4aimar@hotmail.com).
