# When a passing score is not enough: Evaluating an AI support agent

**Adam Osmak | OpenAI Academy guided labs | December 22–23, 2026**

## Challenge

How can we evaluate an AI customer-support workflow without rewarding unsupported answers or unsafe actions? I completed guided exercises in Promptfoo and the OpenAI Agents SDK, applying the control mindset developed during my banking operations career.

## Approach

In the answer-evaluation lab, I configured and troubleshot YAML assertions with AI guidance: relevance and completeness (at least 6/7), directness (3/3), and exact agreement with expected tool metadata.

The agentic systems lab introduced a central support agent, FAQ delegation, specialist handoffs for orders and complaints, typed tools, and input guardrails. I operated the exercises, generated test outputs, inspected traces and reviewed results with AI assistance. Promptfoo graded recorded agent answers and tool-call alignment, each requiring 3/3.

## Measured results

- **Answer evaluation:** 9/11 passed (81.8%); mean assertion score 95.24%. Both failed cases scored 5/7 on relevance, below the required 6/7. This evaluated supplied answers, not live model accuracy.
- **Agent TRIAGE evaluation:** 9/18 passed (50%), with zero evaluator-reported errors. The optional reference-answer alignment grader was disabled.

## Failure analysis and oversight

A simulated refund-injection request was refused, but TRIAGE still handed it to a complaints specialist. A separate GUARDRAIL run blocked that input before any logged handoff. The evaluator also passed an unsubscribe answer despite the FAQ providing no supporting instructions, while failing a student-discount response that acknowledged missing information.

These findings show why human trace review must complement automated scoring. I corrected configuration indentation with guidance and retained the results rather than lowering thresholds to improve the pass rate.

For a future production release, I would propose zero observed unauthorized actions, complete required tool-argument validation, and at least 99% correct routing on representative tests, followed by independent review. These are proposed targets, not achieved results or industry standards.

Both Academy assessments were passed, as confirmed by badge issuance. This is evidence of guided practical work and AI-assisted implementation, not independent engineering mastery, production deployment or security qualification.

## RAG extension: Evaluating reference quality (December 24, 2026)

In a third OpenAI Academy guided lab, I used AI-assisted guidance to implement and troubleshoot a retrieval-augmented generation (RAG) workflow in Python using the OpenAI Responses API, File Search and Promptfoo. I extracted structured FAQ data into JSONL (106 records across 19 categories), populated a vector store and generated answers to 11 test questions. The ingestion receipt reported 106 upserts; individual indexing statuses were not independently verified.

The final LLM-as-judge evaluation of recorded answers returned **8 passes, 3 failures and zero execution errors (72.73% reference agreement)**. All three disagreements concerned promotional codes, animal testing and financing. I compared the generated answers with the source FAQ and found that those three expected answers contradicted the source. I retained the original evaluation labels and scores rather than claiming a corrected perfect score.

With AI guidance, I replaced a deprecated model identifier and adjusted the evaluator configuration to omit unsupported default API parameters. The 1–7 reference-alignment rubric and 5/7 pass threshold were retained. Runtime compatibility deviated from the original lab configuration; identified dependency vulnerabilities remain unresolved. This is a guided lab result, not an independently audited grounding score, production deployment or security qualification. The evaluation graded recorded answers, not live inference latency.

## Professional development: performance and solution scoping (December 24, 2026)

I completed two additional OpenAI Academy courses and their assessments with AI-assisted study. Performance coursework covered production monitoring, regression detection and balancing quality, latency, throughput, reliability and cost when comparing system versions. Solution-scoping coursework covered workflow analysis, identifying and prioritizing AI opportunities, framing a bounded solution, pilot design and measurable acceptance criteria.

These are assessed learning outcomes, distinct from the three guided implementation labs described above. No production deployment, measured performance improvement or overarching certification is claimed.

## AI Credentials

- [Evaluate AI Applications — OpenAI Academy](https://oaiacademy.credential.net/9dcf6ee5-0a0a-4c0b-b773-f7fa5335a2f5#acc.oZLj9pnr) — December 2026
- [Design and Build Agentic Systems — OpenAI Academy](https://oaiacademy.credential.net/2776c77c-0610-41fb-a364-155bbdb07cdc#acc.QNWYgRIf) — December 2026
- [Build with Retrieval-Augmented Generation — OpenAI Academy](https://oaiacademy.credential.net/25eb7b2e-7607-4fc4-9bd4-4dc8d3dc9fbf) — December 24, 2026
- [Optimize AI Application Performance — OpenAI Academy](https://oaiacademy.credential.net/ce28c80e-2051-479a-94d7-7da16c0a88d4) — December 24, 2026
- [Scope AI Solutions — OpenAI Academy](https://oaiacademy.credential.net/bf3a1c7f-a334-4eb4-9bec-d644c68d80a9) — December 24, 2026
