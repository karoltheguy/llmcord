<h1 align="center">
  llmcord
</h1>

<h3 align="center"><i>
  Talk to LLMs with your friends, and have them remember you.
</i></h3>

<p align="center">
  <img src="https://github.com/user-attachments/assets/7791cc6b-6755-484f-a9e3-0707765b081f" alt="">
</p>

llmcord turns Discord into a shared frontend for LLMs. It works with practically
any model, remote or locally hosted, through any OpenAI-compatible API.

This project started as a fork of
[jakobdylanc/llmcord](https://github.com/jakobdylanc/llmcord) and is now
developed independently. It keeps upstream's reply-chain design and config
format, and adds more: the bot follows group conversations, knows who is
talking, and can keep long-term memory about the people it talks to. The code
is split into tested modules and ships as a hardened container image.

## How this differs from upstream llmcord

| | [Upstream llmcord](https://github.com/jakobdylanc/llmcord) | This project |
| --- | --- | --- |
| **Continuing a conversation** | Reply to the bot's message, or post back-to-back messages. | Same, plus @ the bot again without replying and it picks up where you left off with it. |
| **Group chat** | Sees only the reply chain. | Can also read a window of recent channel messages, including from people who never mentioned it. |
| **Who said what** | Messages are prefixed with `<@ID>`. | Messages are prefixed with `<@ID> (Display Name)`, so the model can use names. |
| **Memory** | None. Each reply chain stands alone. | Optional per-user memory in SQLite, with attributed claims, `/memory` and `/forget`. |
| **Deleted messages** | A deleted parent shows a "only using last N messages" warning. | The chain ends quietly at the deleted message. |
| **Code** | One Python file. | Small modules with an offline test suite and opt-in live LLM tests. |
| **Container** | Runs as root, dependencies installed unpinned. | Runs as a non-root user, installs hash-pinned wheels only, works on SELinux hosts, and keeps memory in a named volume that also works under rootless podman. Prebuilt images on GHCR and Docker Hub. |

Setting `implicit_public_chaining: false` and leaving memory and recent context
off gives you behavior close to upstream.

## Features

### Conversations

**Reply chains.** @ the bot to start a conversation and reply to continue. The
reply chain is the conversation history, and it lives in Discord. You can:

- Branch conversations endlessly
- Continue other people's conversations
- @ the bot while replying to ANY message to pull it into the conversation
- Create a [thread](https://support.discord.com/hc/en-us/articles/4403205878423-Threads-FAQ)
  from any message and @ the bot inside to continue there

**Continue without replying.** In a server channel, if the message right before
yours is your own or the bot's answer to you, a fresh @ mention continues that
conversation instead of starting over. Back-to-back messages from the same user
are always chained, so the bot sees all of them. Turn this off with
`implicit_public_chaining: false`.

**DMs.** Conversations continue automatically, no reply needed. @ the bot to
start fresh, or reply to any earlier message to continue from there.

**Group chat awareness.** Set `recent_context_messages` above `0` and the bot
also reads that many recent messages from the channel (within
`recent_context_window_hours`) and merges them with the reply chain in
chronological order. This lets it follow a discussion it was only pulled into
at the end. Messages from other bots are skipped.

**Names, not just IDs.** Every user message reaches the model as
`<@123456789> (Display Name): message`. The model can address people by name
and still mention them with `<@ID>`.

---

### Per-user memory

Off by default. When enabled, a second, cheaper model reads each exchange after
the bot replies and records durable facts. Those facts are injected into the
system prompt on later messages, in any channel or DM.

Two kinds of thing get stored:

- **Self-memory**: what you have told the bot about yourself (preferences,
  background, ongoing projects). Each extraction pass merges new facts into what
  is already stored instead of appending forever.
- **Attributed claims**: statements you made about other people, stored with you
  as the source and them as the subjects. A claim is phrased as "says that..."
  and never treated as fact. The bot records who said it.

What the bot sees in a conversation:

| Memory | When it is injected |
| --- | --- |
| Your own self-memory | Always |
| Claims you made about people in this conversation | Always |
| Other participants' self-memory | Only with `memory_shared: true` |
| Claims others made about people in this conversation | Only with `memory_shared: true` |

`memory_shared` is off by default because someone's memory can hold things they
told the bot privately in DMs. When the combined memory is too long, the least
relevant blocks are dropped first: other participants' memory, then the oldest
claims.

**Slash commands** (replies are only visible to you):

- `/memory` shows your self-memory and the claims you have made about others.
- `/forget` deletes your self-memory, every claim you made, and every claim
  anyone made about you. It asks for confirmation first, and an extraction pass
  that was already running when you confirmed cannot write your data back.

---

### Model switching with `/model`

![image](https://github.com/user-attachments/assets/568e2f5c-bf32-4b77-ab57-198d9120f3d2)

Admins can switch models at runtime. Anyone can run `/model` to see the current
one. Works with remote providers such as
[OpenRouter](https://openrouter.ai/models),
[OpenAI](https://platform.openai.com/docs/models),
[xAI](https://docs.x.ai/docs/models),
[Google](https://ai.google.dev/gemini-api/docs/models),
[Groq](https://groq.com) and [Mistral](https://mistral.ai), local servers such
as [LM Studio](https://lmstudio.ai), [Ollama](https://ollama.com),
[vLLM](https://github.com/vllm-project/vllm) and llama.cpp, or anything else
that speaks the OpenAI `/v1/chat/completions` API.

---

### And more

- Image attachments for vision models (gpt-5, grok-4, claude, gemini, etc.)
- Text file attachments (.txt, .py, .c, etc.)
- Customizable personality through the system prompt, with `{date}` and `{time}` tags
- Streamed responses that turn green when complete and split automatically when too long
- Hot-reloading config: most settings apply on the next message without a restart
- Warnings when limits are hit, like "⚠️ Only using last 25 messages"
- Users, roles and channels allow and block lists, plus admin users
- Size-capped, lock-protected message cache to keep Discord API calls down
- Fully asynchronous

## Quick start

1. Clone the repo:

   ```bash
   git clone https://github.com/karoltheguy/llmcord
   cd llmcord
   ```

2. Create a Discord bot at
   [discord.com/developers/applications](https://discord.com/developers/applications).
   Generate a token under the "Bot" tab and enable **MESSAGE CONTENT INTENT**.

3. Configure the bot. `config-example.yaml` lists every setting with comments.
   Either fill in `config.yaml` directly, or keep secrets out of it and put them
   in a `.env` file. The shipped `config.yaml` already reads these variables:

   ```bash
   DISCORD_BOT_TOKEN=...
   DISCORD_CLIENT_ID=...
   OPENROUTER_API_KEY=...
   ```

4. Run it, one of three ways:

   **Python** (3.13 recommended):

   ```bash
   python -m pip install -U -r requirements.txt
   python llmcord.py
   ```

   **Docker Compose or podman-compose** (recommended):

   ```bash
   docker compose up -d
   ```

   The repo is mounted read-only, so edits to `config.yaml` are picked up live.
   Memory lives in the named `llmcord-data` volume. Host networking is on so the
   container can reach a local Ollama or LM Studio on `localhost`.

   **Prebuilt image**, rebuilt on every push to `main`:

   ```bash
   docker run -d --network host --env-file .env \
     -v ./config.yaml:/app/config.yaml:ro,z \
     -v llmcord-data:/app/data \
     ghcr.io/karoltheguy/llmcord:latest
   ```

   Also published as `docker.io/carolouellet/llmcord:latest`.

5. The invite URL is printed in the log at startup once `client_id` is set.

## Configuration

> Any setting can be read from an environment variable by appending `_env` to
> its name, for example `bot_token_env: DISCORD_BOT_TOKEN`. Variables in a
> `.env` file next to the bot are loaded automatically.

Settings are re-read on every message. The exceptions are `bot_token`,
`client_id`, `status_message`, `memory_enabled` and `memory_db_path`, which need
a restart.

### Discord settings

| Setting | Description |
| --- | --- |
| **bot_token** | Your Discord bot token. Enable "MESSAGE CONTENT INTENT" on the bot. |
| **client_id** | Found under the "OAuth2" tab of your bot. Used to print the invite URL. |
| **status_message** | Custom message on the bot's profile.<br /><br />**Max 128 characters.** |
| **max_text** | Maximum text in a single message, including text attachments.<br /><br />Default: `100000` |
| **max_images** | Maximum image attachments in a single message.<br /><br />Default: `5`<br /><br />**Only applies to vision models.** |
| **max_messages** | Maximum messages sent to the model per request, counting the reply chain and recent context together. The oldest are dropped.<br /><br />Default: `25` |
| **use_plain_responses** | Use plain text instead of embeds. Plain text has a shorter limit, so replies split more often.<br /><br />Default: `false`<br /><br />**Also disables streaming and warnings.** |
| **allow_dms** | Set to `false` to disable DMs for everyone but admins.<br /><br />Default: `true` |
| **permissions** | Allow and block lists for `users`, `roles` and `channels`, each with `allowed_ids` and `blocked_ids`. `users.admin_ids` lists admins, who can switch models and DM the bot even when `allow_dms` is `false`.<br /><br />**An empty `allowed_ids` allows everyone in that category.**<br /><br />**Role and channel permissions do not affect DMs.**<br /><br />**[Category](https://support.discord.com/hc/en-us/articles/115001580171-Channel-Categories-101) IDs work for channels.** |

### Conversation settings

| Setting | Description |
| --- | --- |
| **implicit_public_chaining** | When `true`, an @ mention in a server channel continues the conversation if the previous message is yours or the bot's reply to you. Set to `false` for upstream behavior, where only replies and back-to-back messages chain.<br /><br />Default: `true` |
| **recent_context_messages** | How many recent channel messages to read alongside the reply chain. `0` turns it off.<br /><br />Default: `0`<br /><br />**Everything read is sent to your model provider, including messages from people who never mentioned the bot.** |
| **recent_context_window_hours** | Recent messages older than this are ignored.<br /><br />Default: `24` |

### LLM settings

| Setting | Description |
| --- | --- |
| **providers** | Each provider needs a `base_url` and optionally an `api_key`. Popular ones are included in `config-example.yaml`.<br /><br />**Only OpenAI `/v1/chat/completions` compatible APIs are supported.**<br /><br />**Use `extra_headers`, `extra_query` or `extra_body` for providers that need extra HTTP data. See `azure-openai` for an example.** |
| **models** | Models in `<provider>/<model>: <parameters>` format. They show up as `/model` autocomplete suggestions, and parameters are passed through to the API (e.g. `reasoning_effort`, or OpenRouter `tools`).<br /><br />**The first model is the default at startup.**<br /><br />**Add `:vision` to a model name to force image support if it is not detected.** |
| **system_prompt** | Customize the bot's behavior. Leave blank for none.<br /><br />**`{date}` and `{time}` are replaced with the host's current date and time.**<br /><br />**Recommended: tell the model that `User messages are prefixed with <@ID> (Display Name). Use <@ID> to mention users.`** |

### Memory settings

| Setting | Description |
| --- | --- |
| **memory_enabled** | Set to `true` to store and inject per-user memory.<br /><br />Default: `false` |
| **memory_model** | The `<provider>/<model>` that extracts memory after each reply. **Nothing is recorded until this is set**, even with `memory_enabled: true`. A small, cheap model works; see [Testing a memory model](#testing-a-memory-model). |
| **memory_db_path** | Path to the SQLite database.<br /><br />Default: `data/memory.db`<br /><br />**In the container only `/app/data` is writable, so keep it under `data/`.** |
| **memory_shared** | When `true`, the bot also sees other participants' memory and the claims others made about them.<br /><br />Default: `false` |
| **max_memory_text** | Maximum size of one memory block, and of the stored self-memory.<br /><br />Default: `2000` |
| **max_memory_total** | Maximum size of all injected memory combined.<br /><br />Default: `6000` |
| **memory_extraction_max_messages** | How many recent messages each extraction pass reads.<br /><br />Default: `8` |
| **memory_max_claims_per_extraction** | Maximum claims about other people one pass can record.<br /><br />Default: `20` |
| **memory_extraction_prompt** | Replaces the built-in extraction prompt. It must return the same JSON shape as the default in `memory_extract.py`.<br /><br />**Leave blank to use the default.** |

## Privacy

Worth knowing before you turn features on in a shared server:

- **Everything in the conversation goes to your model provider**: the reply
  chain, recent channel context if enabled, and injected memory.
- **Memory extraction goes to the `memory_model` provider**, which can differ
  from the chat model.
- **Memory is stored in plain SQLite** at `memory_db_path`. Anyone with access
  to the host or volume can read it.
- **Recent context includes bystanders.** With `recent_context_messages` above
  `0`, messages from people who never talked to the bot are sent to the model
  and can feed memory extraction.
- **Users can see and delete their data** with `/memory` and `/forget`.

## Troubleshooting

**"cannot open the memory database" at startup.** The error names the path, the
UID the bot runs as, and whether the directory exists and is writable. In a
container the bot runs as UID 1000 and can only write to `/app/data`. A host
bind mount that UID 1000 cannot write to (common under rootless podman) will
fail; use the named volume from `docker-compose.yaml` instead.

**Upgrading from a version that bind-mounted `./data`.** Copy your existing
`data/memory.db` into the `llmcord-data` volume before starting the new
container, or memory will start empty.

**The bot ignores images.** Vision is detected from the model name. Add
`:vision` to the end of the model name in `models` to force it.

**Memory stays empty.** Check that both `memory_enabled` and `memory_model` are
set, and look for "Error while updating user memory" in the log.

## Development

```text
llmcord.py          Discord events, message chain building, streaming replies
conversation.py     Chaining rules, recent-context selection, name prefixes
prompt.py           System prompt and memory block assembly
memory_store.py     SQLite store for self-memory and attributed claims
memory_extract.py   Extraction prompt and parsing of the model's JSON
memory_commands.py  /memory and /forget logic
permissions.py      Allow and block list checks
models.py           Provider/model parsing and vision detection
config.py           YAML loading and _env resolution
```

Run the offline test suite:

```bash
pip install --require-hashes -r requirements-dev.lock
pytest
```

### Testing a memory model

Live tests call a real LLM and cost tokens, so they are opt-in:

```bash
export LLMCORD_E2E_BASE_URL=https://openrouter.ai/api/v1
export LLMCORD_E2E_API_KEY=sk-...
export LLMCORD_E2E_MODEL=openai/gpt-4o-mini
pytest -m live
```

They double as a fitness check for a candidate `memory_model`. A model that
fails `test_extraction_ignores_transient_chatter` is summarizing chatter instead
of recording durable facts, and will fill memory with noise. Point the
variables at a local server to test for free.

### Dependencies

`requirements.txt` and `requirements-dev.txt` declare what the project needs.
The `.lock` files pin every resolved version with hashes, and the Docker image
and CI install only from them. Regenerate both after changing either
declaration file:

```bash
uv pip compile --generate-hashes --python-version 3.13 --only-binary :all: \
  requirements.txt -o requirements.lock
uv pip compile --generate-hashes --python-version 3.13 --only-binary :all: \
  requirements.txt requirements-dev.txt -o requirements-dev.lock
```

### Commits

Commits follow Conventional Commits with a lowercase description of at most 72
characters, such as `fix(memory): keep claims after a restart (fixes #12)`.
Enable the checked-in hook once per clone so git checks the subject before it
commits:

```bash
git config core.hooksPath .githooks
```

CI runs the same check on every pull request.

## Credits

Based on [llmcord](https://github.com/jakobdylanc/llmcord) by jakobdylanc,
which this project was forked from. Both are licensed under the
[MIT License](LICENSE.md).
