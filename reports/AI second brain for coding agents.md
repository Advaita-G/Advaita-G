# Keep your second brain in plain files

**The short answer: keep using Obsidian, but treat it as the screen you read your notes on, not as the brain itself. The brain is a folder of plain text notes kept in git.** Claude Code and Codex CLI can both read and edit that folder directly. A small free add-on called basic-memory lets both of them search it well. This setup costs $0, keeps your notes on your own computer, and still works if any one company disappears. Nothing on the market in late 2026 beats it for one person using both agents. HeyBrain, the product in the Instagram reel, is a real product that works with both agents. But it is cloud-only, costs $30 to $100 a month, and is built for company documents in Google Drive and Notion, not for coding notes. The man promoting it is almost certainly its co-founder: HeyBrain's own guide is signed "Jayson, Co-founder of HeyBrain", says "Full disclosure: I co-founded it", and is written for viewers "from one of my videos" ([HeyBrain guide](https://heybrain.io/guide-center/claude-memory)). So his comparison with Obsidian is an ad, not a neutral review. **Runner-up:** Notion with its official connector, if you want polished phone apps and are fine with the cloud.

A few terms first. **MCP** (Model Context Protocol) is a standard plug that lets an AI agent use an outside tool, such as a notes app. **AGENTS.md** and **CLAUDE.md** are instruction files that the agent reads at the start of every session. **Tokens** are the units an AI reads and is billed in, so fewer tokens means cheaper, faster sessions. **Local-first** means your data lives on your own machine.

## Both agents already speak the same language: plain files

