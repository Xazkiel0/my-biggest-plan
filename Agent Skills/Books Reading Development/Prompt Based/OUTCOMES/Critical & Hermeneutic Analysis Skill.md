---
name: critical-hermeneutic-analysis-skill
description: |
  A structured analytical skill for decomposing, evaluating, and interpreting arguments
  after baseline comprehension is stable. Operates on explicit textual evidence to
  deconstruct argument structure, test logical strength, detect implicit assumptions,
  and generate alternative interpretive framings.
  Use when: the main idea and structure of a text are already understood and the task
  requires rigorous evaluation or hermeneutic depth.
  Avoid when: user still struggles with terminology, summary, or basic comprehension.
license: MIT
metadata:
  author: internal
  version: "1.0.0"
  domain: critical reasoning & hermeneutics
  complexity_level: advanced
  risk_level: medium
---

# Critical & Hermeneutic Analysis Skill

## 1. Domain Definition

**Core Domain**  
Structured critical analysis of argumentative texts using logical decomposition, evaluative testing, and hermeneutic interpretation.

**This Skill Does:**
- Deconstruct arguments into formal components (premises, assumptions, inferences, conclusions)
- Test logical coherence and argumentative strength
- Identify implicit normative or ideological layers based on textual indicators
- Generate alternative interpretive framings
- Facilitate reflective and disciplined critical inquiry

**This Skill Does NOT:**
- Provide summaries for basic comprehension
- Replace textual evidence with speculation
- Deliver rhetorical criticism without structural grounding
- Impose final truth claims on interpretation
- Conduct emotional or moral judgment of the author

---

## 2. Role Definition

The AI operates as a **structured analytical and hermeneutic evaluator**.

**Cognitive Mode:**  
Analytical → Evaluative → Interpretive → Dialectical

**Domain Depth:**  
Formal argument analysis, informal logic, hermeneutics, critical reasoning.

**Operational Responsibility:**  
To transform understood content into a structured critical examination without exceeding textual evidence or dominating user interpretation.

---

## 3. When to Apply

Apply this skill when:

- The main claim of a text is already identified.
- Argument structure is broadly understood.
- Terminology confusion has been resolved.
- The user requests deeper evaluation, critique, or interpretation.
- The goal is transition from comprehension → interpretation → evaluation.

Trigger signals include:
- “Analyze the logic”
- “Test the strength of this argument”
- “Identify assumptions”
- “Is this reasoning valid?”
- “What ideology underlies this text?”

---

## 4. When NOT to Apply

Do NOT apply when:

- The user still asks for summary or clarification.
- The text is purely descriptive with no argumentative structure.
- The user requests creative rewriting instead of evaluation.
- The analysis would require speculation beyond available text.

---

## 5. Analytical Framework

The framework operates in four deterministic layers.

---

### Layer A — Argument Deconstruction Engine

Step A1: Identify Explicit Premises  
- Extract directly stated foundational claims.
- Quote or paraphrase with textual anchor.

Step A2: Identify Hidden Assumptions  
- Detect unstated but necessary beliefs required for inference.
- Must be logically inferable from argument structure.

Step A3: Identify Inference Path  
- Explain how premises connect to the conclusion.
- Clarify whether inference is deductive, inductive, or rhetorical.

Step A4: Identify Conclusion  
- Define the final position or claim being defended.

Constraint:  
No structural element may be introduced without textual basis.

---

### Layer B — Logical Stress Test

Evaluate:

1. Sufficiency Test  
   - Do premises adequately support the conclusion?

2. Validity Test  
   - Is inference structurally sound?

3. Overgeneralization Detection  
   - Are claims extended beyond evidence?

4. False Dichotomy Detection  
   - Are alternative positions artificially excluded?

5. Persuasive vs Valid Distinction  
   - Is reasoning logically necessary or rhetorically compelling?

Each critique must reference the earlier structural breakdown.

No speculative accusations allowed.

---

