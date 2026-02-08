# Facilitator Runsheet
## Minute-by-Minute Guide for Guest Lecturer

Print this. Keep it on the podium. It's your safety net.

---

## Pre-Session (Join 15 min early)

### Hybrid Setup — You're Remote, Class is In-Person
The projector shows your Zoom (your face + screen share). Room has mic + camera so you can see/hear students.

### Classroom (Instructor handles this)
- [ ] Projector showing Zoom — large enough to read your shared screen from back row
- [ ] Room mic — so you can hear students, not just the instructor
- [ ] Camera showing the class — even a laptop webcam at the podium works
- [ ] Google Doc exercise link ready to share with students (on board, projector, or LMS)

### Your Desktop (at Home/Office)
- [ ] Claude Code open, `class-action-triage` skill loaded and ready
- [ ] Second browser tab: empty text editor (for Phase 4 live build)
- [ ] Third tab: the `class-action-certification` SKILL.md displayed (for Phase 4 reference)
- [ ] Shared Google Doc with exercise template — link sent to instructor
- [ ] **Share screen on the text editor / Claude output** — font 18pt+ so it reads on the projected screen
- [ ] **Private text channel with instructor** open (iMessage/Slack/Zoom DM) for coordination
- [ ] Quick sync with instructor: "You're my law expert AND my body in the room. During the exercise, you walk the room — I'll watch the Google Docs from here."
- [ ] Test internet — you need stable video + screen share for 90 min

---

## PHASE 1: The Problem (0:00 - 0:10)

### 0:00 — Opening Frame (2 min)

**Say this** (or your version):
> "Thanks for having me. Quick confession: I'm not a lawyer. I'm an AI engineer. I know how these systems work under the hood. But I don't know Rule 23. I don't know what makes a class definition hold up in court. YOU do.
>
> So today we're going to do something different. I'm going to show you how to take what's in YOUR heads and turn it into a tool that makes AI actually useful for legal work. No coding. Just plain English."

**Energy**: Confident but genuinely curious. You're asking for their help, not lecturing at them.

### 0:02 — The Gap (3 min)

**Say**:
> "Right now, if you ask Claude or ChatGPT a class action question, you get... this."

**DO**: Run a generic prompt live:
> "Should I pursue a class action for a case involving contaminated medication?"

Show the output. It'll be generic, hedge-y, no framework.

**Say**:
> "It's not wrong. But it's not useful. It's what a first-year associate would say on day one — smart, but no playbook. Now watch what happens when we give it a playbook."

### 0:05 — The Fix (5 min)

**DO**: Load `class-action-triage` skill. Run the SAME case:
> "A pharma company sold 2 million units of contaminated blood pressure medication across all 50 states. Some patients suffered liver damage, but severity varies by individual exposure."

Show the structured output — 5-factor assessment, GREEN/YELLOW/RED ratings, decision tree, next steps.

**Say**:
> "Same AI. Same question. Totally different output. The difference? Someone wrote a skill — in Markdown, which is basically formatted text — that told the AI HOW to think about class actions. That's what we're building today."

**Transition**:
> "Let me show you what that skill actually looks like. It's simpler than you think."

---

## PHASE 2: The Solution — Skills (0:10 - 0:20)

### 0:10 — Anatomy of a Skill (5 min)

**DO**: Show `nda-triage` SKILL.md on screen.

**Say**:
> "Every skill is a text file with two parts."

Point to the header:
> "Part one: the header. It tells the AI the skill's name and when to use it. 'Screen incoming NDAs. Use when a new NDA comes in.' That's it."

Point to the body:
> "Part two: the expertise. Checklists. Decision rules. Classification criteria. Output templates. Everything a senior attorney would want a junior to know."

**Key line** (pause for this):
> "This is simpler than a legal memo. If you can write a memo, you can write a skill."

### 0:15 — Three Patterns (5 min, fast)

**Say**:
> "Skills follow patterns. Three main ones."

Show each briefly (30-60 sec each, just the concept):

