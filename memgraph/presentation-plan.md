# Memgraph Ingester Demo Presentation Plan

Audience: engineers and AI-agent users who want faster, more reliable codebase navigation.
Duration: about 25 minutes.
Demo repo: `memgraph-ingester` itself.

## 0. Speaker Setup Checklist

Run these checks before the presentation, not during the timed demo:

```bash
docker --version
brew --version
memgraph-ingester --version
python3 --version
uvx --version
```

Confirm the local repo is ready:

```bash
cd /Users/Oleksii_Usatov/my/memgraph-ingester
git status --short
```

Keep these terminal tabs ready:

1. Memgraph server tab.
2. Install and ingestion tab.
3. Agent console tab with Memgraph instructions enabled.
4. Backup CLI verification tab using `mgtools`.

Use the newest benchmark headline from the current README and benchmark results:

- With Memgraph: `4,920,496` billed tokens.
- Without Memgraph: `13,934,313` billed tokens.
- Overall reduction: `65%` fewer billed tokens.
- Tool calls: `26%` fewer.
- Files opened: `42%` fewer.

Do not use older benchmark numbers from `docs/guides/getting-started.md`.

## 1. Opening: What This Is (0:00-2:00)

Say:

> Memgraph Ingester indexes a local codebase into Memgraph so an AI agent can start from a real code graph instead of repeatedly scanning raw files. It captures files, packages, types, methods, fields, inheritance, best-effort calls, and optional durable project memory.

Then frame the demo:

> In this demo, we will install it with Homebrew, ingest this project into itself, connect an agent with MCP, show the no-MCP path, and then ask the agent to resolve code with exact graph tools, with RAG, and with project memory.

Main value:

> The point is not just search. The point is controlled discovery: exact symbol lookup when you know the name, semantic RAG when you only know the concept, and memory when the agent should remember project-specific rules across sessions.

## 2. Start Memgraph (2:00-3:30)

Run:

```bash
docker run -p 7687:7687 -p 7444:7444 --name memgraph --memory=4g --memory-swap=4g memgraph/memgraph-mage:3.9.0
```

Say:

> Memgraph exposes Bolt on `bolt://localhost:7687`. The ingester writes project-scoped nodes into this database, so multiple repos can share one Memgraph instance safely.

If the container already exists:

```bash
docker start memgraph
```

## 3. Install With Homebrew (3:30-5:00)

Run:

```bash
brew tap ousatov-ua/memgraph-ingester
brew install memgraph-ingester
memgraph-ingester --version
```

Say:

> Homebrew gives us the native executable. The native executable does not require Java for normal use, and managed parser runtimes mean JavaScript, TypeScript, Python, and ctags fallback can work without installing those runtimes globally.

## 4. Install Agent Access With MCP (5:00-7:00)

Say:

> For agent use, the best path is MCP. The MCP server exposes high-level project-scoped tools: server status, exact lookup, call graph traversal, semantic code search, memory search, and memory lifecycle updates.

Show the MCP server command:

```bash
uvx memgraph-ingester-mcp
```

For Codex, show the config shape:

```toml
[mcp_servers.memgraphIngester]
command = "uvx"
args = ["memgraph-ingester-mcp"]
startup_timeout_ms = 20_000

[mcp_servers.memgraphIngester.env]
MEMGRAPH_INGESTER_MCP_BOLT_URI = "bolt://localhost:7687"
MEMGRAPH_INGESTER_MCP_READ_ONLY = "false"
```

Say:

> Keep read-only mode off for this demo because we want the agent to create a memory record later. In a stricter environment, set `MEMGRAPH_INGESTER_MCP_READ_ONLY` to `true`.

## 5. Ingest This Project Into Itself (7:00-10:00)

Run from the repository root:

```bash
cd /Users/Oleksii_Usatov/my/memgraph-ingester

memgraph-ingester \
  --source . \
  --bolt bolt://localhost:7687 \
  --project memgraph-ingester \
  --with-memories \
  --wipe-project-code \
  --init-instructions \
  --apply-schema
```

Say:

> This applies schema, clears only code graph data for the `memgraph-ingester` project, indexes source files, refreshes code embeddings, includes memory workflows, and installs managed agent instructions.

Important safety note:

> `--wipe-project-code` is project-scoped. It does not delete other projects, and it does not delete memory unless `--wipe-project-memories` is explicitly used.

Verify through the agent if MCP is connected:

