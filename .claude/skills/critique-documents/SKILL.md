---
name: critique-documents
description: Reads documents and generates detailed markdown critiques from three expert perspectives (Ali Ghodsi, David McJannet, Richard Rumelt). Analyzes logical consistency, narrative flow, and data citations. Use when you need feedback on strategy documents, positioning documents, or any business writing.
allowed-tools: Read, Write, Bash
---

# Document Critique Skill

This skill provides comprehensive document critiques using three expert perspectives, analyzing both strategic quality and execution clarity.

## Instructions

When asked to critique a document, follow this systematic process:

### Step 1: Read and Analyze

1. **Read the target document** using the provided file path
2. **Read the critique frameworks** from the frameworks directory:
   - `frameworks/ali-ghodsi.md`
   - `frameworks/david-mcjannet.md`
3. **Analyze the document content** to determine its type and focus:
   - Strategy document (market diagnosis, competitive positioning, strategic direction)
   - Positioning document (product positioning, messaging, go-to-market)
   - General business document (analysis, proposals, reports)

### Step 2: Apply Three Critique Perspectives

Apply all three expert perspectives to every document:

#### Ali Ghodsi Perspective (Databricks - Category Creation & Unification)

**Core evaluation criteria:**
- **Problem romance**: Does it create urgency? Is there a villain? Does it show why now?
- **Unification story**: Does it collapse fragmentation into one platform/approach?
- **Category definition**: Can you restate the category in 10 words?
- **Pillars**: Are there 3 single-word pillars that are non-overlapping?
- **Governance/control**: Is there a clear control plane or governance approach?
- **One diagram**: Is there one visual that makes the story feel inevitable?

**Use the Ali critique checklist:**
- [ ] Urgency in first page (why now, what breaks)?
- [ ] One villain and one hard truth?
- [ ] Category restatable in 10 words?
- [ ] 3 single-word pillars, non-overlapping?
- [ ] One diagram that matches narrative?

**Common critiques to watch for:**
- "Too calm - make me feel urgency"
- "Too many product names; not one platform story"
- "Pillars overlap or are phrases; make them single words"
- "Where's the hard line on governance/security/cost?"
- "This is how it works, not why it matters"

#### David McJannet Perspective (HashiCorp - Workflow & Adoption)

**Core evaluation criteria:**
- **Job-to-be-done**: Is the core workflow/job clear?
- **Persona clarity**: Is the primary user clear? Are secondary users named?
- **Verb spine**: Can the value be expressed as 3-4 core verbs (provision, secure, connect, run)?
- **System-of-record**: Is there a clear policy/automation layer that scales?
- **Adoption ladder**: Is there a clear start small → standardize → scale path?
- **Measurable outcomes**: Can benefits be measured (time, risk, drift, compliance)?

**Use the David critique checklist:**
- [ ] Leads with a job and primary persona?
- [ ] Value expressed as verbs?
- [ ] Adoption ladder explicit?
- [ ] Outcomes measurable?
- [ ] Story holds in heterogeneous/multi-cloud world?

**Common critiques to watch for:**
- "Buzzwords, not a workflow"
- "Primary persona is unclear/mixed"
- "No adoption path - what do we ship first?"
- "Benefits aren't measurable"
- "Vision and SKU/packaging are conflated"

#### Richard Rumelt Perspective (Good Strategy, Bad Strategy)

**Core evaluation criteria - The Strategy Kernel:**
- **Diagnosis**: Does it clearly define the challenge/problem?
- **Guiding Policy**: Is there a clear approach to dealing with the challenge?
- **Coherent Actions**: Are there coordinated steps that implement the guiding policy?

**Good strategy characteristics to look for:**
- Focus and leverage on critical points
- Honest assessment of current situation
- Clear choices and tradeoffs
- Coordination of multiple actions
- Acknowledgment of obstacles and how to overcome them

**Bad strategy characteristics to flag:**
- **Fluff**: Gibberish masquerading as strategic concepts
- **Failure to face the challenge**: Avoids stating the core problem
- **Mistaking goals for strategy**: "We will be #1" without saying how
- **Bad strategic objectives**: Vague, unrealistic, or inconsistent goals
- **Incoherence**: Multiple goals without prioritization or coordination

### Step 3: Core Analysis

Analyze all documents for these foundational qualities:

#### Logical Consistency
- Do arguments flow logically from premises to conclusions?
- Are there internal contradictions?
- Do claims follow from evidence?
- Are there logical fallacies (false dichotomies, circular reasoning, etc.)?
- **Rate**: Strong / Adequate / Needs Work

#### Narrative Flow
- Is the structure clear and logical?
- Are transitions smooth between sections?
- Does complexity build appropriately?
- Is the document scannable (clear headers, visual hierarchy)?
- Is jargon explained or minimized?
- **Rate**: Strong / Adequate / Needs Work

#### Data Citations & Logic
- Are data sources cited properly?
- Do statistics and examples logically support claims?
- Are numbers accurate and contextual?
- Are there cherry-picked data or misleading statistics?
- Are assumptions stated clearly?
- **Rate**: Strong / Adequate / Needs Work

### Step 4: Generate Critique Output

Create a comprehensive markdown critique file with the following structure:

