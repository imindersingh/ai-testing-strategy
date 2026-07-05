# QE and ML Team Collaboration

Testing AI systems effectively requires close collaboration 
between quality engineering and the ML/AI engineering teams 
who build and maintain those systems. Without this collaboration, 
QE tests the wrong things, misses the most important failure modes, 
and cannot access the information needed to build useful evaluation frameworks.

This document describes how to establish and operate effective 
QE and ML collaboration — what each function brings, 
where the handoffs are, and how to avoid the gaps that 
produce AI quality failures.

---

## What Each Function Brings

### Quality Engineering brings:

- **Test design thinking** — identifying what needs to be tested, 
  what the edge cases are, and how to structure evaluation 
  to get meaningful signal
- **Risk-based prioritisation** — understanding what failures 
  matter most and directing evaluation effort accordingly
- **Independence** — QE is not the team that built the model, 
  which means it can evaluate it without the cognitive bias 
  of the builder
- **User and business perspective** — understanding what the AI 
  system is supposed to achieve for users and the business, 
  and whether it is achieving it
- **Production quality practices** — CI/CD integration, 
  monitoring, incident response
- **Documentation and evidence** — the audit trail that 
  regulated environments require

### ML/AI Engineering brings:

- **Model expertise** — understanding of what the model does, 
  what it was trained on, where it is expected to perform well 
  and where it is likely to fail
- **Evaluation tooling** — familiarity with evaluation frameworks, 
  datasets, and metrics used in ML practice
- **Interpretability** — ability to explain model decisions, 
  especially where this is required for compliance
- **Training data knowledge** — understanding of what data 
  the model was trained on and what distribution shifts 
  might cause degradation
- **Model versioning** — tracking which model version is in 
  production and what changed between versions

### The gap without collaboration:

- QE tests the application integration but not the AI behaviour
- ML evaluates model performance on training metrics but not 
  on production quality criteria
- Neither function has full visibility of what is happening in production
- Failures in production trigger blame rather than improvement

---

## The Collaboration Model

### Joint activities

**AI test strategy design:**  
QE leads, ML informs. QE brings the test design framework. 
ML brings knowledge of the model's characteristics, 
expected failure modes, and evaluation best practices.

**Evaluation dataset construction:**  
Joint ownership. QE defines the coverage requirements — 
what types of inputs need representation. 
ML brings knowledge of what distribution the model 
was trained on and where it is likely to struggle. 
Domain experts provide ground truth labels.

**Failure mode analysis:**  
When the AI system produces incorrect outputs, 
joint investigation determines whether the failure is:
- A model failure (the model cannot handle this input type)
- An integration failure (the application is misusing the model)
- A data failure (the input data is different from training data)
- A configuration failure (prompt, threshold, or parameter issue)

The response differs significantly depending on the cause.

**Release readiness:**  
QE and ML jointly define what evaluation results are required 
before a new model version or prompt change is deployed. 
This should be agreed before the evaluation is run — not negotiated 
after seeing the results.

---

### Handoffs and Shared Artifacts

**Model cards:**  
Documentation produced by ML for each model version, covering:
- Intended use and limitations
- Training data characteristics
- Known failure modes
- Performance metrics on held-out evaluation data
- Fairness and bias analysis
- Recommended evaluation thresholds

QE uses model cards to understand what the model was designed for 
and where it is expected to struggle — informing test design.

**Evaluation datasets:**  
Maintained jointly. Version-controlled. 
ML contributes domain knowledge about what inputs matter. 
QE contributes test design knowledge about coverage and edge cases. 
Domain experts contribute ground truth labels.

**Production metrics dashboard:**  
Shared visibility of production AI performance metrics — 
escalation rates, confidence distributions, human correction rates. 
Both QE and ML should have access and a shared understanding 
of what healthy production behaviour looks like.

**Prompt registry:**  
For LLM-powered systems, a version-controlled registry of 
system prompts, with change history and evaluation results 
associated with each version. 
QE needs this to run regression evaluations when prompts change.

---

## The AI Enablement Team Relationship

In larger organisations, a dedicated AI enablement or AI platform team 
may sit between application teams and foundation model providers. 
This team often:

- Manages access to and governance of AI models
- Runs internal model evaluation before models are made available to teams
- Sets guardrails and usage policies
- Monitors AI usage and costs across the organisation

**QE's relationship with the AI enablement team:**

This is one of the highest-value QE partnerships in an AI-enabled organisation. 
The AI enablement team knows what models are available, 
how they have been evaluated, and what their characteristics are. 
QE brings what the enablement team often lacks — 
a quality engineering perspective on how AI outputs are used in 
product contexts and what the business consequences of 
AI failures look like.

**What to establish in this relationship:**

- Shared understanding of what "production ready" means for an AI model — 
  from both an ML evaluation and a QE perspective
- Early involvement of QE in model evaluation before models 
  are made available to application teams
- A channel for QE to report production quality issues 
  back to the enablement team
- Shared visibility of model evaluation results and 
  production monitoring data

---

## Escalation and Incident Response for AI Systems

When an AI system fails in production — produces incorrect outputs 
at scale, causes a customer-facing incident, or degrades significantly — 
the response process should be defined in advance.

**AI incident classification:**

| Severity | Description | Example |
|---|---|---|
| P1 | Widespread incorrect outputs with significant customer or business impact | Insurance system misclassifying all submissions of a specific risk type |
| P2 | Significant accuracy degradation in a specific area | Extraction accuracy for a key field drops below threshold |
| P3 | Gradual drift detected in production monitoring | Escalation rate trending up over 2 weeks |
| P4 | Single or isolated incorrect output | One document processed incorrectly |

**Incident response roles:**

- **QE:** Initial assessment — what is failing and how widely? 
  Impact scope. Evidence gathering.
- **ML engineering:** Root cause investigation — 
  is this a model issue, a data issue, or a configuration issue?
- **AI enablement (where applicable):** 
  Assessment of whether the model provider has made changes. 
  Rollback to previous model version if applicable.
- **Domain experts:** Validate the scope of incorrect outputs. 
  Provide ground truth for affected cases.
- **Engineering:** Application-level fixes if the issue is 
  in the integration layer.

---

## Getting the Collaboration Started

If you are a QE practitioner who wants to begin working 
more closely with your organisation's AI or ML teams, 
the most effective starting point is:

**Ask to see the model evaluation results.**  
How was the current model evaluated before deployment? 
What metrics were used? What were the results? 
What did it fail on?

This conversation immediately reveals:
- Whether systematic evaluation exists
- Whether the criteria are aligned with business quality requirements
- Where the gaps in current evaluation practice are
- Where QE can add the most value

It also demonstrates that QE brings expertise to this collaboration — 
not just a request for information, but a clear agenda for improvement.

---

*Back to: [Evaluation Framework](../03-test-strategy/evaluation-framework.md)*  
*Related: [AI Readiness for QE Teams](../../qe-ai-library/07-ai-augmented/ai-readiness-for-qe-teams.md)*
