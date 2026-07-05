# Confidence Scoring and Accuracy Testing

Confidence scoring is one of the most important safety mechanisms 
in production AI systems — and one of the most frequently 
undertested. A confidence score is only valuable if it 
accurately predicts whether an output is correct. 
An AI system that is always highly confident regardless of accuracy 
is not providing useful signal — it is providing false assurance.

This document covers how to test confidence scores and accuracy 
in AI systems that use them — particularly document extraction, 
classification, and other systems where a human-in-the-loop 
escalation mechanism depends on confidence thresholds.

---

## Why Confidence Testing Matters

Consider an insurance document extraction system that extracts 
risk data from submission documents and assigns confidence scores 
to each extracted field.

The human-in-the-loop mechanism works like this:
- High confidence extraction → flows through automatically
- Low confidence extraction → routed to human operator for review

**If the confidence scores are well-calibrated:**  
This mechanism works as intended. High-confidence extractions 
are genuinely accurate. Low-confidence extractions are correctly 
flagged for human review. The system amplifies human capacity 
while maintaining accuracy.

**If the confidence scores are poorly calibrated:**  
High-confidence incorrect extractions flow through without review. 
Human operators see the confident output and trust it. 
Incorrect data reaches downstream systems, decisions, and customers.

In a regulated industry — insurance, financial services, healthcare — 
this is not an abstract concern. It is a real risk with real consequences.

---

## Confidence Calibration

Confidence calibration measures whether confidence scores 
accurately predict accuracy.

**What perfect calibration looks like:**  
Of all fields extracted with 90% confidence, approximately 90% are correct.
Of all fields extracted with 70% confidence, approximately 70% are correct.
The confidence score is a reliable predictor of accuracy.

**What poor calibration looks like:**  
Of all fields extracted with 90% confidence, only 65% are correct.
The system is overconfident — expressing more certainty than warranted.

Or:
Of all fields extracted with 90% confidence, 99% are correct.
The system is underconfident — suppressing outputs that are actually reliable, 
creating unnecessary human review overhead.

### Measuring Calibration — Expected Calibration Error (ECE)

```
1. Group predictions into confidence bins (e.g. 0-10%, 10-20%, ..., 90-100%)
2. For each bin, calculate:
   - Average confidence score
   - Actual accuracy (proportion of correct predictions)
3. ECE = weighted average of |average confidence - actual accuracy| across bins
   where weight = proportion of predictions in that bin
```

Lower ECE = better calibration.  
ECE < 0.05 is generally considered good calibration.  
ECE > 0.10 warrants investigation.

### Reliability Diagrams

Plot actual accuracy (y-axis) against confidence score (x-axis). 
A perfectly calibrated system produces a diagonal line from (0,0) to (1,1). 

Deviation above the diagonal: system is underconfident.  
Deviation below the diagonal: system is overconfident (more dangerous).

---

## Human Escalation Threshold Testing

For systems with human-in-the-loop escalation, 
the threshold at which outputs are escalated is a critical parameter.

**Too high (escalate almost nothing):**  
Low review burden. High risk of incorrect outputs flowing through.

**Too low (escalate almost everything):**  
High review burden. Low additional value from automation.

**Right threshold:**  
Escalate the outputs that most need human attention — 
those where the system is least reliable — 
while allowing through those where the system is genuinely reliable.

### Testing the Escalation Mechanism

**Functional test: does escalation trigger?**

```
Given: A document with extraction confidence below threshold X
When: The extraction pipeline processes this document
Then: The extraction is flagged for human review
And: It appears in the human review queue with relevant context
```

**Threshold sensitivity analysis:**

Run evaluation dataset at multiple threshold settings.
For each threshold, measure:
- Escalation rate (% of extractions routed to human)
- Accuracy of non-escalated extractions (what flows through automatically)
- Accuracy of escalated extractions (what humans review)

The goal is to find thresholds where non-escalated accuracy 
meets the business requirement while escalation rate is sustainable.

