# AI, Machine Learning and LLM Application Security

## AI system architecture

An AI application may include model weights, inference runtime, prompts, system instructions, retrieval-augmented generation (RAG), vector database, tools/functions, agents, plugins, external APIs, evaluation datasets, fine-tuning pipeline and monitoring. Each component introduces a trust boundary and data flow.

## ML security foundations

Study training, validation and test sets; feature pipelines; labels; model architecture; loss functions; optimisation; inference; model serving; data provenance; and model evaluation. Security concerns include data poisoning, label manipulation, model theft, privacy leakage, adversarial examples, supply-chain risk and insecure model loading.

## Prompt injection

Prompt injection occurs when untrusted content influences model instructions or tool decisions. It may be direct (user input) or indirect (retrieved documents, webpages, emails, code comments). Treat model output and retrieved content as untrusted data. System prompts are not a security boundary. Enforce permissions outside the model and keep tools least-privileged.

## Sensitive information disclosure

Risks include leaking system prompts, secrets, personal data, training data, retrieved documents, conversation history or tool outputs. Apply data minimisation, access control before retrieval, redaction, output filtering, retention limits and tenant isolation. Do not put secrets in prompts or model context.

## Excessive agency and tool security

Agents can call tools, APIs, code execution, browser or file systems. Threats include unapproved actions, privilege escalation through tools, prompt injection, unsafe file access and chained operations. Use explicit tool allowlists, scoped credentials, confirmation for high-impact actions, sandboxing, argument validation, rate limits, audit logs and transaction boundaries. Model-generated plans must not independently grant permissions.

## RAG and vector databases

RAG retrieves content by similarity and provides it to a model. Risks include document poisoning, cross-tenant retrieval, embedding inversion/privacy concerns, metadata filter bypass, stale permissions and citation fabrication. Enforce authorization at retrieval time, partition tenants, preserve document provenance, validate citations and treat retrieved text as untrusted instructions/data.

## Model and data supply chain

Verify model source, hash/signature, licence and provenance. Treat serialized model formats and custom code as executable/untrusted until audited. Protect training data, evaluation sets, fine-tuning adapters, prompts and deployment artefacts. Reproducibility and access control matter.

## Availability and cost

Long context, recursive agents, large file processing, repeated tool calls and expensive inference can cause unbounded consumption. Apply token/context limits, timeouts, budgets, quotas, concurrency caps and circuit breakers. Monitor latency and spend.

## Evaluation and red teaming

Build a threat model and test prompt injection, data leakage, unauthorized tool calls, refusal boundaries, retrieval authorization, output validation, jailbreak robustness, sensitive-data handling and cost abuse. Use representative test suites and human review. A benchmark score does not prove deployment safety.

## OWASP GenAI risk areas

Track the current OWASP GenAI/LLM taxonomy. Common themes include prompt injection, sensitive information disclosure, supply-chain vulnerabilities, data/model poisoning, improper output handling, excessive agency, system prompt leakage, vector/embedding weaknesses, misinformation and unbounded consumption. Taxonomies evolve; verify the current edition.
