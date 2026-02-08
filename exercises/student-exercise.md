# Exercise: Build a Settlement Fairness Analysis Section
## Add to the Case Valuation Skill

**Time**: 25 minutes | **Format**: Work in pairs

---

## Your Task

Add a **"Settlement Fairness Analysis"** section to the `case-valuation` skill. This section should help an AI evaluate whether a proposed class action settlement is fair to class members — the analysis a court performs at a Rule 23(e) fairness hearing.

### You Need to Create:

1. **3-5 factors** a court considers when deciding whether to approve a settlement
2. **A checklist** of red flags that suggest an unfair settlement
3. **A GREEN/YELLOW/RED classification** for settlement fairness

---

## Template (Start Here)

Copy this and fill it in. The parts in `[brackets]` are where YOUR legal knowledge goes.

```markdown
## Settlement Fairness Analysis

When evaluating whether a proposed class action settlement is fair, adequate, and reasonable under Rule 23(e), assess the following factors.

### Fairness Factors

#### Factor 1: [Name this factor]
**Question**: [What should the AI ask about this factor?]
**GREEN**: [What does a good answer look like?]
**YELLOW**: [What's borderline?]
**RED**: [What's clearly unfair?]

#### Factor 2: [Name this factor]
**Question**: [What should the AI ask?]
**GREEN**: [Good]
**YELLOW**: [Borderline]
**RED**: [Unfair]

#### Factor 3: [Name this factor]
**Question**: [What should the AI ask?]
**GREEN**: [Good]
**YELLOW**: [Borderline]
**RED**: [Unfair]

[Add more factors if needed]

### Red Flag Checklist

Flags that suggest closer scrutiny is needed:

- [ ] [Red flag 1 — describe what to watch for]
- [ ] [Red flag 2]
- [ ] [Red flag 3]
- [ ] [Red flag 4]
- [ ] [Red flag 5]

### Classification

#### GREEN — Fair Settlement
**Criteria**: [When should the AI classify a settlement as fair?]
**All present**:
- [ ] [Criterion 1]
- [ ] [Criterion 2]
- [ ] [Criterion 3]

#### YELLOW — Needs Scrutiny
**Criteria**: [When is it borderline?]
**One or more present**:
- [ ] [Issue 1]
- [ ] [Issue 2]

#### RED — Likely Unfair
**Criteria**: [When should the AI flag it as problematic?]
**One or more present**:
- [ ] [Problem 1]
- [ ] [Problem 2]

### Output Format

```
## SETTLEMENT FAIRNESS ASSESSMENT

**Case**: [Name]
**Proposed Settlement**: $[Amount]
**Class Size**: [Number]
**Per-Member Recovery**: $[Amount]

### CLASSIFICATION: [GREEN / YELLOW / RED]

### Factor Analysis
| Factor | Rating | Notes |
|--------|--------|-------|
| [Factor 1] | G/Y/R | |
| [Factor 2] | G/Y/R | |
| [Factor 3] | G/Y/R | |

### Red Flags Identified
- [Any triggered red flags]

### Recommendation
[Fair / Needs modification / Object]
```
```

---

## Hints (If You're Stuck)

### What Factors Do Courts Actually Consider?

Think about what a judge asks at a fairness hearing. Some starting points:

- How does the settlement amount compare to the best possible recovery at trial?
- Are class members getting meaningful compensation?
- How were the negotiations conducted? (arm's length? Or did the lawyers just agree quickly?)
- What do the attorneys' fees look like relative to the class recovery?
- How complex/risky would trial be?
- Did any class members object?

### What Are Settlement Red Flags?

Think about settlements that have been rejected or criticized:

- Attorneys get millions, class members get coupons
- Settlement requires claims process so complex few will file
- "Cy pres" distributions go to charity instead of class members
- Class counsel negotiated fees before negotiating class relief
- Reversionary clause sends unclaimed funds back to defendant

### How Does the GREEN/YELLOW/RED Pattern Work?

Look at how `class-action-triage` does it:

- **GREEN**: All criteria clearly met → proceed with confidence
- **YELLOW**: Some concerns but potentially addressable → investigate further
- **RED**: Fundamental problems → object or reject

Apply the same logic: a GREEN settlement clearly benefits the class. A RED settlement primarily benefits lawyers or the defendant.

---

## Test Scenario

If you get a chance to test your section, use this case:

> **The Pharma Settlement**: The pharma company that sold 2 million contaminated blood pressure medication units offers a $50 million settlement. Terms:
> - Per-member average: $25 (before fees)
> - Attorneys' fees: 33% ($16.5 million)
> - Claims process: submit proof of purchase + medical records
> - Unclaimed funds: revert to defendant after 18 months
> - No admission of liability
> - Class members who suffered liver damage get the same as those with no symptoms

Does your section flag the right issues?
