# AiXOps Agent Skill v1 — Release plan

## Product definition

- **Name:** AiXOps — Email Follow-up Intelligence
- **Launch price target:** USD $9.99 (subject to marketplace fees and listing validation)
- **Target clients:** Claude Code, Codex, Cursor
- **Buyer:** individual developers and small engineering teams
- **Promise:** identify important email follow-ups, explain why they matter, and prepare reply drafts without sending anything automatically.

## Scope

### v1 included
1. Bounded email-thread triage (default 7 days; maximum 50 threads per initial pass).
2. Evidence-based High / Medium / Low priority.
3. Draft replies grounded in thread context.
4. A concise report with coverage and limitations.
5. Safe fallback when no email connector is configured: user supplies thread content.

### Explicitly excluded from v1
- Background polling and scheduled notifications.
- Automatic sending or mailbox modification.
- GitHub monitoring, PR/issue automation, and engineering activity digests.
- A hosted OAuth/token service.
- Claims of universal compatibility with every email connector.

## Architecture

The portable skill is the product. The SKILL.md is the source of truth and is copied into each supported client directory. The agent discovers and uses only the email tools exposed by that client's configured integrations. If no email tools exist, the workflow operates on user-provided email text.

The legacy React/Vercel application is not a runtime dependency. Its Gmail/OAuth code must not be exposed as a required integration until its authentication, token storage, authorization, and API security have been hardened and independently tested.

## Release gates

- [ ] Validate skill discovery and invocation in current Claude Code.
- [ ] Validate skill discovery and invocation in current Codex.
- [ ] Validate skill discovery and invocation in current Cursor.
- [ ] Test triage with sample threads: direct question, promised response overdue, waiting-on-other-party, newsletter, and ambiguous conversation.
- [ ] Verify all recommendations cite thread evidence and do not invent deadlines.
- [ ] Verify no email is sent or modified without explicit user authorization and final confirmation.
- [ ] Review connector permissions and privacy guidance.
- [ ] Add version, changelog, license, and marketplace listing assets.
- [ ] Validate Agensi upload format, pricing, payout, and listing requirements before publishing.

## Next iterations

- **v1.1:** GitHub activity summary and PR/issue follow-up workflow, only after connector/tool availability is validated.
- **v1.2:** configurable team reporting templates and reusable weekly digest.
- **Later:** optional hosted integrations only after API authentication, per-user authorization, encrypted token storage, rate limits, audit logging, and security review.
