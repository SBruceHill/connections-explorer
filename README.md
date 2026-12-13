# Connections Explorer

**An agent that finds surprising paths between ideas by walking Wikipedia's hyperlink graph, then tells the story.**

> *Initial technical exploration.* This repo has the first prototype: a time-boxed Databricks notebook that tests whether an LLM-guided agent can find interesting multi-hop connections. A standalone app is on the [roadmap](#roadmap).

Inspired by James Burke's TV series *Connections*, which traced how one invention led to another in unexpected ways. Give the agent two concepts and it finds a chain of intermediate Wikipedia articles between them, explains why it chose each hop, and writes the chain up as a narrative.

```
Printing press → Mass communication → Twitter → Timeline of social media
              → Internet → Influence of mass media → Influencer
```

> *"The printing press, that humble hero of the Renaissance. Who would have thought that this clanking, inky contraption would set off a chain reaction that would lead us, centuries later, to the influencer — that most modern of creatures?"*
> — generated narrative (Llama 3.1 405B)

The same pattern applies beyond trivia. Finding non-obvious relationships between entities in an unstructured corpus is the core of **M&A due diligence** (hidden links between companies, patents and executives), **supply-chain risk** (tier-1 to tier-3 dependencies), **competitive intelligence** and **regulatory compliance**.

---

## Architecture

![Reference architecture](docs/images/architecture.png)

The agent is a [LangGraph](https://github.com/langchain-ai/langgraph) state machine with four nodes and a conditional loop:

| Node | Role |
|---|---|
| **Search** | Look up the current concept in the connection graph and return its outgoing links |
| **Score** | Rank candidates with a heuristic (specificity, domain crossing, blocklist of "boring bridges" like *United States*) plus a **2-step lookahead** score with a large bonus if the target is reachable in one hop |
| **Select** | An LLM (Llama 3.1 8B) chooses the next hop from the top 8 candidates, given the journey so far, summaries and (optionally) the heuristic scores. Falls back to the top heuristic pick if parsing fails. Every decision is logged to a reasoning trace |
| **Narrate** | An LLM (Llama 3.1 405B) writes a James Burke-style story over the discovered path |

`route_decision()` loops Select → Search until the target is found, the hop budget runs out, or there are no candidates left.

The graph has **329 Wikipedia articles**, built directly from page link metadata (`related_titles`) and filtered to in-corpus links. No LLM extraction is needed.

Full component spec, state schema and data stores: [`docs/architecture.md`](docs/architecture.md). Editable diagram: [`docs/architecture.drawio`](docs/architecture.drawio).

### What makes it agentic (not just shortest-path search)

1. **Lookahead planning**: candidates are judged on where they lead, not just the immediate hop
2. **LLM judgment**: hop selection weighs narrative coherence and domain diversity, not only scores
3. **Reasoning traces**: every hop records alternatives considered, scores and the LLM's rationale
4. **Adaptive control flow**: the graph decides when to keep exploring and when to stop and narrate

---

## Results & observations

![Discovered path](docs/images/path_visualization.png)

In the demo run, the agent **did not reach "Social media"** within its 6-hop budget. It ended at *Influencer*, one concept short. The reasoning traces show why, and that's the most interesting finding of the exploration:

| Hop | Heuristic's pick | LLM's pick |
|---|---|---|
| 3 (from *Twitter*) | *Social media age verification laws by country* (8.78, target 1 hop away) | *Timeline of social media* |
| 5 (from *Internet*) | *National Telecommunications and Information Administration* | *Influence of mass media* |

A heuristic-only `select` node reached the target in four hops. The LLM version told a better story but lost the goal. **"Interesting" and "goal-directed" pull in different directions**, and an agent that optimizes for one at the expense of the other fails in a predictable way. Fixing this trade-off comes first in the roadmap. The reasoning traces are what made the failure visible at all.

---

## Key design decisions

**Graph navigation over semantic search.** The starter environment came with a FAISS vector store. I deliberately didn't use it for navigation:

- *Conceptual fit*: *Connections* is about causal and historical chains (how one idea led to another), and Wikipedia's hyperlinks encode those explicitly. Semantic search finds *similar* concepts, not *connected* ones.
- *Interpretability*: "Article X links to Y" explains itself. "Cosine similarity = 0.87" doesn't.
- *Scope*: the time box went to agentic behavior (lookahead, reasoning traces), not retrieval plumbing.

| | Graph-only | Semantic search | Hybrid |
|---|---|---|---|
| Interpretability | High | Medium | Medium |
| Fit with the concept | Excellent | Poor | Good |
| Novel discoveries | Medium | Low | High |
| Build risk in a time box | Low | Medium | High |

Embeddings still have a place, as a *scoring signal* (semantic distance to the target), for cold-start ("find starting nodes for this question"), and as a fallback jump out of sparse graph regions. See the roadmap.

**Use the metadata that's already there.** Wikipedia page metadata carries roughly 530 related titles per article on average. Building the graph from it is fast, deterministic and editor-curated, compared with LLM entity extraction, which is slower, costs tokens and is less accurate.

**Cache the expensive step.** Corpus loading and graph construction take 5–10 minutes. Pickling the graph cut each later iteration to seconds, which mattered when the agent logic needed many debugging passes.

---

## Roadmap

### Next: standalone app
- [ ] Extract the graph, agent and narrative code from the notebook into a Python package (`connections_explorer/`)
- [ ] Make the LLM provider swappable (Databricks, Anthropic, OpenAI, or a local model via Ollama)
- [ ] Build the graph outside Databricks and ship a precomputed snapshot
- [ ] Streamlit UI: pick two concepts, watch the reasoning trace stream hop by hop, read the narrative
- [ ] Public demo on Streamlit Community Cloud with cached example paths (no API key needed). Live queries use your own key
- [ ] Integration tests on a fixed graph snapshot: reaches target, stays within max hops, no cycles

### Agent improvements
- **Goal-aware selection**: auto-select when the target is one hop away, explain what lookahead scores mean in the prompt, and track how often the LLM overrides the heuristic
- **Bidirectional search**: search forward from the start and backward from the target and meet in the middle, so a 6-hop search becomes two 3-hop searches. (M&A analogy: "who do the acquirer and target both know?")
- **Backtracking**: keep a decision stack in state and add a `backtrack` node that returns to the last decision point and tries the next-best candidate. In LangGraph this is just another conditional edge
- **Semantic scoring**: blend graph heuristics with embedding similarity to the target (e.g. `0.4 × heuristic + 0.6 × semantic`). This is where FAISS earns its place
- **Multi-path exploration**: beam search or several sampled runs, with an LLM judge (or the user) choosing the best story. *Printing press → Mass communication → … → Social media* is a media story, while *Gutenberg → Literacy → Public education → …* is a democratization story
- **Evaluation**: goal-completion rate, hop efficiency against BFS shortest path, domain diversity, and LLM-as-judge narrative quality, all logged to MLflow

### Path to production
| Layer | Approach |
|---|---|
| **Data pipeline** | Scheduled job ingests Wikipedia, builds the graph, writes it to a Delta table (Unity Catalog), partitioned by topic cluster. GraphFrames or Neo4j at larger scale |
| **LLM serving & cost** | Provisioned throughput, not pay-per-token. Fine-tune a smaller narrative model to replace 405B. Cache narrative fragments per edge and compose them. vLLM/TGI on Kubernetes for portability |
| **API** | `POST /explore {start, target, max_hops}` returns the path, reasoning trace and narrative. Packaged as an MLflow model on Databricks Model Serving, or as a containerized FastAPI app. Async with streaming status, since runs take 30–60 s |
| **Reliability** | Retries with backoff. Fallback chain (LLM parse → heuristic, 405B → 8B, live Wikipedia → cached graph). Hard timeout that returns the best partial path. CI integration tests on a graph snapshot |
| **Observability** | Reasoning traces go to structured logs. Track goal-completion rate, p50/p95 latency per node, LLM override rate and sampled narrative quality. Runs are tracked in MLflow for A/B testing scoring functions |

Deployment depends on the target environment: **Databricks-native** is fastest for Databricks shops, **Kubernetes** is most portable, and a **hybrid** (Databricks for data and model serving, K8s for the app layer) fits most enterprises.

---

## Running the notebook

1. Create a [Databricks Free Edition](https://www.databricks.com/learn/free-edition) workspace (serverless compute).
2. Import [`connections_explorer.ipynb`](connections_explorer.ipynb).
3. *Run All*. The first run loads ~330 Wikipedia articles and builds the graph (5–10 min), then caches it to `/Workspace/Shared/connections-explorer-cache/`.

It uses these Databricks Foundation Model endpoints: `databricks-meta-llama-3-1-8b-instruct`, `databricks-meta-llama-3-1-405b-instruct` and `databricks-bge-large-en`. Set `RUN_PHASE_1_TESTS = True` to include the validation tests. Change `DECISION_MODE` to compare `"score_assisted"` with `"semantic_only"` hop selection.

The committed notebook includes the outputs of a full run, so you can read the reasoning traces and narrative without executing anything.

## Repository layout

```
connections_explorer.ipynb   Full prototype with saved outputs
docs/
  architecture.md            Component spec, state schema, data stores
  architecture.drawio        Editable architecture diagram
  images/                    Architecture, LangGraph flow, path visualization
```

## Tech stack

LangGraph · LangChain · Databricks (Model Serving, Foundation Models, serverless) · Llama 3.1 (8B / 405B) · Wikipedia API · NetworkX · Matplotlib

## Acknowledgments

Concept inspired by James Burke's *Connections* (BBC, 1978). Article content comes from [Wikipedia](https://www.wikipedia.org/) under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

Built with [Claude Code](https://claude.com/claude-code) as a pair-programming assistant. Design, scoping decisions and analysis are my own.

## License

[MIT](LICENSE)
