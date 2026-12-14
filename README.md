# UC AI Customer Discovery Engine

An AI-powered customer discovery workflow built to analyse customer feedback at scale, identify recurring behaviours and surface opportunities that may influence repeat bookings for Urban Company.

> **Independent product management case study.** This project is not affiliated with, endorsed by, or developed for Urban Company.

## The Problem

Urban Company generates a significant share of its transaction value from repeat customers.

The product challenge explored in this case study was:

**How might we increase the percentage of customers who complete another booking within 90 days of a completed booking?**

The focus was specifically on customer-side product opportunities.

The project excluded:

- Discounts and coupons
- Membership interventions
- Pricing changes
- Changes to service-professional earnings or management

Before designing a solution, I wanted to understand **why customers return, why they do not return, and what alternatives they choose when another home-service need arises.**

---

## What I Built

I built an AI-powered customer discovery engine using **Dify**.

The system takes customer feedback and helps a researcher investigate questions such as:

- Why do customers return?
- Why might customers not return?
- What happens after a service is completed?
- What alternatives do customers consider?
- What recurring problems appear across feedback?
- What evidence supports a product opportunity?
- What information is missing from the available research?

The goal was not simply to perform sentiment analysis.

The engine was designed to retrieve relevant customer evidence, distinguish between what a customer actually did and what they only intended to do, and generate research insights without inventing unsupported conclusions.

---

## Architecture

![AI Customer Discovery Engine Architecture](architecture.png)

```text
Customer Research Question
          ↓
      Dify Chatflow
          ↓
   Knowledge Retrieval
          ↓
     Qwen3 Reranker
          ↓
      GPT-5-mini
          ↓
 Evidence-backed Analysis
          ↓
Themes / Behaviours / Opportunities
```

### Workflow

**1. User Input**

The researcher asks a customer-discovery question.

Example:

> Why might customers choose another provider after previously using Urban Company?

**2. Knowledge Retrieval**

Dify searches the uploaded customer-feedback knowledge base for relevant reviews.

**3. Reranking**

A Qwen3 reranker improves the relevance of retrieved evidence.

The workflow currently uses:

`Top K = 10`

**4. AI Analysis**

GPT-5-mini analyses the retrieved evidence using a research-specific system prompt.

The prompt instructs the model to:

- Separate evidence from inference
- Avoid fabricating customer behaviour
- Distinguish intention from actual behaviour
- Distinguish alternatives considered from alternatives actually used
- Avoid claiming corpus-wide statistics from a small retrieved sample
- Mark missing information as insufficient evidence
- Account for public-review bias
- Stay within the defined research scope

**5. Research Output**

The engine produces structured, evidence-backed findings that can be used for further product discovery.

---

## Dataset

The discovery engine was built using:

**1,000 public Google Play Store reviews**

The reviews were organised into a research corpus containing fields such as:

- Review text
- Rating
- Date
- Source
- Review title
- Likes
- Unique review ID

Public feedback was used only for research purposes.

No logged-in Urban Company pages or private customer-account information were scraped.

---

## Discovery Findings

A reproducible keyword scan of the 1,000-review corpus surfaced several recurring topics:

| Theme | Reviews matched |
|---|---:|
| Refund / Support | 106 |
| Cancellation / Rescheduling | 95 |
| Price / Extra-charge discussion | 54 |
| Rebook / Repeat discussion | 22 |

These counts were used as directional signals rather than estimates of Urban Company's overall customer population.

The research also surfaced customer behaviours around:

- Reliability
- Service availability
- Cancellation
- Support after service
- Preferred-professional continuity
- Value transparency
- Repeat service usage
- Switching to alternative providers

An important learning was that **the largest complaint theme is not automatically the best product opportunity for improving repeat behaviour.**

---

## Going Beyond Sentiment Analysis

A positive or negative review does not tell us whether a customer actually returned.

For example:

```text
"I loved the service."
```

This indicates satisfaction.

It does **not** prove another booking happened.

Similarly:

```text
"I will definitely book again."
```

indicates intention.

It does **not** prove repeat behaviour.

The discovery engine therefore attempts to distinguish:

**Satisfaction → Intention → Behaviour**

rather than treating them as equivalent.

---

## Human Evaluation: Golden Set

To test the reliability of the AI analysis, I created a **20-review purposive golden set**.

Each review was manually classified according to the behaviour described.

### Classification Framework

**A — Repeat service usage explicitly reported**

**B — Repeat booking reported, but service completion unconfirmed**

**C — Repeat usage implied but not explicitly confirmed**

**D — Repeat usage + actual switching to another provider reported**

**E — Repeat behaviour not established**

The primary rule was:

> Classify actual behaviour, not sentiment.

No 90-day repeat behaviour was inferred unless the available evidence explicitly supported it.

---

## Human vs AI Evaluation

The Dify engine independently classified the same 20 reviews.

### Initial agreement

**13 / 20 = 65%**

The disagreements were then manually reviewed.

Several human labels were corrected where the original interpretation had been too aggressive or inconsistent with the classification rules.

### Agreement after human adjudication

**18 / 20 = 90%**

