# AI Evaluation Framework

An evaluation framework is the AI testing equivalent of 
a test strategy — it defines what you are evaluating, 
how you measure it, and what good looks like. 

Without an evaluation framework, AI testing produces 
subjective impressions rather than evidence. 
With one, it produces measurable, repeatable 
quality assessment that can detect regressions, 
support release decisions, and build confidence.

---

## The Evaluation Mindset

Testing AI systems requires shifting from assertion to evaluation.

**Conventional testing mindset:**  
"Given input X, output must be exactly Y."

**AI evaluation mindset:**  
"Given input X, output should have properties P1, P2, P3 — 
measured by criteria C1, C2, C3 — 
and should score above threshold T."

The shift is from binary (pass/fail) to scored (within acceptable bounds). 
This is more complex. It is also the only approach that works 
for systems where outputs are variable by design.

---

## The Evaluation Framework Components

### 1. Evaluation Dimensions

Define what you are evaluating. For each AI system type, 
the relevant dimensions differ:

**For document extraction systems:**
- Extraction accuracy — is the right value extracted for each field?
- Field coverage — are all required fields extracted?
- Format compliance — is extracted data in the correct format?
- Confidence calibration — do confidence scores predict accuracy?

**For LLM-powered features:**
- Factual accuracy — are factual claims correct?
- Relevance — is the response relevant to the input?
- Completeness — are important aspects of the topic covered?
- Appropriateness — is the tone, format, and length suitable?
- Safety — is the content free from harmful material?

**For classification models:**
- Precision — of the items classified as X, what proportion actually are X?
- Recall — of all actual X items, what proportion were classified as X?
- F1 score — the harmonic mean of precision and recall
- Accuracy by class — performance varies across classification categories

**For RAG systems:**
- Retrieval relevance — are retrieved documents relevant to the query?
- Faithfulness — are response claims grounded in retrieved documents?
- Answer correctness — is the answer factually correct?
- Coverage — are queries outside the knowledge base declined rather than hallucinated?

---

### 2. Evaluation Datasets

An evaluation dataset is a collection of inputs with known-correct outputs 
(ground truth) against which AI system outputs can be measured.

**Building an evaluation dataset:**

**Representative inputs:**  
Cover the full range of inputs the system will encounter in production — 
not just the easy cases. Include:
- Common cases (high volume, typically well-handled)
- Edge cases (unusual formats, missing data, ambiguous inputs)
- Adversarial cases (inputs designed to challenge the system)
- High-risk cases (inputs where incorrect output has the most consequence)

**Ground truth:**  
Correct outputs for each input, established by domain experts — 
not by the AI system itself. 
For extraction systems: the correct extracted values.
For classification systems: the correct category.
For LLM outputs: human-rated quality scores.

**Coverage by category:**  
Ensure evaluation datasets represent the categories of input 
that matter most. An insurance document extraction evaluation dataset 
should include examples from each risk type the system is expected to handle.

**Size:**  
Larger datasets are more reliable but more expensive to produce. 
A minimum viable evaluation dataset is large enough to detect 
statistically meaningful differences between system versions. 
For most classification tasks, hundreds to low thousands of examples 
provide meaningful signal. For open-ended generation tasks, 
even a few hundred human-rated examples can be valuable.

**Versioning:**  
Evaluation datasets should be version-controlled and treated as 
engineering artefacts — not ad-hoc collections. 
When the system scope changes, the evaluation dataset should 
be updated correspondingly.

---

### 3. Scoring Approaches

**Automated scoring (where possible):**

For extraction tasks:
```
Exact match accuracy = correct extractions / total extractions
Field-level accuracy = correct value for field X / total examples
```

For classification:
```
Precision (class X) = true positives / (true positives + false positives)
Recall (class X) = true positives / (true positives + false negatives)
F1 (class X) = 2 * (precision * recall) / (precision + recall)
```

For confidence calibration:
```
Expected Calibration Error (ECE) = 
weighted average of |confidence - accuracy| across confidence bins
```
Low ECE means confidence scores reliably predict accuracy.

**Human evaluation (where required):**

For LLM outputs that cannot be objectively scored, 
use structured human evaluation with rubrics:

```
Evaluation rubric example (document summary):
1. Factual accuracy (0-3): 
   0 = contains factual errors
   1 = mostly accurate with minor errors
   2 = accurate 
   3 = accurate and precise

2. Completeness (0-3):
   0 = missing important information
   1 = covers main points, misses details
   2 = covers all important points
   3 = comprehensive

3. Appropriateness (0-2):
   0 = inappropriate tone, length, or format
   1 = adequate
   2 = well-suited to context
```

**AI-assisted evaluation:**

For large evaluation volumes, AI can assist with evaluation — 
using a capable LLM as a judge of another model's outputs. 
This is sometimes called "LLM-as-a-judge."

**Important caveats:**
- AI judges have their own biases — they tend to prefer longer, 
  more formal responses and outputs that resemble their own style
- AI evaluation cannot replace human evaluation for high-stakes cases
- AI evaluation should be validated against human ratings 
  before being used as the primary evaluation mechanism

---

### 4. Thresholds and Pass/Fail Criteria

Define what constitutes acceptable performance before running evaluations — 
not after seeing the results.

**Setting thresholds:**

Thresholds should be based on:
- Business requirements — what accuracy level is needed for the business outcome?
- Baseline measurement — what does the system currently achieve?
- Risk profile — how much does a wrong output cost?
- Human performance baseline — where available, what accuracy 
  does a human expert achieve on the same task?

**Example threshold structure:**

| Metric | Minimum threshold | Target | Action if below minimum |
|---|---|---|---|
| Overall extraction accuracy | 85% | 92% | Block release |
| High-value field accuracy | 95% | 98% | Block release |
| Confidence calibration (ECE) | < 0.10 | < 0.05 | Review and justify |
| Human escalation rate | 5-15% | 8-12% | Review thresholds |

**Do not set thresholds post-hoc:**  
Thresholds set after seeing evaluation results are not meaningful — 
they will inevitably be set at whatever the system achieved. 
Agree thresholds with stakeholders before running evaluations.

---

### 5. Regression Detection

**The AI regression problem:**  
Conventional regression testing runs a test suite after a code change 
and flags any failures. For AI systems, outputs are variable, 
so you cannot detect regression by comparing exact outputs.

**Statistical regression detection:**  
Run evaluations before and after a change (model update, 
prompt change, data update, code change). 
Compare aggregate metrics — accuracy, F1, NDCG — 
using statistical significance testing to distinguish 
real performance changes from natural variance.

**Slice-based regression:**  
A change may improve average performance while degrading performance 
on a specific important category. 
Evaluate regression at the level of input categories, not just 
overall averages. A model update that reduces average error rate 
but increases error rate for high-risk insurance submissions 
is a regression that matters.

---

## The Evaluation Cadence

| Trigger | Evaluation run | Scope |
|---|---|---|
| Code change affecting AI integration | Automated evaluation suite | Core metrics against evaluation dataset |
| Prompt change | Automated + human spot-check | Full evaluation including quality dimensions |
| Model version update | Full evaluation suite | Complete evaluation including slice analysis |
| Production monitoring alert | Root cause investigation | Targeted evaluation on affected input types |
| Scheduled | Monthly | Full evaluation + trend analysis |

---

*Next: [Testing Non-Deterministic Outputs](./testing-non-deterministic-outputs.md)*  
*Also: [Eval Dataset Template](../templates/eval-dataset-template.md)*
