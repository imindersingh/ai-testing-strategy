# Types of AI Systems

Different AI system architectures have fundamentally different 
testing challenges. Applying a generic "AI testing" approach 
to all of them misses the specific failure modes that matter 
for each type.

This document maps the main types of AI systems you will encounter 
in enterprise software, with their key characteristics and 
primary testing concerns.

---

## Type 1: LLM-Powered Features

**What they are:**  
Product features that use large language models to generate text, 
answer questions, summarise content, or assist users with tasks. 
The LLM is typically accessed via API (OpenAI, Anthropic, Google, 
or similar) and integrated into an application.

**Examples:**
- Customer service chatbots powered by GPT or Claude
- Document summarisation features
- Code generation assistants
- Content generation tools
- Conversational search

**Key characteristics:**
- Output is natural language — inherently variable
- Non-deterministic — same input can produce different outputs
- Behaviour depends on the system prompt and any retrieved context
- Model updates by the provider can change behaviour without code changes

**Primary testing concerns:**
- Output quality and accuracy for the intended use case
- Prompt injection — can users manipulate the system prompt?
- Hallucination — does the system produce confident incorrect answers?
- Content safety — does the system produce harmful, biased, or inappropriate content?
- Consistency — is output quality stable across repeated runs?
- Latency — LLM calls are slow; does this meet UX requirements?
- Cost — LLM API calls have per-token costs; are usage patterns acceptable?

**Testing approach:**  
Evaluation datasets with human-rated ground truth. 
Adversarial prompt testing. 
Content safety classifiers. 
Statistical consistency analysis across repeated runs.

---

## Type 2: Document Extraction and Classification

**What they are:**  
AI systems that process unstructured documents — PDFs, emails, 
images, spreadsheets — and extract structured data or 
classify the documents into categories.

**Examples:**
- Insurance submission processing (e.g. Cytora) — 
  ingesting risk submissions in varied formats, 
  extracting structured underwriting data, classifying risk types
- Invoice processing — extracting line items, amounts, vendors
- Medical records processing — extracting diagnoses, medications, dates
- Legal document classification — identifying contract types, 
  extracting key clauses

**Key characteristics:**
- Input is inherently varied — same type of document 
  from different sources looks different
- Extraction accuracy varies by document quality and format
- Classification may be deterministic (rule-based) or 
  probabilistic (ML/LLM-based)
- Confidence scoring is common — the system indicates 
  how confident it is in each extraction
- Human-in-the-loop escalation for low-confidence outputs 
  is a critical safety mechanism

**Primary testing concerns:**
- Extraction accuracy — is the right data extracted from the right fields?
- Classification accuracy — are documents correctly categorised?
- Confidence calibration — do confidence scores accurately predict accuracy?
  (High confidence should mean high accuracy; low confidence should trigger escalation)
- Human escalation — are low-confidence outputs correctly surfaced for human review?
- Format variation — does accuracy hold across different document formats?
- Edge cases — missing fields, unusual formats, corrupted documents
- Schema compliance — do extracted fields conform to the expected data types?
- Data privacy — is sensitive data handled correctly?

**Testing approach:**  
Evaluation datasets with known-correct extractions. 
Precision and recall measurement. 
Confidence threshold validation. 
Format variation testing across representative document samples.

---

## Type 3: RAG Systems (Retrieval-Augmented Generation)

**What they are:**  
Systems where an LLM's responses are grounded in retrieved documents. 
A user query causes relevant documents to be retrieved from a 
knowledge base, and the LLM uses these documents to formulate 
its response rather than relying purely on its training data.

**Examples:**
- Internal knowledge base chatbots — "how do I submit an expense claim?"
- Policy and compliance assistants — answers grounded in company policy documents
- Technical documentation assistants
- Customer support systems backed by product documentation

**Key characteristics:**
- Response quality depends on both retrieval quality 
  (finding the right documents) and generation quality 
  (using those documents correctly)
- Hallucination risk is lower than pure LLM systems — 
  the model is constrained by retrieved context — 
  but not eliminated
- Retrieval failures (finding the wrong documents) 
  produce plausible-sounding but incorrect answers
- Knowledge base changes affect system behaviour independently of code

**Primary testing concerns:**
- Retrieval relevance — are the right documents retrieved for each query?
- Faithfulness — does the generated response accurately reflect 
  the retrieved documents, or does it add information not in the source?
