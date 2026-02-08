# Guest Lecture: AI Agents for Legal Practice
## Building Domain-Specific Tools for Class Action Litigation

---

## Overview

**Audience**: Law students
**Delivery**: Zoom (remote)
**Instructor**: Course professor (law expert) — your co-pilot for the session
**Guest Lecturer**: AI/Claude expert (not a lawyer)
**Core Message**: AI is powerful but dumb without YOUR legal expertise. Skills are written in plain English — only you can build them.

### Learning Objectives

By the end, students will:
1. Understand that AI agents need domain expertise to be useful
2. Recognize the structure of effective legal AI skills
3. Experience building a skill collaboratively (and see their input change AI output)
4. Create their own skill section for class action certification analysis

---

## The Power Dynamic (READ THIS FIRST)

You are NOT the expert teaching students. You are the AI expert who NEEDS their legal expertise.

**Your opening frame**:
> "I know how AI works. I don't know law. I can build the tool, but only YOU know what goes inside it. Today we're going to prove that your legal knowledge is the scarce ingredient — the thing AI can't generate on its own."

**The instructor** is your co-pilot: the law expert who validates student contributions, adds nuance, and pushes back when the AI oversimplifies. Brief the instructor beforehand on this role (see SETUP-CHECKLIST.md).

---

## Revised Lecture Flow (90 minutes)

### Phase 1: The Problem (10 min)

**Point**: General AI is powerful but lacks specialized legal knowledge.

**Opening** (set the frame):
> "I know AI. I don't know law. Today I need YOUR expertise to build something useful."

AI doesn't have:
- Detailed procedural frameworks (Rule 23)
- Practice-specific checklists
- Firm playbooks
- Nuanced judgment from experience

**Analogy**: AI is like a brilliant law graduate on day one — smart but needs onboarding. Skills are the onboarding documents.

**Quick proof**: Show Claude answering a generic class action question (decent but shallow). Then show the SAME question with the `class-action-triage` skill loaded (structured, thorough, actionable). The difference is the skill — which a lawyer wrote in plain English.

### Phase 2: The Solution — Skills (10 min)

**Point**: Skills are structured cheat sheets for AI. No code required.

Show ONE skill anatomy — `nda-triage`:
- Header: name + when to trigger
- Body: checklists, decision rules, output template
- **Key insight**: "This is simpler than a legal memo. If you can write a memo, you can write a skill."

