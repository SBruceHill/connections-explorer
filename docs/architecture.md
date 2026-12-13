# Reference Architecture: Connections Explorer

![Architecture](images/architecture.png)

*Editable source: [`architecture.drawio`](architecture.drawio)*

## 1. System Overview
This architecture describes an agentic "Connections Explorer" built on LangChain + LangGraph inside Databricks.
Inspired by James Burke's *Connections* TV series, the system discovers surprising intermediate connections between two concepts (e.g., "Printing Press" → "Social Media") by traversing Wikipedia's hyperlink graph, then generates a narrative explaining the chain.

The agent uses **four LangGraph nodes** — Search, Score, Select, Narrate — with a conditional loop from Select back to Search, enabling multi-hop graph traversal with agentic planning and LLM-based decision-making.

---

## 2. High-Level Components (Diagram Nodes)

### Node: Search
**Purpose:** Retrieve available outgoing links from the current position in the knowledge graph.
**Internal Logic:**
- Read `current_concept` from agent state
- Look up the concept in the in-memory `connection_graph` dictionary
- Retrieve all outgoing `links` (derived from Wikipedia `related_titles` metadata)
- Return the link list for downstream scoring
- Handle dead ends gracefully (concept missing or no outgoing links)

**Inputs:** `ConnectionState` (specifically `current_concept` and `graph`)
**Outputs:** `current_links` — list of reachable concept titles

---

### Node: Score
**Purpose:** Evaluate and rank candidate links using heuristic scoring with agentic lookahead planning.
**Internal Logic:**
- Filter out already-visited concepts and out-of-corpus links
- Cap candidates at 20 for performance
- For each candidate, compute two scores:
  - **Immediate score** (`score_connection`): Penalizes blocklisted generic bridges (e.g., "United States"), rewards specificity (rare concepts score higher), and rewards domain crossing (low category overlap between source and target)
  - **Future score** (`lookahead_score`): Simulates 2–3 steps ahead — evaluates average quality of the candidate's own outgoing links, with a large bonus (+10) if the target concept is directly reachable from the candidate
- Combine into `total_score = immediate_score + future_score`
- Sort candidates by total score (descending) and return the ranked list

**Inputs:** `ConnectionState` (specifically `current_links`, `visited`, `current_concept`, `target_concept`, `graph`)
**Outputs:** `scored_candidates` — list of dicts with `concept`, `immediate_score`, `future_score`, `total_score`

---

### Node: Select
**Purpose:** Make the hop decision using LLM-based reasoning, with heuristic fallback.
**Internal Logic:**
- Take the top 8 scored candidates from the Score node
- Build a rich prompt for the LLM containing:
  - Journey so far (breadcrumb path)
  - Current concept summary (from graph metadata)
  - Candidate details: name, summary, outgoing link count, whether target is reachable in 1 hop
  - Optionally, heuristic scores as advisory signals (when `DECISION_MODE = "score_assisted"`)
- Invoke `databricks-meta-llama-3-1-8b-instruct` via `ChatDatabricks` to choose the next hop
- Parse the LLM response to extract the chosen concept and reasoning text
- Fall back to the top heuristic-scored candidate if LLM parsing fails
- Log a structured reasoning trace (hop number, from/to, alternatives considered, LLM reasoning, decision mode)
- Update state: advance `current_concept`, append to `path` and `visited`, increment `hop_count`, set `found` flag if target reached

**Inputs:** `ConnectionState` (specifically `scored_candidates`, `current_concept`, `target_concept`, `hop_count`, `max_hops`, `path`, `visited`, `reasoning_trace`, `graph`)
**Outputs:** Updated `current_concept`, `path`, `visited`, `hop_count`, `reasoning_trace`, `found`

---