> Please call `server_status` for project `memgraph-ingester` and summarize the indexed languages, file count, method count, and vector indexes.

Backup CLI verification:

```bash
.venv-mgtools/bin/mgtools server_status --project memgraph-ingester
```

## 6. No-MCP Path With `mgtools` (10:00-12:00)

Say:

> MCP is the cleanest agent integration, but Memgraph Ingester also supports environments where no MCP server is available. In that case, it can install instructions that tell the agent to use the `mgtools` CLI. The CLI exposes the same endpoint family, one subcommand per tool.

Install no-MCP instructions:

```bash
memgraph-ingester -P memgraph-ingester --no-mcp --with-memories
```

Install the CLI helper:

```bash
python3 -m venv .venv-mgtools
.venv-mgtools/bin/pip install --quiet --upgrade memgraph-ingester-tool
.venv-mgtools/bin/mgtools server_status --project memgraph-ingester
```

Say:

> The important rule for no-MCP mode is that agents should call the venv binary by path. They should not rely on shell state or `PATH` persisting between tool calls.

## 7. Short Explanation: Embeddings And RAG (12:00-14:00)

Say:

> Embeddings turn text into vectors, so conceptually similar text lands close together. RAG, retrieval-augmented generation, uses those vectors to find relevant context before the agent answers.

Then distinguish Memgraph Ingester from plain text chunking:

> Here, RAG chunks are not detached snippets. `CodeChunk` rows are derived from parsed structure and linked back to files, classes, methods, and fields. `MemoryChunk` rows are derived from durable project memory records. So the agent can search semantically first, then verify with exact graph relationships and source locations.

Use this contrast:

> Exact lookup answers: "I know the symbol; show me its implementation and callers." RAG answers: "I do not know the symbol; find the concept."

## 8. Agent Demo: Exact Lookup Without RAG (14:00-16:00)

Goal: show deterministic graph traversal when the symbol is known.

Tell the agent:

> Using the Memgraph code graph for project `memgraph-ingester`, find the implementation of `AgentInstructionsInstaller.install` and its direct callers without using RAG or semantic search. Use exact symbol/call-graph tools only, then summarize the files and line ranges you found.

Expected agent behavior:

- Use exact method lookup for `AgentInstructionsInstaller.install`.
- Use caller lookup for direct callers.
- Return implementation file and line range.
- Return caller files and line ranges.
- Avoid broad source scans and semantic search.

Backup CLI commands:

```bash
.venv-mgtools/bin/mgtools code_lookup_methods AgentInstructionsInstaller.install --project memgraph-ingester --limit 5 --format table_json
.venv-mgtools/bin/mgtools code_callers AgentInstructionsInstaller.install --project memgraph-ingester --limit 5 --include-tests --format table_json
```

Say:

> This is not RAG. This is graph structure: known method, exact symbol lookup, direct call edges.

## 9. Agent Demo: Semantic Search With RAG (16:00-18:00)

Goal: show concept-first discovery when the symbol is not known.

Tell the agent:

> Using RAG/semantic search in the Memgraph code graph for project `memgraph-ingester`, find where the project implements agent instruction setup for both MCP and no-MCP workflows. Start from a semantic query, then verify the best result with exact graph lookup before answering.

Expected agent behavior:

- Start with a semantic code search around agent instructions, MCP, no-MCP, and memory workflow.
- Identify likely implementation around instruction options and installer behavior.
- Verify the result with exact lookup before answering.
- Explain the difference between discovery and verification.

Backup CLI command:

```bash
.venv-mgtools/bin/mgtools code_search "agent instructions without MCP CLI template memory workflow" --project memgraph-ingester --limit 5 --format table_json
```

Say:

> This is where RAG helps: we started with a concept, not a method name. But we still verify through structure before trusting the answer.

## 10. Agent Demo: Create Memory Through The Agent (18:00-20:00)

Goal: show durable project knowledge created from a natural-language instruction.

Tell the agent:

> Please remember as a soft Rule: when working on agent instruction setup, always present both paths: MCP server setup and no-MCP `mgtools` setup; link this memory to the class `io.github.ousatov.tools.memgraph.AgentInstructionsInstaller`.

Say:

> I am not manually writing Cypher or calling the memory CLI here. I am telling the agent what to remember. The agent should map that sentence onto the memory schema, create a Rule, and link it to a code reference.

Expected agent behavior:

- Inspect memory schema if needed.
- Create a `Rule` with severity `soft`.
- Link the memory to `io.github.ousatov.tools.memgraph.AgentInstructionsInstaller`.
- Report the memory ID and summarize the saved rule.