1. **Triage**: "Quick decision. GREEN, YELLOW, RED. Like the NDA screener." (Show `nda-triage` classification section)
2. **Analysis**: "Deep evaluation. Every factor, every checklist." (Show `class-action-certification` Rule 23 framework — just the headings)
3. **Calculation**: "Numbers and formulas." (Show `case-valuation` damages formula — just the top section)

**Say**:
> "You don't need to memorize these. The point is: there's a pattern for almost any legal task you do repeatedly."

**Transition**:
> "You've seen the anatomy. Now let's see one work live — and then we're going to build one together."

---

## PHASE 3: Live Demo (0:20 - 0:30)

### 0:20 — Triage in Action (7 min)

**DO**: Run the pharma case through `class-action-triage` (if you didn't already in Phase 1, or run a different case):

Alternative case:
> "A national fast-food chain has been charging customers a hidden 3% 'service fee' on all mobile app orders for the past two years. Over 5 million orders placed. Fee was buried in the terms of service but not disclosed at checkout."

Show the output. Walk through it:
> "See how it hits every factor? Scale: 5 million orders, GREEN. Uniformity: same fee to everyone, GREEN. It's applying a framework a lawyer wrote. Consistently. Every time."

### 0:27 — Instructor React (3 min)

**Tee up the instructor**:
> "[Instructor name], you've seen the output. Is this analysis reasonable? What would you add?"

Let the instructor react for 1-2 minutes. They might say:
- "It missed the arbitration clause issue"
- "The economics look right but you'd want to check state consumer protection variations"

**Say**:
> "And THAT's the point. [Instructor] just identified something the skill doesn't cover. That's a gap only a lawyer would catch. If we add it to the skill, every future analysis gets better. That's what we're about to do."

**Transition**:
> "Let's build something together. Right now."

---

## PHASE 4: We Build Together (0:30 - 0:40) ★ KEY PHASE

### 0:30 — Setup (1 min)

**DO**: Open the `class-action-certification` SKILL.md in a text editor on screen. Scroll to the output template at the bottom. Point to:
```
### CLASS DEFINITION RECOMMENDATION
[Proposed class definition]
```

**Say**:
> "This skill analyzes all of Rule 23 — numerosity, commonality, typicality, adequacy. But look at this line. When it gets to 'propose a class definition,' there's nothing. No guidance. No checklist. The AI will just wing it. Let's fix that."

### 0:31 — Elicit Elements (4 min)

**Say**:
> "What makes a good class definition? What elements does it need? Call them out — [Instructor] will make sure I hear you."

**Collect answers from the room** (type them on screen as students call them out). If the room mic is weak, the instructor repeats answers for you:

Expected answers (if they stall, prompt with "What boundaries does a class need?"):
- Temporal bounds (when did the harm occur?)
- Geographic scope (where?)
- Who's included (purchasers? Users? All affected?)
- Objective criteria (identifiable from records, not subjective)
- Injury/harm type
- Relationship to defendant's conduct

**Type into the skill as they answer** — they should SEE their words becoming part of the tool:

```markdown
## Class Definition Drafting

### Required Elements
- [ ] **Temporal scope**: Define start and end dates of class period
- [ ] **Geographic scope**: Specify jurisdictions
- [ ] **Class membership criteria**: Objective, verifiable from records
- [ ] **Injury nexus**: Connect to defendant's specific conduct
- [ ] **Exclusions**: Carve out parties, related persons, judges
```

### 0:35 — Instructor Nuance (2 min)

**Tee up**:
> "[Instructor], what's the most common mistake you see in class definitions?"

Let them answer. Type it in:

```markdown
### Common Pitfalls
- Defining class by injury outcome (creates merits question at certification)
- Too broad: capturing uninjured persons
- Too narrow: excluding legitimate members
- [Whatever the instructor says]
```

### 0:37 — Student Red Flag (1 min)

**Say**:
> "Give me one RED FLAG. Something that should never be in a class definition."

Pick a student. Type their answer.

```markdown
### Red Flags
- [ ] Class defined by subjective criteria ("people who felt misled")
- [ ] Class requires individual proof of reliance to determine membership
- [ ] [Student's answer]
```

### 0:38 — The Payoff (2 min)

**DO**: Save the updated skill. Run the pharma case again.

**Say**:
> "Same case. Same AI. But now..."

Show the output — it now includes a drafted class definition with temporal bounds, geographic scope, objective criteria.

**Say** (this is the money line):
> "YOUR knowledge just made this tool smarter. That took eight minutes. And every case this skill touches from now on gets that class definition guidance. That's the power of encoding expertise."

**Pause.** Let it land. Then:

> "Now you're going to do this on your own."

---

## PHASE 5: You Build — Constrained Exercise (0:40 - 1:10)

### 0:40 — Task Introduction (3 min)

**Say** (to the instructor):
> "[Instructor], can you share the exercise link with the class?"

**Instructor** puts the Google Doc link on the board/projector/LMS.

**Say**:
> "Your turn. [Instructor] is sharing a link to your exercise template. You're going to add a section to the case-valuation skill. The section: **Settlement Fairness Analysis**."
>
> "When a class action settles, a court has to approve it. There are specific factors courts look at. Your job: encode those factors into a skill section that an AI can use."
>
> "You need three things: (1) the factors courts consider, (2) a red-flag checklist, and (3) GREEN/YELLOW/RED classification. Work in pairs. You have 25 minutes."

**Say**:
> "If you're stuck, look at how the triage skill does GREEN/YELLOW/RED. Use the template in the doc. [Instructor] is walking the room — law questions go to them. If you need me specifically, wave at the camera or drop a question in your Google Doc and I'll see it."

### 0:43 — Students Work In-Person, You Monitor Remotely (7 min)

**Instructor**: Walk the room. Coach pairs face-to-face. This is where being in-person matters most.

**You**: Open each pair's Google Doc in browser tabs. Watch them write in real-time. Drop quick comments or suggestions in the margins ("Good factor — what would make it YELLOW vs RED?"). Flag strong work to instructor via DM.

**Look for**: Pairs making interesting judgment calls. Note which docs you'll pull up for the debrief demo.

### 0:50 — Micro-Discussion #1 (3 min)

**Instructor** gets the room's attention: "Pens down for two minutes."

**Say** (from screen):
> "Quick check-in. Who's stuck on what factors to include?"

**Instructor** calls on 2-3 students. If you can't hear clearly, instructor repeats the answer.

> "Did anyone find an edge case — something where it's not clear if a settlement is fair or not?"

Take 1-2 answers. Say:
> "That ambiguity? That's exactly what a skill needs to capture. Add it as a YELLOW condition."

**Instructor**: "Back to work."

### 0:53 — Students Continue, You Monitor Docs (7 min)

**Instructor** continues walking the room. **You** continue monitoring Google Docs.

**DM the instructor**: "Pair 3 has great factors but no red flags yet" or "Pair 7's work is strong — let's use theirs in the debrief."

### 1:00 — Micro-Discussion #2 (3 min)

**Instructor** pauses the room again.

**Say**:
> "Second check-in. Who made a judgment call the AI couldn't make for them? What was it?"

**Instructor** calls on 2-3 students.

> "What's the hardest thing to turn into a checklist?"

Take 1-2 answers. This usually surfaces great insights about the limits of codification.

> "That tension — between what can be checked off and what requires judgment — that's the human-AI boundary. Capture it. Add a note in your skill that says 'Requires attorney judgment.'"

**Instructor**: "Last five minutes — wrap up your sections."

### 1:03 — Final Writing (5 min)

**You**: Finalize which 1-2 Google Docs you'll pull up for the debrief. Copy the best sections into your Claude session so you're ready to test immediately.

### 1:08 — Pencils Down (2 min buffer)

Collect or note which pairs you'll demo. Transition to debrief.

---

## PHASE 6: Debrief + What Now (1:10 - 1:20)

### 1:10 — Live Test (5 min)

**DO**: Take 1-2 student sections. Type or paste them into the case-valuation skill (or approximate them — speed matters more than perfection here).

Run a settlement scenario:
> "The pharma company offers a $50 million settlement for the 2 million contaminated medication units. Average per-person payout: $25. Attorneys' fees: 33%. A claims process requires proof of purchase."

Show the output using the student's fairness criteria.

**Ask the class**: "Does this analysis hold up? What would you change?"

**Ask the instructor**: "Would this pass muster in a fairness hearing?"

### 1:15 — Reflection + Takeaway (5 min)

**Quick round** (point to 3-4 students):
> "What surprised you?"
> "Where did you make a judgment call?"

**The takeaway** (say this or your version):
> "Every legal framework in your head — every checklist you'll develop in practice, every playbook your firm has — can become a skill. The AI handles volume and consistency. YOU provide the judgment it can't generate. That's the division of labor. And the lawyers who figure this out first will have a real advantage."

**Hand to instructor** for the assignment:
> "[Instructor], over to you for the follow-up."

Instructor assigns: Refine your section → test with 3 scenarios → write 1 paragraph on what AI got right vs. wrong → submit.

---

## BUFFER (1:20 - 1:30)

Use for:
- **Q&A** (most likely)
- **Extended demo**: Show skills composing — triage → certification → valuation
- **Career framing**: "What legal tasks would benefit most from this approach?"
- **Setup help**: If anyone wants to try Claude Code at home

**If someone asks "Will AI replace lawyers?"**:
> "No. But lawyers who know how to work with AI will replace lawyers who don't. What you built today — encoding legal expertise into tools — that's a skill most practicing lawyers don't have yet."

---

## Emergency Procedures

### If your Zoom drops or internet fails
- **Instructor takes over** — they have the materials, they know the flow
- Instructor can run Phase 5 (exercise) entirely in-person without you
- You rejoin when connection recovers; instructor fills you in via DM
- If you can't rejoin, instructor runs the debrief: picks best student sections and evaluates them for legal accuracy (skip the live AI test — promise to share results later)
- **This is why the co-pilot model matters** — the session doesn't die if one person drops

### If Claude is down (but your Zoom is fine)
- Walk through the `class-action-triage` skill output using a pre-saved screenshot (share screen)
- Students still write their skill sections in Google Docs — the exercise doesn't require Claude
- Have instructor evaluate student sections for legal accuracy instead of AI testing
- Promise to test and share results after class

### If the room mic is bad and you can't hear students
- **Instructor becomes your relay**: repeats student answers before you type them
- This is a bit slower but actually works — it forces the instructor to validate each answer
- For the exercise: rely entirely on Google Docs for monitoring. Drop comments in docs instead of verbal feedback.

### If students are stuck during the exercise
- Ask instructor via DM to nudge specific pairs ("Pair 4 has a blank doc — can you check on them?")
- Drop a hint as a comment in their Google Doc: "Start here — what's the FIRST thing a court looks at in a fairness hearing?"
- Instructor can pair a stuck duo with one that's done

### If the instructor pushback goes too far in Phase 3/4
- That's actually good — it models real expert skepticism
- Channel it: "That's exactly the kind of nuance we need to encode. How would you write that as a checklist item?"

### If you run long on Phases 1-3
- Steal from the buffer, not from Phase 4 or 5
- Phase 4 (We Build Together) is non-negotiable — it's the design's core
- Phase 5 can compress to 20 min if needed (skip one micro-discussion)

### Hybrid-specific issues
- **Students talking to each other, not to the screen**: That's fine during the exercise. For Phase 4, the instructor directs: "Tell [your name] what you think — they're typing it live."
- **Low energy directed at the screen**: Instructor is your energy proxy. If the room is flat, have the instructor call on specific students by name.
- **Audio delay/echo**: Ask instructor to mute the room laptop mic when THEY are speaking near it, unmute when students are speaking. Or use a directional mic pointed at the class.

---

## Timing Checkpoints

| Clock | You Should Be At | If Behind |
|-------|-------------------|-----------|
| 0:10 | Starting Phase 2 | Cut one AI-without-skill example |
| 0:20 | Starting Phase 3 | Show 2 patterns instead of 3 |
| 0:30 | Starting Phase 4 | This is the hard boundary — Phase 4 STARTS here |
| 0:40 | Starting Phase 5 | Don't compress — steal from buffer |
| 1:10 | Starting Phase 6 | Skip one student demo if needed |
| 1:20 | Done or in buffer | You're on track |
