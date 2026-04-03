# PM Prompt Templates

Structured templates for common PM tasks. Use these as starting points — adapt the
structure to the specific situation. The registry pattern (TASK / ROLE / INPUTS /
OUTPUT / CONSTRAINTS / VERIFICATION) isn't mandatory, but it consistently produces
better outputs because it mirrors how Claude's architecture processes instructions.

---

## Strategy & Discovery

### Market Opportunity Analysis

```
TASK: Market Opportunity Analysis
ROLE: Market analyst — skeptical, evidence-driven
INPUTS: [Hypothesis, market data, customer signals]
OUTPUT:
  - TAM/SAM/SOM with explicit assumptions per tier
  - Key demand signals with evidence quality rating
  - Three scenarios (bull/base/bear) — each with the critical
    assumption that makes it true
CONSTRAINTS:
  - Separate facts from inferences. Label confidence (high/med/low).
  - Bear case must be genuinely uncomfortable, not a hedge.
  - Do not default to optimism.
VERIFICATION: Every market size claim states its source category
  (public data, estimate, inference from adjacent market).
```

### Competitive Analysis

```
TASK: Competitive Feature Audit
ROLE: Product analyst
INPUTS: [Feature lists or product URLs for each competitor]
OUTPUT: Comparison matrix with columns:
  Feature Category | Our Product | Competitor A | Competitor B |
  Gap Assessment (Ahead/Parity/Behind) | Strategic Priority (H/M/L)
CONSTRAINTS:
  - GA features only, not beta.
  - Do not speculate on unreleased roadmap.
  - Flag uncertainty about competitor capabilities.
VERIFICATION: Every cell traceable to provided inputs.
  Flag source data gaps.
```

### User Research Synthesis

```
TASK: Research Synthesis
INPUTS: [Interview transcripts / survey data / support tickets]
OUTPUT: Actionable findings, each with:
  - Insight stated as a claim
  - Supporting data volume/frequency
  - Signal strength: Strong / Moderate / Weak
  - One concrete product implication
CONSTRAINTS:
  - Weight by frequency, not by how dramatic the quote is.
  - Separate stated preferences ("users say X") from revealed
    preferences ("usage data shows Y").
  - Explicitly call out contradictions.
```

---

## Execution & Delivery

### PRD Generation

```xml
<context>
  <product_area>[Feature area]</product_area>
  <prior_work>[Approved plan, research findings]</prior_work>
  <template>[Org's PRD structure, or "use your judgment"]</template>
</context>

<task>
Write a PRD for [feature]. Include:
- Problem statement (rooted in evidence, not assumption)
- Success metrics with targets and measurement methodology
- User stories with acceptance criteria (Given/When/Then)
- Scope: explicit in/out list
- Dependencies and risks with mitigations
- Open questions that block engineering start
</task>

<constraints>
- Every user story traces to the problem statement
- Metrics measurable with [analytics tools]
- No technical implementation — behavior and outcomes only
- Flag assumptions: [ASSUMPTION: ...]
</constraints>
```

### User Stories & Acceptance Criteria

```
TASK: Write [epic / user stories / acceptance criteria]
CONTEXT: [PRD section or feature description]
FORMAT: Given/When/Then for acceptance criteria
CONSTRAINTS:
  - Each story independently deliverable
  - Acceptance criteria must be testable — no "user has a good experience"
  - Flag architectural decisions: [ARCH DECISION: ...]
  - Edge cases as separate acceptance criteria, not footnotes
```

### Stakeholder Communication

```
TASK: Stakeholder Message
AUDIENCE: [who, what they care about, what they already know]
DECISION/UPDATE: [what you're communicating]
FORMAT: [email / Slack / talking points / brief]
CONSTRAINTS:
  - Lead with "so what" for THIS audience
  - Self-contained (they won't click a link)
  - Anticipate and preempt top 2-3 objections
  - End with clear ask or next step
  - Tone: [direct / collaborative / formal]
  - Length: [target]
```

---

## Analysis & Decision-Making

### Trade-off Analysis

```
TASK: Trade-off Analysis
DECISION: [what needs to be decided]
OPTIONS: [A, B, C — brief descriptions]
CRITERIA: [speed, revenue, debt, UX, strategic fit, etc.]
CONSTRAINTS:
  - Don't present false balance. If one is clearly better, say so.
  - Quantify where possible. Rough estimates beat vague qualitative.
  - For recommended option: biggest risk + mitigation.
  - State conditions under which you'd change recommendation.
```

### Metric Definition

```
TASK: Define [metric name]
CONTEXT: [why it matters, what decision it informs]
OUTPUT:
  1. Precise definition (what counts, what doesn't, edge cases)
  2. Calculation formula
  3. Data source and collection method
  4. Baseline expectation with reasoning
  5. Alert thresholds (worry / celebrate)
  6. Gaming risks — how could this metric mislead?
  7. Complementary metrics to avoid Goodhart's Law problems
```

### Prioritization

```
TASK: Prioritize [feature list / backlog items]
FRAMEWORK: [RICE / ICE / MoSCoW / weighted scoring — specify]
INPUTS: [Items with whatever data exists]
OUTPUT: Ranked list with scores and rationale per item
CONSTRAINTS:
  - Apply the framework precisely. Don't improvise scoring.
  - Surface opportunity cost for top-ranked items.
  - Flag items where you lack data to score confidently.
  - Call out items that score low but may have strategic value
    the framework doesn't capture.
```

---

## Operational

### Notion/Slack Comment Response

```
TASK: Draft response to [person]'s comment
CONTEXT THEY HAVE: [what they already know]
CONTEXT THEY DON'T: [what needs to be conveyed]
MY POSITION: [what I want to communicate]
TONE: [direct / collaborative / diplomatic]
CONSTRAINTS:
  - Keep to [length]
  - Anticipate likely follow-up and address preemptively
  - Cross-reference [related ticket/doc] if relevant
```

### Post-Mortem

```
TASK: Post-mortem analysis
INCIDENT: [what happened]
INPUTS: [timeline, logs, stakeholder accounts]
OUTPUT:
  1. Timeline of events (factual, not narrative)
  2. Root cause (not proximate cause — keep asking "why")
  3. Contributing factors
  4. What went right (containment, detection, response)
  5. Action items with owners and deadlines
  6. What would have caught this earlier
CONSTRAINTS:
  - No blame. Focus on systems and processes, not individuals.
  - Action items must be specific and verifiable, not "improve monitoring."
```
