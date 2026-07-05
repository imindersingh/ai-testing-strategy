# AI Testing Strategy

> *"Testing AI-powered systems requires a fundamentally different mindset 
> from testing conventional software. The output is often non-deterministic. 
> The behaviour depends on model versions, prompts, and data that change 
> independently of the code. The failure modes are unfamiliar. 
> And the consequences of getting it wrong — in regulated industries 
> especially — can be significant."*

---

## What This Is

A practitioner's guide to testing AI-powered applications — 
covering the types of AI systems you will encounter, 
why testing them is different, and how to build a 
quality strategy for systems where the output cannot 
be fully predicted or scripted in advance.

This strategy is forward-looking. The field of AI testing 
is maturing rapidly, and many of the approaches here are 
emerging rather than established. What is stable is the 
thinking framework — the types of AI systems, the failure 
modes that matter, and the principles that apply 
regardless of which specific tools and techniques you use.

---

## Why AI Testing Is Different

Conventional software testing rests on a core assumption: 
given the same input, the system will always produce the same output. 
Correctness can be verified with assertions. Coverage can be measured. 
Regression is detectable.

AI-powered systems break this assumption in several ways:

**Non-determinism:** LLM-powered systems can produce different 
outputs for identical inputs. Correctness is probabilistic, 
not absolute.

**Emergent behaviour:** AI systems can produce outputs that were 
not explicitly programmed and cannot be fully anticipated by the 
people who built them.

**Data dependency:** AI system behaviour depends on training data, 
fine-tuning data, and in RAG systems, retrieval data. 
Changes to these affect behaviour independently of code changes.

**Confidence without accuracy:** AI systems — particularly LLMs — 
can produce incorrect outputs with high apparent confidence. 
The system does not know when it is wrong.

**Model drift:** AI models can drift over time as they are updated, 
fine-tuned, or as the data distributions they process change — 
producing different behaviour without any code change.

**Evaluation complexity:** How do you assert that a generated 
document summary is correct? How do you measure whether 
a classification was accurate? These questions require 
new evaluation approaches that go beyond traditional assertions.

---

## The Types of AI Systems This Strategy Covers

Different types of AI systems have different testing needs. 
This strategy covers:

- **LLM-powered features** — generative AI integrated into products
- **Document extraction and classification** — AI that processes 
  unstructured documents into structured data (e.g. insurance submission processing)
- **RAG systems** — retrieval-augmented generation where AI answers 
  are grounded in retrieved documents
- **Classification and prediction models** — ML models that categorise 
  or score inputs
- **Agentic AI** — AI systems that take sequences of actions 
  to complete complex tasks

---

## Experience Context

This strategy has been shaped in part by exposure to insurance 
domain AI applications — specifically systems that ingest unstructured 
documents (PDFs, emails, spreadsheets), classify them, extract 
structured data, and route them through underwriting workflows. 
These systems combine document extraction, LLM-powered classification, 
confidence scoring, and human-in-the-loop escalation — 
representing several of the most challenging AI testing scenarios.

The principles and techniques here apply beyond insurance — 
to any domain where AI processes documents, generates outputs, 
or makes decisions that have business or regulatory consequences.

---

## How to Use This Strategy

**If you are testing an AI system for the first time:**  
Start with `01-foundations` to understand the landscape, 
then go to `02-ai-system-types` to find the type most 
relevant to your system.

**If you are building an AI test strategy for your organisation:**  
Use the template in `templates/ai-test-strategy-template.md` 
as your starting point.

**If you are working with an ML or AI engineering team:**  
See `05-working-with-model-teams` for how QE and ML collaborate effectively.

---

## Structure

```
01-foundations/          Why AI testing is different, types of AI systems, key concepts
02-ai-system-types/      Deep dive on each type — specific testing challenges
03-test-strategy/        How to build a strategy — evaluation framework, output validation
04-techniques/           Specific techniques — evals, red teaming, confidence testing
05-working-with-model-teams/  QE and ML collaboration model
templates/               AI test strategy template, eval dataset template
anti-patterns/           What goes wrong when testing AI systems
```

---

*Strategy version: 1.0 | Field is evolving rapidly — review regularly.*