- Groundedness — can every factual claim in the response be traced 
  to a retrieved document?
- Coverage — are queries outside the knowledge base handled 
  appropriately (declined rather than hallucinated)?
- Knowledge base changes — when source documents change, 
  does the system's behaviour update correctly?
- Context window usage — are retrieved documents being used 
  effectively within the context window?

**Testing approach:**  
Query-document pairs with relevance ratings. 
Faithfulness evaluation — comparing response claims to source documents. 
Coverage testing — queries that should and should not be answerable. 
Regression testing when knowledge base changes.

---

## Type 4: Classification and Prediction Models

**What they are:**  
Traditional ML models that classify inputs into categories 
or predict numerical values. Often built on structured data 
rather than natural language.

**Examples:**
- Fraud detection — classifying transactions as fraudulent or legitimate
- Credit scoring — predicting credit risk
- Churn prediction — predicting customer attrition probability
- Risk scoring in underwriting — scoring insurance submissions

**Key characteristics:**
- More deterministic than LLMs — same input produces same output 
  for a given model version
- Performance is measurable with standard metrics: 
  precision, recall, F1, AUC-ROC
- Model version changes can be treated more like code changes 
  for regression purposes
- Training data quality is a primary determinant of model quality
- Bias in training data produces biased predictions

**Primary testing concerns:**
- Accuracy across the full range of inputs — not just the average case
- Performance on edge cases and rare inputs
- Fairness — does the model perform consistently across 
  demographic groups or other sensitive segments?
- Threshold sensitivity — how sensitive is downstream behaviour 
  to changes in the decision threshold?
- Data drift — does model performance degrade as input 
  data distributions shift over time?
- Explainability — for regulated industries, can predictions 
  be explained and audited?

**Testing approach:**  
Holdout evaluation datasets. 
Precision/recall/F1 measurement across categories. 
Slice-based evaluation (performance by segment). 
Threshold analysis. 
Fairness metrics. 
Monitoring for production drift.

---

## Type 5: Agentic AI

**What they are:**  
AI systems that take sequences of actions to complete complex tasks, 
often using tools (web search, API calls, code execution, 
file system access) and making decisions about what to do next 
based on intermediate results.

**Examples:**
- Cytora's Autopilot — agentic workflows that process insurance 
  submissions end-to-end from ingestion to decision
- AI coding assistants that plan and execute multi-step code changes
- Research agents that gather, synthesise, and report on information
- Customer service agents that retrieve account information, 
  process requests, and take actions in backend systems

**Key characteristics:**
- Multi-step — behaviour emerges from a sequence of decisions, 
  not a single inference
- Tool use — agents interact with external systems, 
  creating side effects that are harder to test and roll back
- State accumulation — decisions at each step affect what is available 
  at subsequent steps
- Failure modes cascade — an early wrong decision leads to 
  subsequent wrong decisions
- Highly non-deterministic — the same goal can be achieved 
  through many different paths

**Primary testing concerns:**
- Goal completion — does the agent successfully complete the task?
- Action safety — does the agent take only appropriate actions? 
  Can it be induced to take harmful actions?
- Error recovery — when a tool call fails or returns unexpected results, 
  does the agent handle it appropriately?
- Loop detection — does the agent recognise when it is stuck 
  and escalate rather than looping indefinitely?
- Authorisation boundaries — does the agent stay within its 
  permitted scope of action?
- Auditability — can the sequence of actions be reconstructed 
  after the fact for review?
- Cost and latency — multi-step agents make many LLM calls; 
  are cost and latency acceptable?

**Testing approach:**  
Task completion evaluation against defined success criteria. 
Action sequence logging and analysis. 
Adversarial inputs designed to induce out-of-scope actions. 
Boundary testing for tool permissions. 
Monitoring of production agent behaviour.

---

## Mixed Systems

Many production AI systems combine multiple types:

**Cytora (example):**
- Document classification (Type 2) — categorising submission documents
- Data extraction (Type 2) — extracting structured underwriting data
- LLM-powered processing (Type 1) — using LLMs for complex field extraction
- Agentic workflows (Type 5) — Autopilot processing submissions end-to-end
- Confidence scoring — human escalation for low-confidence outputs

Testing a mixed system requires applying the relevant concerns 
from each type — and understanding how failures in one component 
propagate through the system.

---

*Next: [Key Concepts in AI Testing](./key-concepts.md)*
