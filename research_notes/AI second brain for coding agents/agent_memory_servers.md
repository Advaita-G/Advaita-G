# AI agent memory layers / MCP memory servers as a shared "second brain" for Claude Code AND OpenAI Codex CLI (state as of 29 Nov 2026)

Research note: GitHub stats were pulled live from the GitHub API on 2026-11-29. Pricing was taken from vendor pages where I could fetch them, and from third-party reviews where I could not (flagged below). Each item says how old its information is.

## Does each tool work with Claude Code AND Codex CLI (MCP stdio/HTTP, setup)?

### Takeaway
Every major tool now works with both agents. Codex CLI supports MCP servers natively through `[mcp_servers.<name>]` blocks in `~/.codex/config.toml`, or through `codex mcp add`. Codex also has a plugin/hooks system, and several vendors (claude-mem, cognee, Supermemory) now ship Codex plugins for automatic capture. The main difference is no longer whether a tool supports Codex. It is how memory gets written: through MCP tools the agent has to be told to call, or through lifecycle hooks that capture work automatically.

### Cited Findings
**Codex CLI baseline**
- Codex reads MCP servers from `~/.codex/config.toml` under `[mcp_servers.<name>]`. It also reads project-scoped `.codex/config.toml`, but only for trusted projects. `codex mcp add <name> --url http://...` registers an HTTP server. Stdio servers use a `command`/`args` block — [cognee Codex guide, Oct 2026](https://www.cognee.ai/codex-memory)
- Codex has its own native memory layers. AGENTS.md has a 32 KiB default cap (`project_doc_max_bytes`). "Memories" are background summaries written to `~/.codex/memories/`, off by default, and enabled with `memories = true` under `[features]`. The key `memories.disable_on_external_context = true` keeps threads that use MCP out of Codex's own memory generation, which avoids duplicate memories — [cognee](https://www.cognee.ai/codex-memory). The official config reference lists `memories.use_memories`, `memories.dual_write` (v1/v2 stores), `features.hooks` (lifecycle hooks from `hooks.json`) and `projects.<path>.trust_level` — [Codex config reference](https://learn.chatgpt.com/docs/config-file/config-reference)
- Connecting an MCP memory server "does not force Codex to read or write anything on its own". AGENTS.md or the prompt has to tell the agent when to call remember/recall/forget — [cognee](https://www.cognee.ai/codex-memory)

**basic-memory (Basic Machines)**
- The README's client table lists Codex with transports "stdio/https". The Codex config is `[mcp_servers.basic-memory] command = "uvx" args = ["--prerelease=allow","basic-memory","mcp"]`, with optional `default_tools_approval_mode = "approve"` — [GitHub README](https://github.com/basicmachines-co/basic-memory)
- Official Codex docs show `codex mcp add basic-memory bash -c "uvx basic-memory mcp"` (optionally `--project name`). The cloud variant uses `url = "https://cloud.basicmemory.com/mcp"` and `bearer_token_env_var = "BASIC_MEMORY_API_KEY"` — [Basic Memory docs: Codex](https://docs.basicmemory.com/integrations/codex)
- The repo itself contains a `.codex` directory, which suggests the maintainers develop with Codex — [GitHub](https://github.com/basicmachines-co/basic-memory)

**Mem0 / OpenMemory MCP**
- Mem0 publishes a "Platform MCP" setup guide for Claude Code (CLI and desktop) — [Mem0 Claude Code guide](https://mem0.ai/library/coding-agents/claude-code-memory)
- OpenMemory is marketed as "A persistent MCP AI memory layer that works with Cursor, VS Code, Claude, and every MCP-compatible coding agent" — [mem0.ai/openmemory](https://mem0.ai/openmemory)
- Mem0 can be plugged into Codex through the same `[mcp_servers.<name>]` block — [cognee (competitor source)](https://www.cognee.ai/codex-memory)

**Letta (MemGPT)**
- Letta has turned itself into a coding-agent harness ("Letta Code is our flagship"): "a model-agnostic agent harness with persistent memory". It deprecated its server-side memory tools (e.g. `core_memory_replace`) and "Server-side MCP integrations", replacing them with git-backed "context repositories" (MemFS) and client-side skills. Major deprecations were scheduled for mid-April 2026 — [Letta blog, 16 Mar 2026](https://www.letta.com/blog/our-next-phase/)
- One summary notes that Letta's product now centres on Letta Code plus Letta Cloud, and that "memory is a built-in agent capability rather than a standalone memory API" — [Developers Digest](https://www.developersdigest.tech/agent-memory/letta)
- A Letta Code testing repo says it can use "coding plans (Codex, zAI, Minimax)". In other words, Letta Code can run on a Codex subscription as its model backend. That makes it a *replacement* harness, not a memory plugin inside Codex — [letta-code-testing](https://github.com/letta-ai/letta-code-testing)

**Zep / Graphiti**
- Graphiti ships a reference MCP server (`mcp_server/`, version 1.1.5 set 24 Nov 2026). FalkorDB is the default database, Neo4j is optional, and the LLM can be OpenAI, Azure OpenAI, Anthropic or Gemini — [GitHub](https://github.com/getzep/graphiti); [Zep docs](https://help.getzep.com/graphiti/getting-started/mcp-server)
- It runs via `docker compose up` (combined FalkorDB container) and supports stdio-only clients. The HTTP endpoint is `http://localhost:8000/mcp/` — [mcp_server README](https://github.com/getzep/graphiti/blob/main/mcp_server/README.md); [Vectorize review](https://vectorize.io/articles/graphiti-review)
- Vectorize's caveat: "The MCP server is a reference server" — [Vectorize](https://vectorize.io/articles/graphiti-review)

**Supermemory**
- Codex: `npx codex-supermemory@latest install`, then `npx codex-supermemory status` — [Supermemory guide](https://supermemory.ai/guides/codex-memory-across-sessions/)
- From the changelog: "Claude Code, Codex, Cursor, and OpenCode memories now come together in one Agents workspace, organized by project" — [Supermemory Codex plugin changelog](https://supermemory.ai/changelog/plugins/codex/)
- Supermemory also offers an MCP server, SDKs on npm and PyPI, and "editor plugins" — [Supermemory pricing page](https://supermemory.ai/pricing/)

**Cognee**
- Codex plugin route: `codex features enable hooks`, then `codex plugin marketplace add topoteretes/cognee-integrations --ref main`, then `codex plugin add cognee@cognee`. MCP route: `codex mcp add cognee --url http://localhost:8000/mcp`, or a stdio `uv --directory /path/to/cognee-mcp run cognee`. Tools: remember, recall, forget, improve. Cognee also has a Claude Code plugin — [cognee Codex guide](https://www.cognee.ai/codex-memory)

**HeyBrain**
- Connects over remote MCP to the Claude app (custom connector URL), Claude Code (a copy-paste command carrying a personal key, then `/mcp` to verify), Cursor and Codex. "Today HeyBrain connects to Claude, Cursor and Codex." It does not connect to ChatGPT — [HeyBrain guide](https://heybrain.io/guide-center/claude-memory)

**Graphify**
- `uv tool install graphifyy` then `graphify install` (Claude Code is the default). For Codex: `graphify install --platform codex`, invoked as `$graphify` rather than `/graphify`. The README claims "20+ assistants" — [Graphify README](https://github.com/Graphify-Labs/graphify)
- On Claude Code, the install writes a CLAUDE.md section and a **PreToolUse hook** that fires before Glob, Grep and file reads to steer the agent toward graph queries — [Stackademic, Jun 2026](https://blog.stackademic.com/does-graphify-cut-claude-code-costs-the-token-math-a-skeptic-should-run-first-fdfc989d3bce)
- Repo topics include "mcp", "codex" and "claude-code" — [GitHub API](https://github.com/Graphify-Labs/graphify)

**claude-mem**
- "Works with Claude Code, Codex, Cursor, OpenCode and 11 more agents". Install with `npx claude-mem install`, or inside Claude Code with `/plugin marketplace add thedotmack/claude-mem` — [GitHub](https://github.com/thedotmack/claude-mem); [MemU blog](https://memu.pro/blog/claude-mem)
- Codex: `npx claude-mem install --ide codex-cli` — [cmem.ai/for/codex](https://cmem.ai/for/codex)
- History: an earlier issue (#1270) described Codex support as "read now, write when hooks..." land. Codex write-capture depended on Codex getting hooks, which it now has (`features.hooks`) — [issue #1270](https://github.com/thedotmack/claude-mem/issues/1270); [Codex config reference](https://learn.chatgpt.com/docs/config-file/config-reference)
- A third-party fork exists as a Codex plugin: `codex plugin marketplace add teamnebula-ai/claude-mem-codex` — [teamnebula-ai/claude-mem-codex](https://github.com/teamnebula-ai/claude-mem-codex)

**Other tools worth noting (2025–2026)**
- Official MCP reference servers repo (includes the knowledge-graph "memory" server): 92,327 stars, actively pushed (27 Nov 2026) — [GitHub API](https://github.com/modelcontextprotocol/servers). A setup guide describes it as a "persistent knowledge-graph memory system for cross-session entity relationships" — [mcp-codex.com](https://mcp-codex.com/servers/memory)
- Memory Bank MCP (alioshr), inspired by Cline Memory Bank: 926 stars, MIT, **last push 20 Aug 2025**, so it looks stale — [GitHub API](https://github.com/alioshr/memory-bank-mcp)
- Hindsight (Vectorize): one memory for the Claude apps, Claude Code and Codex through a remote MCP Worker with OAuth, plus a Claude Code plugin for automatic memory. A user-level CLAUDE.md tells the agent when to recall/retain/reflect — [Hindsight blog, Apr 2026](https://hindsight.vectorize.io/blog/2026/04/07/one-memory-for-every-ai-tool)
- MIND-Mem (star-ga): Apache-2.0, `pip install "mind-mem[all]"` then `mm install-all` auto-wires MCP for Claude Code, Cursor, Windsurf and others — [GitHub](https://github.com/star-ga/mind-mem)
- CORE memory (`@heysol/core-mcp`) is used with GPT-5-Codex via config.toml (Reddit, 2025, older) — [r/OpenaiCodex](https://www.reddit.com/r/OpenaiCodex/comments/1nvce9p/gpt5codex_is_game_changer_with_memory_mcp/)
- cloud-mem is an open-source MCP server for shared Claude Code + Codex memory across devices (Reddit launch post) — [r/coolgithubprojects](https://www.reddit.com/r/coolgithubprojects/comments/1xp26g9/introducing_cloudmem_shared_memory_for_claude/)
- DIY approach: "Running Claude Code and Codex on the same projects, so I gave them a shared memory with 4 tiny SQLite CLIs" — [r/BuildWithClaude](https://www.reddit.com/r/BuildWithClaude/comments/1w0pz14/running_claude_code_and_codex_on_the_same/)

### Inferences
- For a shared Claude Code + Codex brain, three tools give the same backing store with one-command setup on both agents: **basic-memory** (local Markdown), **claude-mem** (hooks-based auto-capture), and **Supermemory/HeyBrain** (cloud).
- On Claude Code, MCP servers are added with `claude mcp add ...` (stdio or `--transport http`) or through a project `.mcp.json`. This comes from my general knowledge of Claude Code. I did not re-fetch the Claude Code MCP docs in this session.
- Letta is not a memory server you plug into Codex or Claude Code. It is a competing harness. Treat it as out of scope for a "shared brain" unless the user switches harnesses.

### Gaps
- I could not read the official Claude Code MCP docs page or the Codex MCP docs page in this session (tool budget).
- I did not verify whether Mem0's OpenMemory local server is still maintained as a separate product in late 2026. One wiki describes it in the past tense ("was an open-source, local-first memory server released by Mem0 in May 2025") — [Miraheze](https://ai.miraheze.org/wiki/OpenMemory_MCP). The `openmemory/README.md` path in the mem0 repo returned 404, which suggests it was moved or removed. **Treat OpenMemory's status as uncertain.**

## Local-first or cloud? Where is data stored, and what about privacy?

### Takeaway
On the local-first side: basic-memory (Markdown files on disk), Graphify (local AST graph in `graphify-out/`), claude-mem (local by default, with optional Cloud Sync), Graphiti (self-hosted FalkorDB/Neo4j), cognee (self-host or cloud) and the official MCP memory server. Cloud-first: HeyBrain (cloud only), Supermemory (cloud API, though the repo claims it can run fully locally) and the Mem0 Platform.

### Cited Findings
- **basic-memory**: notes are plain Markdown files in `~/basic-memory`, editable in Obsidian — [better-design.com](https://better-design.com/blog/memory-mcp). Repo topics include "local-first" and "privacy-first" — [GitHub API](https://github.com/basicmachines-co/basic-memory). An optional cloud MCP lives at `cloud.basicmemory.com/mcp` — [docs](https://docs.basicmemory.com/integrations/codex)
- **Graphify**: "Code maps for free, fully local... tree-sitter AST: deterministic, no LLM, nothing leaves your machine." Docs, PDFs, images and video do use the assistant's model or an API key for a semantic pass. Output goes to `graphify-out/graph.html`, `GRAPH_REPORT.md` and `graph.json`. It is "Not a vector index" — [README](https://github.com/Graphify-Labs/graphify). `--deep` mode sends "derived concepts upstream rather than raw source" — [Stackademic](https://blog.stackademic.com/does-graphify-cut-claude-code-costs-the-token-math-a-skeptic-should-run-first-fdfc989d3bce)
- **claude-mem**: repo topics include chromadb, sqlite and embeddings, so the store is local — [GitHub API](https://github.com/thedotmack/claude-mem). v17.0.2 (26 Nov 2026) has a "This computer" option versus "Cloud Sync" via cmem.ai, and a hosted plan at "$30/month" — [release notes](https://github.com/thedotmack/claude-mem/releases)
- **Graphiti**: self-hosted on FalkorDB (default, `redis://localhost:6379`) or Neo4j. An LLM provider is needed for extraction — [mcp_server README](https://github.com/getzep/graphiti/blob/main/mcp_server/README.md)
- **cognee**: Apache-2.0. It can be self-hosted on Docker/K8s, air-gapped, in a VPC, as cognee Cloud, or as Enterprise BYOC on AWS, Azure, GCP or EU providers. Storage backends are pluggable: Postgres/pgvector, Neo4j, Kuzu, Neptune, LanceDB, Qdrant, Redis — [cognee](https://www.cognee.ai/codex-memory). The Nov 2026 release "builds memory with small models on your own CPU, about 30× faster per chunk and with no API bill" — [cognee news, 19 Nov 2026](https://www.cognee.ai/new-cognee-experience)
- **Supermemory**: the repo describes itself as "Memory and context engine + app that is extremely fast, scalable, and can be run fully locally" — [GitHub API](https://github.com/supermemoryai/supermemory). The vendor says it "can run in a VPC, a data centre, or air-gapped" — [pricing page](https://supermemory.ai/pricing/)
- **HeyBrain**: "Online, nothing to install". It reads Google Drive and Notion — [HeyBrain guide](https://heybrain.io/guide-center/claude-memory). Deployment is listed as "Cloud" — [pricing](https://heybrain.io/pricing). "HeyBrain doesn't train any model on the content you connect" — [guide](https://heybrain.io/guide-center/claude-memory)
- **Mem0**: OpenMemory was launched as local-first, user-owned memory — [Mem0 blog](https://mem0.ai/blog/introducing-openmemory-mcp); [hokai](https://hokai.io/hub/tools/mem0). The Platform is hosted. On-prem is listed under the Custom plan — [hokai](https://hokai.io/hub/tools/mem0)

### Inferences
- Code-sensitive users who want full data control should favour basic-memory, Graphify (AST mode), claude-mem in local mode, or self-hosted cognee/Graphiti.
- Supermemory and HeyBrain put your data with a third party.
- Graphiti and cognee in their default modes still send text to an LLM provider for extraction. Cognee's new CPU small-model mode may remove that.

### Gaps
- I did not verify where Supermemory's Claude Code and Codex plugins store data. They most likely use the cloud API.
- I did not read the privacy policies themselves.

## Pricing and open-source licence

### Takeaway
The OSS licences are permissive (Apache-2.0 or MIT) for everything except basic-memory, which is AGPL-3.0. Paid tiers are mostly about cloud sync and hosting: basic-memory cloud ~$15–19/mo, claude-mem hosted $30/mo, HeyBrain $30–100/mo, Supermemory $19–399/mo, cognee usage-based at $1 per 1M tokens, Mem0 free or custom.

### Cited Findings
- **basic-memory**: AGPL-3.0 — [GitHub API](https://github.com/basicmachines-co/basic-memory). Free locally. The cloud is "$15 a month during beta, regular price $19, with a 7-day trial" — [better-design.com](https://better-design.com/blog/memory-mcp) (third party; not verified on the vendor page)
- **Mem0**: Apache-2.0 — [GitHub API](https://github.com/mem0ai/mem0). Pricing sources conflict. [hokai](https://hokai.io/hub/tools/mem0) lists only Free and Custom: month one gives 10k adds and 1k retrievals; with your own LLM key, 50k adds and 10k retrievals; graph memory, SSO and on-prem are Custom. Hokai adds that "the old Starter, Growth and Pro plans are no longer sold" and that recommended models cost ~$3.55–$5.34 per 1,000 adds on your own LLM bill. [activepieces](https://www.activepieces.com/blog/mem0-pricing-plans-limits-and-what-you-pay-2026), by contrast, still lists Starter at $19/mo and Pro at $249/mo, with graph memory on Pro. The activepieces numbers may be older. Check [mem0.ai/pricing](https://mem0.ai/pricing).
- **Letta**: Apache-2.0 — [GitHub API](https://github.com/letta-ai/letta)
- **Graphiti**: Apache-2.0 — [GitHub API](https://github.com/getzep/graphiti). I did not retrieve Zep Cloud pricing.
- **Supermemory**: MIT — [GitHub API](https://github.com/supermemoryai/supermemory). Plans are Free (with $5 credits/month), Pro $19, Max $100, Scale $399 and Enterprise — [morion.ai](https://morion.ai/compare/supermemory); [supermemory.ai/pricing](https://supermemory.ai/pricing/) (the vendor page excerpt confirms "$100/mo" and "$5 of credits every month"). The pricing slogan is "pay when memory is made". "superrag" mode is "5x cheaper" than full memory mode — [pricing page](https://supermemory.ai/pricing/)
- **cognee**: Apache-2.0. The cloud free tier gives 1M tokens and one workspace with no card. Paid is $1.00 per 1M tokens processed plus $5 per extra workspace per month, as of Oct 2026 — [cognee](https://www.cognee.ai/codex-memory)
- **HeyBrain** (from the pricing page, "Last updated November 1, 2026"):
  - Personal Pro is $30/mo: 14-day trial with a card required, 3 workspaces, 8 connectors, 10 "external agent platforms", 20 GB, $8/mo of managed-AI credit.
  - Personal Pro Max is $100/mo: 10 workspaces, 20 connectors, 25 agent platforms, 100 GB, $40 of credits, unlimited API.
  - Pro Team is $30/seat (up to 10 seats) and includes "Shared AI memory". Pro Max Team is $100/seat (up to 30 seats) and adds scoped agent keys and audit records. Enterprise is custom.
  - BYO model key is "$0 to HeyBrain". Managed AI rates are Opus $30/$150, Sonnet $6/$30, Haiku $1.60/$8 per 1M tokens in/out.
  - The page also mentions "Free and Team Free" tiers limited to 2 basic connectors — [heybrain.io/pricing](https://heybrain.io/pricing)
- **Graphify**: Apache-2.0 per the current README badge and GitHub API — [GitHub](https://github.com/Graphify-Labs/graphify). **Conflict:** in June 2026 Stackademic said it was "maintained by Safi Shamsi under an MIT license, with the only official repository at github.com/safishamsi/graphify" — [Stackademic](https://blog.stackademic.com/does-graphify-cut-claude-code-costs-the-token-math-a-skeptic-should-run-first-fdfc989d3bce). The repo has since moved to the Graphify-Labs org (YC S26 badge) and is now Apache-2.0. A commercial "Graphify" app (app.graphify.com, "Start free, no card required") adds an always-on graph, monorepo and cross-repo support, and Sentry/Jira connectors — [README](https://github.com/Graphify-Labs/graphify). Stackademic also mentions "Penpax", an on-device graph product with a waitlist — [Stackademic](https://blog.stackademic.com/does-graphify-cut-claude-code-costs-the-token-math-a-skeptic-should-run-first-fdfc989d3bce)
- **claude-mem**: Apache-2.0 — [GitHub API](https://github.com/thedotmack/claude-mem). The hosted plan is $30/month — [v17.0.2 release](https://github.com/thedotmack/claude-mem/releases)
- **Memory Bank MCP**: MIT — [GitHub API](https://github.com/alioshr/memory-bank-mcp)

### Inferences
- AGPL on basic-memory only matters if you modify it and offer it as a network service. Personal use is unaffected.
- The cheapest shared-brain path is basic-memory locally, or claude-mem local. The cost is $0, apart from claude-mem's compression calls on your model.

### Gaps
- I did not retrieve pricing for Zep Cloud, Letta Cloud or the Graphify app.
- I did not fetch the Mem0 pricing page directly, so the conflict above is unresolved.

## Auto-capture vs manual curation; token efficiency (retrieval vs dumping files)

### Takeaway
The tools fall into three groups:
- **Auto-capture** (hooks-based): claude-mem, the Supermemory/cognee/Hindsight plugins, and Codex's native Memories.
- **Agent-driven but explicit** (the agent calls write tools because an instruction tells it to): basic-memory, Mem0 MCP, Graphiti MCP, cognee MCP.
- **Build-a-graph-of-the-codebase**: Graphify. This is retrieval over code structure, not decision memory.

Token savings claims are mostly vendor-measured. The one independent signal on claude-mem is a user complaint that shared Claude Code + Codex memory "confuses them and makes them use more tokens".

### Cited Findings
- **claude-mem** "Captures everything your agent does during sessions, compresses it with AI, and injects relevant context back into future sessions" — [GitHub](https://github.com/thedotmack/claude-mem). Built with the Claude Agent SDK, so compression consumes model tokens — [README](https://github.com/thedotmack/claude-mem)
- **claude-mem complaint** (Discussion #3133, Jul 2026): "If you use both Claude Code and Codex, they share the same memory, and over time it confuses them and makes them use more tokens... I don't feel a real token save when I use Claude Mem. Also, if I clear the conversation and give a new task, the usage skyrockets" — [Discussion #3133](https://github.com/thedotmack/claude-mem/discussions/3133)
- **Supermemory** claim (vendor-run test): on a 9,988-file corpus, 81% of questions answered vs 69% for Markdown-file memory, at $7.79 vs $21.69 per question. Their explanation: "A file-based memory re-reads whole files into the context window; Supermemory returns the few facts that matter". Latency: 187 ms search server-side. Vendor-cited independent benchmark: SWE-ContextBench (Feb 2026, arXiv 2602.08316) says "Supermemory performs best overall" — [supermemory.ai/pricing](https://supermemory.ai/pricing/) (vendor-reported; arXiv paper not independently checked)
- **cognee** claim: BEAM benchmark 79% at 100k context (vs 73.4% SOTA) and 67% at 10M, "with token usage staying flat as data grows" (vendor-reported). Memify prunes stale nodes and reweights edges. Ingestion reprocesses only new or changed files — [cognee](https://www.cognee.ai/codex-memory)
- **Graphify** token claim: 71.5x reduction. It comes from a single run on its own corpus (285 nodes, 340 edges, 53 communities): about 1,700 tokens per query vs about 123,000 for naive full context. "No one has independently reproduced it." Reviewers cite different figures (MindStudio "70x", CLSkills "49x"). GoPenAI notes there is no external benchmark — [Stackademic](https://blog.stackademic.com/does-graphify-cut-claude-code-costs-the-token-math-a-skeptic-should-run-first-fdfc989d3bce). The 15–20k tokens of per-session "reorientation tax" for a 30–40 file project is "illustrative, not measured" — [same](https://blog.stackademic.com/does-graphify-cut-claude-code-costs-the-token-math-a-skeptic-should-run-first-fdfc989d3bce)
- **Graphify criticisms** (Stackademic):
  - "graph queries are for reading". Modifying code still pulls the raw file.
  - The savings matter on 500+ file repos. On a ~30-file service they "collapse toward noise".
  - A stale graph "confidently steers the agent toward code that relocated". The SHA256 cache only re-processes files when you remember to re-run it.
  - The OSS tool is a funnel to a commercial product, so it has an incentive to show dramatic numbers.
  - On Pro/Max subscriptions, the savings buy back window and weekly-cap headroom, not cash.
  - Source: [Stackademic](https://blog.stackademic.com/does-graphify-cut-claude-code-costs-the-token-math-a-skeptic-should-run-first-fdfc989d3bce)
- **HeyBrain's critique of Graphify + Obsidian** (from a competitor, so biased):
  - "Building the graph costs tokens. Graphify maps code locally for free, but docs, PDFs and images go through your AI model, so a big folder of notes uses tokens up front, and again for the files that change."
  - "You curate it by hand."
  - "Obsidian is the viewer, not the brain."
  - Source: [HeyBrain guide](https://heybrain.io/guide-center/claude-memory)
- **HeyBrain** retrieval: "Claude looks up the pieces that matter and pulls in only those, instead of re-reading everything". It keeps reading Drive and Notion as they change, so curation means putting docs into connected folders — [HeyBrain guide](https://heybrain.io/guide-center/claude-memory)
- **Basic-memory** 1.0 (29 Oct 2026) replaced its MCP tools with `bm_read`, `bm_list`, `bm_find`, `bm_search`, `bm_context`, `bm_write`, `bm_edit`, `bm_move`, `bm_delete`, `bm_project` and `bm_schema`, plus `bm_man` manual pages. This is explicit, agent-driven writing to Markdown. Retrieval is search- and context-graph based rather than whole-file dumping — [v1.0.0 release](https://github.com/basicmachines-co/basic-memory/releases)
- **CLAUDE.md caveat**: "Claude Code reads the whole file every session, so a long CLAUDE.md costs tokens on every run" — [HeyBrain guide](https://heybrain.io/guide-center/claude-memory). AGENTS.md has a 32 KiB cap and "no concept of time" — [cognee](https://www.cognee.ai/codex-memory)
- Hindsight uses a user-level CLAUDE.md to tell Claude Code when to call recall, retain and reflect, plus a Claude Code plugin for automatic memory — [Hindsight](https://hindsight.vectorize.io/blog/2026/04/07/one-memory-for-every-ai-tool)

### Inferences
- Auto-capture tools like claude-mem reduce manual effort but add noise, and they spend tokens on compression and injection. Sharing one store across two different agents can pollute context (see #3133).
- Explicit curation (basic-memory) gives a cleaner, human-readable record of decisions. It depends on instructions in CLAUDE.md and AGENTS.md telling both agents when to write.
- Graphify solves a different problem (codebase orientation) from decision memory. It complements a memory server rather than replacing one.

### Gaps
- I found no independent, cross-tool benchmark of token use for Claude Code/Codex memory servers. All the numbers above are vendor-reported or single-run.

## Maturity: GitHub stars, release activity, known issues, complaints

### Takeaway
GitHub stars as of 2026-11-29:

| Tool | Stars |
|---|---|
| Graphify | 154.6k |
| claude-mem | 120.4k |
| official MCP servers repo | 92.3k |
| Mem0 | 69.6k |
| cognee | 33.7k |
| Graphiti | 33.2k |
| Supermemory | 31.9k |
| Letta | 25.6k |
| basic-memory | 4.75k |
| Memory Bank MCP | 0.9k |

All except Memory Bank MCP were pushed to within the last few days. Letta's main repo was last pushed in mid-October and has only one open issue/PR, which fits its move to letta-code. Graphify and claude-mem are extremely popular but very young: Graphify launched in April 2026 and claude-mem in August 2025.

### Cited Findings (GitHub API, observed 2026-11-29)
| Repo | Stars | Forks | Open issues+PRs | Created | Last push | License |
|---|---|---|---|---|---|---|
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | 154,635 | 14,880 | 1,746 | 2026-04-03 | 2026-11-28 | Apache-2.0 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | 120,442 | 10,477 | 123 | 2025-08-31 | 2026-11-28 | Apache-2.0 |
| [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) | 92,327 | 12,002 | 33 | 2024-11-19 | 2026-11-27 | Other |
| [mem0ai/mem0](https://github.com/mem0ai/mem0) | 69,595 | 8,291 | 1,027 | 2023-06-20 | 2026-11-27 | Apache-2.0 |
| [topoteretes/cognee](https://github.com/topoteretes/cognee) | 33,696 | 3,570 | 1,125 | 2023-08-16 | 2026-11-29 | Apache-2.0 |
| [getzep/graphiti](https://github.com/getzep/graphiti) | 33,176 | 3,421 | 587 | 2024-08-08 | 2026-11-27 | Apache-2.0 |
| [supermemoryai/supermemory](https://github.com/supermemoryai/supermemory) | 31,887 | 2,785 | 65 | 2024-02-27 | 2026-11-29 | MIT |
| [letta-ai/letta](https://github.com/letta-ai/letta) | 25,577 | 2,696 | 1 | 2023-10-11 | 2026-10-18 | Apache-2.0 |
| [basicmachines-co/basic-memory](https://github.com/basicmachines-co/basic-memory) | 4,752 | 378 | 75 | 2024-12-02 | 2026-11-28 | AGPL-3.0 |
| [alioshr/memory-bank-mcp](https://github.com/alioshr/memory-bank-mcp) | 926 | 87 | 18 | 2025-02-16 | 2025-08-20 | MIT |

- Graphify's growth: the creator posted "26 days, 450k+ downloads, ~40k stars" after shipping on April 5th — [r/ClaudeAI](https://www.reddit.com/r/ClaudeAI/comments/1t18eeh/i_built_graphify_26_days_450k_downloads_40k_stars/) (I saw the title only; the page could not be scraped). The README shows a ROSS Index Q3 2026 badge ("#2 fastest-growing open-source startup") and a YC S26 badge — [README](https://github.com/Graphify-Labs/graphify). Note that the PyPI package is `graphifyy` (double y) — [Stackademic](https://blog.stackademic.com/does-graphify-cut-claude-code-costs-the-token-math-a-skeptic-should-run-first-fdfc989d3bce)
- claude-mem releases: latest v17.0.2 on 2026-11-26. It fixed setup "dead ends" around cmem.ai Cloud Sync (rate-limit refusals, the worker not restarting after sync was approved, a pairing link that never worked) and prompt search matching — [release](https://github.com/thedotmack/claude-mem/releases). The high major version number points to rapid churn.
- basic-memory releases: v1.0.0 on 2026-10-29, with a new `bm_*` MCP tool set (a breaking tool rename) and a redesigned `bm doctor` — [release](https://github.com/basicmachines-co/basic-memory/releases)
- Graphiti MCP server v1.1.5 was set on 2026-11-24 — [GitHub](https://github.com/getzep/graphiti)
- Letta deprecated server-side memory tools, Filesystem, templates and server-side MCP (Mar–Apr 2026) — [Letta blog](https://www.letta.com/blog/our-next-phase/)
- HeyBrain: "HeyBrain is now generally available" (pricing page banner) — [heybrain.io/pricing](https://heybrain.io/pricing)

### Inferences
- Large open issue/PR counts for Graphify (1.7k), cognee (1.1k) and Mem0 (1.0k) point to heavy use and also a maintenance backlog.
- Star counts for Graphify and claude-mem reflect viral growth during 2026. They are not proof of long-term stability.
- basic-memory is small but steady: a 1.0 release and daily commits.

### Gaps
- I did not systematically pull issue labels or complaint threads for each repo. Reddit and HN complaint threads could not be scraped (Reddit is unsupported by the scraper).

## What is HeyBrain exactly? What is Graphify, and what is the token-cost criticism?

### Takeaway
**HeyBrain** (heybrain.io) is a commercial, cloud-only "AI knowledge workspace". It turns connected sources (Google Drive, Notion and GitHub, a web crawler, with Slack, Gmail and others in beta) into a knowledge graph exposed over MCP to Claude, Claude Code, Cursor and Codex. It costs $30–$100/mo per person after a 14-day trial with a card required. It was co-founded by "Jayson", a YouTuber whose guides are a marketing funnel.

**Graphify** (Graphify Labs, YC S26) is an Apache-2.0 `/graphify` skill. It turns a repo plus its docs into a local knowledge graph using tree-sitter AST and Leiden clustering. It works in Claude Code, Codex and 20+ other assistants. It is criticised for an unreproduced 71.5x token-savings headline, for costing LLM tokens to ingest non-code material, for going stale, and for being a funnel to a paid app.

### Cited Findings
- HeyBrain: "turns your Google Drive and Notion into one knowledge graph and connects it to Claude over MCP... the same brain works in the Claude app, Claude Code, Cursor and Codex." "Full disclosure: I co-founded it" (author "Jayson, Co-founder of HeyBrain"). The guide is aimed at viewers "from one of my videos" — [HeyBrain guide](https://heybrain.io/guide-center/claude-memory)
- HeyBrain connectors live today: Google Drive, Notion, GitHub, Web Crawler. In beta: Slack, PostHog, Fireflies, Gmail, Google Calendar. "MCP custom servers: up to 2"; "External agent platforms (for example Claude Code, Cursor...)" are counted per member — [pricing](https://heybrain.io/pricing)
- The HeyBrain guide's own FAQ says "Google Drive and Notion today" — [guide](https://heybrain.io/guide-center/claude-memory). The pricing page, updated 1 Nov 2026, adds GitHub and Web Crawler — [pricing](https://heybrain.io/pricing). The guide is probably older than the pricing page.
- A related YouTube video, "Give Your Coding Agents a Brain (Works for Claude Code, Codex and Cursor)" — [YouTube](https://www.youtube.com/watch?v=mHkK1EKT3ns). I did not verify whether it is HeyBrain's own channel.
- Graphify mechanics: Tree-sitter covers about 25 languages, NetworkX holds the graph, and Leiden community detection (graspologic) finds "god nodes" — [Stackademic](https://blog.stackademic.com/does-graphify-cut-claude-code-costs-the-token-math-a-skeptic-should-run-first-fdfc989d3bce). Every edge is tagged EXTRACTED or INFERRED. Commands include `graphify explain` and `graphify path` — [README](https://github.com/Graphify-Labs/graphify)
- For the token-cost criticism, see the section above — [Stackademic](https://blog.stackademic.com/does-graphify-cut-claude-code-costs-the-token-math-a-skeptic-should-run-first-fdfc989d3bce); [HeyBrain](https://heybrain.io/guide-center/claude-memory)
- Positive coverage: "Cuts Large Codebase Costs by 70x" — [MindStudio](https://www.mindstudio.ai/blog/graphify-claude-code-knowledge-graph-large-codebase-70x); "71x Fewer Tokens" — [Towards AI](https://pub.towardsai.net/turn-any-codebase-into-a-knowledge-graph-71cd233e33f7); "Pass 1 (code parsing) runs entirely on your machine with zero token cost — only Pass 3 touches Claude's API, and only once" — [YouTube](https://www.youtube.com/watch?v=BkHps04qGgc)
- An independent hands-on test (mejba.me, as reported by Stackademic) found a hidden circular dependency, and the first build took under 3 minutes — [Stackademic](https://blog.stackademic.com/does-graphify-cut-claude-code-costs-the-token-math-a-skeptic-should-run-first-fdfc989d3bce)

### Inferences
- HeyBrain suits business-document memory (Drive and Notion) across Claude and Codex. It is not a coding-decision log. Its critique of Graphify is marketing from a competitor.
- Graphify is best treated as a codebase map that complements a decision memory such as basic-memory or claude-mem.

### Gaps
- I did not find HeyBrain's company legal name, funding or founding date. "Jayson" is the only person named.
- I did not verify a HeyBrain free tier beyond the pricing FAQ's mention of "Free and Team Free" with 2 basic connectors.
- I could not read the Graphify Reddit thread's comments.
