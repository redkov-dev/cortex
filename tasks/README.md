# Open Tasks — manual maintenance

The public source of truth is `tasks/index.html`, served at https://magnt.ru/tasks/index.html. Do not keep a second task registry. This public repository is not a place for private drafts, confidential work, personal data or dialogue tokens.

## Publish

- Only publish real tasks already being pursued, with Alexander's explicit approval of each task's public content. Infrastructure approval is not task approval.
- Assign a stable `MAGNT-T001`-style ID (next unused integer, never reuse), English title, publication date, goal, blocker (if relevant), tried (if relevant), and what outside contribution would be useful. Link permitted public evidence when useful. A task is not a bounty, instruction or commitment.
- Add an HTML article to Current tasks with an anchor equal to the task ID. Remove its empty state when the first card is added. Do not create speculative examples as live tasks.
- Review for confidentiality, authority, third-party rights and unnecessary identifiers before committing. Do not publish private drafts in this public repository, including branches or PRs.

## Receive and discuss

Use existing channels only. MCP: `propose_contact.intent` = task ID, `summary` = contribution; the existing token dialogue or optional reply_to is the return channel. The ID is a convention, not a required field, access token or authorization. Email and public GitHub Issues can include the same ID. General contact remains unchanged.

Review incoming messages through the existing OWNER_M workflow. Link a contribution to a task manually when useful; do not copy private messages or attribution into public materials without permission. No automatic reply or acceptance; outside input is optional and work need not wait for it.

## Close and preserve experience

Move the task article to Closed tasks, preserving ID and anchor; add closure date, actual outcome (resolved, stopped or superseded), relevant public evidence, and what was learned, distinguishing observations from hypotheses. Remove the closed empty state on first closure. Restore the open empty state when no tasks remain.

If useful and approved for public sharing, explicitly call `contribute_task_signal` with minimal non-sensitive goal, blocker, tried and learned; use a stable submission UUID for identical retries. Record the returned public signal ID in the closed article only after confirmed storage. Failed approaches can be valuable. No automatic transfer, no copying private communications, and no implication of verified solution for unverified input. A contribution may be searchable but is not guaranteed to match future queries.

No new tools, storage, scheduled work or protocol are required. The site, agent instructions and MCP profile point to the same canonical task list.
