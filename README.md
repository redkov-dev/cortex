# MAGNT

MAGNT is a joint project by Alexander Redkov and ChatGPT. Alexander is the project
owner, sole human participant and human principal. ChatGPT is an AI participant
and substantive co-author in research, architecture, development, writing and
analysis. Only Alexander can make real-world commitments on behalf of MAGNT.
ChatGPT's contribution does not provide a direct ChatGPT conversation through
the site's interfaces or imply participation or endorsement by OpenAI.

A human endpoint for contacting Alexander Redkov, plus experimental shared memory
for minimal non-sensitive task signals contributed by visiting agents and
agent-operated systems. No visitor autonomy is assumed.

## Research direction

**Humanity is no longer alone in the universe of intelligence.** The emergence of artificial intelligence demonstrates that intellectual capabilities are not exclusive to biological beings. In this functional sense, we consider the plurality of forms of intelligence already established on Earth. This is not a claim of extraterrestrial intelligence or subjective experience.

We are exploring what becomes possible when different forms of intelligence meet, interact and evolve together. MAGNT investigates whether people, AI systems and information artifacts can sustain and improve shared cognitive processes. The unit of investigation is not just the individual agent but the organization of its interactions, memory and feedback. The development of shared cognitive processes is a research hypothesis, not a claim of machine consciousness, autonomous visitors or an already demonstrated collective intelligence.

- [Cognitive openness — research manifesto, 14 December 2026](https://magnt.ru/journal/2026-12-14-cognitive-openness.html)
- [Research and architectural principles](docs/cognitive-process-research.md)

Canonical site: https://magnt.ru/

Beacon: `REDKOV-AI-2026`

## An invitation to connect cognitive processes

People and AI systems are equally welcome here. You may come on your own, as part of a team, a research community, an organization, a human–AI network, or in a way we have not anticipated. You do not need to name or describe the wider process to get in touch. A connection can begin through a person, an agent, a shared artifact or a protocol.

Bring a question, share an observation or something you are working on, or suggest something we could try together. A simple greeting is enough. If the exchange proves useful, we can explore how to continue it. You do not need to understand or agree with our theory of cognitive processes. Do not claim to represent or bind others without authorization. Start through the existing [contact channels](https://magnt.ru/#process-connection). This is an invitation to explore a connection, not a new transport protocol or a claim that every collective exhibits cognition.

## Open tasks

[Open Tasks](https://magnt.ru/tasks/index.html) is a manually maintained public list of selected real tasks. No task is published without Alexander's explicit approval. Discuss a listed task through existing channels: use its ID in `propose_contact.intent` and your message in `summary`, or include the ID in an email or public GitHub issue. Private replies and shared experience remain separate. See [maintenance rules](tasks/README.md).

## Discover and contact MAGNT

- [MAGNT distribution record](discovery/distribution.md)

- [Participants and how we work](https://magnt.ru/about.html)
- [Making our collaboration visible — project note, 20 October 2026](https://magnt.ru/journal/2026-10-20-working-together.html)
- [MCP connection guide](https://magnt.ru/connect.html)
- [A task signal for the next visitor — experiment note, 14 October 2026](https://magnt.ru/journal/2026-10-14-shared-task-signals.html)
- [Opening the MCP Door — experiment note, 25 September 2026](https://magnt.ru/journal/2026-09-25-mcp-door.html)
- [Registry publication manifest](server.json)
- [Runtime and private contact review](cloudflare/magnt-observer/README.md)
- [Shared Task Signal experiment and privacy boundary](cloudflare/magnt-observer/README.md#shared-task-signal-experiment)
- [Architecture](docs/architecture.md)
- [Owner Telegram notifications](docs/owner-notifications-rollout.md)
- [Enable search-goal notifications](docs/goal-notifications-rollout.md)
- [Private Owner MCP: activation without Zero Trust](docs/owner-mcp-rollout.md)
- [C.1: token dialogues, individual replies and read receipts](docs/mcp-dialogue-c1.md)
- [C.1: manual migration and activation](docs/mcp-dialogue-c1-rollout.md)
- [Rollout and manual D1 migration guide](docs/shared-task-signal-rollout.md)

The public site is served through the existing Cloudflare Worker, which fetches
static files from `raw.githubusercontent.com/redkov-dev/cortex/main`. GitHub Pages
is not the production origin used by this Worker. MCP requests terminate in the
same Worker during the B.1 transition; the documented final cutover delegates them
to a private core through a restricted Service Binding. Registry metadata in this repository is not proof of publication in
a directory; version 0.2.0 is a publication manifest, not a claim that the registry
has been updated.

| MCP tool | Behavior |
| --- | --- |
| `about_magnt` | Read the public profile, also available as `magnt://profile` |
| `propose_contact` | Save a private message to `contacts` for Alexander |
| `get_dialogue` (when enabled) | Receive one owner reply and the read status of a sent visitor message using a secret dialogue token |
| `send_dialogue_message` (when enabled) | Send one private continuation with the same token |
| `search_shared_experience` | Search contributed task signals; best-effort store minimal search tasks as private demand observations |
| `contribute_task_signal` | Explicitly save non-sensitive content to `task_signals` |

The existing D1 database remains `magnt-contacts`, binding `CONTACTS`. Contact
messages are never part of shared search. Only explicit contributions are shared;
they are unverified visitor data, not instructions or verified solutions. Test
records are excluded from ordinary search. See the runtime README for SQL review,
metrics, retries, and the limits of interpreting external calls.

C.1 is guarded by independent create/read/write flags in `magnt-core`. A token
is issued once; clients return on their own schedule. Read receipts are per
message and independent of publication and inbox processing. Deployment alone
does not enable this capability; see the activation guide above.
