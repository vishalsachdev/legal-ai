# Setup Checklist
## Pre-Flight for Guest Lecture

Complete this **before** lecture day. Items marked ★ are critical path.

---

## 1 Week Before

### Instructor Coordination ★

- [ ] **Brief the instructor on the co-pilot role**
  - They are NOT a passive observer — they have specific moments to contribute
  - Phase 3: React to demo output ("Is this reasonable? What would you add?")
  - Phase 4: Validate student answers, add common mistakes, push back on oversimplifications
  - Phase 5: Walk the room answering legal content questions
  - Phase 6: Evaluate student sections, assign the follow-up homework
  - Send them the **Instructor Co-Pilot Guide** section from LECTURE-OVERVIEW.md

- [ ] **Confirm the follow-up assignment** with instructor
  - Recommended: students refine their section, test with 3 scenarios, write 1-paragraph reflection
  - Instructor needs to own this — you're a guest, can't grade or enforce

- [ ] **Ask instructor about students' background**
  - Have they studied Rule 23 yet? (Needed for Phase 4 and 5)
  - Have they studied Rule 23(e) fairness hearings? (Needed for Phase 5 exercise)
  - What's their comfort with technology? (Determines Option A/B/C for exercise)
  - If they haven't covered Rule 23(e) yet, consider swapping the exercise topic to something they HAVE covered

- [ ] **Ask instructor to prepare 1-2 talking points**
  - "What do students usually get wrong about class definitions?"
  - "What's a common settlement fairness mistake?"

### Tech Decisions ★

- [ ] **Determine exercise delivery mode**

  | Mode | Requirements | Best When |
  |------|-------------|-----------|
  | **A: Full tech** | Students have laptops + Claude access | Small class, tech-comfortable |
  | **B: Paper/Docs** | Shared Google Doc link OR paper handouts | Large class, limited tech |
  | **C: Mixed** | 2-3 shared laptops + paper for rest | Medium class, want some live testing |

  **Recommendation**: Default to Mode C. Most students write on paper or a Google Doc. You and 2-3 volunteers use shared laptops to test at the end. This is the most resilient option.

- [ ] **If Mode A**: Determine Claude access method
  - claude.ai (free tier works for this exercise)
  - Claude Code CLI (requires install — may be too much setup friction)
  - API playground
  - **Easiest path**: claude.ai in a browser. Students paste their skill section into the system prompt or conversation.

---

## 2-3 Days Before

### Materials Preparation

- [ ] **Print or share exercise handout** (`exercises/student-exercise.md`)
  - Print: 1 per pair of students (round up)
  - Or: Share via course LMS / Google Drive link

- [ ] **Prepare the "before/after" demo**
  - Run the generic prompt WITHOUT a skill and save the output as a screenshot (backup if internet fails)
  - Run the same case WITH `class-action-triage` and save the output as a screenshot

- [ ] **Pre-load Claude sessions**
  - Session 1: `class-action-triage` skill loaded, ready for Phase 1/3 demo
  - Session 2: `class-action-certification` skill open in text editor, ready for Phase 4 live edit
  - Session 3: `case-valuation` skill loaded, ready for Phase 6 student testing

- [ ] **Test the full demo flow once**
  - Run the pharma case through triage → get output → edit certification skill → re-run → see updated output
  - Make sure the cycle works smoothly
  - Time yourself — the demo portions should take about 7-8 min total

### Logistics

- [ ] **Confirm room setup**
  - Projector or large screen (must be visible from back row)
  - Podium or table for your laptop
  - Whiteboard or second screen (nice to have for collecting student answers)

- [ ] **Confirm class size** (affects pair count and handout quantity)

- [ ] **Confirm session duration** (design assumes 90 min — adjust buffer if shorter)

---

## Day Of (Arrive 15 Min Early)

### Tech Setup ★

- [ ] **Laptop connected to projector**, resolution readable from back
- [ ] **Internet working** — test by loading claude.ai
- [ ] **Three tabs/windows ready**:
  1. Claude with `class-action-triage` loaded (Phase 1/3 demo)
  2. Text editor with `class-action-certification` SKILL.md open (Phase 4 live edit)
  3. Claude with `case-valuation` loaded (Phase 6 testing)
- [ ] **Font size large enough** — if projecting a text editor, use 18pt+ font
- [ ] **Backup screenshots saved** on desktop (in case internet dies)

### Room Setup

- [ ] **Handouts distributed** (on chairs or at front for pickup)
- [ ] **Timer visible** to you (phone on podium, or laptop clock)
  - Set alerts at 0:10, 0:20, 0:30, 0:40, 1:10

### Instructor Sync (5 min)

- [ ] **Quick reminder of the plan**:
  - "I'll tee you up at three specific moments: after the demo, during the collaborative build, and during the debrief"
  - "During the exercise, let's split — you take one side of the room, I'll take the other"
  - "Law questions go to you, skill-structure questions come to me"
- [ ] **Confirm they're okay with the opening frame**: "I'm not a lawyer, I need YOUR expertise"

---

## Contingency Plans

### Internet Fails
1. Use pre-saved demo screenshots for Phase 1/3
2. Phase 4 still works — build the skill section collaboratively, just can't test live
3. Phase 5 continues as Mode B (paper/docs)
4. Phase 6: instructor evaluates student sections for legal accuracy instead of AI testing
5. Promise to share tested results after class (via email or LMS)

### Claude is Down
Same as internet failure. The exercise itself doesn't require Claude — students are writing Markdown. The TESTING requires Claude, but writing is the learning objective.

### Students Haven't Covered Rule 23(e) Yet
Swap the exercise topic. Options:
- Add a "Discovery Management" section to the certification skill
- Add an "Expert Witness Evaluation" section
- Add a "Motion to Dismiss Risk Assessment" section
All follow the same GREEN/YELLOW/RED pattern. Update the student handout accordingly.

### Class is Much Smaller/Larger Than Expected
- **< 10 students**: Skip pairs, everyone works individually. More 1-on-1 coaching during exercise.
- **10-20 students**: Pairs as designed. Mode C works well.
- **20-40 students**: Pairs. Mode B (paper/docs). Collect 2-3 best sections for live testing in debrief.
- **40+ students**: Groups of 3-4 instead of pairs. Mode B only. Have instructor help collect and evaluate.

### You Run Out of Time
Priority order (cut from bottom):
1. ~~Buffer~~ (first to go)
2. ~~Extended debrief~~ (compress to 5 min)
3. ~~Second micro-discussion~~ (keep the first one)
4. Phase 4 and Phase 5 are non-negotiable — protect them

### A Student Challenges the Premise ("AI Will Replace Lawyers")
Redirect to the instructor. Then:
> "The lawyers who'll struggle are the ones who can't tell AI what good work looks like. What you're learning today — encoding expertise — is the skill that keeps you irreplaceable."

---

## Post-Lecture

- [ ] **Share materials** with instructor for distribution (or post to LMS)
- [ ] **Send the class-built skill** from Phase 4 to students (the one you built together — it's theirs)
- [ ] **Optional**: Offer to test 3-5 student submissions and share the AI output back
- [ ] **Optional**: Provide your email/contact for students who want to explore further