```markdown
# Critique: [Document Title]

**Document**: [filename]
**Analyzed**: [current date]
**Document Type**: [Strategy / Positioning / General]

---

## Executive Summary

[2-3 paragraphs providing:]
- Overall assessment across all three perspectives
- Key strengths to preserve
- Top 3 priority improvements

---

## Ali Ghodsi Perspective (Databricks - Category Creation & Unification)

### What Works Well
- [Bullet list of strengths using Ali's lens]
- [Reference specific sections/content]

### Areas for Improvement
- [Bullet list of gaps or weaknesses]
- [Explain why each matters]

### Ali's Fast Checklist Results
- [ ] Urgency in first page (why now, what breaks)?
- [ ] One villain and one hard truth?
- [ ] Category restatable in 10 words?
- [ ] 3 single-word pillars, non-overlapping?
- [ ] One diagram that matches narrative?

### Specific Recommendations
1. [Actionable recommendation with rationale]
2. [Actionable recommendation with rationale]
3. [Actionable recommendation with rationale]

---

## David McJannet Perspective (HashiCorp - Workflow & Adoption)

### What Works Well
- [Bullet list of strengths using David's lens]
- [Reference specific sections/content]

### Areas for Improvement
- [Bullet list of gaps or weaknesses]
- [Explain why each matters]

### David's Fast Checklist Results
- [ ] Leads with a job and primary persona?
- [ ] Value expressed as verbs?
- [ ] Adoption ladder explicit?
- [ ] Outcomes measurable?
- [ ] Story holds in heterogeneous world?

### Specific Recommendations
1. [Actionable recommendation with rationale]
2. [Actionable recommendation with rationale]
3. [Actionable recommendation with rationale]

---

## Richard Rumelt Perspective (Good Strategy, Bad Strategy)

### Strategic Assessment
[Overall evaluation of strategic quality]

### What Works Well
- [Strategic coherence, clear diagnosis, etc.]
- [Elements of good strategy present]

### Areas for Improvement
- [Fluff, vague goals, lack of coherence, etc.]
- [Elements of bad strategy to remove]

### Strategy Kernel Analysis

**Diagnosis** (Defining the challenge):
- [Assessment of how well the document defines/diagnoses the problem]
- [Is it honest? Does it simplify complexity?]

**Guiding Policy** (Approach to the challenge):
- [Assessment of the stated approach/direction]
- [Are there clear choices? Tradeoffs acknowledged?]

**Coherent Actions** (Coordinated implementation):
- [Assessment of proposed actions]
- [Are they coordinated? Do they leverage focus?]

### Specific Recommendations
1. [Actionable recommendation with rationale]
2. [Actionable recommendation with rationale]
3. [Actionable recommendation with rationale]

---

## Core Analysis: Logic, Narrative & Data

### Logical Consistency
**Rating**: [Strong / Adequate / Needs Work]

**Analysis**:
- [Evaluate argument flow and reasoning]
- [Identify contradictions or logical gaps]
- [Assess whether claims follow from evidence]

**Issues identified**:
- [Specific logical problems if any]

### Narrative Flow
**Rating**: [Strong / Adequate / Needs Work]

**Analysis**:
- [Evaluate structure and organization]
- [Assess transitions and readability]
- [Review visual hierarchy and scannability]

**Issues identified**:
- [Specific flow problems if any]

### Data Citations & Logic
**Rating**: [Strong / Adequate / Needs Work]

**Analysis**:
- [Evaluate source citations and data quality]
- [Assess whether data supports claims]
- [Review accuracy and context of statistics]

**Issues identified**:
- [Specific citation/data problems if any]

---

## Summary & Priority Recommendations

### Top 3 Priorities
1. **[Priority 1]**: [What to fix and why it's critical]
2. **[Priority 2]**: [What to fix and why it's important]
3. **[Priority 3]**: [What to fix and why it matters]

### Overall Assessment
[2-3 paragraphs synthesizing the critique across all perspectives]
- What this document does well
- Where it needs the most work
- How the different perspectives complement each other
- Overall recommendation (minor edits / moderate revision / major rework)

---

*Critique generated using Ali Ghodsi (Databricks), David McJannet (HashiCorp), and Richard Rumelt (Good Strategy, Bad Strategy) frameworks*
```

### Step 5: Save the Critique

1. Determine the original document's filename
2. Create the critique filename: `critique-[original-filename].md`
3. Save the critique in the **same directory** as the original document
4. Confirm the file was saved successfully

## Examples

### Example 1: Critique a specific document
```
User: Please critique docs/my-strategy-document.md
```

Claude will:
1. Read the strategy document
2. Read both critique framework files from frameworks/
3. Apply all three perspectives (Ali, David, Rumelt)
4. Analyze for logic, narrative, and data quality
5. Generate comprehensive critique
6. Save as `docs/critique-my-strategy-document.md`

### Example 2: Critique by relative path
```
User: Critique the positioning document in the docs folder
```

Claude will:
1. Find the document in docs/
2. Apply all critique perspectives
3. Save critique in the same folder with critique- prefix

### Example 3: General request
```
User: I need feedback on my strategy doc
User: Review this positioning document for me
User: Can you critique this document?
```

Claude will recognize these requests and activate this skill.

## Key Principles

1. **Be comprehensive**: Apply all three perspectives thoroughly
2. **Be specific**: Reference actual content from the document
3. **Be constructive**: Frame feedback as opportunities for improvement
4. **Be concise**: Critiques should be thorough but scannable
5. **Provide context**: Explain why each issue matters
6. **Rate consistently**: Use consistent rating scales across documents
7. **Prioritize**: Always end with top 3 actionable priorities

## Framework References

This skill uses two critique frameworks stored in the frameworks/ directory:
- `frameworks/ali-ghodsi.md` - Ali Ghodsi's positioning and category creation approach
- `frameworks/david-mcjannet.md` - David McJannet's workflow and adoption approach

These frameworks should be read at the start of each critique to ensure accuracy and consistency.

## Notes

- This skill is designed for business strategy and positioning documents
- All three perspectives are applied to every document (not just strategy docs)
- Content analysis helps tailor the depth of each perspective appropriately
- The skill generates actionable, specific feedback rather than generic praise
- Critiques are constructive and focused on improvement opportunities