This year the two agents became much easier to share. **Claude Code has read AGENTS.md natively since version 2.1.277 (September 2026)** if there is no CLAUDE.md in the folder ([Simon Willison](https://simonwillison.net/2026/Sep/18/thariq-shihipar/)). Codex has always used AGENTS.md. AGENTS.md is now an open standard run by a Linux Foundation group that Anthropic and OpenAI co-founded ([Linux Foundation](https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation)). Any blog post that calls Claude Code "the holdout" is out of date.

Both agents also handle MCP. Codex lists connectors in `~/.codex/config.toml` ([Codex MCP docs](https://learn.chatgpt.com/docs/extend/mcp)). Claude Code adds them with `claude mcp add`. So almost every memory tool now works with both agents. The real question is different: **where do the notes live, and who writes them?**

Here the experts mostly agree. Anthropic tells agents to keep small pointers, such as file paths, and to open files only when needed ([Anthropic](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)). OpenAI says Codex's built-in memory is "a helpful recall layer", and that rules belong in AGENTS.md ([Codex Memories docs](https://learn.chatgpt.com/docs/customization/memories)). **Letta built its name on fancy agent memory, and even it moved its coding agent to markdown files in git** ([Letta](https://www.letta.com/blog/context-repositories/)). One developer on Hacker News tried "probably 10-20" memory projects and found nothing better than "my own library of markdown files" ([HN](https://news.ycombinator.com/item?id=46426624)). Vector databases and knowledge graphs only start to pay off with thousands of notes nobody curates by hand. Even then, they work best as a search index on top of the files, not as the place the notes live ([Jotura](https://jotura.io/guides/vector-database-vs-markdown-agent-memory/)).

## Obsidian wins because its notes are just a folder

**Obsidian is still the only mainstream notes app whose notes are a plain folder of markdown files.** Start Claude Code or Codex inside that folder and it can search and edit your notes with no add-on at all ([SystemSculpt](https://systemsculpt.com/blog/obsidian-mcp-server)). Obsidian added an official command-line tool in February 2026, but it only works while the Obsidian app is open ([dsebastien](https://www.dsebastien.net/the-complete-guide-to-the-obsidian-cli-everything-you-can-do-from-the-terminal/)). A popular community plugin, with about 872,000 downloads, now gives Obsidian an MCP connector with setups for both agents ([contextbolt](https://contextbolt.com/blog/obsidian-mcp-claude/)). Obsidian is free. Its Sync service is $4 a month if you want notes on your phone, and it is end-to-end encrypted ([Techpresso](https://academy.techpresso.co/reviews/is-obsidian-worth-it)).

Is there a better notes app? Not for this job. Here is how the other options look in late 2026.

| App | Notes stored as | Works with both agents? | Cost | Status in late 2026 |
|---|---|---|---|---|
| **Obsidian** | Plain files on your disk | Yes, with no add-on needed | Free; Sync $4/mo | Strong momentum |
| Notion | Notion's cloud | Yes, official hosted MCP | Free to $20/mo | Mature and polished |
| Tana Outliner | Tana's cloud | Yes, official local MCP | Free; $8/mo | Company switched its main brand to a meetings product |
| Logseq | Plain files (old version) or a database (new version) | Partly | Free | Split in two in April; new version still beta |
| Anytype | Encrypted local database | Yes, via official MCP | Free locally | Its search misses full note text |
| Capacities | Its cloud | Yes, needs the $120/yr plan | $0 to $120/yr | Fine |
| Mem | Its cloud | Yes | n/a | **Shutting down Jan 15, 2027** |

Sources: [harbor.my](https://harbor.my/blog/best-notes-apps-with-mcp/), [Notion](https://developers.notion.com/guides/mcp/get-started-with-mcp), [Tana](https://outliner.tana.inc/blog/the-next-chapter-for-tana), [Logseq forum](https://discuss.logseq.com/t/whats-new-with-logseq-db-may-16th-2026/35020), [Mem](https://get.mem.ai/blog/mem-is-shutting-down). Note that harbor.my is itself a notes vendor.

The table hides a pattern. **In 2026 alone, one AI notes app shut down (Mem), one was archived (Reor), and one changed what its company focuses on (Tana)** ([GitHub Reor](https://github.com/reorproject/reor)). Plain files protect you from all three. One caveat cuts across every option: whatever the agent reads goes to Anthropic or OpenAI ([harbor.my](https://harbor.my/blog/best-notes-apps-with-mcp/)). "Local-first" protects where your notes are stored. It does not stop the AI company from seeing what the agent reads.

## HeyBrain and Graphify solve different problems from yours

**HeyBrain** is a paid cloud service. It turns your Google Drive, Notion, GitHub and web pages into one searchable "knowledge graph", which is a web of linked facts. It plugs into Claude, Claude Code, Cursor and Codex ([HeyBrain guide](https://heybrain.io/guide-center/claude-memory)). Personal Pro costs **$30 a month and Pro Max $100 a month**, with a 14-day trial that needs a card. It runs only in the cloud ([HeyBrain pricing](https://heybrain.io/pricing)). Its pitch is that you do not curate anything: it keeps reading your connected folders as they change. That is genuinely useful if your knowledge already lives in Drive and Notion, and especially for a team. It does not help with the thing coding agents most need to remember: your decisions, conventions and lessons from past sessions.

Now the reel's claim. HeyBrain's guide makes three criticisms of Obsidian plus Graphify. Building a graph of documents costs tokens. You curate it by hand. And "Obsidian is the viewer, not the brain" ([HeyBrain guide](https://heybrain.io/guide-center/claude-memory)). **The first two are fair. The third is true, and it is the point.** The brain should be plain files, with Obsidian as a nice window onto them. The person writing these criticisms co-founded the competing product. The notes did not directly confirm that the Instagram account @jaysonbrg belongs to the guide's author. Still, the matching name, the "Full disclosure: I co-founded it" line and the video funnel make it very likely.

**Graphify** is a different kind of tool. It builds a map of your *code*, showing which files and functions connect, so the agent reads less. It is free, open source, runs locally for code, and works in both Claude Code and Codex ([Graphify README](https://github.com/Graphify-Labs/graphify)). It is hugely popular, with about 155,000 GitHub stars. But **its famous "71.5x fewer tokens" claim comes from one run on its own test project, and nobody has independently reproduced it** ([Stackademic](https://blog.stackademic.com/does-graphify-cut-claude-code-costs-the-token-math-a-skeptic-should-run-first-fdfc989d3bce)). The same review says the savings fade to "noise" on small projects of about 30 files. It also says a stale map "confidently steers the agent toward code that relocated", and that the free tool funnels users toward a paid app. Graphify is a code map, not a memory. It is worth adding only on big codebases, roughly 500 files or more.

## Auto-capture tools save effort but add clutter

Some tools write memory for you. **claude-mem** (about 120,000 stars) records everything the agent does, compresses it with AI, and feeds it back later. It works with both agents and runs locally by default ([GitHub](https://github.com/thedotmack/claude-mem)). But one user reported that when Claude Code and Codex share it, "over time it confuses them and makes them use more tokens" ([Discussion #3133](https://github.com/thedotmack/claude-mem/discussions/3133)). The compression step also burns tokens on your own subscription. Cloud tools like Supermemory ($19 to $399 a month) claim better accuracy at lower cost, but those numbers come from their own tests ([Supermemory pricing](https://supermemory.ai/pricing/)).

Bigger memory is not automatically better. A February 2026 study found that instruction files like AGENTS.md often *lowered* agents' success on coding tasks and **raised costs by over 20%**, because agents dutifully follow whatever is written there ([arXiv 2602.11988](https://arxiv.org/abs/2602.11988)). Anthropic's own advice is to keep each CLAUDE.md under 200 lines ([Claude Code memory docs](https://code.claude.com/docs/en/memory)). The lesson is simple. **A small, hand-checked set of notes beats a large pile the agent wrote itself.** basic-memory sits in the middle. The agent writes notes when your instructions tell it to, the notes are plain markdown you can open in Obsidian, and search finds the right note without loading everything ([basic-memory releases](https://github.com/basicmachines-co/basic-memory/releases)). It is free locally, reached version 1.0 on October 29, 2026, and has official setup steps for Codex ([basic-memory Codex docs](https://docs.basicmemory.com/integrations/codex)). It is a small project, at 4,750 stars, but it is updated daily.

## The setup, step by step

This takes about an hour. Everything here comes from the official docs cited above. Two parts are untested and are marked as such.

| Step | What to do | Why |
|---|---|---|
| 1 | Make one folder, e.g. `~/brain`, and run `git init` in it. Open it as an Obsidian vault. | One home for notes; git keeps the history and lets you undo bad edits. |
| 2 | Inside it, create `AGENTS.md` (under ~200 lines: who you are, your rules, a map of folders) and folders `notes/`, `decisions/`, `sessions/`. | AGENTS.md is the only file both agents load every time, so keep it short. |
| 3 | Codex: link it as your global file with `ln -s ~/brain/AGENTS.md ~/.codex/AGENTS.md`. | Codex loads `~/.codex/AGENTS.md` in every session ([Codex docs](https://learn.chatgpt.com/docs/agent-configuration/agents-md)). |
| 4 | Claude Code: put the single line `@~/brain/AGENTS.md` in `~/.claude/CLAUDE.md`. | Claude imports it with no approval pop-up. Codex does not understand `@` imports, so use this line only in Claude's file ([Claude Code memory docs](https://code.claude.com/docs/en/memory)). |
| 5 | Install basic-memory for both agents and point it at `~/brain` (see the commands below). | Gives both agents good search plus write tools over the same files. Pointing it at the vault folder is supported in principle but untested here; run `bm doctor` to check. |
| 6 | In AGENTS.md, tell the agents *when* to write: "At the end of a task, add one dated note to `decisions/` or `sessions/` for anything worth remembering." | Connecting a memory tool does not make an agent use it; the instruction does ([cognee](https://www.cognee.ai/codex-memory)). |
| 7 | Once a week, skim new notes in Obsidian. Delete wrong or stale ones, merge duplicates, then commit. | Stale notes get "trusted" by the agent later ([Anthropic](https://www.anthropic.com/research/components-of-agent-memory)). |
| 8 | Optional: Obsidian Sync ($4/mo) for your phone. Optional: Graphify only on big repos. | Keeps the extras out unless they earn their place. |

The basic-memory commands come from its docs ([GitHub README](https://github.com/basicmachines-co/basic-memory), [Codex docs](https://docs.basicmemory.com/integrations/codex)):

```bash
# Codex
codex mcp add basic-memory bash -c "uvx basic-memory mcp"
# Claude Code
claude mcp add basic-memory -- uvx basic-memory mcp
```

The Claude Code line follows the standard `claude mcp add` pattern. It was not checked against basic-memory's Claude page.

Leave Claude's built-in "auto memory" and Codex's optional "memories" as each agent's private scratchpad. Do not make either one your shared store. Each lives on one machine, belongs to one tool, and neither syncs ([Claude Code memory docs](https://code.claude.com/docs/en/memory); [Codex Memories docs](https://learn.chatgpt.com/docs/customization/memories)). There is also one trap. If you later add a `CLAUDE.local.md` file to a project, Claude quietly stops reading that project's AGENTS.md ([Claude Code memory docs](https://code.claude.com/docs/en/memory)).

**What to avoid.** Do not sign up for Mem, which is shutting down, or Reor, which is archived. Do not expose SiYuan's built-in MCP unless it is fully patched: it had a 2026 security hole rated 9.8 out of 10 ([GHSA-p279-fmx8-wwvv](https://github.com/advisories/GHSA-p279-fmx8-wwvv)). Do not move to the new database version of Logseq yet, because it is still beta ([GitHub Logseq](https://github.com/logseq/logseq)). Do not install Letta expecting a memory plug-in. It is a whole separate coding agent ([Letta](https://www.letta.com/blog/our-next-phase/)). Do not share one auto-capture store across both agents without watching your token use. Never put passwords or API keys in any note. Do not pay for HeyBrain unless your knowledge really lives in Google Drive or Notion and you want zero curation.

## Conclusion

The reel frames this as one app against another, but that is the wrong contest. In 2026 the two big agent makers converged on the same plain file (AGENTS.md), the same plug (MCP) and the same advice: small notes, opened only when needed. The winning setup is therefore a format, not a product. Products built on that format can come and go without costing you your notes. Every tool in this space measures its own token savings, so treat any "70x" or "5x" figure as marketing until someone outside the company reproduces it.

Choose the runner-up, Notion with its official connector, only if you mainly take notes on your phone, work with a team, or want cloud agents to reach your notes. HeyBrain makes sense in one narrow case: a team whose knowledge already lives in Drive and Notion and is willing to pay to skip curation. For everyone else, the cheapest option is also the safest one: a git folder, a short AGENTS.md, and ten minutes of tidying each week.
