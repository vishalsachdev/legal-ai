# Guest Lecture: AI Agents for Legal Practice
## Building Domain-Specific Tools for Class Action Litigation

---

## Overview

**Audience**: 60 law students (in-person classroom)
**Delivery**: Hybrid — guest lecturer remote via Zoom, projected on classroom screen. Instructor and students are in-person.
**Instructor**: Course professor (law expert) — your co-pilot AND your body in the room
**Guest Lecturer**: AI/Claude expert (not a lawyer) — remote via Zoom
**Core Message**: AI is powerful but dumb without YOUR legal expertise. Skills are written in plain English — only you can build them.
**Case**: *Valenzuela v. Lakefront Mobility, Inc.* — students are currently drafting class action complaints for this AI hiring discrimination case.

### Learning Objectives

By the end, students will:
1. Understand that AI agents need domain expertise to be useful
2. Recognize the structure of effective legal AI skills
3. Experience building a skill collaboratively (and see their input change AI output)
4. Create their own Rule 23(a) allegations guidance for the Valenzuela case — directly useful for their current assignment

---

## The Power Dynamic (READ THIS FIRST)

You are NOT the expert teaching students. You are the AI expert who NEEDS their legal expertise.

**Your opening frame**:
> "I know how AI works. I don't know law. I can build the tool, but only YOU know what goes inside it. Today we're going to prove that your legal knowledge is the scarce ingredient — the thing AI can't generate on its own."

**The hybrid setup reinforces this**: You're the remote tech person on the screen. The instructor and students are the law experts in the room. The physical separation makes the division visceral — you're literally the AI side, they're literally the human side.

**The instructor** is your co-pilot AND your body in the room: the law expert who validates student contributions, facilitates in-room discussion, walks between groups during the exercise, and relays energy between you and the class. Brief the instructor beforehand on this expanded role (see SETUP-CHECKLIST.md).

**The meta-irony**: The Valenzuela case is about AI bias in hiring (TalentSift IQ). Students are using AI (Claude + skills) to draft the complaint. Acknowledge this tension once:
> "You're using AI to build a tool to sue a company for using AI badly. That's the point — AI is just a tool. The question is whether the humans using it apply judgment. TalentSift didn't. You are."

---

## Revised Lecture Flow (60 minutes)

### Phase 1+2: The Problem + Skills (8 min)

**Point**: General AI is powerful but lacks specialized legal knowledge. Skills fix that.

**Opening** (set the frame):
> "I know AI. I don't know law. Today I need YOUR expertise to build something useful."

**Quick proof**: Show Claude answering a generic class action question about the Valenzuela facts (decent but shallow). Then show the SAME question with the `class-action-triage` skill loaded (structured, thorough, actionable). The difference is the skill — which a lawyer wrote in plain English.

**Skill anatomy** (2 min, fast): Show ONE skill — `nda-triage`:
- Header: name + when to trigger
- Body: checklists, decision rules, output template
- **Key insight**: "This is simpler than a legal memo. If you can write a memo, you can write a skill."

**Three patterns** (30 seconds each):
1. **Triage** (GREEN/YELLOW/RED) → `nda-triage`, `class-action-triage`
2. **Analysis** (deep evaluation) → `class-action-certification`
3. **Calculation** (formulas + worksheets) → `case-valuation`

**Transition**: "You've seen what skills look like. Now let's see one work."

### Phase 3: Live Demo (7 min)

**Point**: Show a skill in action with the case students are working on.

1. Load `class-action-triage` skill
2. Run the Valenzuela case facts through it:
   > "Marina Valenzuela, 55, applied for VP of Business Transformation at Lakefront Mobility. LMI uses an AI screening tool called TalentSift IQ that auto-rejects candidates scoring below 70. Marina was rejected within 24 hours. Data shows auto-rejection rates of 78% for women over 40 vs. 49% for men under 40. 31,500 applicants screened in Q1 2025 alone."
3. Show the structured output — systematic framework, GREEN/YELLOW/RED per factor
4. Point out: "This structure, these factors, these decision rules — a lawyer wrote all of that. The AI just applied it consistently."

**Instructor moment**: Ask the instructor to react — "Is this analysis reasonable? What would you add?" This models the human-in-the-loop relationship.

### Phase 4: We Build Together — Valenzuela Class Definition (10 min) ★ KEY PHASE

**Point**: Students experience their expertise directly improving AI output, using the case they're already working on.

