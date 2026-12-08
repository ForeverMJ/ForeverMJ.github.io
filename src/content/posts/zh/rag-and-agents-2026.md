---
title: 'RAG 技术的最新进展，以及和 Agent 的结合（2026 年整理）'
description: '整理 RAG 这两年的变化：检索层、GraphRAG、长上下文、评测、agentic RAG、coding agent、agent 记忆和多 agent 分工，并结合 2026 年的两份结果讨论"再查一次"什么时候才有用。'
date: 2026-12-08
lang: zh
tags: ['RAG', 'AI Agent', 'Agentic RAG', 'LLM', '信息检索']
---

> 整理时间：2026 年 12 月。主要材料截至 2026 年上半年，文中数字均来自原论文或原博客，我没有自己复现。

我是 AI Agent 工程师 / 研究者，关注可验证的多 agent 系统，也就是让 agent 的结果能被检查、能放心交付。这份笔记是我为了理清 RAG 这两年的变化，以及它和 agent 怎么结合而整理的。一句话概括我的看法：**检索已经从生成前固定执行一次的步骤，变成了 agent 按需调用的工具；但 agent 擅长的是"怎么查"，"信哪篇、够不够"还需要专门的组件来把关。**

## RAG 本身的进展

**1. 检索质量（基础层，已比较成熟）**
- 混合检索已是标配：BM25 + 稠密向量，常用 RRF 融合，再接 reranker（cross-encoder 或 LLM 重排）。产品名、错误码、ID 这类内容仍然是关键词检索更准。
- 分块的改进：Anthropic 的 Contextual Retrieval（2024）先让模型给每个块生成一段上下文说明，再建索引。他们报告检索失败减少 49%，加上 reranker 后减少 67%。late chunking 和按文档结构切分也在解决同一个问题。
- 多向量和多模态检索：ColBERT 类的 late interaction；ColPali 把 PDF 页面直接当图像检索，绕过 OCR 和版面解析。

**2. 结构化知识：GraphRAG 一类**
- 从文档里抽取实体和关系建成图，再做社区摘要，用来回答需要多跳推理或"全局总结"的问题（微软 GraphRAG）。
- LightRAG、HippoRAG 等想用更便宜的索引拿到类似效果。实际落地时建图贵、更新难，一般只在多跳问题占比高的场景用。

**3. 长上下文对 RAG 的冲击**
- 上下文窗口到了百万 token 级，加上 prompt caching，小而稳定的语料可以直接放进 prompt。
- 语料大、更新频繁、需要权限控制或出处引用时，还是要检索。两者是互补关系。

**4. 评测**
- 检索和生成分开评：检索看 recall@k、nDCG；生成看 faithfulness（忠实度）和 answer relevance。常用工具有 Ragas、ARES 等。
- LLM-as-judge 用得很普遍，但评判器本身也会出错，看到几个点的提升时最好抽样人工核对。

## 和 Agent 的结合

**1. Agentic RAG：检索变成工具**
- 由 agent 决定要不要检索、查什么、用哪个源（向量库、SQL、Web、API），结果不够就改写 query 再查，即 ReAct 式的循环。
- 研究脉络：Self-RAG（Asai 等，2023，模型自己判断是否检索、证据是否可信）、Corrective RAG（Yan 等，2024，检索质量差时切换到 Web 搜索等备用方案）、Adaptive-RAG（Jeong 等，2024，按问题难度选择不检索、单次检索或多步检索）、Search-R1（Jin 等，2025，用强化学习训练模型在推理中多次搜索）。
- 产品层面，OpenAI、Google、Anthropic 的 Deep Research 本质上是长程的 agentic RAG：规划，多轮搜索、阅读、反思，最后写成报告。

**2. Agentic 不一定更好：一篇对比论文**

Ferrazzi 等人的《Is Agentic RAG worth it?》（arXiv 2601.07711，2026）拿一条调好的固定管线（semantic router 判断意图、HyDE 改写、cross-encoder 重排前 20 条）和一个单工具 agent 对比，生成模型为 Qwen3 0.6B–32B，数据集为 NQ、FiQA、CQADupStack、FEVER。
- query 改写上 agent 更好：NDCG@10 平均高 2.8 分，NQ 上高 7.8 分。
- 再检索几乎没有收益：agent 约 10% 的情况会重新检索，拿回来的文档有 53% 是已经有的。固定管线里的 reranker 效果明显。
- 意图判断有好有坏：FEVER 上 agent 的 F1 低约 29 分，主要是召回低。
- 成本：平均 3.3 倍输入 token、1.9 倍输出 token、1.5 倍耗时。
- 作者结论：两者都不是在所有情况下更好，调好的固定管线可以追平甚至超过 agent 且更便宜，建议结合使用，比如在 agent 流程中加回明确的重排步骤。

**3. 让"多查几次"真正起作用：Google 的做法**

