# Personal knowledge / note apps as human-facing "second brains" that Claude Code and Codex CLI can read and write (state as of late Nov 2026)

Research date: 2026-11-29. Most sources are dated Feb to Nov 2026. Older items are flagged. Two of the comparison sources (harbor.my, brain-tube.com) are vendor blogs written by competing note apps. Their tables come from reading vendor docs and are useful, but they have a commercial interest.

## Storage format: plain markdown on disk vs proprietary DB or cloud. Can an agent read the files directly with no plugin?

### Takeaway
Obsidian is still the only mainstream option where the canonical store is a plain folder of markdown files, so Claude Code or Codex launched in the vault folder can grep and edit it with no plugin at all. Logseq's actively developed version moved to SQLite in 2026. A read-only "Markdown Mirror" softens this, but two-way sync had not shipped as of the May 2026 update. Every other app (Tana, Capacities, Anytype, Notion, Heptabase, Reflect, Mem) stores notes in a proprietary database or cloud, so an agent needs an MCP server or API to reach them.

### Cited Findings
- **Obsidian**: a vault is a folder of Markdown files. Claude Code and Codex "already read, search and edit files in the folder they start in, so they need no MCP server for your notes" (`cd ~/vault && claude`, or `codex`). Working this way skips Obsidian's search index, the currently open note, and its commands. — [SystemSculpt](https://systemsculpt.com/blog/obsidian-mcp-server)
- For batch operations, Claude Code working directly on the vault files is "often better than the MCP route," because it can run scripts over the whole vault instead of patching one note per tool call. — [usecarly](https://www.usecarly.com/blog/claude-obsidian-integration/)
- **Logseq split into two products on 24 April 2026.** "Logseq OG" (file-based markdown) continues with no forced migration: "Markdown will always be supported through Logseq OG." The DB (SQLite) version carries the Logseq name and gets the development work. — [Baalda](https://baalda.com/blog/logseq-team-knowledge-base); [Reddit r/logseq](https://www.reddit.com/r/logseq/comments/1swpxht/big_update_logseq_is_splitting_into_two_versions/). One third-party source describes OG as "in maintenance." — [Skein](https://www.skeinnotes.app/blog/skein-vs-logseq)
- **Logseq DB "Markdown Mirror"** (May 2026) writes a plain markdown projection of a DB graph to a folder on disk and keeps it in sync, with stable block ids embedded in comments. It is opt-in per graph. The two-way version, where file edits flow back into the DB, was "in active development on a feature branch and not yet shipped." — [Logseq forum, May 16 2026](https://discuss.logseq.com/t/whats-new-with-logseq-db-may-16th-2026/35020)
- Logseq's GitHub README (commit dated Nov 25, 2026) says: "The DB version is in beta status while the new mobile app and RTC is in alpha." — [GitHub logseq/logseq](https://github.com/logseq/logseq)
- In Sept 2026 a user called the Logseq DB "2.0.1 (Beta Testing)" "experimental, unstable, and unfinished." — [Logseq forum](https://discuss.logseq.com/t/is-anyone-planning-to-use-og-version-indefinitely/35091)
- **Anytype, Capacities, Heptabase**: Anytype data lives on "your devices, encrypted"; Heptabase lives in "Heptabase's cloud"; Obsidian lives on "your device." — [Capacities' Notion-alternatives page](https://capacities.io/notion-alternatives) (written by a competitor)
- **SiYuan**: the Go kernel "manages the filesystem, handles data persistence in SQLite, and provides an HTTP/WebSocket API." — [DeepWiki siyuan](https://deepwiki.com/siyuan-community/siyuan)
- **Reor** stored notes as local markdown, but the repository was **archived on Mar 7, 2026** and is read-only. Its last release was v0.2.32 (Apr 5, 2025) and its last commit May 13, 2025. — [GitHub reorproject/reor](https://github.com/reorproject/reor); [issues page archive notice](https://github.com/reorproject/reor/issues)
- **Khoj** is an AGPL-3.0, self-hostable "AI second brain." It indexes your notes, PDFs and Notion and connects to Obsidian, Emacs, the web, phone and WhatsApp. It is a RAG and chat layer over other stores, not a note editor. — [GitHub khoj-ai/khoj](https://github.com/khoj-ai/khoj); [PromptQuorum review](https://www.promptquorum.com/power-local-llm/khoj-ai-second-brain-review)

### Inferences
- For "agent reads and writes files with zero integration," Obsidian (and Logseq OG) are the only real candidates. Logseq DB's mirror is read-only for now, so agent writes still need its CLI or MCP.
- Reor should be treated as dead. Khoj is a complementary retrieval layer, not a second-brain app in this sense.

### Gaps
- I did not verify SiYuan's .sy JSON file format details or whether agents can usefully edit those files directly.
- I did not verify Anytype's on-disk format beyond "local, encrypted."

## Official or community MCP servers: do they work with Claude Code and Codex?

### Takeaway
By late 2026 nearly every app here has an official MCP server. A Sept 2026 survey found 16 of 24 notes apps ship their own. Obsidian is the notable exception: it has no official MCP server but does have an official CLI (v1.12, Feb 2026), and the community Local REST API plugin has served MCP natively since May 2026. Hosted servers (Notion, Capacities, Heptabase) work from any client. Local servers (Tana, Anytype, Logseq, Reflect, Obsidian plugins) need the desktop app running on the same machine. That suits Claude Code and Codex CLI but not cloud or web agents.

### Cited Findings
**Obsidian**
- The official **Obsidian CLI** shipped with v1.12 (Feb 2026). It started as Catalyst early access, has been in the standard desktop release since 1.12.4, and has run as a native binary since 1.12.7. It is free. It is **not headless**: the Obsidian GUI app must be running, and the first command launches it. It is desktop only, its exit codes are always 0 even on errors, it has no batching, and concurrent `eval` or `move` calls can collide. — [dsebastien guide (Jul 2026, upd. Oct 2026)](https://www.dsebastien.net/the-complete-guide-to-the-obsidian-cli-everything-you-can-do-from-the-terminal/)
- CLI commands include `search`, `search:context`, `backlinks`, `links`, `unresolved`, `orphans`, `tasks`, `property:set`, `daily:append`, `move` (which auto-updates backlinks), `base:query`, `history:restore`, `sync:*`, `eval` and many more. — [dsebastien](https://www.dsebastien.net/the-complete-guide-to-the-obsidian-cli-everything-you-can-do-from-the-terminal/); [Obsidian Help: CLI](https://obsidian.md/help/cli)
- Practitioners tell agents to prefer `obsidian search` and `obsidian backlinks` over grep and find for graph queries. — [prokopov.me](https://prokopov.me/posts/obsidian-cli-changes-everything-for-ai-agents/)
- Obsidian Sync also has a separate **headless client** (open beta, Node 22+) for keeping a vault synced on a server. — [dsebastien](https://www.dsebastien.net/the-complete-guide-to-the-obsidian-cli-everything-you-can-do-from-the-terminal/)
- The **Local REST API with MCP** plugin (coddingtonbear) added a built-in MCP server at `/mcp/` in v4.0 (May 14, 2026 commit: "Add built-in MCP server at /mcp/ with 15 vault tools"). It was renamed in v4.1.1, has about 872,000 downloads, and its latest release is 5.5.2 (Oct 17, 2026). — [GitHub](https://github.com/coddingtonbear/obsidian-local-rest-api); [contextbolt](https://contextbolt.com/blog/obsidian-mcp-claude/); [usecarly](https://www.usecarly.com/blog/claude-obsidian-integration/)
- Setup: Claude Code uses `claude mcp add --transport http obsidian https://127.0.0.1:27124/mcp/ --header "Authorization: Bearer …"`; Codex uses an `[mcp_servers.obsidian]` block with url `http://127.0.0.1:27123/mcp/` and `bearer_token_env_var`. — [contextbolt](https://contextbolt.com/blog/obsidian-mcp-claude/)
- One report says Claude Code 2.1.316 rejected the plugin's self-signed HTTPS certificate (`UNSUPPORTED_CONSTRAINT_TYPE`). The workaround is the plain HTTP port, which is unencrypted locally. — [SystemSculpt](https://systemsculpt.com/blog/obsidian-mcp-server)
- Caveats: the plugin is "one developer's project," has no read-only mode, and "one of its tools can run any Obsidian command." — [harbor.my, checked Sep 16 2026](https://harbor.my/blog/best-notes-apps-with-mcp/)
- Alternatives include Anthropic's reference Filesystem MCP server pointed at the vault, community servers (mcp-obsidian, obsidian-mcp-server, MCPVault), and the dsebastien `obsidian-cli-rest` plugin, which wraps CLI commands as HTTP plus MCP. — [contextbolt](https://contextbolt.com/blog/obsidian-mcp-claude/); [GitHub dsebastien/obsidian-cli-rest](https://github.com/dsebastien/obsidian-cli-rest/blob/main/AGENTS.md)
- The SystemSculpt plugin runs your own signed-in Claude Code or Codex in an Obsidian chat pane. — [SystemSculpt](https://systemsculpt.com/blog/obsidian-mcp-server)

**Notion**
- The official hosted MCP server is at `https://mcp.notion.com/mcp`. Notion's docs give setup for Codex (`[mcp_servers.notion] url = …`), Claude Code, Cursor, VS Code, Devin and others. — [Notion developers](https://developers.notion.com/guides/mcp/get-started-with-mcp)
- Claude Code: `claude mcp add --transport http notion https://mcp.notion.com/mcp`, or install Notion's plugin with skills and slash commands. It works on every Notion plan. — [ivgraph](https://ivgraph.com/journal/claude-code-notion-mcp/)
- The server has 36 tools, works on the free plan, and has **no delete tool**. Search changed twice in early Sept 2026, and semantic search now requires Notion AI. — [harbor.my](https://harbor.my/blog/best-notes-apps-with-mcp/)
- A separate open-source local server, `@notionhq/notion-mcp-server`, uses an integration token. — [GitHub makenotion](https://github.com/makenotion/notion-mcp-server)

**Tana**
- **Rebrand:** the original product is now **"Tana Outliner"** at outliner.tana.inc. "Tana" (tana.inc, from March 16, 2026) is a separate new "agentic meeting platform with native video calls." — [Tana Current May 2026](https://outliner.tana.inc/blog/tana-current-may-2026); [llms.txt](https://outliner.tana.inc/llms.txt); [The next chapter for Tana](https://outliner.tana.inc/blog/the-next-chapter-for-tana)
- Tana Outliner has a local MCP server inside the desktop app (`http://localhost:8262/mcp`). It is on by default and runs whenever the app is open. A hosted MCP (beta) works without the app but needs a paid plan. Read tools: `list_workspaces`, `search_nodes`, `read_node`, `get_children`, `list_tags`, `get_tag_schema`. Write tools: `import_tana_paste`, `edit_node`, `tag`, `set_field_content`, `create_tag`, `trash_node` and more. Tana documents support for Claude Code, Codex CLI, Gemini CLI, Cursor and others. — [Tana Outliner API and MCP (mod. Jul 24 2026)](https://outliner.tana.inc/learn/features/local-api-mcp); [Tana guide for Claude Code/Codex/Gemini CLI](https://outliner.tana.inc/learn/guides/ai-assistants-mcp)
- A Reddit user said the announcement of the new Tana "made me lose confidence in the product." — [r/TanaInc](https://www.reddit.com/r/TanaInc/comments/1s92oo9/tana_would_be_perfect_if_it_handled_long_form/)

**Logseq**
- Logseq DB has a built-in MCP server (beta): six tools, no delete. — [harbor.my](https://harbor.my/blog/best-notes-apps-with-mcp/). This is contradicted by [brain-tube (Nov 21 2026)](https://brain-tube.com/compare/second-brain-apps-with-mcp), which lists Logseq as "community only (mcp-logseq via HTTP API)." brain-tube is probably describing OG.
- The Logseq CLI "is now a real thing" (May 2026). It is bundled with desktop releases, has `qmd query` for running queries from the terminal, and can drive "Logseq from agents, cron jobs, or CI without needing the GUI running." There is also a new `logseq-answer-machine` agent skill. — [Logseq forum May 16 2026](https://discuss.logseq.com/t/whats-new-with-logseq-db-may-16th-2026/35020)

**Anytype**
- The official `@anyproto/anytype-mcp` wraps Anytype's local API (announced around mid-2025, which is older info). The API is "fully offline, directly from Anytype Desktop," and uses an API key. — [GitHub anyproto/anytype-mcp](https://github.com/anyproto/anytype-mcp); [r/Anytype announcement](https://www.reddit.com/r/Anytype/comments/1l9ktpq/announcing_the_anytype_api_developer_portal_mcp/)
- It is local and free with 34 tools. Search matches titles and snippets, not full note text. Deletes archive objects. — [harbor.my](https://harbor.my/blog/best-notes-apps-with-mcp/)

**Capacities**
- Capacities has an official hosted MCP server, listed in both ChatGPT's and Claude's directories. It has 15 tools, no delete tool, covers one space per connection, and needs Pro ($119.88/yr). — [harbor.my](https://harbor.my/blog/best-notes-apps-with-mcp/); [Capacities docs](https://docs.capacities.io/developer/model-context-protocol)

**Heptabase**
- Heptabase has an official hosted MCP: `claude mcp add --transport http heptabase-mcp https://api.heptabase.com/mcp`. — [Heptabase support](https://support.heptabase.com/en/articles/12679581-heptabase-mcp)
- It has 19 tools with no delete or upload, and Heptabase does not say which plans include it. — [harbor.my](https://harbor.my/blog/best-notes-apps-with-mcp/). brain-tube notes a read-only connection option. — [brain-tube](https://brain-tube.com/compare/second-brain-apps-with-mcp)

**Reflect**
- Reflect's MCP is local, Mac-only and in beta; ChatGPT Desktop is not supported. — [harbor.my](https://harbor.my/blog/best-notes-apps-with-mcp/)
- It is installed via the terminal. Read and search arrived in March 2026 and editing in April 2026. — [brain-tube](https://brain-tube.com/compare/second-brain-apps-with-mcp)

**Mem**
- Mem has a hosted MCP that works with Claude, ChatGPT, Claude Code CLI and Codex CLI. — [Mem docs](https://docs.mem.ai/mcp/overview)
- **Mem is shutting down** (see the maturity section).

**SiYuan**
- SiYuan ships an MCP capability inside the app, as several 2026 CVEs show. There is an "incomplete path blocklist in the MCP file tool" before v3.8.0. CVE-2026-66012 is an "unauthenticated administrator takeover … using MCP missing authorization," and a public exploit exists. CVE-2026-32767 is rated CVSS 9.8. — [VulnCheck](https://www.vulncheck.com/advisories/siyuan-before-incomplete-path-blocklist-via-mcp-file-tool); [Kitploit](https://kitploit.com/en/tools/github/hunt-benito/siyuan-mcp-admin-takeover-cve-2026-66012-missing-authorization); [Kromse](https://www.kromse.com/live/story/tev_42f6a3919dafde1bb950465c93af893cb001e0f7); [GHSA-p279-fmx8-wwvv](https://github.com/advisories/GHSA-p279-fmx8-wwvv)
- Community MCP servers (npx `siyuan-mcp`, `siyuan-query-mcp`) use the kernel API at port 6806 with a token. — [GitHub MyrkoF/siyuan-mcp](https://github.com/MyrkoF/siyuan-mcp); [explainx](https://explainx.ai/mcp-servers/siyuan)

**Field survey**
- 16 of the 24 notes apps checked ship their own MCP server: Anytype, Bear, Capacities, Craft, Evernote, Harbor, Heptabase, Hjarni, Joplin, Logseq, Mem, Notejoy, NotePlan, Notion, Reflect and Tana. The Evernote, Joplin, Reflect and Logseq servers are labeled beta. Obsidian relies on a community plugin. — [harbor.my (Sep 16 2026, upd. Nov 11 2026)](https://harbor.my/blog/best-notes-apps-with-mcp/)
- Hosted servers (Notion, Capacities, Heptabase, Mem, Craft) work from ChatGPT web and phone. Local servers do not. — [harbor.my](https://harbor.my/blog/best-notes-apps-with-mcp/)

### Inferences
- For Claude Code and Codex CLI on a dev machine, local servers are fine. For cloud-hosted agents (Claude Code on the web, Codex cloud) only hosted MCP (Notion, Capacities, Heptabase, Tana hosted beta) or a git-synced markdown vault would work. Obsidian vaults would have to be synced into the sandbox via git or the headless Sync client.
- Obsidian's agent story is now three layers: raw files, the official CLI (needs the GUI running), and community MCP.
- SiYuan's built-in MCP has a serious 2026 security record, so check versions before exposing it.

### Gaps
- I did not confirm the release date or tool list of SiYuan's built-in MCP from SiYuan's own changelog.
- I did not confirm Codex-specific setup docs for Capacities, Heptabase or Anytype. Generic Streamable HTTP or stdio should work, but this is unverified.
- The Logseq built-in MCP claim conflicts between sources, as noted above.

## Local-first, privacy, sync, cost

### Takeaway
Obsidian (free app, Sync $4–$8/mo), Logseq (free, open source), Anytype (free local, E2EE, plans from $4/mo) and SiYuan are local-first. Tana, Capacities, Heptabase, Notion and Reflect are cloud-hosted. Paid tiers are mostly $8–$20 per user per month, and some apps gate MCP behind a paid plan.

### Cited Findings
- **Obsidian**: free, including for work. Sync Standard is $4/mo yearly ($5 monthly) for 1 vault, 1 GB and 1 month of history. Sync Plus is $8 yearly ($10 monthly) for 10 vaults, 10 GB (up to 100 GB) and 12 months of history. Prices as listed Oct 19, 2026. — [Techpresso](https://academy.techpresso.co/reviews/is-obsidian-worth-it)
- Publish is $8/site/mo billed yearly. — [Fabric](https://fabric.so/de/comparison/best-notion-alternative)
- Sync is end-to-end encrypted. — [ivgraph](https://ivgraph.com/journal/anytype-vs-notion/)
- **Anytype**: free for local use. Plans start at $4/mo billed yearly (Plus: 1 GB of remote storage). Sync is included and E2EE, works directly over a local network, or through your own server. — [markdowntools](https://www.markdowntools.com/directory/compare/notion-vs-anytype); [ivgraph](https://ivgraph.com/journal/anytype-vs-notion/)
- **Notion**: Free; Plus $10 and Business $20 per member per month, billed yearly. — [ivgraph](https://ivgraph.com/journal/anytype-vs-notion/); [Notion pricing](https://www.notion.com/pricing)
- **Logseq**: free. The DB beta and its sync come with Open Collective backing, from $5/mo. — [Capacities](https://capacities.io/notion-alternatives)
- New Sync testing opened to Open Collective sponsors in May 2026. — [Logseq forum](https://discuss.logseq.com/t/whats-new-with-logseq-db-may-16th-2026/35020)
- **Heptabase**: Pro $8.99/mo and Premium $17.99/mo, billed yearly. No free plan, trial only. Data lives in Heptabase's cloud. — [Capacities](https://capacities.io/notion-alternatives)
- **Capacities**: free Basic. Pro is $9.99/mo ($119.88/yr), and MCP requires Pro. — [brain-tube](https://brain-tube.com/compare/second-brain-apps-with-mcp); [harbor.my](https://harbor.my/blog/best-notes-apps-with-mcp/)
- **Tana**: Free; Plus $8/mo. — [brain-tube](https://brain-tube.com/compare/second-brain-apps-with-mcp). The local MCP is free; the hosted MCP needs a paid plan. — [Tana](https://outliner.tana.inc/learn/features/local-api-mcp)
- **Reflect**: $10/mo billed yearly, with E2EE. — [harbor.my](https://harbor.my/blog/best-notes-apps-with-mcp/); [AICentralResources](https://www.aicentralresources.com/compare/mem-vs-reflect-notes)
- **Khoj**: free and self-hostable (pip or docker). A cloud version at app.khoj.dev has a free tier. It supports local LLMs via Ollama. — [hoangyell](https://hoangyell.com/khoj-explained/)
- Privacy caveat that applies to all of these: "whatever the assistant reads goes to the AI company. That part never changes." — [harbor.my](https://harbor.my/blog/best-notes-apps-with-mcp/)

### Inferences
- The cheapest fully local, agent-friendly stack is an Obsidian vault in git ($0), with Obsidian Sync ($4/mo) added if you want mobile.

### Gaps
- I did not verify current SiYuan pricing (Pro or sync subscription) or Tana Outliner pricing changes after the rebrand.

## Human usability: mobile apps, capture speed, linking, graph, search

### Takeaway
I found little hard comparative data on usability this cycle. The evidence points to Obsidian and Notion as mature on mobile. Logseq DB's mobile app is still alpha. Graph views exist in Obsidian, Logseq (rebuilt in 2026) and Anytype.

### Cited Findings
- The Logseq DB mobile app and real-time collaboration (RTC) are in alpha. — [GitHub logseq](https://github.com/logseq/logseq)
- Logseq's Graph View V2 was rebuilt from scratch in May 2026 for 10k+ block graphs, and the mobile app was migrated to Capacitor 8. — [Logseq forum](https://discuss.logseq.com/t/whats-new-with-logseq-db-may-16th-2026/35020)
- A community "fast, native android app for Logseq OG" thread (Sep 2026) suggests the official OG mobile experience is lacking. — [Logseq forum](https://discuss.logseq.com/t/whats-new-with-logseq-db-may-16th-2026/35020)
- Obsidian's CLI is desktop only, with no mobile CLI. — [dsebastien](https://www.dsebastien.net/the-complete-guide-to-the-obsidian-cli-everything-you-can-do-from-the-terminal/)
- Obsidian added Bases, a database-like view with a calendar view, in 2026. — [PKMer weekly Mar 2026](https://pkmer.net/en/weekly/2026-03-27-obsidian-weekly/)
- Anytype vs Notion comparisons cover graph view and offline use. Anytype has a graph view. — [ivgraph](https://ivgraph.com/journal/anytype-vs-notion/)
- A Tana user says it "would be perfect if it handled long form content better." — [r/TanaInc](https://www.reddit.com/r/TanaInc/comments/1s92oo9/tana_would_be_perfect_if_it_handled_long_form/)

### Gaps
- I found no independent 2026 benchmarks of capture speed or mobile quality across apps. The report writer should rely on general reputation, flagged as such, or leave this qualitative.

## Built-in AI features and manual curation burden

### Takeaway
The AI-native auto-organizing apps (Mem, Reor) have failed or stalled. Structured apps (Tana supertags, Capacities objects, Notion databases) put AI inside a schema. Obsidian has no built-in AI and relies on plugins and external agents, so curation stays manual unless an agent does it.

### Cited Findings
- Notion's semantic search over MCP now requires Notion AI. — [harbor.my](https://harbor.my/blog/best-notes-apps-with-mcp/)
- Mem was the only server found that documents search inside attachments (PDFs, images, recordings) across the whole library. Notes created through MCP count against the plan allowance, which is 25 new notes a month on Free. — [harbor.my](https://harbor.my/blog/best-notes-apps-with-mcp/)
- Obsidian: AI agents drive it "largely through the CLI (or via a REST/MCP plugin)." Example agent workflows include daily-note prepends, frontmatter property sets and task toggles. — [dsebastien](https://www.dsebastien.net/the-complete-guide-to-the-obsidian-cli-everything-you-can-do-from-the-terminal/); [Artem Zhutov](https://artemxtech.substack.com/p/obsidian-cli-changed-how-my-agent); [Mark Nagelberg, Mar 2026](https://www.marknagelberg.com/what-i-learned-building-ai-agents-on-top-of-the-obsidian-cli/)
- Logseq forum threads show demand for agent use: "How is Logseq's Official Development Aligning With the Emerging Agentic-AI Trend?" (22 replies, 3.9k views) and "Logseq for managing agent context." — [Logseq forum](https://discuss.logseq.com/t/whats-new-with-logseq-db-may-16th-2026/35020)
- Reor's pitch was "self-organizing note-taking powered by local AI models." The project is now archived. — [r/PKMS (2024, older)](https://www.reddit.com/r/PKMS/comments/18xiabl/reor_a_selforganizing_notetaking_app_powered_by/); [GitHub](https://github.com/reorproject/reor)

### Inferences
- With Claude Code or Codex as the curator, an app's built-in AI matters less than a clean, scriptable store. That favors markdown, or apps with rich write tools such as Tana's tag and field tools.

### Gaps
- I did not research current Notion AI agent features or pricing in depth, nor Capacities, Heptabase or Tana built-in AI specifics in 2026.

## Maturity and momentum in 2026, including newer AI-native apps

### Takeaway
Obsidian has the strongest momentum: an official CLI, a headless Sync client and a large plugin ecosystem. Notion is entrenched, with a polished official MCP. Logseq is in a risky transition (split, DB still beta). Tana's company pivoted its flagship brand to a meetings product. Mem is shutting down and Reor is archived. A wave of small "AI-first" notes apps (Hjarni, Harbor, BrainTube, Notejoy) launched with MCP, but they are young or single-developer projects.

### Cited Findings
- **Mem shutdown:** announced Nov 16, 2026. Notes become read-only Dec 18, 2026 and Mem closes Jan 15, 2027. Charging is paused. Export routes go to Apple Notes, Notion, Google Docs, Obsidian and OneNote. No reason was given. — [Mem blog](https://get.mem.ai/blog/mem-is-shutting-down); [Cleve](https://www.cleve.ai/blog/mem-ai-shutting-down); [Fabric](https://fabric.so/blog/mem-shutting-down-what-to-do)
- **Reor**: archived Mar 7, 2026. — [GitHub](https://github.com/reorproject/reor/discussions/502)
- **Tana**: the original app was renamed Tana Outliner and the new "Tana" is a meetings and agents product. — [Tana blog](https://outliner.tana.inc/blog/the-next-chapter-for-tana); [Medium review: "The New Tana: A Great Idea That Still Feels Unfinished"](https://medium.com/@danielasgharian/the-new-tana-a-great-idea-that-still-feels-unfinished-6167a3e9d7bf)
- **Logseq**: split on Apr 24, 2026. The public roadmap is hosted in Logseq. The DB is still beta in Nov 2026, though commits are active (Nov 25, 2026). A Mar 2026 Reddit user asked whether the project "has been abandoned" after about two years of waiting for the DB version. — [Baalda](https://baalda.com/blog/logseq-team-knowledge-base); [GitHub](https://github.com/logseq/logseq); [r/logseq](https://www.reddit.com/r/logseq/comments/1s4d4eq/update_on_database_version/)
- **Obsidian**: the CLI shipped in Feb 2026, and a crop of 2026 articles cover agents on top of it. The Local REST API plugin has about 872k downloads and was last released Oct 2026. — [dsebastien](https://www.dsebastien.net/the-complete-guide-to-the-obsidian-cli-everything-you-can-do-from-the-terminal/); [contextbolt](https://contextbolt.com/blog/obsidian-mcp-claude/)
- **Khoj**: about 38K GitHub stars, still active as a self-hostable AI layer. — [Facebook video post citing GitHub](https://www.facebook.com/brandonbetv/videos/an-ai-second-brain-you-can-host-yourself-khoj-agpl-30-about-38k-stars-on-github-/1117390930996686/) (weak source; star count unverified)
- **Newer AI-native and MCP-first apps (2026)**:
  - Hjarni was founded in 2026 by one developer. It has about 40 tools and a listing in Claude's connector directory, and its phone apps launched in August. Its free plan is capped at 25 notes.
  - Harbor offers hosted MCP at $99/yr.
  - Notejoy has hosted MCP with 21 tools, free.
  - Craft has hosted MCP with read-only and scoped connections, free. — all [harbor.my](https://harbor.my/blog/best-notes-apps-with-mcp/)
  - BrainTube has hosted MCP with 44 tools, from free to $19/mo. — [brain-tube](https://brain-tube.com/compare/second-brain-apps-with-mcp)
- Bear (Mac) ships a 26-tool local MCP plus a CLI. Overwrites require proof the agent read the current version, and since 2.9 you can scope it by tag. Joplin ships a beta local MCP with every tool off by default and local semantic search. — [harbor.my](https://harbor.my/blog/best-notes-apps-with-mcp/)
- Notesnook declined an MCP server in April 2026 and plans a CLI instead. Apple Notes, OneNote and Google Keep have no official MCP. — [harbor.my](https://harbor.my/blog/best-notes-apps-with-mcp/)

### Inferences
- Vendor-lock risk is real: in 2026 alone, one AI-native note app shut down (Mem), one was archived (Reor), and one rebranded and pivoted (Tana). Plain markdown on disk hedges against all three.
- Candidates for a human-plus-agent shared brain by late 2026:
  - Obsidian vault in git, accessed via files and the CLI, with optional Local REST API MCP. This is the most robust choice.
  - Notion with hosted MCP, best for teams or cloud agents.
  - Tana Outliner with local MCP, which has the richest structured write tools but uncertain company focus.
  - Logseq DB with CLI and mirror, promising but beta.

### Gaps
- I did not find independent usage or market-share numbers for 2026 for any of these apps.
- I did not investigate Capacities' or Heptabase's 2026 roadmaps or funding.
- I did not survey other newer AI-native apps (e.g., Fabric, Recall, Saner) beyond brief mentions.