This should **not** be interpreted as a statistically validated 90% model accuracy.

The golden set was small and purposively selected.

Instead, the exercise demonstrated something more important for this project:

**AI-generated research still requires human evaluation and clearly defined behavioural rules.**

---

## Where the AI Struggled

Two important failure patterns remained after adjudication.

### 1. Switching behaviour ambiguity

A customer may mention another provider without clearly stating that they actually switched.

The model sometimes interpreted the mention too conservatively or too aggressively.

### 2. Implied repeat behaviour

Language such as:

> "Make every booking worth it"

may imply multiple bookings, but does not explicitly establish completed repeat usage.

This creates ambiguity between inferred behaviour and verified behaviour.

These cases reinforced the need for conservative evidence standards.

---

## Research Bias & Limitations

Public reviews have important limitations.

### Review-selection bias

Customers with very positive or very negative experiences may be more likely to post reviews.

Therefore:

**Review frequency ≠ population frequency**

### Silent non-returners

A customer who stops using Urban Company may never write a review.

This means public reviews alone cannot fully explain non-return behaviour.

### No transaction history

The public dataset does not contain verified booking histories.

Therefore, the engine cannot determine the actual 90-day repeat rate.

### Limited segmentation

City and household-type information were not consistently available in the review corpus.

The engine should therefore not fabricate these segments.

### Retrieval limitations

Retrieval quality also affects AI analysis.

During testing, some repeat-behaviour queries returned reviews that were not the strongest available examples.

This demonstrated that a good LLM does not automatically guarantee good research output—the retrieval layer also needs evaluation.

---

## Why Human Research Was Still Necessary

The AI discovery engine was used for **secondary research and hypothesis generation**, not as a replacement for customer interviews.

Primary research was subsequently used to challenge several assumptions generated during discovery.

For example, an early hypothesis was that customers might delay action because they were uncertain about what service they needed.

Interviews challenged that assumption.

Users generally wanted their problem solved; they were not necessarily delaying the service.

This changed the product framing from:

```text
How do we remind customers to book again?
```

toward:

```text
When a genuine home-service need arises,
how can we help an existing customer make the right next decision?
```

That distinction influenced the eventual MVP direction.

---

## Live Discovery Engine

You can try the deployed Dify workflow here:

https://udify.app/chat/PTZz7NLxBSktXaET

Example questions to try:

```text
What evidence suggests customers use Urban Company repeatedly?
```

```text
Why do customers consider alternative providers?
```

```text
What recurring post-service problems appear in customer feedback?
```

Remember that responses depend on retrieved evidence and should be treated as **research assistance, not ground truth**.

---

## Repository

The repository includes the exported Dify application:

```text
UC – AI Customer Discovery Assistant.ifpkg
```

The `.ifpkg` contains the workflow configuration required to reproduce the discovery-engine structure.

The customer-feedback knowledge base itself is not embedded inside the exported Dify application.

---

## Importing the Workflow into Dify

To explore the workflow:

1. Create or sign in to a Dify account.
2. Open Dify Studio.
3. Import the `.ifpkg` application from this repository.
4. Configure the required model providers.
5. Create your own knowledge base.
6. Connect the Knowledge Retrieval node to that dataset.
7. Test the workflow using research questions.

Model credentials and API keys are **not included in this repository**.

---

## Product Discovery Process

This engine was one component of a larger product-management process:

```text
Business Metric
      ↓
Metric Decomposition
      ↓
AI Secondary Research
      ↓
Human Evaluation
      ↓
Customer Interviews
      ↓
Problem Definition
      ↓
AI-Native MVP
      ↓
User Testing
      ↓
Success Metrics
```

The key principle throughout the project was:

> **AI can accelerate discovery, but evidence determines the product decision.**

---

## Key Learnings

This project changed how I think about AI-assisted product discovery.

**1. Sentiment is not behaviour.**

A happy customer is not necessarily a repeat customer.

**2. Customer behaviour is not automatically the root cause.**

"Customer chose another provider" describes what happened. Product discovery still needs to understand why that alternative won.

**3. Retrieval quality matters.**

An LLM can only reason over the evidence it receives.

**4. AI outputs need human evaluation.**

The initial 65% human-AI agreement exposed classification ambiguity that would have remained hidden without a golden set.

**5. Secondary research generates hypotheses; interviews test them.**

Some of the most useful findings came from discovering that an initial hypothesis was wrong.

**6. Product recommendations should not manufacture demand.**

A customer-facing AI system should recommend professional service only when the customer's actual situation warrants it.

---

## Tools Used

- **Dify** — AI workflow and knowledge retrieval
- **GPT-5-mini** — research analysis
- **Qwen3 Reranker** — retrieval reranking
- **Google Play Store reviews** — public customer-feedback dataset
- **Human-labelled golden set** — AI evaluation

---

## Disclaimer

This is an independent educational product-management case study.

It is **not affiliated with, sponsored by, endorsed by, or developed on behalf of Urban Company**.

Urban Company and related trademarks belong to their respective owners.

The research uses public customer feedback and should not be interpreted as representing Urban Company's internal customer data, internal metrics, or official business conclusions.