### Node: Narrate
**Purpose:** Generate a James Burke-style narrative from the discovered connection path.
**Internal Logic:**
- Reconstruct the full path (`start_concept` + intermediate hops)
- Build context by extracting graph summaries for each consecutive pair in the path
- Construct a prompt that instructs the LLM to write as James Burke — with wit, charm, storytelling, and a sense of wonder at hidden connections
- Invoke `databricks-meta-llama-3-1-405b-instruct` via `ChatDatabricks` for high-quality narrative generation
- Handle incomplete paths gracefully (target not reached)
- Return fallback text if LLM call fails

**Inputs:** `ConnectionState` (specifically `start_concept`, `target_concept`, `path`, `graph`, `found`)
**Outputs:** `narrative` — the generated story text

---

## 3. Diagram Edges (Flow Connections)

### Primary Flow
- **[Entry Point]** → Search
- Search → Score
- Score → Select
- Select → Narrate *(conditional: when target reached, max hops exceeded, or dead end)*
- Narrate → **[END]**

### Conditional Loop
- Select → Search *(conditional: when target not yet reached, hops remaining, and candidates available)*

The routing logic is implemented via `route_decision()` attached as a conditional edge from Select:
- Returns `"narrate"` if: `found == True`, `hop_count >= max_hops`, or `scored_candidates` is empty
- Returns `"search"` otherwise (continue exploring)

---

## 4. Agent State Schema

The `ConnectionState` (TypedDict) is passed through all nodes:

| Field | Type | Description |
|-------|------|-------------|
| `start_concept` | `str` | Starting concept (e.g., "Printing press") |
| `target_concept` | `str` | Goal concept (e.g., "Social media") |
| `current_concept` | `str` | Current position in graph |
| `path` | `List[str]` | Concepts visited so far (excluding start) |
| `visited` | `Set[str]` | All visited concepts (cycle detection) |
| `hop_count` | `int` | Number of hops taken |
| `max_hops` | `int` | Maximum hops allowed |
| `found` | `bool` | Whether target has been reached |
| `reasoning_trace` | `List[Dict]` | Log of all decisions with rationale |
| `graph` | `Dict` | The connection graph (passed through state) |
| `current_links` | `List[str]` | Working data: links from current concept |
| `scored_candidates` | `List[Dict]` | Working data: scored candidate list |
| `narrative` | `str` | Final generated narrative |

---

## 5. Data Stores (for diagram)

### Data Store: Wikipedia Loader
- Loads Wikipedia pages via LangChain's `WikipediaLoader` with `load_all_available_meta=True`
- Converts pages into Document objects with `related_titles` in metadata
- Provides title, summary, source URL, and related titles

### Data Store: Connection Graph (In-Memory Dict)
- Built from Wikipedia document metadata (`related_titles`)
- Each node stores: `links` (filtered to in-corpus titles), `summary`, `source`, `content`
- Links are filtered to only include titles present in the loaded corpus
- Used by Search, Score, Select, and Narrate nodes
- Cached as a pickle in the Databricks workspace for fast reloads

### Data Store: FAISS Vector Store
- Built from Wikipedia documents using Databricks embeddings
- Provided by the Databricks starter template (environment smoke test)
- Not directly used by the agent graph traversal flow

---

## 6. LLM Endpoints

| Purpose | Endpoint | Used By |
|---------|----------|---------|
| Hop decision-making | `databricks-meta-llama-3-1-8b-instruct` | Select node |
| Narrative generation | `databricks-meta-llama-3-1-405b-instruct` | Narrate node |

---

## 7. What Makes It Agentic

1. **Lookahead planning** (Score node): Evaluates 2–3 steps ahead instead of greedy selection
2. **LLM-based reasoning** (Select node): An LLM chooses hops based on narrative coherence and domain diversity, not just scores
3. **Reasoning traces**: Every decision is logged with rationale, alternatives considered, and scores
4. **Adaptive routing** (route_decision): Conditional loop enables multi-hop exploration with termination logic
5. **Blocklist filtering**: Avoids generic "boring bridges" to find surprising connections

---

## 8. Execution Environment (for diagram annotation)
- Databricks Free Edition
- Serverless cluster
- LangChain + LangGraph orchestration
- Notebook-based execution

---