**Setup**: Display the `class-action-certification` skill on screen. Point to the "Class Definition Recommendation" line — it says `[Proposed class definition]` but there's NO guidance on HOW to draft one.

> "This skill can analyze certification factors, but it can't draft a class definition. It doesn't know how. YOU do — you're literally drafting one for your assignment right now. Let's fix this skill together."

**Facilitation script**:

1. **"Who's in the Valenzuela class?"**
   - All applicants? Only those auto-rejected? Only women over 40?
   - Collect answers — type them on screen in real-time

2. **"What's the temporal scope?"**
   - Since TalentSift was implemented in late 2024? Since Q1 2025 (when they have data)?
   - When does it end?

3. **"Do you need subclasses?"**
   - One for age discrimination, one for sex discrimination?
   - Or one unified class with both claims?

4. **Ask the instructor**: "Would this definition survive a motion to dismiss?"
   - Add their answer as a refinement

5. **Run the Valenzuela facts again** with the new class definition section added
   - Show the output now includes a drafted class definition
   - "YOUR knowledge just made this tool smarter. That took 10 minutes."

**The aha moment**: Students see their verbal expertise become a working tool component — for the exact case they're writing about.

### Phase 5: You Build — 4-Zone Rule 23(a) Exercise (20 min)

**Point**: Each zone tackles ONE Rule 23(a) prerequisite. Groups of 3 produce allegations guidance the AI can use.

**Room layout**: Split into 4 zones (~15 students each, 5 groups of 3):

| Zone | Prerequisite | Their Task |
|------|-------------|------------|
| **Zone 1** (left) | Numerosity | What facts to allege, what makes numerosity strong/weak for Valenzuela |
| **Zone 2** (center-left) | Commonality | Common questions of law/fact. Post-*Wal-Mart v. Dukes* analysis |
| **Zone 3** (center-right) | Typicality | Is Marina typical? What defenses could undercut this? |
| **Zone 4** (right) | Adequacy | Representative and counsel adequacy for this case |

Each group produces:
1. **Allegations guidance**: What specific facts should the AI allege for this prerequisite?
2. **Strength/weakness checklist**: GREEN/YELLOW/RED indicators
3. **Valenzuela-specific analysis**: How does this case score?

**How it works**:
- Students work **in-person in groups of 3** at their desks, writing in a shared Google Doc (one section per zone, ~5 group slots per section)
- Instructor assigns zones by seating location (left side = Zone 1, etc.)
- **Instructor walks the room** answering law questions and coaching groups
- **You monitor the Google Doc remotely** — see all groups' progress in real-time
- If a group needs you specifically, you comment directly in their Google Doc section

**Micro-discussion at 10 minutes** — Instructor pauses the room:
> "Quick check: who's finding their prerequisite easy to allege? Who's finding it hard?"

Take 2-3 answers. This surfaces interesting differences between the four prerequisites.

**Role split during exercise**:
| Who | Does What |
|-----|-----------|
| **Instructor (in room)** | Walk between groups, answer law questions, coach face-to-face, facilitate micro-discussion, identify best submissions per zone |
| **You (on screen)** | Monitor all Google Doc sections, drop comments/suggestions, flag great work to instructor via DM, prepare for assembly debrief |

### Phase 6: Assembly Debrief (8 min)

**Point**: Assemble the four zone outputs into one complete Rule 23(a) skill and test it live.

1. **Pick the best submission from each zone** (identified during exercise via Google Doc monitoring)
2. **Paste all 4 into the certification skill** — one section per prerequisite
3. **Run the Valenzuela case**: "Draft the Rule 23(a) class action allegations for Valenzuela v. LMI"
4. **Show the structured output** — each prerequisite addressed with the class's own framework

**The money line**:
> "The class just built this. 60 people, 20 minutes, and the AI now has a Rule 23(a) playbook for your case. One section from each zone — numerosity, commonality, typicality, adequacy. That's the power of encoding expertise."

**Quick reflection** (point to 2-3 students):
> "What surprised you?"
> "Where did your group make a judgment call?"

**The takeaway**:
> "Every legal framework in your head — every checklist you'll develop in practice — can become a skill. The AI handles volume and consistency. YOU provide the judgment it can't generate. That's the division of labor."

### Buffer (7 min)

**Purpose**: Q&A, overflow, or extend the debrief if it's going well.

If time allows:
- Show how skills compose — triage feeds into certification feeds into valuation
- Open discussion: "What would you build next for your assignment?"
- Acknowledge the meta-irony: using AI to sue over AI

