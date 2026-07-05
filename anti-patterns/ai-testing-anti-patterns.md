# AI Testing Anti-Patterns

The anti-patterns that produce false confidence when testing 
AI-powered systems. Some are familiar from conventional testing 
applied in the wrong context. Others are specific to AI systems.

---

## Anti-Pattern 1: Testing the Integration, Not the AI

**What it looks like:**  
The test suite validates that the AI system is called correctly, 
that the response is received, that it is parsed correctly, 
and that it is stored. The quality of what the AI system 
actually returned is not evaluated.

```python
# Anti-pattern: tests the plumbing, not the AI
def test_extraction_endpoint():
    response = client.post("/extract", json={"document": test_doc})
    assert response.status_code == 200
    assert "extracted_data" in response.json()
    # Never checks whether extracted_data is actually correct
```

**Why it happens:**  
Integration testing is familiar. Evaluating AI output quality 
requires building evaluation infrastructure — datasets, 
scoring approaches, thresholds — that takes more effort.

**Why it fails:**  
A system can have 100% integration test coverage and have 
its AI component producing incorrect outputs on 20% of documents. 
The tests will all pass. The quality failure is invisible.

**The fix:**  
Evaluation against ground truth. At least a subset of tests 
must verify that AI outputs are correct — not just that 
they were received and stored.

---

## Anti-Pattern 2: Asserting Exact AI Outputs

**What it looks like:**  
Tests assert that LLM-generated text is exactly equal to 
a previously recorded output.

```python
# Anti-pattern: brittle exact matching on non-deterministic output
def test_summary_generation():
    summary = ai_system.summarise(document)
    assert summary == "The document discusses quarterly financial performance..."
    # Will fail whenever the model is updated or temperature varies
```

**Why it happens:**  
Exact assertions are the natural testing pattern and require 
no evaluation infrastructure.

**Why it fails:**  
LLM outputs are non-deterministic. Exact assertions will fail 
on any model update, any temperature variation, and sometimes 
on identical inputs. The test suite becomes unreliable 
and is eventually disabled.

**The fix:**  
Property-based assertions for LLM outputs. 
Test that the output has the right properties — 
is non-empty, mentions key entities, 
is within length bounds, does not contain prohibited content — 
rather than matching exact text.

```python
# Better: property-based assertions
def test_summary_generation():
    summary = ai_system.summarise(document)
    assert len(summary) > 50  # Not empty
    assert len(summary) < 500  # Within length bounds
    assert "Q3" in summary  # Key term present
    assert not contains_prohibited_content(summary)  # Safety check
```

---

## Anti-Pattern 3: Evaluation Only on Easy Examples

**What it looks like:**  
The evaluation dataset consists primarily of clean, 
well-formatted, standard examples. 
Edge cases, difficult formats, and adversarial inputs 
are not represented.

**Why it happens:**  
Clean examples are easier to label. They produce better metrics. 
They make the system look good.

**Why it fails:**  
Production inputs are not clean, well-formatted, and standard. 
The AI system will encounter difficult documents, unusual formats, 
and adversarial inputs. If these are not in the evaluation set, 
performance on them is unknown — until production reveals it.

**The fix:**  
Deliberately sample difficult examples into evaluation datasets. 
Include:
- Documents with poor formatting or quality
- Unusual layouts that the system was not designed for
- Ambiguous inputs where the correct output is unclear
- Inputs known to cause problems in production
- Adversarial inputs designed to probe system boundaries

---

## Anti-Pattern 4: Ignoring Confidence Scores

**What it looks like:**  
The AI system produces confidence scores with each output, 
but they are never tested or monitored. 
Human escalation thresholds are set once and never reviewed.

**Why it happens:**  
Confidence testing requires calibration analysis — 
a concept from ML evaluation that QE practitioners 
may not be familiar with. It seems like an ML concern.

**Why it fails:**  
An overconfident AI system routes incorrect outputs through 
the human-in-the-loop mechanism without triggering review. 
The escalation mechanism — the safety net — does not catch 
what it is supposed to catch.

**The fix:**  
Calibration testing as a standard part of AI system evaluation. 
See: [Confidence and Accuracy Testing](../04-techniques/confidence-and-accuracy-testing.md).

---

## Anti-Pattern 5: No Regression Testing for Prompt Changes

**What it looks like:**  
The system prompt or model instructions are changed without 
running an evaluation suite to detect performance changes.

**Why it happens:**  
Prompt changes feel less significant than code changes. 
"We just adjusted some wording" does not trigger the same 
rigour as a code deployment.

**Why it fails:**  
Prompt changes can cause significant performance regressions — 
sometimes improvements in one area, degradations in another. 
A prompt that performs better on average may perform significantly 
worse on high-risk input categories.

**The fix:**  
Prompt changes trigger evaluation runs, just like code changes. 
Maintain a prompt registry with version history and 
associated evaluation results for each version.

---

## Anti-Pattern 6: Treating AI Quality as a Launch Concern Only

**What it looks like:**  
AI system quality is evaluated rigorously before launch 
and then monitored lightly or not at all in production.

**Why it happens:**  
Pre-launch evaluation is a defined activity with a deadline. 
Production monitoring requires ongoing investment 
without a natural completion point.

**Why it fails:**  
AI systems degrade in production. Model updates, 
data distribution shifts, and accumulation of edge cases 
in production data all cause quality to drift from 
the launch baseline. Without monitoring, this drift 
is invisible until it causes a significant customer-facing failure.

**The fix:**  
Production monitoring as a standard part of AI system operation. 
Define the metrics, set the thresholds, establish the alerting, 
and review the trends — not just at launch, but continuously.

---

## Anti-Pattern 7: QE and ML Working Independently

**What it looks like:**  
ML teams evaluate models using ML metrics (accuracy, F1, AUC). 
QE teams test the application integration. 
Neither team has full visibility of the other's work. 
Production quality failures fall between the two functions.

**Why it happens:**  
QE and ML have different backgrounds, different tooling, 
and different definitions of quality. 
Without deliberate effort to bridge them, they default 
to working independently.

**Why it fails:**  
ML metrics measure model performance on training and test sets. 
They do not measure whether the model performs acceptably 
in the specific product context, for the specific user population, 
on the specific types of inputs that production produces. 
This gap is where production AI quality failures live.

**The fix:**  
Structured collaboration between QE and ML from the design phase. 
Joint evaluation criteria. Shared production monitoring. 
Regular joint review of AI quality metrics.

See: [QE and ML Collaboration](../05-working-with-model-teams/qe-ml-collaboration.md)

---

## Anti-Pattern 8: Applying Manual QA Patterns to AI Evaluation

**What it looks like:**  
A QA analyst manually tests an AI system by running inputs 
and checking outputs, writing up pass/fail results in a spreadsheet, 
with no systematic sampling, no statistical analysis, 
and no automation.

**Why it happens:**  
It is the familiar pattern applied to an unfamiliar problem.

**Why it fails:**  
Manual evaluation of AI systems is slow, expensive, 
inconsistent (inter-rater reliability is rarely controlled for), 
and not reproducible. It cannot detect subtle performance 
changes between model versions. It does not scale to the 
volume of inputs needed for meaningful evaluation.

**The fix:**  
Structured, automated evaluation using evaluation datasets 
and defined scoring approaches. Manual human evaluation 
as a complement to automated evaluation — 
for cases where automated scoring is not feasible — 
not as the primary mechanism.

---

*Back to: [Why AI Testing Is Different](../01-foundations/why-ai-testing-is-different.md)*
