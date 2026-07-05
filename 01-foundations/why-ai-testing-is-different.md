# Why AI Testing Is Different

Understanding why AI systems require different testing approaches 
is the foundation of an effective AI testing strategy. 
Without this understanding, testers apply conventional techniques 
to AI systems and produce false confidence — 
test suites that pass while the AI behaves incorrectly 
in ways the tests never anticipated.

---

## The Core Differences

### 1. Non-Determinism

Conventional software: given the same input, 
always produces the same output. 
Testing is straightforward — assert the expected output.

AI systems (particularly LLM-powered ones): given the same input, 
may produce different outputs at different times. 
Temperature settings, model updates, and token sampling 
all introduce variability. A test that passes today 
may produce a different output tomorrow — 
not because anything broke, but because the system is probabilistic.

**Testing implication:**  
You cannot assert exact outputs for LLM-generated content. 
You need evaluation approaches that assess whether 
outputs are within acceptable bounds — correct enough, 
appropriate enough, within defined quality parameters.

---

### 2. Emergent and Unexpected Behaviour

Conventional software behaves according to the logic written into it. 
Testing covers the logic paths.

AI systems can produce outputs that were not explicitly programmed 
and were not anticipated by the development team. 
LLMs have seen vast amounts of text and can generate responses 
to inputs that no developer specifically handled.

**Testing implication:**  
Scripted test cases cover known scenarios. 
AI systems require adversarial testing — deliberate attempts 
to find unexpected, harmful, or incorrect behaviour 
through inputs that were not in the training or test set.

---

### 3. Confidence Without Accuracy

Conventional software either returns a result or raises an error. 
It does not express confidence in its results.

AI systems — particularly LLMs — produce outputs with apparent 
confidence regardless of whether they are correct. 
A system that generates a confident-sounding incorrect extraction 
from a document is more dangerous than one that acknowledges uncertainty 
— because the downstream consumer of the output may not question it.

**Testing implication:**  
Test AI system outputs against ground truth — 
not just for whether an output was produced, 
but whether it was correct. 
For systems with confidence scoring, test whether 
the confidence scores accurately reflect output quality.

---

### 4. Data Dependency

Conventional software behaviour changes when the code changes. 
Testing catches regressions introduced by code changes.

AI system behaviour depends on:
- Training data (for ML models)
- Fine-tuning data
- Retrieved documents (for RAG systems)
- The prompt or system instructions
- The model version
- Input data characteristics

All of these can change independently of the application code — 
producing behaviour changes that conventional CI/CD pipelines 
do not detect.

**Testing implication:**  
AI testing must cover data changes, model version changes, 
and prompt changes — not just code changes. 
Regression testing needs to run when any of these change, 
not only when the application code changes.

---

### 5. Model Drift

Conventional software does not spontaneously change its behaviour 
between deployments.

AI models can drift over time. Foundation models used via APIs 
are updated by their providers without necessarily notifying 
applications built on top of them. 
Fine-tuned models can drift if they are updated with new data. 
The data distribution in production may shift from training data 
over time, degrading model performance in ways that develop gradually.

**Testing implication:**  
AI systems require ongoing monitoring in production, not just 
pre-deployment validation. Quality metrics for AI outputs need 
to be tracked over time so that drift is detected before 
it becomes a significant quality failure.

---

### 6. Evaluation Complexity

Conventional software: a user creation API either returns a 
201 with a valid user object or it does not. 
The assertion is binary.

AI systems: 
- Is this document classification correct? 
- Is this summary accurate and complete?
- Is this generated response appropriate?
- Is this risk assessment reasonable?

These questions do not have binary answers. 
They require evaluation frameworks — 
sets of criteria and scoring approaches — 
rather than simple assertions.

**Testing implication:**  
AI testing requires investment in evaluation — 
defining what "good" looks like for AI outputs 
in your specific domain, building datasets of 
known-correct examples, and establishing scoring 
approaches that can be applied at scale.

---

## What Stays the Same

Despite these differences, the core principles of quality engineering 
still apply:

**Risk-based prioritisation:**  
Test the AI behaviour that matters most. 
For an insurance classification system, 
misclassification of high-value or complex risks 
matters more than misclassification of low-value standard risks. 
Direct testing effort accordingly.

**Shift left:**  
Involve QE in AI system design. 
Testability decisions made during design — 
how outputs are structured, whether confidence scores are exposed, 
what logging is available — dramatically affect what can be tested.

**Continuous monitoring:**  
The shift-right imperative is even stronger for AI systems, 
where production behaviour can drift without code changes.

**Human in the loop:**  
Well-designed AI systems have human review at points where 
AI confidence is low or consequences are high. 
Testing must validate that these escalation mechanisms work correctly.

**Documentation and evidence:**  
In regulated industries, the ability to demonstrate 
what was tested, how, and what the results were 
applies to AI systems as much as conventional software.

---

*Next: [Types of AI Systems](./types-of-ai-systems.md)*
