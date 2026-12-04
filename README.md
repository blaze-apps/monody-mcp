# monody for Claude Code and Codex

[monody](https://monody.ai) is a DAW (digital audio workstation) for Mac and Windows with an MCP server built into the app. MCP (Model Context Protocol) is the standard way an AI app works with another app. Through it, Claude Code or Codex on the same computer can read the session you have open and edit it: notes, sounds, devices, routing, automation and the mix.

Each `run_commands` call is one all-or-nothing transaction and one labeled undo step in the app, so Undo walks back exactly what the model did.

This repository holds:

- [Six skills for Claude Code](#skills) in [`skills/`](skills): checks for the mix, kick against bass, loudness and the notes, an arrangement map, and one that shapes synth sounds.
- The setup guide for the server, on this page.

The server ships inside the monody desktop app, which is commercial and closed source.

- Setup guide: https://monody.ai/mcp
- The skills, with logs of their test runs: https://monody.ai/skills
- Download: https://monody.ai/download
- Plans: https://monody.ai/pricing

## Skills

Each skill is a folder with one `SKILL.md` file. Its description tells Claude when to use it; its steps tell Claude which of monody's tools to call, what to look for in the answers and how to write the report.

| Skill | What it does | Changes the session |
|---|---|---|
| [`checking-mix`](skills/checking-mix/SKILL.md) | Level, masking and stereo problems, per track and per section, with the number behind each one | No |
| [`checking-kick-and-bass`](skills/checking-kick-and-bass/SKILL.md) | Whether the kick and the bass share an octave, their timing, and the bars where they clash | No |
| [`checking-loudness`](skills/checking-loudness/SKILL.md) | Integrated LUFS and true peak against a delivery target, and what to change first | No |
| [`checking-notes`](skills/checking-notes/SKILL.md) | Notes out of key, wrong chords, the bass against the chords, doubled or stuck notes and range, with bars | No |
| [`mapping-arrangements`](skills/mapping-arrangements/SKILL.md) | Sections bar by bar, what enters and leaves, and the longest stretch where nothing changes | No |
| [`designing-sounds`](skills/designing-sounds/SKILL.md) | Turns a request in words ("rounder", "glassier", "more grit") into a preset and settings on monody's synths, lists every setting it moved, then measures | Yes, in undoable steps |

The five that only read never change the session: a fix is your next request. We ran each skill in Claude Code against monody and kept the logs. The test songs, what each skill found and what it got wrong are on [Claude Skills for monody](https://monody.ai/skills); the format itself, and music skills by other people, are in [Claude Skills for music production](https://monody.ai/blog/claude-skills-for-music-production).

### Install them in Claude Code

All six at once, as a plugin:

```sh
claude plugin marketplace add blaze-apps/monody-mcp
claude plugin install monody@monody-mcp
```

Or one at a time: copy a folder from [`skills/`](skills) into `~/.claude/skills/`, so the file sits at `~/.claude/skills/checking-mix/SKILL.md`. For one project only, use that project's `.claude/skills/` folder. Five are also ZIP downloads on [monody.ai/skills](https://monody.ai/skills); `mapping-arrangements` is in [the skills guide](https://monody.ai/blog/claude-skills-for-music-production#one-to-copy-an-arrangement-map).

With monody open and connected (see [Connect Claude Code](#connect-claude-code)), ask in your own words: "check the mix", "is the kick fighting the bass?", "is this loud enough to export?", "check the notes", "map the arrangement". You can also type a skill's name after a slash: `/checking-mix` for a copied folder, `/monody:checking-mix` for the plugin.

Each folder holds one file. Read it before you install it: Anthropic advises using skills "only from trusted sources" ([Agent Skills overview](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)).

The skills run in Claude Code. A connector added on claude.ai or in Claude's phone apps is reached from Anthropic's cloud, and monody's server listens only on your own computer.

## What you need

- **monody** for Mac or Windows, 0.9.9 or later.
- **A monody plan that includes MCP:** Lifetime (one-time), Pro or Studio.
- **Claude Code or Codex on your own plan.** Calls made over MCP use your own Claude or ChatGPT plan and do not spend monody's AI credits.

## How it connects

| | |
|---|---|
| Transport | Streamable HTTP, stateless |
| Endpoint | `http://127.0.0.1:<port>/mcp` (the app takes the first free port from 8710) |
| Protocol version | `2025-06-18` (`2025-03-26` is also accepted) |
| Auth | `Authorization: Bearer <key>`; the app creates the key |
| Capabilities | Tools |

The server listens only on your computer's loopback address. A client on another machine, or a chat app in a browser or on a phone, cannot reach it directly.

In monody, open **Settings → Claude & Codex**. That page has the details for each app, each with its own Copy button. The address and the key are your own, so copy them from the app, not from this page. Keep monody open on the same computer while you work.

## Connect Claude Code

1. In **Settings → Claude & Codex**, pick **Claude Code** and copy the line. It looks like this:

   ```sh
   claude mcp add --transport http --scope user monody http://127.0.0.1:8710/mcp \
     --header "Authorization: Bearer <your key>"
   ```

2. Paste it into Terminal on a Mac, or PowerShell on Windows, and press Return.
3. Start `claude` and ask about your project.

`--scope user` makes monody available from any folder. To check the connection, type `/mcp` inside Claude Code or run `claude mcp list`: monody should be listed as connected. "Added" only means the configuration was saved. If you added monody before, run `claude mcp remove monody` first, then paste the new line.

## Connect Codex

1. In Codex, open **Settings → MCP servers → Add server** and choose **Streamable HTTP**.
2. Fill in the name `monody`, the URL, and one header: the key `Authorization` with the value `Bearer <your key>`. **Settings → Claude & Codex** in monody shows each of these with its own Copy button.
3. Save, restart Codex, and ask about your project.

Codex in a terminal or an editor reads the same settings. There you can add the lines monody shows to `config.toml`, in the `.codex` folder of your home folder, instead:

```toml
[mcp_servers.monody]
url = "http://127.0.0.1:8710/mcp"
http_headers = { Authorization = "Bearer <your key>" }
```

Codex may ask for your approval before it runs a monody tool.

## Another app

Any app on the same computer that can connect to an MCP server over streamable HTTP and send a header can use the URL and the `Authorization` header from **Settings → Claude & Codex → Another app**.

Keep the key private: whoever has it can change your projects. **New key** on the same page replaces the key and disconnects apps that use the old one.

## Tools

| Tool | What it does |
|---|---|
| `get_project` | Reads the session: tempo, tracks, clips, notes, device chains, automation, routing and transport. A large project comes back as an overview first |
| `get_reference` | Reads monody's reference by topic: the commands, the device schemas, the preset sounds and the guides |
| `get_selection` | Reads what you have selected in the app |
| `run_commands` | Applies a batch of monody commands as one labeled, undoable transaction; all or nothing |
| `action_history` | Groups several calls into one action, and lists, undoes or redoes those actions |
| `undo` / `redo` | Steps through history, yours and the model's |
| `transport` | Play, stop, seek, set the loop |
| `apply_sound_preset` | Puts one of monody's preset sounds, or a random one, on a MIDI track |
| `find_sounds` / `audition_sounds` | Searches the preset sounds by role and register, and renders up to three of them on your own notes to compare |
| `search_library` / `describe_library_sound` / `list_library_kits` | Searches the drum and sample library and lists the factory kits |
| `search_plugins` / `describe_plugin` / `search_plugin_presets` | Searches your installed plugins and reads their parameters and presets |
| `render_wav` | Renders the song to a WAV file in the project folder |
| `analyze_mix` | Renders the song and measures it for release: LUFS, true peak, balance, masking, sections |
| `analyze_range` | Measures one range of the song in a private render |
| `master_to_target` | Adjusts loudness toward a target as one undoable step and reports the measured result; `mode: "tonal"` can also add one gentle EQ (at most 3 dB) |
| `separate_stems` | Separates one audio clip into vocals, drums, bass and other, then adds the parts you choose as new tracks in one undoable step |

The server lists more tools than this table. Your client's tool list shows the full set for your version of the app.

The server sends a short core of rules when a client connects. The full command reference, the device schemas and the sound list are read on demand with `get_reference`, so long instructions are not cut off by the client.

## How edits behave

- **Checked before they apply.** Commands are validated first. If one command in a `run_commands` batch fails, nothing is applied and a structured error comes back for the model to fix.
- **One call, one undo step.** Each successful call is a single labeled step in the app's history, attributed to the AI. A request that takes several calls is several steps unless the client groups them with `action_history`.
- **Visible in the app.** The edits land in the session you have open. You can see them, play them and change them by hand.
- **Deterministic renders.** Offline renders are bit-exact, and the app's test suite checks them against a golden render.

## Try one change first

Work on a copy: **Project → Save a copy…**, then **Save and open copy**.

Ask the model to read without changing anything:

> Read the current project without changing anything. Tell me its name, the track names and their current volume settings, and which tracks have volume automation. Then wait.

Check the answer against the app, then ask for one small edit:

> Read the project again, then lower only "[track name]" by 3 dB in a single run_commands call. If the name is ambiguous, its volume is automated, or the change is refused, stop and explain. Report the before and after values, then wait.

Listen, and use Undo in monody if you don't want it.

More requests once that works:

- "Route the drums to a new bus and put a bus compressor on it."
- "Add a tempo-synced delay to the lead, dotted eighth, mostly dry."
- "Analyze the mix for streaming and tell me the three biggest problems."

For a whole session with its log, see [Can Claude mix and master a song?](https://monody.ai/blog/can-claude-mix-and-master) and, for Codex, [Codex for music production](https://monody.ai/blog/codex-for-music-production).

## Limits

- The server listens only on your own computer. A client on another machine, a chat app in a browser or a phone app cannot reach it.
- Tool calls need a Lifetime, Pro or Studio plan.
- `master_to_target` may miss its target. Read the measured LUFS and true peak, and listen before you keep the change.
- `separate_stems` needs a one-time model download that you start in the app, and separation is an estimate: sounds can spill between parts.
- A plugin's parameters are read on demand. One device can have at most 48 automated or macro-driven parameters.
- The skills read settings, notes and numbers from renders. They do not listen: whether the hook should sit higher or the bass should duck is a call for someone who can hear it.

## Other DAWs

This server drives monody only. For Ableton Live, REAPER and other DAWs, community-built MCP servers exist; monody's guides compare them: [DAW MCP servers compared](https://monody.ai/blog/daw-mcp-servers), [Claude and Ableton Live](https://monody.ai/blog/ableton-mcp), [Claude and REAPER](https://monody.ai/blog/reaper-ai-workflows), [Claude for music production](https://monody.ai/blog/claude-for-music-production).

## Support

Email support@monody.ai. Please don't paste your key into an issue.

## License

The skills and this page are under the [MIT license](LICENSE). The monody app is commercial software with its own terms.

monody is not affiliated with Anthropic or OpenAI. Claude is a trademark of Anthropic; Codex and ChatGPT are trademarks of OpenAI.