Google Research 2026 年 6 月介绍了 Gemini Enterprise Agent Platform 中的 agentic RAG（public preview），是多 agent 结构：planner 拆问题、选语料库，query 改写和并行检索由专门的 agent 负责，最后由 synthesis agent 生成回答。
- 核心组件是 Sufficient Context Agent：检查检索片段和回答草稿，指出缺少的信息，再触发新一轮检索。Google 把这种特性称为 persistence。
- 报告结果：事实性数据集上准确率比标准 RAG 最多高 34%；FramesQA 上需要从 4 个语料库中选对来源时，正确率 90.1%；延迟与单语料库时相近。
- 需要注意：评测使用 LLM 打分，正文没有给出基线的具体数值，34% 是相对还是绝对提升也没有说明。

**4. Coding agent 的 RAG 走了另一条路**
- Claude Code、Codex 这类 coding agent 多数不用向量索引，而是让 agent 自己用 grep、glob、读文件去找代码（agentic search）。Claude Code 团队在访谈中提到，早期试过向量索引，后来发现 agent 自己搜索效果更好。
- 原因：代码需要精确匹配；仓库每次提交都在变，索引容易过期；agent 找到后可以直接打开文件确认。
- 由此引出一个设计问题：这批数据真的需要向量库吗？代码、日志、结构化数据往往用工具检索就够；大量自然语言文档、用户不知道该搜什么关键词的场景，向量检索仍然有价值。

**5. RAG 被纳入"上下文工程"和"agent 记忆"**
- context engineering（参考综述 arXiv 2507.13334）把上下文窗口当作预算来管理，检索、记忆、工具结果、对话压缩都在其中，RAG 只是手段之一。
- agent 记忆可以看作"对 agent 自己的经历做 RAG"：要决定写什么、怎么组织、什么时候取出、怎么遗忘。2025–2026 年的几篇综述（arXiv 2512.13564、2602.19320、2603.07670）讨论了记忆系统效果不好的原因：写入噪声、取到过期或互相矛盾的记录、缺少遗忘策略，以及记忆污染的风险。
- MCP 让检索源标准化：知识库、数据库、SaaS 都可以作为 MCP server 接给 agent，企业 RAG 越来越多地做成"agent + 一组检索工具"的形态。

**6. 多 agent 分工**
- 常见结构：规划 agent 拆解问题，多个检索子 agent 并行查不同来源或子问题，汇总 agent 合成答案；可以再加一个验证 agent 检查引用是否支持结论。上面 Google 的系统就是这种结构。
- 收益是覆盖面广、可并行；代价是 token 成本成倍增加，子 agent 之间交接时会丢信息。

## 我的看法

1. **agent 会查，但不太会判断。** Ferrazzi 的实验里，agent 改写 query 比规则好，但自己决定再查时，拿回来的一半以上是旧文档；Google 的系统之所以能靠"一直查"提升效果，是因为有一个组件必须先说出缺什么。我的理解是，重新检索只有在带着具体目标时才有用。
2. **检索质量仍然是瓶颈。** 召回不到的文档，agent 推理能力再强也补不回来。所以我会先把混合检索、reranker 和评测集做好，再考虑加 agent。
3. **按问题类型分流。** agent 要多花约 3 倍的输入 token，简单的事实问答走固定管线，多跳、跨数据源的问题再交给 agent，中间用一个路由分开。
4. **评判器是最该怀疑的部分。** 我在研究代码方向的 LLM 验证器，体会是判断"对不对、够不够"的组件一旦出错，后面循环多少轮都没用。RAG 也一样，LLM 打分的结果最好抽样人工核对。
5. **企业场景先保证权限和出处。** 权限过滤放在检索查询里做，每个结论都要能指向原文。

欢迎指正，也很想听到在自己数据上比较过 agentic RAG 和固定管线的经验。

## 参考资料

- Ferrazzi et al., Is Agentic RAG worth it? An experimental comparison of RAG approaches, arXiv:2601.07711. https://arxiv.org/abs/2601.07711
- Google Research, Unlocking dependable responses with Gemini Enterprise Agent Platform's Agentic RAG（2026-06）. https://research.google/blog/unlocking-dependable-responses-with-gemini-enterprise-agent-platforms-agentic-rag/
- Singh et al., Agentic Retrieval-Augmented Generation: A Survey on Agentic RAG, arXiv:2501.09136. https://arxiv.org/abs/2501.09136
- Anthropic, Introducing Contextual Retrieval（2024）. https://www.anthropic.com/news/contextual-retrieval
- Asai et al., Self-RAG, arXiv:2310.11511 / Yan et al., Corrective RAG, arXiv:2401.15884 / Jeong et al., Adaptive-RAG, arXiv:2403.14403 / Jin et al., Search-R1, arXiv:2503.09516
- Mei et al., A Survey of Context Engineering for Large Language Models, arXiv:2507.13334. https://arxiv.org/abs/2507.13334
- agent 记忆综述：arXiv:2512.13564、arXiv:2602.19320、arXiv:2603.07670
