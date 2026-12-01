# Breakthrough

Connects your AI assistant (like Claude, ChatGPT or Cursor) to a living playbook distilled
from your sales calls, so it always has the right context and knows what works best across
your organization, without you having to manage any of it yourself.

Everything is scoped to your own Breakthrough organization. The plugin reads your data and
can add or update contacts when you ask; it never posts, sends, or publishes anything on your
behalf.

## Install

The plugin is distributed through the public GitHub marketplace repository
[`breakthroughsales/plugin`](https://github.com/breakthroughsales/plugin). Adding that
marketplace is normally a per-account step, so each person does it once — a teammate having
it does not put it on your account.

The exception is a **Cursor team**, where an admin can make it available to the whole team.

Skills and tools install together wherever the host supports plugins — Claude and Cursor
from this repository, ChatGPT from the ChatGPT plugin directory (see below). Claude works
either way, desktop or web.

### Claude Desktop and claude.ai

1. **Customize** in the left nav, then the **Plugins** tab.
2. **Add** (top right) → **Add marketplace**.
3. **Add from a repository** (not **Browse Anthropic sources**).
4. In **URL**, enter `https://github.com/breakthroughsales/plugin`, then **Sync**.
5. Breakthrough installs from the marketplace on its own, which takes a few seconds. If it
   has not appeared under **Yours** after a minute, open **Discover** and click **Add** on
   the Breakthrough card.
6. In Claude Desktop, quit and reopen the app so the change takes effect.

To check which release you are on, **Add** → **Manage marketplaces** shows the exact commit
it last synced. Compare it against the newest commit on
[`breakthroughsales/plugin`](https://github.com/breakthroughsales/plugin/commits/main).

### Claude Code

```bash
claude plugin marketplace add breakthroughsales/plugin
claude plugin install breakthrough@breakthrough
```

Or interactively: `/plugin marketplace add breakthroughsales/plugin`, then `/plugin`.

### ChatGPT

Install Breakthrough from the ChatGPT plugin directory:
<https://chatgpt.com/plugins/plugin_asdk_app_6ac60755990481918de6a1f3b22dcf8e>. Click
**Install plugin** and sign in to Breakthrough. The plugin includes the connector, so there is
no separate connector step. Don't add this repository as a marketplace in ChatGPT or Codex:
the directory version is the one OpenAI reviews and keeps up to date.

### Cursor

1. **Customize** in the left nav, then **Plugins**.
2. **+ Add** → **From GitHub Repository**.
3. In **Repository**, enter `https://github.com/breakthroughsales/plugin`.
4. Set **Scope** to **User** for just you, or **Team** to make it available to your Cursor
   team, then **Import**.
5. Open **Breakthrough** and click **Add to Cursor**.
6. Quit and reopen Cursor so the change takes effect.

Cursor bundles rules, skills, subagents, commands, MCP servers and hooks into one
installable package, so the skills and the MCP server arrive together as they do on Claude.

### First run

Whichever host you use, it connects to Breakthrough automatically once enabled; the first
request opens a browser window to sign in. If you have already added Breakthrough as a
custom connector, the plugin reuses that existing connection rather than adding a second
one.

## Skills

Your assistant selects these from your request, so you rarely need to type one. Command
names differ by surface: in Claude Desktop and claude.ai they are unprefixed
(`/answer`), while Claude Code namespaces them per plugin
(`/breakthrough:answer`).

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

`gather-context` is the exception: it sets `disable-model-invocation: true`. It's a
subroutine the answering skill runs first, not something a user asks for,
and leaving it auto-selectable made it compete with every other skill on each
prospect-related request. You can still run it directly to preload an account before a
working session.

## What it does not do

This brings Breakthrough's **reasoning** to your assistant against the same production
data. It is not a second Breakthrough client. It cannot write into Breakthrough chat threads, or
create and save Breakthrough Documents. Drafts go to your conversation or to local files.

Web search uses the assistant's own built-in search.

Emails, LinkedIn messages, and call notes are written by your assistant in its own
formats, from the context the plugin loads. Nothing is ever sent on your behalf.

## Authentication

**Normally** you sign in through the browser on first use. Nothing to configure.

**Without a browser** — for automated or headless setups, email
support@breakthroughsales.io.

## Troubleshooting

**"Repository not found" when adding the marketplace.** Check the owner. It is
`breakthroughsales/plugin`; `breakthrough/plugin` does not exist.

**A teammate has it and you don't see it.** Adding a marketplace is normally per account,
not per company, so add it yourself with the steps above. The exception is a Cursor team
whose admin has added it — there it arrives without you adding the
marketplace yourself, and if it has not, ask the admin rather than adding your own copy, since
two sources registering a plugin of the same name collide.

**"Failed to add marketplace" in Claude Desktop.** Usually stale local state, not a problem
with the repository. Claude Desktop caches the marketplace list and does not notice changes
made on claude.ai until it restarts, so it can refuse an add that collides with a
registration the server no longer has. Quit and reopen Claude Desktop, then look before you
add — the plugin may already be there. Marketplaces are stored per account, not per device,
so adding on either surface is enough for both.

**"Source manifest was not found at any supported path" when importing.** Leave **Path**
and **Branch, tag, or commit** empty. "Repository root" is the label an existing import
displays for an empty path, not a value to type — typing it makes the importer look under a
literal `Repository root/` directory and every manifest path misses.

**`421` from `/mcp` while `/health` returns `200`.** Not an auth failure — the request
is being rejected before it reaches authentication. Report it to the Breakthrough team
rather than regenerating tokens.

**"Couldn't register with Breakthrough's sign-in service."** The client tried to register
itself with our sign-in service, which we do not allow — it should be using the client id the
plugin ships. Plugin 0.20.2 and later declare it, so updating fixes this. To connect without
updating, or when adding the MCP server on its own, open the connector's settings and enter
`breakthrough-mcp` as the **OAuth Client ID** and leave the other fields empty.

**Every tool returns `{"status": "skipped", "reason": "missing_or_invalid_license_context"}`.**
The session is not authenticated against Breakthrough. Confirm with `whoami` — the
returned `license_id` will be missing.

**Every tool returns `{"status": "no_account"}`.** You signed in, but you don't have a
Breakthrough account yet. Create one at the `sign_up_url` it gives you (your email is
filled in), signing up with the same Google or Microsoft account you connected with.
Then ask again; you don't need to reconnect.

**Changed a skill and nothing happened.** Skill edits apply immediately. Changes to the
plugin's server or manifest configuration need `/reload-plugins` or a restart.

## Reporting problems

Send the failing request and what you expected to the Breakthrough team. Skill and tool
behaviour is versioned with the plugin, so include the version shown on the plugin's page.
