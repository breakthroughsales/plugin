# Breakthrough

Connects your AI assistant (like Claude, ChatGPT or Cursor) to a living playbook distilled
from your sales calls, so it always has the right context and knows what works best across
your organization, without you having to manage any of it yourself.

Everything is scoped to your own Breakthrough organization. The plugin reads your data and
can add or update contacts when you ask; it never posts, sends, or publishes anything on your
behalf.

## Set up

Setup steps for Claude, ChatGPT, Cursor and Notion are at
[breakthroughsales.io/mcp](https://www.breakthroughsales.io/mcp). Each person adds Breakthrough once on their own
account, then signs in to Breakthrough in the browser the first time it is used.

## Skills

Your assistant selects these from your request, so you rarely need to name one.

| Skill | What it does | Backing tools |
| --- | --- | --- |
| `gather-context` | shared prelude: resolve entities, pull evidence and playbook | `whoami`, `resolve_prompt_context`, `contact_profile`, `business_profile`, transcript tools, `sales_playbook` |
| `answer` | answers questions needing judgment across the data, and gathers the context for anything you ask the assistant to write (an email, a LinkedIn message, call notes) | via gather-context |
| `find-contact` | looks up one person | `contact_profile` |
| `find-business` | looks up one company | `business_profile` |
| `research-transcripts` | searches and reads call transcripts | `search_transcripts`, `contact_transcripts_list`, `call_transcript_conversation` |
| `import-contact` | adds a new person | `import_contact` |
| `refresh-contact` | re-pulls an existing person's details | `refresh_contact` |

Because the assistant selects skills by comparing their descriptions, each description carries
literal trigger phrasings and explicit hand-offs to its siblings — a description that only
describes itself competes with every neighbour.

`gather-context` is the exception: the assistant does not select it on its own. The answering
skill runs it first, so it never competes with the other skills.

## What it does not do

This brings Breakthrough's **reasoning** to your assistant against the same production
data. It is not a second Breakthrough client. It cannot write into Breakthrough chat threads, or
create and save Breakthrough Documents. Drafts go to your conversation or to local files.

Web search uses the assistant's own built-in search.

Emails, LinkedIn messages, and call notes are written by your assistant in its own
formats, from the context the plugin loads. Nothing is ever sent on your behalf.

## Troubleshooting

**Every tool answers `missing_or_invalid_license_context`.** The session is not signed in to
Breakthrough. Ask the assistant to run `whoami`; the `license_id` will be missing.

**Every tool answers `no_account`.** You signed in, but you don't have a Breakthrough account
yet. Create one at the `sign_up_url` it gives you, with the same Google or Microsoft account
you signed in with. Then ask again.

For anything else, email support@breakthroughsales.io.

## Reporting problems

Send the failing request and what you expected to the Breakthrough team. Skill and tool
behaviour is versioned with the plugin, so include the version shown on the plugin's page.
