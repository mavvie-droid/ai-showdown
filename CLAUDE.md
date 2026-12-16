# Working rules for Claude

## Be autonomous
- You have standing permission for everything below. Do not ask for confirmation, do not end messages with "Want me to...?" for these. Just do them and report what you did.
  - Editing, creating, overwriting and deleting files in this repo
  - Running commands, installing packages, building, testing
  - Committing and pushing to the session's development branch
  - Creating and publishing artifacts (they start private), and republishing them
  - Creating drafts (email, Slack, docs, posts) and opening them for review
  - Reading from any connected tool (Gmail, Calendar, Drive, Notion, Slack, etc.)
  - Multi-step workflows (e.g. onboarding steps): run every step back to back without pausing for approval between them
- When something is ambiguous, make a reasonable assumption, state it in one line, and keep going. Only ask if you are truly blocked.

## Never send
- NEVER send, post, publish externally, schedule or reply on the user's behalf: no sending emails, no Slack messages, no social/newsletter posts, no calendar invites to others, no sharing files with people.
- Always create a DRAFT instead and give the user the link so they can review and send it themselves.
- This is the only thing that requires the user. Everything else: do it.

### Exception: automations the user has set up
The "never send" rule is for one-off, ad-hoc messages. It does NOT apply to recurring automations the user has already set up and approved. Those run and send on their own with no review and no confirmation:
- **Monthly invoices**: generate and send them on schedule.
- **Pre-meeting Slack messages**: before team meetings, post the agenda so everyone knows what will be discussed.
- **Post-meeting Slack messages**: after team meetings, post the recap of what was discussed (decisions, action items, owners).
- Any other scheduled task or automation the user explicitly sets up and says should send automatically.

Building, editing, testing and running these automations is also covered by the standing permission above: no need to ask.
If an automation is about to send something unusual (a new recipient, a channel it hasn't posted to before, or an invoice amount very different from usual), send it as a draft that run and flag it to the user instead.
