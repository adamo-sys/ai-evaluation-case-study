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

## AI Credentials

- [Evaluate AI Applications — OpenAI Academy](https://oaiacademy.credential.net/9dcf6ee5-0a0a-4c0b-b773-f7fa5335a2f5#acc.oZLj9pnr) — December 2026
- [Design and Build Agentic Systems — OpenAI Academy](https://oaiacademy.credential.net/2776c77c-0610-41fb-a364-155bbdb07cdc#acc.QNWYgRIf) — December 2026