Backup verification:

```bash
.venv-mgtools/bin/mgtools memory_orientation --compact --project memgraph-ingester
```

## 11. Agent Demo: Search Memory With RAG (20:00-21:30)

Goal: show that memory participates in RAG and affects future answers.

Tell the agent:

> Search project memory for guidance about configuring agents with MCP and without MCP. Use memory RAG first, then fetch the matching memory record and explain how it should affect your answer.

Expected agent behavior:

- Use memory RAG/search first.
- Fetch the matching memory record.
- Explain that future answers about agent setup should include both MCP and no-MCP paths.

Backup CLI command:

```bash
.venv-mgtools/bin/mgtools memory_search "configure agents with MCP and without MCP" --project memgraph-ingester --limit 5
```

Say:

> This is the difference between a stateless assistant and a project-aware agent. The memory is not buried in chat history. It is stored next to the graph and can be retrieved semantically.

## 12. Fast Live Code-Edit Task (21:30-24:00)

Goal: demonstrate a real code edit and show, without prompting it directly, that the agent follows
the Rule created earlier.

Tell the agent:

> Make the agent instruction setup help clearer. Keep the edit tiny and run focused tests.

Why this is a good live task:

- It edits real Java code, but should stay near CLI/help text.
- It is fast: likely targets are `AgentInstructionsInstaller`, `InstructionsCliOptions`, or instruction templates.
- The prompt does not mention project memory, rules, MCP, no-MCP, or `mgtools`.
- The saved Rule is linked to the agent instruction setup code, so a well-guided agent should discover and apply it during normal orientation.
- It has a clear pass/fail signal: the final edit or summary should preserve both setup paths, not collapse the guidance to only MCP or only CLI.

Expected agent behavior:

- Perform normal project orientation, which should surface the Rule created in section 10 because it is attached to agent instruction setup code.
- Use code graph lookup or RAG to locate the relevant implementation before reading source.
- Make a narrow code edit in the agent instruction setup/help area.
- Preserve both setup paths in the resulting help or generated guidance: MCP server setup and no-MCP `mgtools` setup.
- Run focused instruction-related tests, for example `IngesterCliInstructionsTest` and `AgentInstructionsInstallerTest`.
- Report the changed file, exact behavior change, validation result, and any project rule it applied.

Suggested validation command for the agent:

```bash
rtk bash /tmp/maven-summary.sh -q -Dtest=IngesterCliInstructionsTest,AgentInstructionsInstallerTest test
```

Say:

> Notice that the prompt was deliberately tiny. If the agent still preserves both setup paths, it means project memory is shaping the edit without being spoon-fed in the request.


## 13. Close (24:00-25:00)

Say:

> Memgraph Ingester gives an agent three modes of knowing: exact structure when the name is known, RAG when the concept is known, and memory when the project has durable rules. In the benchmark on this codebase, Memgraph-backed runs used 65% fewer billed tokens overall, with 26% fewer tool calls and 42% fewer opened files.

Final takeaway:

> Use exact lookup for precision, RAG for discovery, and memory for durable team/project knowledge.

## Fallbacks And Recovery

If Docker Memgraph is already running:

```bash
docker start memgraph
```

If Homebrew install is already done:

```bash
memgraph-ingester --version
```

If MCP is unavailable, switch to no-MCP mode:

```bash
memgraph-ingester -P memgraph-ingester --no-mcp --with-memories
python3 -m venv .venv-mgtools
.venv-mgtools/bin/pip install --quiet --upgrade memgraph-ingester-tool
.venv-mgtools/bin/mgtools server_status --project memgraph-ingester
```

If memory write access is disabled, say:

> In this environment memory writes are read-only, so I will show the intended sentence and then demonstrate memory search against existing records.

If semantic search returns a noisy result, say:

> RAG is discovery, not proof. I will verify the candidate with exact graph lookup before treating it as the answer.

If ingestion takes too long during the live demo:

```bash
.venv-mgtools/bin/mgtools server_status --project memgraph-ingester
```

Then say:

> I pre-indexed the project so we can focus on agent behavior rather than waiting on ingestion.

## Cleanup After The Demo

Stop Memgraph if needed:

```bash
docker stop memgraph
```

Do not delete demo memories during the talk. If cleanup is needed later, use exact memory IDs and prefer status changes over deletion unless the memory was wrong or duplicated.
