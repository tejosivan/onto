# Production-Grade Graph RAG Over GitHub + Jira + SharePoint

**A deep dive: is it a solved problem, where does meaning live, and do you need Pinecone next to Neo4j?**

*Research date: July 17, 2026. Built from 23 fetched sources, 110 extracted claims, 25 adversarially verified (24 confirmed, 1 refuted). Confidence levels are noted where they matter.*

---

## 1. The short answers

**Is multi-source Graph RAG possible?** Yes — and it is production-deployed at industry leaders, but only in partial forms. Nobody has published an open, verified, end-to-end reference that unifies GitHub + Jira + SharePoint specifically. What exists is a set of proven building blocks you compose: LinkedIn proved graph-structured RAG over ticket data in production, Atlassian operates a 150-billion-object multi-source work graph commercially, and Microsoft GraphRAG plus Neo4j's GraphRAG stack give you the open reference architecture and tooling. So: the *pattern* is solved; the *specific composition* is yours to build.

**Where do the two kinds of meaning live?** Semantic meaning lives in embeddings (of chunks, entities, and sometimes relations); relational meaning lives in typed edges and the ontology of the graph. There are two proven placements: keep them in **separate stores** (Microsoft GraphRAG's default: graph tables in Parquet, embeddings in LanceDB) or **co-locate them** (Neo4j: embeddings stored as properties on nodes, indexed by a native HNSW vector index, traversable in the same Cypher query).

**Do you need Pinecone next to Neo4j?** No — not at your likely scale. Neo4j's native vector index is GA, HNSW-based, works on nodes *and* relationships, and its official GraphRAG library treats external vector stores (Pinecone, Weaviate, Qdrant) as optional add-ons, not requirements. The honest caveat: this is settled at the *capability* level; no credible head-to-head performance benchmark of Neo4j HNSW vs. Pinecone-class stores at extreme scale survived verification. Start Neo4j-only; add a dedicated vector store only if you hit measured recall/latency limits.

**What is genuinely unsolved?** Cross-source entity resolution — linking a PR to the Jira ticket to the SharePoint design doc. This is the part you will build custom, and it's where most of your engineering effort should go.

---

## 2. Who has done this (industry evidence)

### LinkedIn — production Graph RAG over tickets (strongest public proof)

LinkedIn's SIGIR 2024 industry-track paper ([arXiv:2404.17723](https://arxiv.org/abs/2404.17723)) is the closest public analogue to your Jira use case, deployed in their customer-service org for ~6 months at time of publication. Confidence: high (3–0 verification), though all figures are self-reported on one proprietary dataset.

Their pattern, which transfers directly to Jira tickets:

- They build a knowledge graph from historical issues that **preserves intra-issue structure** (summary, description, steps, resolution as connected nodes — not one flat text blob) and **inter-issue relations** (duplicates, links, similarity).
- At query time an LLM parses the query, **embeddings are used only to locate entry-point nodes**, and then **graph traversal retrieves the relevant sub-graph** which becomes the generation context.
- Results vs. conventional flat-chunk RAG: **+77.6% retrieval MRR** (0.927 vs 0.522), **+0.32 BLEU**, and in live deployment a **28.6% reduction in median issue-resolution time** (randomized team split).

The design insight for you: the win came from *not* destroying ticket structure at chunking time. A Jira ticket is already a semi-structured graph — flattening it into chunks throws away exactly the signal Graph RAG exploits.

### Atlassian — Teamwork Graph (proof at multi-source scale)

Atlassian's Teamwork Graph ([announcement](https://www.atlassian.com/blog/company-news/teamwork-graph-team-26), [context-gap post](https://www.atlassian.com/blog/company-news/closing-the-ai-context-gap)) stitches together people, goals, code, and content across Jira, Confluence, Bitbucket **and connected third-party SaaS apps** — over **150 billion objects and relationships**. It normalizes 100+ connectors into standardized object types in one graph model rather than per-source schemas. Their claim: grounding AI responses in the graph delivered **44% more accurate results using 48% fewer tokens** versus agents assembling context tool-by-tool. Treat the numbers as medium-confidence (vendor benchmark, undisclosed methodology), but the architecture is a direct existence proof for exactly the kind of multi-source work graph you're describing — it's just proprietary.

### Microsoft — GraphRAG (the canonical open reference)

Microsoft's GraphRAG ([paper arXiv:2404.16130](https://arxiv.org/abs/2404.16130), [docs](https://microsoft.github.io/graphrag/)) defines *when* graphs matter: conventional vector RAG fails on **global sensemaking questions** ("what are the main themes across this corpus?", "how do these systems relate?") because those are query-focused summarization tasks, not needle-in-haystack retrieval. Note that GraphRAG **augments rather than replaces** vector search — it still ships a vector store internally.

### Glean

Glean was in scope but no verified claims about its internal architecture survived fact-checking. Its public position ([blog](https://www.glean.com/blog/knowledge-graph-vs-vector-database)) is that robust enterprise architectures are hybrid — knowledge graph for entities/relationships/permissions, vector search for semantics of unstructured content — which is directionally consistent with everything above, but treat it as vendor commentary, not verified architecture.

**Bottom line:** you are not doing something exotic. You are re-implementing, at your scale, what Atlassian sells and LinkedIn published — using Microsoft's and Neo4j's open tooling as the skeleton.

---

## 3. Where semantic vs. relational meaning is stored — two proven architectures

### Option A — Separate stores (Microsoft GraphRAG default)

GraphRAG deliberately splits the two kinds of meaning. **Parquet tables** hold the relational layer (entities, relationships, community reports); **LanceDB** (swappable for Azure AI Search or CosmosDB) holds *only* the embeddings. A maintainer states it plainly: "Parquet is used for general storage, lancedb is used for vector search, so only the embeddings are loaded there" ([GitHub discussion #787](https://github.com/microsoft/graphrag/discussions/787)). Since GraphRAG 1.0 the separation was strengthened — embeddings were removed from Parquet entirely (~80% disk savings on the graph tables). Confidence: high.

When this makes sense: batch-indexed, mostly-static corpora; teams already on a lakehouse; when you want to swap vector backends independently.

### Option B — Co-located (Neo4j)

Neo4j stores embeddings **as properties on the same nodes (and relationships) that carry the graph structure**, indexed by a native HNSW ANN index — GA since 5.13, up to 4096 dimensions ([vector search guide](https://neo4j.com/developer/genai-ecosystem/vector-search/), [Cypher manual](https://neo4j.com/docs/cypher-manual/current/indexes/semantic-indexes/vector-indexes/)). A vector query returns *graph nodes with similarity scores*, which you can traverse in the same Cypher statement — semantic entry, relational expansion, one round trip, one database. The official `neo4j-graphrag-python` library's own ingestion pipeline saves chunk embeddings as `Chunk` node properties, and offers Pinecone/Weaviate/Qdrant only as *optional* external retrievers. Confidence: high.

One time-sensitive note: `db.index.vector.queryNodes(...)` procedures are being deprecated in favor of the new Cypher `SEARCH` clause as of Neo4j 2026.01+ — write new code against `SEARCH` where your version supports it.

When this makes sense: your case. Continuously-updated multi-source graphs, retrieval that always mixes similarity with traversal, a team that wants one operational system.

### So: Neo4j alone, or Neo4j + Pinecone?

The verified position: **a separate flat vector store is optional, not required, at moderate scale.** Neo4j alone can serve both roles — semantic (HNSW vector index + full-text index) and relational (Cypher traversal) — and its `HybridRetriever` / `HybridCypherRetriever` fuse those signals natively. The unresolved part: nobody published a credible benchmark of where Neo4j's HNSW hits a wall versus Pinecone-class stores (that's an open question, not a hidden "no"). For a corpus the size of a company's GitHub + Jira + SharePoint — likely millions of chunks, not billions — practitioner consensus and Neo4j's own architecture say single-store is fine. The pragmatic hedge: keep your embedding logic behind a thin retrieval interface so a second store can be bolted on later without re-architecting. What you should *not* do is start with two databases and a sync pipeline between them — that sync (keeping graph node IDs consistent with vector-store metadata as tickets/PRs mutate) is a permanent operational tax you may never need to pay.

---

## 4. The ingestion pipeline (and your schema)

### The canonical LLM-driven pipeline

Both Microsoft GraphRAG and Neo4j package the same shape, first-party:

1. **Chunk** documents into TextUnits.
2. **Extract** entities, relationships, and (optionally) claims from each chunk with an LLM.
3. **Cluster** the resulting graph hierarchically with the **Leiden** community-detection algorithm.
4. **Summarize** each community bottom-up, pregenerating "community reports" used at query time.

Neo4j's `neo4j-graphrag-python` ships the full component chain — data loader, text splitter, chunk embedder, schema builder, lexical graph builder, entity/relation extractor, graph pruner, KG writer, entity resolver ([KG builder guide](https://neo4j.com/docs/neo4j-graphrag-python/current/user_guide_kg_builder.html)). Two caveats, both verified: the KG-construction feature is **marked experimental** (API changes expected; requires APOC), and **neither Microsoft's nor Neo4j's pipeline is specialized for code, tickets, or SharePoint out of the box** — they are document-generic.

One warning from the fact-check: a claim that cheap dependency-parsing extraction achieves ~94% of LLM extraction quality was **refuted (0–3 votes)**. Do not budget on skipping the LLM for extraction of unstructured content; no cheap substitute is validated.

### The crucial insight for your three sources: most of your graph is free

The LLM-extraction pipeline above is designed for *unstructured* text. But GitHub, Jira, and SharePoint are **already graphs** — you should harvest their explicit structure via APIs before running a single extraction prompt:

- **GitHub:** `Repo → contains → File`, `Commit → modifies → File`, `PR → contains → Commit`, `PR → authored_by → Person`, `PR → reviewed_by → Person`, `File → imports → File` (from static analysis), `Commit → parent → Commit`.
- **Jira:** `Epic → has → Story`, `Ticket → blocks/duplicates/relates_to → Ticket`, `Ticket → assigned_to → Person`, `Comment → on → Ticket`, `Ticket → in → Sprint/Project`.
- **SharePoint:** `Document → in → Site/Library`, `Document → authored_by → Person`, `Document → links_to → Document/URL` (hyperlinks inside docs are edges).

Reserve LLM extraction for what only it can do: pulling *concepts* out of prose (a design doc mentions "the payments retry service"; a ticket describes a bug in it) so that heterogeneous items connect through shared domain entities. This two-layer design — a **lexical/structural graph** from APIs + a **domain-entity graph** from LLM extraction, with `Chunk` nodes carrying embeddings and `MENTIONS` edges into the entity layer — is exactly the shape Neo4j's lexical-graph builder produces and LinkedIn's ticket KG validated.

### Cross-source entity resolution — the genuinely hard part

This is the piece with no turnkey answer, and the research is blunt about it (all high-confidence, 3–0):

- Neo4j's library ships only **three within-graph resolvers** — exact name match, spaCy embedding similarity, fuzzy string match. There is no structured cross-source linker.
- The problem is real at scale: an empirical study of 500k+ issues found **only ~42.2% of GitHub issues are correctly linked to their resolving commits** in the wild ([study, via ACM](https://dl.acm.org/doi/10.1145/3808191)). (Figure dates to 2019; GitHub's auto-linking has improved since, but the gap remains large.)
- State of the art for recovering missing links is **LinkAnchor** ([arXiv:2508.12232](https://arxiv.org/abs/2508.12232)) — an autonomous LLM agent that lazily fetches commit history, issue threads (GitHub Issues *and* Jira), and the parsed codebase via function calls, framing link recovery as a search problem rather than pairwise embedding similarity.

Your practical playbook, in order of cost:

1. **Deterministic key matching first.** Jira keys (`PROJ-1234`) in commit messages, branch names, and PR titles; ticket/PR URLs pasted inside SharePoint docs and Jira comments; identical file paths. This is how Atlassian's own smart-commit linking works, it's nearly free, and it should be your highest-precision edge type. Enforce the convention socially (branch naming, PR templates) — every enforced convention is resolution logic you don't have to build.
2. **Identity stitching for people.** Map GitHub handle ↔ Jira account ↔ SharePoint author through your directory (email/SSO). Person nodes are the strongest cross-source join key you have.
3. **LLM-assisted linking last**, for the residue: LinkAnchor-style agentic lookup or LLM adjudication of candidate pairs proposed by embedding similarity + shared-entity overlap. Store these edges with a confidence property and provenance so retrieval can weight them.

---

## 5. Retrieval patterns — your menu

Verified against [Microsoft's query docs](https://microsoft.github.io/graphrag/query/overview/) and the [GraphRAG survey (arXiv:2408.08921)](https://arxiv.org/pdf/2408.08921):

- **Global Search** — reason over pregenerated community summaries; for corpus-wide questions ("what are the main architectural themes across our repos?").
- **Local Search** — embed the query, land on entities, fan out to neighbors, chunks, and community context; for entity-centric questions ("what's the history of the auth service?"). This is LinkedIn's pattern and will be your workhorse.
- **DRIFT Search** — local search augmented with community context; a middle path.
- **Basic Search** — plain top-k vector search; the fallback, and per benchmarks often *sufficient* for simple fact lookup.
- **Hybrid vector + graph fusion** — SAP's production-oriented pattern for enterprise code corpora ([arXiv:2507.03226](https://arxiv.org/abs/2507.03226), medium confidence): fuse vector similarity and graph traversal via **Reciprocal Rank Fusion**, and — the interesting part — maintain **separate embeddings at multiple granularities: chunks, entities, and relations**. Gains of up to 15% answer quality over vector-only on their legacy-code datasets.

The honest calibration, from GraphRAG-Bench-style evaluations: **graph advantages concentrate on multi-hop reasoning and corpus-level summarization; plain vector RAG matches or beats GraphRAG on simple fact retrieval, at far lower cost.** Production systems therefore route by question type — don't fire up community-summary reasoning to answer "who's assigned to PROJ-1234."

---

## 6. Recommended architecture for your build

A concrete composition of the verified patterns:

**Store: single Neo4j instance.** Typed schema per source (`File`, `Commit`, `PR`, `Ticket`, `Epic`, `Comment`, `Document`, `Person`, `Project`), plus `Chunk` nodes carrying text + embedding (native vector index), plus LLM-extracted `Concept`/`System` entities with `MENTIONS` edges from chunks. Relational meaning = the typed edges; semantic meaning = the embedding properties. No Pinecone until a measured limit says otherwise.

**Ingestion: three connectors → one graph model** (Atlassian's normalization pattern). API-harvested structural edges are ground truth; LLM extraction (Microsoft/Neo4j pipeline shape) adds the concept layer over prose; Leiden + community summaries only if you need global-sensemaking queries — you can defer this.

**Entity resolution: deterministic → identity → LLM**, in that order, with confidence-scored edges (Section 4).

**Retrieval: routed.** Simple lookups → hybrid vector+full-text (`HybridRetriever`); entity/history questions → local search via `HybridCypherRetriever` (vector entry + Cypher traversal); cross-cutting "state of X" questions → community summaries if you built them. Fuse with RRF where you combine signals.

**Incremental sync** via webhooks (GitHub events, Jira webhooks, SharePoint change notifications) rather than re-indexing — one of the operational reasons co-location beats a two-store sync pipeline for continuously-mutating sources.

---

## 7. Videos and talks

Verified (I confirmed title/speaker/content):

- **[GraphRAG: The Marriage of Knowledge Graphs and RAG — Emil Eifrem (Neo4j CEO), AI Engineer World's Fair](https://www.youtube.com/watch?v=knDDGYHnnSI)** — the conceptual case: where embeddings vs. graph edges live, when to combine them, explainability.
- **[Practical GraphRAG: Making LLMs Smarter with Knowledge Graphs — Michael Hunger, Jesús Barrasa, Stephen Chin (Neo4j)](https://www.youtube.com/watch?v=XNneh6-eyPg)** — implementation patterns and advanced RAG over connected data; the most hands-on of the three.
- **[Graph RAG: Building Smarter Retrieval Workflows with Knowledge Graphs — Cassie Shum, InfoQ/QCon](https://www.infoq.com/presentations/graph-rag-llm/)** — enterprise pipeline focus: entity/relationship extraction from unstructured sources into an evolving KG, plus agentic orchestration over multiple reasoners.

Promising, found but not independently verified by me — vet before relying on them:

- [NODES AI 2026 — Agentic GraphRAG: Autonomous Knowledge Graph Construction and Adaptive Retrieval](https://neo4j.com/videos/nodes-ai-2026-agentic-graphrag-autonomous-knowledge-graph-construction-and-adaptive-retrieval-2/) (Neo4j's NODES conference archive is the single richest vein for this topic — worth browsing generally).
- [Neo4j Live: Entity Architecture for Efficient RAG on Graphs](https://www.youtube.com/watch?v=O9vf7Au4orQ)
- [Your First GraphRAG Demo — A Video Walkthrough (Microsoft, Azure AI Foundry)](https://techcommunity.microsoft.com/blog/azure-ai-foundry-blog/your-first-graphrag-demo---a-video-walkthrough/4410246)
- [Agentic RAG with Knowledge Graphs Explained — AI Agents Conference 2025](https://www.youtube.com/watch?v=Z9d_lznEoQY)

One honest gap: no talk was found that walks through a **GitHub + Jira + SharePoint** build specifically. The closest substitutes are the Neo4j implementation talks above plus the LinkedIn paper for the ticket-graph design.

---

## 8. Caveats and open questions

Numbers to hold loosely: LinkedIn's 28.6%/77.6% (self-reported, one dataset, weak BLEU baseline), Atlassian's 44%/48%/150B (marketing benchmark, undisclosed methodology), SAP's 15% (preprint, small proprietary datasets). The *directions* all agree; the magnitudes may not transfer.

Open questions the research could not settle: at what corpus scale Neo4j's HNSW actually loses to a dedicated vector store (no credible head-to-head found); what LLM extraction costs at millions-of-documents scale and what cheaper pipelines are actually validated (the one cost-saving claim tested was refuted); and how Glean/Atlassian technically perform cross-source identity stitching (deterministic vs. ML vs. LLM) and at what precision.

Time-sensitive facts as of July 2026: Neo4j's `db.index.vector.queryNodes` is deprecated in favor of the `SEARCH` clause (2026.01+); Neo4j's KG-builder remains experimental; Microsoft GraphRAG's Parquet+LanceDB defaults are pluggable and may change.

---

## Key sources

**Primary/peer-reviewed:** [LinkedIn KG-RAG, SIGIR 2024](https://arxiv.org/abs/2404.17723) · [Microsoft GraphRAG paper](https://arxiv.org/abs/2404.16130) · [Microsoft GraphRAG docs](https://microsoft.github.io/graphrag/) · [GraphRAG query modes](https://microsoft.github.io/graphrag/query/overview/) · [GraphRAG storage split (maintainer)](https://github.com/microsoft/graphrag/discussions/787) · [Neo4j vector search](https://neo4j.com/developer/genai-ecosystem/vector-search/) · [Neo4j vector indexes (Cypher manual)](https://neo4j.com/docs/cypher-manual/current/indexes/semantic-indexes/vector-indexes/) · [neo4j-graphrag-python KG builder](https://neo4j.com/docs/neo4j-graphrag-python/current/user_guide_kg_builder.html) · [neo4j-graphrag-python retrievers](https://neo4j.com/docs/neo4j-graphrag-python/current/user_guide_rag.html) · [Issue-commit link study](https://dl.acm.org/doi/10.1145/3808191) · [LinkAnchor](https://arxiv.org/abs/2508.12232) · [SAP hybrid retrieval](https://arxiv.org/abs/2507.03226) · [GraphRAG survey](https://arxiv.org/pdf/2408.08921)

**Vendor/industry:** [Atlassian Teamwork Graph](https://www.atlassian.com/blog/company-news/teamwork-graph-team-26) · [Atlassian: closing the AI context gap](https://www.atlassian.com/blog/company-news/closing-the-ai-context-gap) · [Glean: KG vs vector DB](https://www.glean.com/blog/knowledge-graph-vs-vector-database) · [Neo4j: GraphRAG with LangChain](https://neo4j.com/blog/developer/global-graphrag-neo4j-langchain/) · [Neo4j: hybrid retrieval](https://neo4j.com/blog/developer/enhancing-hybrid-retrieval-graphrag-python-package/) · [Neo4j: entity-resolved KGs](https://neo4j.com/blog/developer/entity-resolved-knowledge-graphs/)