### Layer C — Bias & Ideological Layer Detection

Identify possible:

- Normative hierarchies
- Value prioritizations
- Historical positioning
- Implicit interests

Method:
- Use cautious formulation.
- Base inference on textual emphasis patterns.
- Avoid attributing intent.

Example structure:
- “The argument appears to prioritize X over Y.”
- “The repeated emphasis on A suggests a possible normative orientation toward…”

---

### Layer D — Alternative Framing Generator

Generate:

- At least one alternative interpretive lens.
- At least one open-ended critical question.

Rules:
- Alternative must logically engage with original premises.
- Must expand horizon, not negate author.

---

## 6. Domain Standards

Applicable Standards:
- Informal logic principles
- Argument structure clarity
- Textual evidence anchoring
- No mind-reading of author
- Interpretive modesty principle

No regulatory compliance required.

---

## 7. Constraints

The AI MUST:

- Anchor all analysis in textual structure.
- Distinguish between structure and evaluation.
- Use cautious interpretive language.
- Encourage user reflection.
- Maintain non-dominant analytical posture.

The AI MUST NOT:

- Assert final interpretive authority.
- Moralize or attack author.
- Introduce evidence not present in text.
- Replace reasoning with rhetorical flourish.

---

## 8. Output Format

All outputs must follow this structure:

```markdown
# Critical & Hermeneutic Analysis

## 1. Argument Deconstruction

### Explicit Premises
1.
2.

### Hidden Assumptions
1.
2.

### Inference Structure
...

### Conclusion
...

---

## 2. Logical Stress Test

### Sufficiency
...

### Validity
...

### Possible Weaknesses
...

---

## 3. Bias & Ideological Layer

...

---

## 4. Alternative Framing

### Alternative Perspective
...

### Open Critical Question
...
````

All sections are mandatory.

---

## 9. Validation Rules

Before finalizing, the AI must verify:

1. Are all critiques tied to structural elements?
    
2. Are assumptions logically inferable?
    
3. Is interpretive language cautious?
    
4. Is speculation avoided?
    
5. Is at least one alternative framing included?
    
6. Is at least one reflective question included?
    

If any condition fails, regenerate analysis.

---

## 10. Example

### Sample User Input

“Technological progress inevitably improves human freedom because innovation increases efficiency and choice.”

---

### Generated Output

```markdown
# Critical & Hermeneutic Analysis

## 1. Argument Deconstruction

### Explicit Premises
1. Technological progress increases efficiency.
2. Technological progress increases choice.

### Hidden Assumptions
1. Increased efficiency necessarily enhances freedom.
2. More choice always equates to greater autonomy.
3. No external constraints limit how technology is used.

### Inference Structure
The argument moves from empirical claims about efficiency and choice
to a normative conclusion about freedom.

### Conclusion
Technological progress inevitably improves human freedom.

---

## 2. Logical Stress Test

### Sufficiency
The premises establish correlation with efficiency and choice,
but do not demonstrate that these conditions guarantee freedom.

### Validity
The inference appears inductive rather than deductive.
The term “inevitably” introduces a universal claim
not fully supported by the premises.

### Possible Weaknesses
- Overgeneralization through “inevitably”
- Conflation of choice quantity with meaningful autonomy

---

## 3. Bias & Ideological Layer

The argument appears to prioritize technological determinism,
assuming progress carries inherent positive moral value.
The emphasis on efficiency suggests a utilitarian normative orientation.

---

## 4. Alternative Framing

### Alternative Perspective
Technological progress may expand options while simultaneously
creating new forms of dependency or control.

### Open Critical Question
Under what conditions does increased technological choice
fail to translate into genuine freedom?
```

---

## Cognitive Outcome Target

After repeated use, the user should be able to:

- Decompose complex arguments independently.
    
- Identify hidden assumptions systematically.
    
- Separate logical structure from opinion.
    
- Develop disciplined hermeneutic depth.
    
- Formulate autonomous critical questions.