# Engineering Knowledge Graph Ontology

**Sources covered:** GitHub · Jira · SharePoint
**Model:** Labeled property graph (Neo4j / Memgraph / Neptune / FalkorDB compatible)
**Purpose:** Foundation schema for a cross-source knowledge graph and GraphRAG retrieval layer
**Version:** 1.0 — July 2026

---

## 1. Design Principles

These six principles drive every modeling decision below. Read this section first — the rest of the document is mechanical once these are clear.

**P1 — One Person, many accounts.** The single highest-value decision in a multi-source graph. A GitHub committer, a Jira assignee, and a SharePoint document author are often the same human. We model one unified `Person` node per human, with an `Account` node per source system identity, connected via `HAS_ACCOUNT`. Entity resolution happens at ingestion (primary key: email; fallback: display-name matching with manual review). If you skip this, cross-source questions ("what has Priya worked on?") become impossible.

**P2 — Provenance on everything.** Every node and relationship ingested from a source system carries: `source` (`github` | `jira` | `sharepoint`), `sourceId` (the system's native ID), `url` (deep link back to the source), and `ingestedAt` / `syncedAt` timestamps. This makes the graph auditable, refreshable, and lets GraphRAG answers cite their sources.

**P3 — Secondary labels for abstraction.** Property graphs allow multiple labels per node. Every node gets one *primary* label (e.g., `PullRequest`) and one or more *secondary* labels that group it into an abstract category. This lets queries span sources without enumerating types (`MATCH (w:WorkItem) WHERE ...` finds Jira issues *and* pull requests).

| Secondary label | Members |
|---|---|
| `Actor` | Person, Team, Account |
| `Container` | Organization, Repository, JiraProject, Board, Site, DocumentLibrary, Folder |
| `WorkItem` | JiraIssue, PullRequest, GitHubIssue |
| `Content` | File, Document, SitePage, Comment, Review, Commit (message), JiraIssue (description) |
| `Event` | Commit, Release, WorkflowRun, DocumentVersion |
| `SemanticNode` | Chunk, Topic, Community |

**P4 — Statuses and labels are properties, not nodes.** Workflow status (`"In Progress"`), Jira labels, file language, etc. are stored as node properties (indexed where needed), not as separate nodes. Nodes are reserved for things with identity and relationships. Exception: `Component` and `Version` in Jira are nodes because tickets genuinely relate *through* them.

**P5 — Text-bearing nodes anchor the GraphRAG layer.** Any node whose text you want retrievable (documents, code files, ticket descriptions, PR bodies, comments) is chunked; `Chunk` nodes hold embeddings and link back via `PART_OF`. Extracted entities and topics link chunks to the domain graph via `MENTIONS`. This is the bridge between vector search and graph traversal — see §7.

**P6 — Cross-source edges are first-class, extracted at ingestion.** The payoff of this whole exercise is edges like `(Commit)-[:REFERENCES]->(JiraIssue)` (parsed from smart-commit keys like `PROJ-123` in commit messages) and `(Document)-[:MENTIONS]->(Repository)`. These are listed in §6 and should be treated as required pipeline features, not nice-to-haves.

---

## 2. Node Catalog — Shared / Cross-Source

### Person `(:Person:Actor)`
The unified human identity. One node per real person, regardless of how many systems they appear in.

| Property | Type | Notes |
|---|---|---|
| `id` | string | Internal UUID (you mint this) |
| `displayName` | string | Canonical name |
| `email` | string | Primary resolution key; unique-indexed |
| `title` | string | Job title, if known |
| `active` | boolean | Still at the org? |

### Account `(:Account:Actor)`
A per-system identity owned by a Person. Keeps messy source-system usernames out of the Person node.

| Property | Type | Notes |
|---|---|---|
| `source` | string | `github` \| `jira` \| `sharepoint` |
| `sourceId` | string | e.g., GitHub login, Jira accountId, AAD object ID |
| `username` | string | Display handle in that system |
| `url` | string | Profile URL |

### Team `(:Team:Actor)`
| Property | Type | Notes |
|---|---|---|
| `name` | string | |
| `source` | string | Where it was discovered (GitHub team, Jira group, or manually curated) |

### Project `(:Project)`
A *business-level* initiative or product area — deliberately distinct from `JiraProject` and `Repository`. This is the umbrella node that ties a Jira project, three repos, and a SharePoint site together. Usually curated manually or inferred from naming conventions.

| Property | Type | Notes |
|---|---|---|
| `name` | string | |
| `key` | string | Short code if you have one |
| `description` | string | |
| `status` | string | active \| sunset \| planned |

---

## 3. Node Catalog — GitHub

### Organization `(:Organization:Container)`
| Property | Type |
|---|---|
| `login` | string |
| `name` | string |
| `url` | string |

### Repository `(:Repository:Container)`
| Property | Type | Notes |
|---|---|---|
| `name` | string | |
| `fullName` | string | `org/name`, unique-indexed |
| `description` | string | |
| `defaultBranch` | string | |
| `primaryLanguage` | string | |
| `visibility` | string | public \| private \| internal |
| `isArchived` | boolean | |
| `createdAt`, `pushedAt` | datetime | |

### Branch `(:Branch)`
| Property | Type | Notes |
|---|---|---|
| `name` | string | |
| `isDefault` | boolean | |
| `isProtected` | boolean | |

### Commit `(:Commit:Event:Content)`
| Property | Type | Notes |
|---|---|---|
| `sha` | string | Unique-indexed |
| `message` | string | Text-bearing → chunked for RAG |
| `authoredAt`, `committedAt` | datetime | |
| `additions`, `deletions`, `filesChanged` | int | |

### File `(:File:Content)`
One node per file *path* per repository (current head state; history lives on `MODIFIED` edges from commits). Markdown/docs files additionally get the `:Document` secondary label so documentation queries span GitHub and SharePoint.

| Property | Type | Notes |
|---|---|---|
| `path` | string | Repo-relative; with repo, forms unique key |
| `name` | string | Basename |
| `extension` | string | |
| `language` | string | Detected language |
| `kind` | string | `code` \| `markdown` \| `config` \| `data` \| `other` |
| `sizeBytes`, `lineCount` | int | |

### PullRequest `(:PullRequest:WorkItem:Content)`
| Property | Type | Notes |
|---|---|---|
| `number` | int | With repo, forms unique key |
| `title`, `body` | string | Text-bearing |
| `state` | string | open \| merged \| closed |
| `isDraft` | boolean | |
| `createdAt`, `mergedAt`, `closedAt` | datetime | |
| `additions`, `deletions`, `changedFiles` | int | |

### GitHubIssue `(:GitHubIssue:WorkItem:Content)`
Include only if your team actually uses GitHub Issues alongside Jira; otherwise omit.

| Property | Type |
|---|---|
| `number` | int |
| `title`, `body` | string |
| `state` | string |
| `labels` | string[] |
| `createdAt`, `closedAt` | datetime |

### Review `(:Review:Content)`
A PR review (approve / request changes / comment), distinct from individual comments.

| Property | Type | Notes |
|---|---|---|
| `state` | string | approved \| changes_requested \| commented \| dismissed |
| `body` | string | Text-bearing |
| `submittedAt` | datetime | |

### Comment `(:Comment:Content)`
Shared node type across all three systems — PR comments, Jira comments, and (if ingested) SharePoint comments all use it; `source` disambiguates.

| Property | Type | Notes |
|---|---|---|
| `body` | string | Text-bearing |
| `createdAt` | datetime | |
| `source` | string | github \| jira \| sharepoint |

### Release `(:Release:Event)`
| Property | Type | Notes |
|---|---|---|
| `tagName` | string | |
| `name` | string | |
| `body` | string | Release notes — text-bearing |
| `publishedAt` | datetime | |
| `isPrerelease` | boolean | |

### WorkflowRun `(:WorkflowRun:Event)` — *optional*
CI/CD runs. Include if build/deploy questions matter ("what broke the build?").

| Property | Type |
|---|---|
| `workflowName` | string |
| `status`, `conclusion` | string |
| `startedAt`, `completedAt` | datetime |

---

## 4. Node Catalog — Jira

### JiraProject `(:JiraProject:Container)`
| Property | Type | Notes |
|---|---|---|
| `key` | string | e.g., `PLAT`; unique-indexed |
| `name` | string | |
| `projectType` | string | software \| service_desk \| business |
| `lead` | — | Modeled as edge `LED_BY` → Person |

### JiraIssue `(:JiraIssue:WorkItem:Content)`
One node type for all issue types — `issueType` is a property. Epics additionally get a secondary `:Epic` label for convenient traversal.

| Property | Type | Notes |
|---|---|---|
| `key` | string | e.g., `PLAT-482`; unique-indexed. **This is the join key for cross-source references** |
| `issueType` | string | Epic \| Story \| Task \| Bug \| Sub-task \| custom |
| `summary` | string | Text-bearing |
| `description` | string | Text-bearing |
| `status` | string | Current workflow status |
| `statusCategory` | string | todo \| in_progress \| done |
| `priority` | string | |
| `labels` | string[] | |
| `storyPoints` | float | |
| `createdAt`, `updatedAt`, `resolvedAt`, `dueDate` | datetime | |

### Sprint `(:Sprint)`
| Property | Type |
|---|---|
| `name` | string |
| `state` | string (future \| active \| closed) |
| `startDate`, `endDate` | datetime |
| `goal` | string |

### Board `(:Board:Container)` — *optional*
| Property | Type |
|---|---|
| `name` | string |
| `type` | string (scrum \| kanban) |

### Component `(:Component)`
Functional area within a Jira project (e.g., "Auth service", "Mobile app"). Valuable because it often maps to repositories — a natural cross-source bridge.

| Property | Type |
|---|---|
| `name` | string |
| `description` | string |

### Version `(:Version:Event)`
Jira fix version / release.

| Property | Type |
|---|---|
| `name` | string |
| `released` | boolean |
| `releaseDate` | datetime |

---

## 5. Node Catalog — SharePoint

### Site `(:Site:Container)`
| Property | Type |
|---|---|
| `name` | string |
| `url` | string |
| `description` | string |

### DocumentLibrary `(:DocumentLibrary:Container)`
| Property | Type |
|---|---|
| `name` | string |

### Folder `(:Folder:Container)`
| Property | Type | Notes |
|---|---|---|
| `name` | string | |
| `path` | string | Library-relative |

### Document `(:Document:Content)`
Word, PowerPoint, Excel, PDF, and other files in libraries. Note that GitHub markdown files also carry `:Document` (see §3), so "all documentation" is one label query.

| Property | Type | Notes |
|---|---|---|
| `name` | string | Filename |
| `title` | string | Document title metadata |
| `fileType` | string | docx \| pptx \| xlsx \| pdf \| … |
| `sizeBytes` | int | |
| `createdAt`, `modifiedAt` | datetime | |
| `versionLabel` | string | Current major.minor |
| `sensitivity` | string | Sensitivity/retention label if used |

### SitePage `(:SitePage:Content)`
SharePoint modern pages / wiki pages.

| Property | Type |
|---|---|
| `title` | string |
| `createdAt`, `modifiedAt` | datetime |

### DocumentVersion `(:DocumentVersion:Event)` — *optional*
Include only if version-history questions matter; otherwise `versionLabel` on Document suffices.

| Property | Type |
|---|---|
| `versionLabel` | string |
| `modifiedAt` | datetime |
| `comment` | string |

### ListItem `(:ListItem:Content)` — *optional*
For SharePoint lists (trackers, registers) if your org uses them as structured data.

---

## 6. Relationship Catalog

Direction convention: edges read left-to-right as a sentence — `(Person)-[:AUTHORED]->(Commit)`.

### 6.1 Identity & organization

| Relationship | From → To | Properties | Notes |
|---|---|---|---|
| `HAS_ACCOUNT` | Person → Account | | The identity-resolution join |
| `MEMBER_OF` | Person → Team | `role` | |
| `MEMBER_OF` | Team → Organization | | |
| `CONTRIBUTES_TO` | Person → Project | `role` | Optional curated edge |

### 6.2 GitHub — structure

| Relationship | From → To | Properties | Notes |
|---|---|---|---|
| `OWNED_BY` | Repository → Organization | | |
| `BRANCH_OF` | Branch → Repository | | |
| `IN_REPOSITORY` | File → Repository | | |
| `IN_REPOSITORY` | Commit → Repository | | |
| `ON_BRANCH` | Commit → Branch | | Best-effort; commits reachable from many branches |
| `PARENT_OF` | Commit → Commit | | Commit DAG; merge commits have two parents |

### 6.3 GitHub — activity

| Relationship | From → To | Properties | Notes |
|---|---|---|---|
| `AUTHORED` | Person → Commit | | Via Account resolution |
| `COMMITTED` | Person → Commit | | When committer ≠ author |
| `MODIFIED` | Commit → File | `changeType` (added\|modified\|deleted\|renamed), `additions`, `deletions` | The code-history workhorse |
| `OPENED` | Person → PullRequest | | |
| `OPENED` | Person → GitHubIssue | | |
| `MERGED` | Person → PullRequest | | |
| `INCLUDES` | PullRequest → Commit | | |
| `FROM_BRANCH` / `TO_BRANCH` | PullRequest → Branch | | Head and base |
| `IN_REPOSITORY` | PullRequest → Repository | | Also GitHubIssue, Release |
| `WROTE` | Person → Review | | |
| `REVIEWS` | Review → PullRequest | | |
| `REQUESTED_REVIEWER` | PullRequest → Person | | |
| `WROTE` | Person → Comment | | All sources |
| `ON` | Comment → PullRequest \| GitHubIssue \| JiraIssue \| Document | | Polymorphic target |
| `TAGS` | Release → Commit | | |
| `RELEASES` | Release → Repository | | |
| `RAN_FOR` | WorkflowRun → Commit \| PullRequest | | Optional |

### 6.4 Jira

| Relationship | From → To | Properties | Notes |
|---|---|---|---|
| `IN_PROJECT` | JiraIssue → JiraProject | | |
| `LED_BY` | JiraProject → Person | | |
| `PART_OF_EPIC` | JiraIssue → JiraIssue(:Epic) | | |
| `SUBTASK_OF` | JiraIssue → JiraIssue | | |
| `BLOCKS` | JiraIssue → JiraIssue | | Directional |
| `DUPLICATES` | JiraIssue → JiraIssue | | |
| `RELATES_TO` | JiraIssue → JiraIssue | `linkType` | Catch-all for other Jira link types |
| `IN_SPRINT` | JiraIssue → Sprint | | Multi-sprint carryover = multiple edges |
| `ON_BOARD` | Sprint → Board | | Optional |
| `REPORTED` | Person → JiraIssue | | |
| `ASSIGNED_TO` | JiraIssue → Person | | Current assignee |
| `AFFECTS` | JiraIssue → Component | | |
| `IN_PROJECT` | Component → JiraProject | | |
| `FIXED_IN` | JiraIssue → Version | | |
| `IN_PROJECT` | Version → JiraProject | | |

### 6.5 SharePoint

| Relationship | From → To | Properties | Notes |
|---|---|---|---|
| `IN_SITE` | DocumentLibrary → Site | | Also SitePage → Site |
| `IN_LIBRARY` | Folder → DocumentLibrary | | Top-level folders |
| `IN_FOLDER` | Folder → Folder | | Nesting |
| `IN_FOLDER` | Document → Folder | | Or `IN_LIBRARY` if at root |
| `AUTHORED` | Person → Document \| SitePage | | Created-by |
| `LAST_MODIFIED` | Person → Document \| SitePage | | |
| `VERSION_OF` | DocumentVersion → Document | | Optional |
| `LINKS_TO` | Document \| SitePage → Document \| SitePage | | Parsed hyperlinks |

### 6.6 Cross-source edges ⭐

These are the reason to build a graph instead of three silos. All are extracted at ingestion by parsing text for issue keys (`PLAT-482`), repo/PR URLs, and document links — plus a small amount of manual curation for `PART_OF`.

| Relationship | From → To | Extraction method |
|---|---|---|
| `REFERENCES` | Commit → JiraIssue | Issue key in commit message (smart commits) |
| `IMPLEMENTS` | PullRequest → JiraIssue | Issue key in PR title/body/branch name |
| `REFERENCES` | JiraIssue → PullRequest \| Repository | GitHub URLs in issue description/comments (Jira dev panel) |
| `MENTIONS` | Document \| SitePage → JiraIssue \| Repository \| PullRequest \| Person | Keys, URLs, names parsed from document text |
| `MENTIONS` | Comment → JiraIssue \| PullRequest \| Person | Same, in comments |
| `DOCUMENTS` | Document \| SitePage \| File(:Document) → Repository \| Component \| Project | Curated or classifier-assigned |
| `MAPS_TO` | Component → Repository | Curated; usually obvious and hugely valuable |
| `PART_OF` | Repository \| JiraProject \| Site → Project | Curated umbrella grouping |
| `CORRESPONDS_TO` | Version(Jira) → Release(GitHub) | Name/date matching |

### 6.7 GraphRAG semantic layer

| Relationship | From → To | Properties | Notes |
|---|---|---|---|
| `PART_OF` | Chunk → any `:Content` node | `position` | Chunk provenance |
| `NEXT` | Chunk → Chunk | | Reading order within a source |
| `MENTIONS` | Chunk → Person \| JiraIssue \| Repository \| File \| Component \| Topic \| … | `confidence` | Entity linking from NER/LLM extraction |
| `ABOUT` | Chunk → Topic | `score` | |
| `RELATED_TO` | Topic → Topic | `weight` | Co-occurrence |
| `IN_COMMUNITY` | Topic \| entity → Community | | Optional, Microsoft-GraphRAG-style |

---

## 7. The GraphRAG Layer

### Chunk `(:Chunk:SemanticNode)`
The retrieval unit. Every text-bearing node (`Document`, `SitePage`, `File`, `JiraIssue` summary+description, `PullRequest` body, `Comment`, `Commit` message, `Review` body) is split into chunks at ingestion.

| Property | Type | Notes |
|---|---|---|
| `text` | string | The chunk content |
| `embedding` | float[] | Vector-indexed (e.g., Neo4j vector index) |
| `tokenCount` | int | |
| `position` | int | Order within source |
| `sourceType` | string | Denormalized label of the source node |

### Topic `(:Topic:SemanticNode)`
Extracted concept/theme (e.g., "authentication", "rate limiting", "Q3 migration").

| Property | Type |
|---|---|
| `name` | string |
| `description` | string |
| `frequency` | int |

### Community `(:Community:SemanticNode)` — *optional*
Cluster of related entities/topics with an LLM-written summary, per the Microsoft GraphRAG pattern. Enables "global" questions ("what are the main themes of work this quarter?"). Add later — it's a derived artifact, not a schema commitment.

### How retrieval works with this schema

1. **Vector entry:** embed the user's question, hit the vector index on `Chunk.embedding` → top-k chunks.
2. **Graph expansion:** from those chunks, traverse `PART_OF` to source nodes, then 1–2 hops through domain edges (`IMPLEMENTS`, `REFERENCES`, `ASSIGNED_TO`, `MODIFIED`, `DOCUMENTS`) to gather connected context.
3. **Structured entry (alternative):** for entity-anchored questions ("what's the status of PLAT-482?"), match the entity directly by key and traverse — no vectors needed.
4. **Assemble + cite:** collected chunks and node facts go into the prompt; every node's `url` property provides the citation link.

---

## 8. Recommended Constraints & Indexes (Cypher)

```cypher
// Uniqueness
CREATE CONSTRAINT person_email IF NOT EXISTS
  FOR (p:Person) REQUIRE p.email IS UNIQUE;
CREATE CONSTRAINT account_identity IF NOT EXISTS
  FOR (a:Account) REQUIRE (a.source, a.sourceId) IS UNIQUE;
CREATE CONSTRAINT repo_fullname IF NOT EXISTS
  FOR (r:Repository) REQUIRE r.fullName IS UNIQUE;
CREATE CONSTRAINT commit_sha IF NOT EXISTS
  FOR (c:Commit) REQUIRE c.sha IS UNIQUE;
CREATE CONSTRAINT jira_issue_key IF NOT EXISTS
  FOR (i:JiraIssue) REQUIRE i.key IS UNIQUE;
CREATE CONSTRAINT jira_project_key IF NOT EXISTS
  FOR (p:JiraProject) REQUIRE p.key IS UNIQUE;

// Lookup indexes
CREATE INDEX file_path IF NOT EXISTS FOR (f:File) ON (f.path);
CREATE INDEX issue_status IF NOT EXISTS FOR (i:JiraIssue) ON (i.status);
CREATE INDEX pr_state IF NOT EXISTS FOR (p:PullRequest) ON (p.state);
CREATE INDEX doc_modified IF NOT EXISTS FOR (d:Document) ON (d.modifiedAt);

// Vector index for GraphRAG
CREATE VECTOR INDEX chunk_embedding IF NOT EXISTS
  FOR (c:Chunk) ON (c.embedding)
  OPTIONS {indexConfig: {`vector.dimensions`: 1536, `vector.similarity_function`: 'cosine'}};
```

---

## 9. Example Queries the Ontology Unlocks

```cypher
// "Who knows the most about the auth service?"
MATCH (p:Person)-[:AUTHORED]->(c:Commit)-[:MODIFIED]->(f:File)
WHERE f.path CONTAINS 'auth'
RETURN p.displayName, count(DISTINCT c) AS commits
ORDER BY commits DESC LIMIT 5;

// "What code changes shipped for ticket PLAT-482, and is it documented?"
MATCH (i:JiraIssue {key: 'PLAT-482'})
OPTIONAL MATCH (pr:PullRequest)-[:IMPLEMENTS]->(i)
OPTIONAL MATCH (pr)-[:INCLUDES]->(c:Commit)-[:MODIFIED]->(f:File)
OPTIONAL MATCH (d:Document)-[:MENTIONS]->(i)
RETURN i.summary, collect(DISTINCT pr.title), collect(DISTINCT f.path),
       collect(DISTINCT d.name);

// "Which open tickets touch components whose repos changed this week?"
MATCH (i:JiraIssue {statusCategory: 'in_progress'})-[:AFFECTS]->(:Component)
      -[:MAPS_TO]->(r:Repository)<-[:IN_REPOSITORY]-(c:Commit)
WHERE c.committedAt > datetime() - duration('P7D')
RETURN i.key, i.summary, r.fullName, count(c) AS recentCommits;

// "Find documentation related to what this PR changes" (GraphRAG expansion)
MATCH (pr:PullRequest {number: 1417})-[:INCLUDES]->(:Commit)-[:MODIFIED]->(f:File)
MATCH (f)<-[:MENTIONS]-(ch:Chunk)-[:PART_OF]->(d:Document)
RETURN DISTINCT d.name, d.url;
```

---

## 10. Scope Decisions & Extension Points

**Deliberately excluded (add only when a real question demands it):**

- **Code symbols (Function/Class nodes).** A full code graph is its own project; start with File-level granularity, which answers most questions. Extension: add `(:Symbol)-[:DEFINED_IN]->(File)` later via tree-sitter parsing.
- **Jira status history as nodes.** Current status is a property. If cycle-time analytics matter, add `(:StatusTransition:Event)` nodes later.
- **SharePoint permissions/ACLs.** Important for *enforcement* but belongs in the retrieval layer (filter by user's allowed sites at query time), not the ontology.
- **Attachment binaries.** Model attachments as `Document` nodes with a `MENTIONS`/`ON` edge to their parent ticket/PR if needed.

**Ingestion order recommendation:** Person/Account resolution first, then GitHub structure, then Jira, then the cross-source reference extraction pass, then SharePoint, then chunking/embedding. Cross-source extraction reruns whenever any source syncs.