**If someone asks "Will AI replace lawyers?"**:
> "No. But lawyers who know how to work with AI will replace lawyers who don't. What you built today — encoding legal expertise into tools — that's a skill most practicing lawyers don't have yet."

---

## Timing Summary

| Phase | Time | What Happens |
|-------|------|-------------|
| **1+2. Problem + Skills** | 8 min | Combined. Before/after demo with Valenzuela. Quick skill anatomy. |
| **3. Live Demo** | 7 min | Triage skill on Valenzuela case. Instructor reacts. |
| **4. We Build Together** | 10 min | Class drafts Valenzuela class definition collaboratively. |
| **5. You Build (4 zones)** | 20 min | Groups of 3, each zone tackles one Rule 23(a) prerequisite. 1 micro-discussion at 10 min. |
| **6. Assembly Debrief** | 8 min | Pick best section from each zone. Assemble into complete skill. Test live. |
| **Buffer** | 7 min | Q&A / overflow |
| **Total** | **60 min** | |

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
| `exercises/we-build-together.md` | Template for Phase 4 collaborative build (Valenzuela class definition) |
| `exercises/student-exercise.md` | The 4-zone Rule 23(a) exercise with templates and hints |
| `exercises/valenzuela-v-lmi-fact-pattern.md` | Case fact pattern (students already have this for their assignment) |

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
- Review the Valenzuela fact pattern — students are already working on this case
- Prepare 1-2 "what students usually get wrong" points about class definitions and Rule 23(a)

### During the Lecture (Hybrid — You're in the Room)

The instructor's role is bigger in this setup. You're the in-room presence while the guest lecturer is on screen.

| Phase | Instructor Role (in room) | Guest Lecturer Role (on screen) |
|-------|---------------------------|--------------------------------|
| **Phase 1+2** | Sit with students. React naturally. | Presents from Zoom, shares screen. |
| **Phase 3** | Stand up and react to demo: "That's reasonable, but I'd add..." | Runs the Valenzuela demo, shares output. |
| **Phase 4** | Facilitate calling on students. Repeat answers if room mic is weak. Add your expertise. Validate the class definition. | Types student answers into the skill live. Runs the test. |
| **Phase 5** | **Assign zones by seating.** Walk the room coaching groups. Pick best submission per zone. | Monitor Google Doc remotely. Drop comments. Flag great work via DM. Prep for debrief. |
| **Phase 6** | Call on students. Evaluate assembled skill for legal accuracy. | Assemble the 4 sections. Test live. React to output. |

**Key logistics**:
- Room needs a **decent microphone** (omnidirectional or ceiling mic) so the guest lecturer can hear students, not just you
- Room needs a **camera** pointing at the class (even a laptop webcam at the podium works)
- **Projector/screen** shows the Zoom call — guest lecturer's face + their screen share
- You and the guest lecturer should have a **private text channel** (iMessage, Slack, or Zoom DM) for coordination during the session
- **Zone assignment**: Divide the room into 4 zones by seating (left, center-left, center-right, right). Each zone gets one Rule 23(a) prerequisite.

### After the Lecture
- Students can use the assembled Rule 23(a) skill to help with their Valenzuela complaint assignment
- Optionally: collect the best student sections into a "class-built skill" and share it back
- The exercise output is directly useful for their current drafting work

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

## Discussion Prompts

### At 10-Minute Mark (During Exercise)
- "Which prerequisite feels easiest to allege for Valenzuela? Which is hardest?"
- "Did anyone find something the AI would get wrong without your guidance?"

### During Debrief
- "What legal tasks from your other courses would benefit from this?"
- "What's dangerous about over-relying on AI for this kind of analysis?"
- "How does this change how you think about your Valenzuela complaint?"

---

## Homework Options (For Instructor to Assign)

### Primary (Recommended)
Use the class-built Rule 23(a) skill to assist with your Valenzuela complaint:
1. Run your draft class allegations through the assembled skill
2. Refine based on what the AI catches vs. misses
3. Write 1 paragraph: What did the AI get right? What did it miss?
4. Submit the complaint draft + reflection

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
- The irony of using AI to litigate AI bias claims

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
│   ├── we-build-together.md     ← Phase 4 collaborative template (Valenzuela class definition)
│   ├── student-exercise.md      ← Phase 5: 4-zone Rule 23(a) exercise
│   └── valenzuela-v-lmi-fact-pattern.md  ← Case fact pattern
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