Show the THREE patterns (30 seconds each, don't belabor):
1. **Triage** (GREEN/YELLOW/RED) → `nda-triage`, `class-action-triage`
2. **Analysis** (deep evaluation) → `class-action-certification`
3. **Calculation** (formulas + worksheets) → `case-valuation`

**Transition**: "You've seen what skills look like. Now let's see one work."

### Phase 3: Live Demo (10 min)

**Point**: Show a skill in action. Fast, concrete, impressive.

1. Load `class-action-triage` skill
2. Give the sample case:
   > "A pharma company sold 2 million units of contaminated blood pressure medication across all 50 states. Some patients suffered liver damage, but severity varies by individual exposure."
3. Show the structured output — systematic framework, GREEN/YELLOW/RED per factor
4. Point out: "This structure, these factors, these decision rules — a lawyer wrote all of that. The AI just applied it consistently."

**Instructor moment**: Ask the instructor to react — "Is this analysis reasonable? What would you add?" This models the human-in-the-loop relationship.

### Phase 4: We Build Together (10 min) ★ KEY PHASE

**Point**: Students experience their expertise directly improving AI output.

**Setup**: Display the `class-action-certification` skill on screen. Point to the "Class Definition Recommendation" line in the output template — it says `[Proposed class definition]` but there's NO guidance on HOW to draft one.

> "This skill can analyze certification factors, but it can't draft a class definition. It doesn't know how. YOU do. Let's fix that together."

**Facilitation script**:

1. **Ask the class**: "What makes a good class definition? What elements does it need?"
   - Collect 3-4 answers (e.g., temporal bounds, geographic scope, injury type, objective criteria)
   - Write them into a new `## Class Definition Drafting` section in real-time

2. **Ask the instructor**: "What's the most common mistake in class definitions?"
   - Add their answer as a "Common Pitfalls" subsection

3. **Ask a student**: "Give me a RED FLAG — something that should NEVER be in a class definition."
   - Add it to a red flags checklist

4. **Run the pharma case again** with the new section added
   - Show the output now includes a drafted class definition
   - "YOUR knowledge just made this tool smarter. That took 5 minutes."

**The aha moment**: Students see their verbal expertise become a working tool component in real-time.

### Phase 5: You Build — Constrained Exercise (30 min)

**Point**: Students build their own skill section with clear scope and deliverable.

**THE TASK** (one task, clear deliverable):

> Add a **"Settlement Fairness Analysis"** section to the `case-valuation` skill. The section should help an AI evaluate whether a proposed class action settlement is fair to class members.
>
> Your section needs:
> 1. **3-5 factors** a court considers when approving settlements
> 2. **A checklist** of red flags that suggest an unfair settlement
> 3. **A GREEN/YELLOW/RED classification** for settlement fairness
>
> Use the template in your Student Guide. Work in pairs.

**Why this task**: It's constrained enough to start immediately, legal enough to require real knowledge, and produces a testable artifact. Students can reference Rule 23(e) and the fairness hearing framework they've studied.

**How it works (Zoom)**:
- Students work in **breakout rooms** (pairs), writing in a shared Google Doc per pair
- Share a Google Doc template link in chat before sending them to breakouts
- You and instructor **rotate through breakout rooms** during the exercise (2-3 min per room)
- Law questions go to the instructor; skill-structure questions go to you
- Students can also post questions in Zoom chat — instructor monitors chat while you rotate rooms

**Micro-discussions woven in** (do NOT save these for the end):

- **At 10 minutes** — Bring everyone back to main room: "Who's stuck on what factors to include? Who found an edge case?" (2-3 min discussion)
- **At 20 minutes** — Bring everyone back: "Who made a judgment call the AI couldn't make for them? What was it?" (2-3 min discussion)

**Instructor role during exercise**: Co-host on Zoom. Rotate through breakout rooms you're not in. Monitor chat for questions. When students ask "should I include X?" — that's the instructor's moment.

### Phase 6: Debrief + What Now (10 min)

**Point**: Consolidate learning. Give one concrete next step.

1. **Test 1-2 student sections live** (pick the best ones during the exercise)
   - Run the pharma case with their settlement fairness section added
   - Show the output. Ask the class: "Does this analysis hold up?"

2. **Reflection** (quick round):
   - "What surprised you about building this?"
   - "Where did you have to make a judgment call?"
   - "What would you build next?"

3. **The takeaway**:
   > "Every legal framework in your head — every checklist you'll develop in practice — can become a skill. The AI handles volume and consistency. You provide the judgment it can't generate. That's the division of labor."

4. **One concrete next step** (for the instructor to assign):
   - Take the skill section you built today → refine it → test with 3 different scenarios → submit with a 1-paragraph reflection on what the AI got right and wrong.

### Buffer (10 min)

**Purpose**: Q&A, setup overflow, or extend the exercise if it's going well.

If time allows:
- Show how skills compose — triage feeds into certification feeds into valuation
- Take a student's completed section and show it working live
- Open discussion: "What legal tasks would benefit most from this approach?"

---

## Timing Summary

| Phase | Time | What Happens |
|-------|------|-------------|
| **1. The Problem** | 10 min | Frame: "I need YOUR expertise" + before/after demo |
| **2. The Solution** | 10 min | One skill anatomy + three patterns (quick) |
| **3. Live Demo** | 10 min | Triage skill on pharma case |
| **4. We Build Together** | 10 min | Class adds class-definition section collaboratively |
| **5. You Build** | 30 min | Pairs build settlement fairness section (2 micro-discussions) |
| **6. Debrief** | 10 min | Test student work live + takeaway + next step |
| **Buffer** | 10 min | Q&A / overflow |
| **Total** | **90 min** | |

---

## Materials in This Package

### Facilitator Materials

| File | Purpose |
|------|---------|
| `FACILITATOR-RUNSHEET.md` | Minute-by-minute guide with talking points and cues |
| `SETUP-CHECKLIST.md` | Pre-flight: tech, room, instructor coordination |

### Exercise Materials

| File | Purpose |
|------|---------|
| `exercises/we-build-together.md` | Template for Phase 4 collaborative build |
| `exercises/student-exercise.md` | The constrained exercise with template and hints |

### Example Skills (Pre-Built)

| Skill | Purpose | Pattern |
|-------|---------|---------|
| `class-action-triage` | Quick intake screening | Triage (G/Y/R) |
| `class-action-certification` | Rule 23 analysis | Analysis |
| `case-valuation` | Settlement/trial value | Calculation |

### Reference Skills

| Skill | Purpose | Good Example Of |
|-------|---------|-----------------|
| `nda-triage` | NDA screening | Simple triage |
| `legal-risk-assessment` | Risk classification | Matrix framework |

### Student Guide

| File | Purpose |
|------|---------|
| `STUDENT-GUIDE.md` | Comprehensive reference with templates |

---

## Instructor Co-Pilot Guide

### Before the Lecture
- Read SETUP-CHECKLIST.md
- Review the `class-action-certification` skill (you'll validate student contributions during Phase 4)
- Prepare 1-2 "what students usually get wrong" points about class definitions and settlement fairness

### During the Lecture (Zoom)

| Phase | Your Role |
|-------|-----------|
| **Phase 1** | Camera on, react visibly. You're a participant today (builds solidarity). |
| **Phase 3** | Unmute and react to demo output: "That's reasonable, but I'd add..." |
| **Phase 4** | Validate student answers in real-time. Add nuance. Push back on oversimplifications. |
| **Phase 5** | Rotate through breakout rooms (opposite set from guest lecturer). Monitor Zoom chat for questions. |
| **Phase 6** | Evaluate student sections for legal accuracy. Assign the follow-up. |

**Zoom logistics**: You must be a **co-host** so you can create/manage breakout rooms and rotate freely.

### After the Lecture
- Assign the follow-up exercise (refine → test → reflect)
- Optionally: collect the best student sections into a "class-built skill" and share it back

---

## Key Talking Points

### Why Skills Matter
- **Consistency**: Same framework every time
- **Completeness**: Checklists ensure nothing missed
- **Efficiency**: Foundational analysis automated
- **Scalability**: One expert's knowledge serves many matters
- **Training**: Skills encode and transmit expertise

### Human-AI Division of Labor

| AI Does Well | Humans Do Better |
|--------------|------------------|
| Applying frameworks | Defining what matters |
| Checking checklists | Judgment on edge cases |
| Consistent output | Strategic decisions |
| Processing volume | Client context |
| Documenting | Relationships |

### Limitations (address honestly)
- Skills encode existing knowledge — don't create new arguments
- May miss nuances experienced practitioners catch
- Need updating as law evolves
- Professional responsibility still applies
- AI hallucination is real — always verify citations

---

## Discussion Prompts (Use During Exercise, Not After)

### At 10-Minute Mark (During Exercise)
- "Who's stuck? What factor are you debating?"
- "Did anyone find something the AI would get wrong without your guidance?"

### At 20-Minute Mark (During Exercise)
- "Who made a judgment call? What was it?"
- "What's the hardest thing to express as a checklist?"

### During Debrief
- "What legal tasks from your other courses would benefit from this?"
- "What's dangerous about over-relying on AI for this kind of analysis?"
- "What expertise would you encode before leaving a job?"

---

## Homework Options (For Instructor to Assign)

### Primary (Recommended)
Take the settlement fairness section you built today:
1. Refine based on class discussion
2. Test with 3 different scenarios (vary the facts)
3. Write 1 paragraph: What did the AI get right? What did it miss?
4. Submit the skill section + reflection

### Alternative: Build a New Skill
Create a complete skill for a different legal domain:
- Discovery management triage
- Expert witness evaluation
- Motion to dismiss screening
- Contract risk assessment
Must include: header, framework, checklist, classification, output template, one worked example.

### Alternative: Critical Analysis
2-3 page analysis:
- How AI skills might change class action practice
- What can and can't be encoded
- Ethical considerations for AI-assisted legal analysis

---

## File Structure

```
legal-ai/
├── LECTURE-OVERVIEW.md          ← This file
├── STUDENT-GUIDE.md             ← Student reference
├── FACILITATOR-RUNSHEET.md      ← Minute-by-minute guide
├── SETUP-CHECKLIST.md           ← Pre-flight checklist
│
├── exercises/
│   ├── we-build-together.md     ← Phase 4 collaborative template
│   └── student-exercise.md      ← Phase 5 constrained exercise
│
├── example-skills/
│   ├── class-action-certification/
│   │   └── SKILL.md
│   ├── case-valuation/
│   │   └── SKILL.md
│   └── class-action-triage/
│       └── SKILL.md
│
└── reference-skills/
    ├── nda-triage/
    │   └── SKILL.md
    └── legal-risk-assessment/
        └── SKILL.md
```

---

*The goal: students leave knowing that AI tools are only as good as the expertise inside them — and THEY are the ones with the expertise.*
