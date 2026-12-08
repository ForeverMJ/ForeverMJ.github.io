---
title: 'Recent Progress in RAG and How It Combines with AI Agents (2026 Notes)'
description: 'Notes on how RAG changed over the past two years: the retrieval layer, GraphRAG, long context, evaluation, agentic RAG, coding agents, agent memory and multi-agent setups, with two 2026 results on when searching again actually helps.'
date: 2026-12-08
lang: en
tags: ['RAG', 'AI Agents', 'Agentic RAG', 'LLM', 'Information Retrieval']
---

> Written in December 2026. Most sources are from the first half of 2026. All numbers come from the original papers or blog posts; I have not reproduced them myself.

I'm an AI Agent Engineer & Researcher working on verifiable multi-agent systems, meaning agents whose results can be checked and trusted enough to hand off. I put these notes together to sort out how RAG has changed over the past two years and how it now fits together with agents. My view in one sentence: **retrieval has moved from a fixed step run once before generation to a tool that an agent calls when it needs to, but agents are good at deciding how to search, and deciding which document to trust and whether the context is enough still needs a dedicated component.**

## Progress in RAG itself

**1. Retrieval quality (the base layer, fairly mature)**
- Hybrid retrieval is the default: BM25 plus dense vectors, usually fused with RRF, followed by a reranker (a cross-encoder or an LLM). Keyword search is still more accurate for product names, error codes and IDs.
- Better chunking: Anthropic's Contextual Retrieval (2024) has a model write a short, chunk-specific context note for each chunk before indexing. They reported 49% fewer failed retrievals, and 67% fewer with a reranker added. Late chunking and structure-aware splitting address the same problem.
- Multi-vector and multimodal retrieval: ColBERT-style late interaction; ColPali retrieves PDF pages directly as images, skipping OCR and layout parsing.

**2. Structured knowledge: GraphRAG and friends**
- Extract entities and relations from documents into a graph, then build community summaries, so the system can answer multi-hop questions or "summarize the whole corpus" questions (Microsoft GraphRAG).
- LightRAG and HippoRAG aim for similar benefits with cheaper indexing. In practice graphs are expensive to build and hard to keep updated, so they are mostly used where multi-hop questions make up a large share of traffic.

**3. What long context did to RAG**
- With million-token context windows and prompt caching, a small, stable corpus can go straight into the prompt.
- When the corpus is large, changes often, or needs access control or source citations, you still need retrieval. The two complement each other.

**4. Evaluation**
- Evaluate retrieval and generation separately: recall@k and nDCG for retrieval; faithfulness and answer relevance for generation. Common tools include Ragas and ARES.
- LLM-as-judge is everywhere, but the judge makes mistakes too. When you see an improvement of a few points, spot-check a sample by hand.

## Combining RAG with agents

**1. Agentic RAG: retrieval becomes a tool**
- The agent decides whether to retrieve, what to search for and which source to use (vector store, SQL, web, API), and rewrites the query and searches again when results fall short. This is the ReAct-style loop.
- The research lineage: Self-RAG (Asai et al., 2023; the model decides when to retrieve and whether the evidence is trustworthy), Corrective RAG (Yan et al., 2024; falls back to web search or similar when retrieval quality is poor), Adaptive-RAG (Jeong et al., 2024; picks no retrieval, single-step or multi-step retrieval based on question difficulty), and Search-R1 (Jin et al., 2025; reinforcement learning to teach the model to search multiple times while reasoning).
- On the product side, Deep Research from OpenAI, Google and Anthropic is essentially long-horizon agentic RAG: plan, run several rounds of searching, reading and reflecting, then write a report.

**2. Agentic is not always better: a comparison study**

Ferrazzi et al., "Is Agentic RAG worth it?" (arXiv 2601.07711, 2026), compare a well-tuned fixed pipeline (a semantic router for intent, HyDE query rewriting, a cross-encoder reranking the top 20) against a single-tool agent. Generators are Qwen3 from 0.6B to 32B; datasets are NQ, FiQA, CQADupStack and FEVER.
- The agent was better at query rewriting: +2.8 NDCG@10 on average, +7.8 on NQ.
- Re-retrieval brought almost no benefit. The agent re-retrieved in about 10% of cases, and 53% of the documents it got back were ones it already had. The fixed pipeline's reranker helped clearly.
- Intent handling was mixed: on FEVER the agent's F1 was about 29 points lower, mainly because of low recall.
- Cost: on average 3.3x the input tokens, 1.9x the output tokens and 1.5x the time.
- The authors' conclusion: neither approach is better in every case; a well-tuned fixed pipeline can match or beat the agent while being cheaper, so the two should be combined, for example by adding an explicit reranking step back into the agentic flow.

**3. Making "search again" actually work: Google's approach**