**Example output:**

| Confidence Threshold | Auto-processed | Auto-processing Accuracy | Escalated | Escalated Accuracy |
|---|---|---|---|---|
| 95% | 45% | 99.2% | 55% | 87.3% |
| 90% | 62% | 97.8% | 38% | 83.1% |
| 80% | 78% | 95.4% | 22% | 79.2% |
| 70% | 88% | 92.1% | 12% | 74.6% |

The business decides: what accuracy is acceptable for auto-processed fields? 
What escalation rate is operationally sustainable?

---

## Field-Level Accuracy Testing

For document extraction systems, test accuracy at the individual field level — 
not just overall extraction accuracy.

Different fields have different:
- Importance (a misextracted sum insured is more consequential 
  than a misextracted policyholder phone number)
- Difficulty (structured fields like dates and reference numbers 
  are easier to extract than free-text fields)
- Variability (some fields appear consistently; others vary by document type)

**Field-level evaluation:**

```python
# Pseudocode structure for field-level evaluation
for document in evaluation_dataset:
    extracted = ai_system.extract(document.content)
    ground_truth = document.ground_truth
    
    for field in expected_fields:
        predicted_value = extracted.get(field)
        correct_value = ground_truth.get(field)
        confidence = extracted.confidence(field)
        
        results.record(
            field=field,
            correct=(predicted_value == correct_value),
            confidence=confidence,
            document_type=document.type
        )

# Then analyse by field, by document type, by confidence band
```

**Report structure:**

| Field | Accuracy | Avg Confidence | Calibration Error | Notes |
|---|---|---|---|---|
| sum_insured | 97.2% | 0.94 | 0.03 | Well calibrated |
| policy_start_date | 99.1% | 0.98 | 0.01 | Excellent |
| risk_location | 89.4% | 0.91 | 0.09 | Overconfident — investigate |
| risk_description | 71.3% | 0.76 | 0.12 | Significant calibration issue |

---

## Accuracy Across Document Variations

Document extraction systems encounter documents in many formats. 
Accuracy that is acceptable on standard-format documents may 
degrade significantly on:

- Handwritten or poor-quality scanned documents
- Non-standard formats (different layout, different field locations)
- Multi-page complex documents
- Documents with tables and structured data
- Documents in different languages (if the system is multilingual)
- Email bodies vs PDF attachments
- Historical documents with older formatting conventions

**Test matrix — document variation:**

| Document Type | Sample Size | Extraction Accuracy | Notes |
|---|---|---|---|
| Standard PDF, digital | 200 | 97.4% | Baseline |
| Scanned PDF, good quality | 100 | 94.2% | Acceptable degradation |
| Scanned PDF, poor quality | 50 | 78.1% | Review threshold |
| Excel spreadsheet | 75 | 91.3% | |
| Email body | 60 | 88.7% | |
| Non-standard format | 40 | 83.2% | Identify common variants |

---

## Monitoring Confidence and Accuracy in Production

Pre-deployment evaluation establishes the baseline. 
Production monitoring detects when performance drifts.

**Production metrics to track:**

- **Escalation rate trend:** Is the proportion of documents 
  being escalated to human review changing over time? 
  An increasing escalation rate may indicate model confidence degradation 
  or a shift in the distribution of documents being processed.

- **Human correction rate:** Of documents reviewed by humans, 
  what proportion are corrected? 
  An increasing correction rate indicates degrading accuracy.

- **Sampling-based accuracy monitoring:** 
  Periodically sample auto-processed extractions and have 
  domain experts verify accuracy. 
  This provides ground truth on what is flowing through automatically.

- **Distribution monitoring:** Are the types of documents being processed 
  shifting? If the system starts receiving document types 
  it was not trained on, accuracy will degrade.

---

*Back to: [Evaluation Framework](../03-test-strategy/evaluation-framework.md)*  
*Also: [Working With Model Teams](../05-working-with-model-teams/qe-ml-collaboration.md)*
