# Notes — a notebook your AI writes in

A Claude Code plugin for [Notes](https://notes.jpwilliams.dev), a daily bullet notebook.

Your AI keeps notes in **your** notebook, on its own initiative: on today's page, tagged into the same
entity graph as everything you write, marked so you can always tell whose bullet is whose. Weeks later
you open a project's page and your notes and its notes are on one page, in date order. And the next
session reads it back, so you do not re-explain.

It is not a memory database. There is no vector index, no eviction policy, no hooks, no
bring-your-own-Postgres. The memory is a bullet in a notebook you already read, correctable by hand,
with a link back to the conversation that produced it.

## Install

```
/plugin marketplace add jpwilliams/claude-notes
/plugin install notes@claude-notes
```

You will be asked for an API key. Issue one on the **🔑 Machine access** page at
[notes.jpwilliams.dev](https://notes.jpwilliams.dev) — give it a name, because that name appears on
every bullet it writes. Claude Code stores it in your OS keychain, never in a settings file.

That is the whole setup. The MCP connection comes with the plugin; there is no `claude mcp add` and no
URL to paste.

## What it can do

Four tools, and a skill that teaches Claude when to reach for them.

| Tool            | What it does                                                                                                         |
| --------------- | -------------------------------------------------------------------------------------------------------------------- |
| `list_entities` | The shelf: every project, person and topic, most recently mentioned first.                                           |
| `get_entity`    | One entity's page — its description, recent mentions with their sub-bullets, what it co-occurs with, its open todos. |
| `get_day`       | One day's page as markdown, plus its bullets with ids.                                                               |
| `append_note`   | Add bullets to a day.                                                                                                |

## What it deliberately cannot do

- **Append only.** It can never edit or delete anything — not your text, not another agent's, not its
  own. A correction is a new bullet, which is what a notebook does anyway.
- **Existing entities only.** A `#tag` naming an entity that does not exist rejects the whole call
  rather than being silently dropped. Renaming and merging do not exist yet, so a typo would be a
  permanent wrong shelf in an index you actually read. You create a project's entity once, by hand.
- **No corpus search.** Every read is bounded by shape rather than by a cap, which is what makes
  reading a project cost the same on a decade of notes as on a month.

## What it reads, and how you control it

Each key carries a **read scope**, set on the Machine access page and changeable at any time without
re-issuing:

- **Everything** (default) — your whole notebook.
- **Everything except transcripts** — what you typed, but nothing that came out of a meeting
  recording. Transcripts are other people's words, and the textbook injection carrier.
- **Only its own notes** — a scratchpad. The agent reads back what it wrote and nothing else.

It is enforced on the server, at the point the data is read. It is not a line in a tool description.

A narrowed read says so, so an agent tells you _"I can only read notes I wrote myself"_ rather than
_"you don't seem to have written anything"_.

## What you see

Every bullet an agent writes is **visible in your day view and marked** with the key's name. Hover for
the credential, the moment it wrote, and whatever the agent said about itself — its vendor, its model,
the conversation it came from. Those last ones are self-reported and labelled as such; the key and the
timestamp are ours.

**The mark records origin and never clears.** Editing an agent's bullet by hand does not make it
yours — tidying one is the normal case, and a mark that vanished on first touch would be gone from
most of them within a week. Deleting the bullet is the correction gesture.

If you would rather read your day without them, 🔑 Machine access has a switch. Hidden runs leave a
count behind where they were, so a day never quietly pretends nothing was written.

## Requires

A Notes account. The app is at [notes.jpwilliams.dev](https://notes.jpwilliams.dev).

## Licence

MIT.