In June 2026 Google Research described the agentic RAG in Gemini Enterprise Agent Platform (public preview). It is a multi-agent design: a planner splits the question and chooses corpora, dedicated agents handle query rewriting and parallel search, and a synthesis agent writes the answer.
- The core component is the Sufficient Context Agent. It checks the retrieved snippets and a draft answer, points out what information is missing, and only then triggers another round of retrieval. Google calls this property persistence.
- Reported results: up to 34% higher accuracy than standard RAG on factuality datasets; 90.1% correct on FramesQA when the right source had to be chosen from 4 corpora; latency close to the single-corpus setting.
- Caveats: evaluation used an LLM judge, the post gives no exact baseline numbers, and it does not say whether the 34% is relative or absolute.

**4. Coding agents took a different path**
- Most coding agents, such as Claude Code and Codex, don't use a vector index. They let the agent find code itself with grep, glob and file reads (agentic search). The Claude Code team has said in interviews that they tried a vector index early on and found that letting the agent search on its own worked better.
- Why: code needs exact matches; the repository changes with every commit, so an index goes stale quickly; and the agent can open the file it found and check it.
- This raises a design question: does this data really need a vector store? Code, logs and structured data are often fine with tool-based search. Large volumes of natural-language documents, where users don't know what keywords to search for, are where vector retrieval still earns its place.

**5. RAG is being folded into context engineering and agent memory**
- Context engineering (see the survey arXiv 2507.13334) manages the context window as a budget. Retrieval, memory, tool results and conversation compression all live inside it, and RAG is one technique among several.
- Agent memory can be seen as RAG over the agent's own experience: it has to decide what to write, how to organize it, when to retrieve it and how to forget. Several 2025–2026 surveys (arXiv 2512.13564, 2602.19320, 2603.07670) discuss why memory systems underperform: noisy writes, retrieval of stale or conflicting records, no forgetting policy, and the risk of memory poisoning.
- MCP has standardized retrieval sources. Knowledge bases, databases and SaaS tools can all be connected to an agent as MCP servers, and enterprise RAG increasingly takes the shape of "an agent plus a set of retrieval tools".

**6. Division of labor in multi-agent systems**
- A common structure: a planning agent breaks down the question, several retrieval sub-agents search different sources or sub-questions in parallel, and an aggregation agent writes the answer. A verification agent can be added to check that the citations actually support the conclusions. Google's system above follows this structure.
- The upside is coverage and parallelism. The cost is a multiplied token bill and information lost in handoffs between sub-agents.

## My take

1. **Agents can search, but they still judge poorly.** In the Ferrazzi experiments, the agent rewrote queries better than hand-written rules, but when it decided on its own to search again, more than half of what came back was already in hand. Google's system gains from persistence because a component has to say what is missing before the next search. My reading is that re-retrieval only helps when it goes out with a specific target.
2. **Retrieval quality is still the bottleneck.** No amount of reasoning can make up for a document that was never retrieved. So I would get hybrid retrieval, a reranker and an evaluation set right first, and only then add an agent.
3. **Route by question type.** An agent costs about 3x the input tokens. Send simple factual questions down the fixed pipeline and multi-hop or cross-source questions to the agent, with a router in between.
4. **The judge is the part to doubt most.** I research LLM-based verifiers for code, and my experience is that once the component deciding "is this right, is this enough" gets it wrong, no number of loop iterations will help. RAG is the same: spot-check LLM-judged results by hand.
5. **In enterprise settings, permissions and citations come first.** Apply access-control filters inside the retrieval query, and make every conclusion point back to the source text.

Corrections are welcome, and I'd especially like to hear from anyone who has compared agentic RAG with a well-tuned fixed pipeline on their own data.

## References

- Ferrazzi et al., Is Agentic RAG worth it? An experimental comparison of RAG approaches, arXiv:2601.07711. https://arxiv.org/abs/2601.07711
- Google Research, Unlocking dependable responses with Gemini Enterprise Agent Platform's Agentic RAG (June 2026). https://research.google/blog/unlocking-dependable-responses-with-gemini-enterprise-agent-platforms-agentic-rag/
- Singh et al., Agentic Retrieval-Augmented Generation: A Survey on Agentic RAG, arXiv:2501.09136. https://arxiv.org/abs/2501.09136
- Anthropic, Introducing Contextual Retrieval (2024). https://www.anthropic.com/news/contextual-retrieval
- Asai et al., Self-RAG, arXiv:2310.11511 / Yan et al., Corrective RAG, arXiv:2401.15884 / Jeong et al., Adaptive-RAG, arXiv:2403.14403 / Jin et al., Search-R1, arXiv:2503.09516
- Mei et al., A Survey of Context Engineering for Large Language Models, arXiv:2507.13334. https://arxiv.org/abs/2507.13334
- Surveys on agent memory: arXiv:2512.13564, arXiv:2602.19320, arXiv:2603.07670
