# Building AI Skills for Legal Practice
## A Guide for Law Students (No Coding Required!)

---

## The Big Idea

AI is powerful but general-purpose. It doesn't have YOUR legal expertise. A "skill" is how you give it that expertise — in plain English.

**The key insight**: If you can write a legal memo, you can write a skill. Skills are written in Markdown (formatted text), not code. And the AI is only as good as the expertise you put into it.

---

## What is a "Skill"?

A skill is **a structured cheat sheet for an AI**. When you give Claude a skill, you're providing:

1. **Domain expertise** it wouldn't otherwise have
2. **Structured workflows** for approaching problems
3. **Checklists** that ensure nothing is missed
4. **Output templates** that standardize results

Without a skill, AI gives you generic answers. With a skill, it applies YOUR framework consistently.

---

## Anatomy of a Skill

Every skill is a text file called `SKILL.md` with two parts:

### Part 1: The Header

```yaml
---
name: class-action-triage
description: Rapidly screen potential cases for class action
  suitability. Use when a new matter comes in.
---
```

This tells Claude the skill's name and **when to use it**.

### Part 2: The Body

The body contains your expertise in Markdown:
- Role definition ("You are a class action intake specialist...")
- Frameworks and checklists
- Decision criteria (GREEN/YELLOW/RED)
- Output templates

---

## Three Skill Patterns

### Pattern 1: Triage/Classification
**Best for**: Quick decisions, risk screening, routing

Quick classification into GREEN (proceed) / YELLOW (investigate) / RED (stop).

**Structure**: Factors → Decision rules → Classification → Routing

**Examples**: `nda-triage`, `class-action-triage`

### Pattern 2: Analysis/Assessment
**Best for**: Detailed evaluation, certification analysis, due diligence

Deep evaluation against a legal framework with multiple factors.

**Structure**: Framework → Factor-by-factor checklist → Scoring → Comprehensive output

**Examples**: `class-action-certification`, `legal-risk-assessment`

### Pattern 3: Calculation/Valuation
**Best for**: Damages, case value, financial analysis

Formulas, worksheets, and sensitivity analysis.

**Structure**: Methodology → Formulas → Benchmarks → Ranges

**Examples**: `case-valuation`

---

## Today's Exercise: Settlement Fairness Analysis

You'll add a section to the `case-valuation` skill. Your section helps an AI evaluate whether a proposed class action settlement is fair to class members.

### What You Need to Create:

1. **3-5 factors** a court considers when approving settlements (Rule 23(e))
2. **A checklist** of red flags that suggest an unfair settlement
3. **A GREEN/YELLOW/RED classification** for settlement fairness

### The Template

See the separate exercise handout (`exercises/student-exercise.md`) for the full template with hints.

### Quick Reference: How GREEN/YELLOW/RED Works

Look at how the triage skill classifies cases:

| Level | Meaning | Action |
|-------|---------|--------|
| **GREEN** | All criteria clearly met | Proceed with confidence |
| **YELLOW** | Some concerns, potentially addressable | Investigate further |
| **RED** | Fundamental problems | Object or reject |

Apply the same logic to settlements:
- **GREEN**: Settlement clearly benefits the class
- **YELLOW**: Some concerns that may be addressable with modifications
- **RED**: Settlement primarily benefits lawyers or the defendant

---

## Markdown Quick Reference

You need very little formatting. Here's what's useful:

```markdown
# Heading 1
## Heading 2
### Heading 3

**Bold text**
*Italic text*

- Bullet point
- Another bullet

1. Numbered item
2. Another item

| Column 1 | Column 2 |
|----------|----------|
| Data     | Data     |

- [ ] Unchecked checkbox
- [x] Checked checkbox
```

That's it. If you can use these, you can write a skill.

---

## Building Your Own Skills (Beyond Today)

### Step 1: Identify the Task

Ask yourself:
- What repetitive legal analysis do I do (or will I do)?
- What framework or checklist does a senior attorney use?
- What would you teach a new associate on their first day?

### Step 2: Define the Trigger

Write a clear description of when to use this skill:

```yaml
description: Screen incoming NDAs and classify as GREEN
  (standard), YELLOW (needs review), or RED (significant
  issues). Use when assessing NDA risk level.
```

### Step 3: Structure Your Expertise

Break down your knowledge into:
1. **Role** — What persona should the AI adopt?
2. **Framework** — What analytical structure?
3. **Checklists** — What must be evaluated?
4. **Decision rules** — How to classify results?
5. **Output template** — What format for results?

### Step 4: Write in Markdown

Use the template below. Replace everything in `[brackets]`.

### Step 5: Test and Iterate

1. Give the AI a sample case — does it use your framework?
2. Try edge cases — how does it handle ambiguity?
3. Check the output — does it match your template?
4. Refine based on what's missing or wrong

---

## Full Skill Template

```markdown
---
name: [skill-name]
description: [What it does. When to use it.]
---

# [Skill Name]

You are a [role] helping attorneys [do what].

**Important**: You assist with legal workflows but do not
provide legal advice.

## Framework

### Step 1: [Name]
[Instructions]

**Checklist**:
- [ ] Item 1
- [ ] Item 2

### Step 2: [Name]
[Instructions]

| Factor | Good | Bad |
|--------|------|-----|
| [Factor 1] | [Sign] | [Sign] |

## Classification

### GREEN - [Good outcome]
**Criteria**:
- [ ] Criterion 1
- [ ] Criterion 2

**Action**: [What to do]

### YELLOW - [Needs review]
**Criteria**:
- [ ] Issue 1

**Action**: [What to do]

### RED - [Problem]
**Criteria**:
- [ ] Deal-breaker

**Action**: [What to do]

## Output Template

    ## ASSESSMENT

    **Matter**: [Description]
    **Classification**: [GREEN/YELLOW/RED]

    ### Findings
    [Summary]

    ### Recommendation
    [Next steps]
```

---

## Best Practices

### DO:
- **Be specific** — vague instructions produce vague results
- **Use checklists** — ensure nothing is missed
- **Provide decision rules** — "If X, then Y"
- **Include output templates** — standardize what comes back
- **Mark where judgment is needed** — "Requires attorney judgment" is a valid instruction

### DON'T:
- **Assume the AI knows specialized terms** — define them
- **Try to cover everything** — focus on what the AI wouldn't know
- **Forget edge cases** — what about ambiguous situations?
- **Skip the output template** — structure is what makes skills useful

---

## Included Materials

### Example Skills (Class Action)
- `class-action-triage/` — Quick intake screening (GREEN/YELLOW/RED)
- `class-action-certification/` — Full Rule 23 analysis
- `case-valuation/` — Settlement and trial value

### Reference Skills
- `nda-triage/` — Simple triage example
- `legal-risk-assessment/` — Severity x likelihood matrix

---

## The Takeaway

AI tools are only as good as the expertise inside them. Right now, most AI for lawyers is generic. The lawyers who learn to encode their expertise into tools — to turn their frameworks, checklists, and judgment into skills — will have a significant advantage.

You don't need to code. You need to think clearly about what you know and write it down in a structured way. That's a skill you're already building in law school.

---

*The best skills come from real expertise applied to real problems.*
