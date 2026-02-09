# Facilitator Runsheet
## Minute-by-Minute Guide for Guest Lecturer

Print this. Keep it next to you. It's your safety net.

---

## Pre-Session (Join 15 min early)

### Hybrid Setup — You're Remote, Class is In-Person
The projector shows your Zoom (your face + screen share). Room has mic + camera so you can see/hear students.

### Classroom (Instructor handles this)
- [ ] Projector showing Zoom — large enough to read your shared screen from back row
- [ ] Room mic — so you can hear students, not just the instructor
- [ ] Camera showing the class — even a laptop webcam at the podium works
- [ ] Google Doc exercise link ready to share with students (on board, projector, or LMS)
- [ ] Room divided into **4 zones** by seating (left, center-left, center-right, right) — instructor will assign during Phase 5

### Your Desktop (at Home/Office)
- [ ] Claude Code open, `class-action-triage` skill loaded and ready
- [ ] Second browser tab: empty text editor (for Phase 4 live build)
- [ ] Third tab: the `class-action-certification` SKILL.md displayed (for Phase 4 reference)
- [ ] Shared Google Doc with exercise template — link sent to instructor
- [ ] **Share screen on the text editor / Claude output** — font 18pt+ so it reads on the projected screen
- [ ] **Private text channel with instructor** open (iMessage/Slack/Zoom DM) for coordination
- [ ] Quick sync with instructor: "You're my law expert AND my body in the room. During the exercise, you walk the room — I'll watch the Google Docs from here."
- [ ] Test internet — you need stable video + screen share for 60 min
- [ ] **Valenzuela fact pattern** open for quick reference (you'll use these facts throughout)

---

## PHASE 1+2: The Problem + Skills (0:00 - 0:08)

### 0:00 — Opening Frame (2 min)

**Say this** (or your version):
> "Thanks for having me. Quick confession: I'm not a lawyer. I'm an AI engineer. I know how these systems work under the hood. But I don't know Rule 23. I don't know what makes a class definition hold up in court. YOU do.
>
> So today we're going to do something different. I'm going to show you how to take what's in YOUR heads and turn it into a tool that makes AI actually useful for legal work. No coding. Just plain English.
>
> And we're going to use a case you already know — Valenzuela v. Lakefront Mobility."

**Energy**: Confident but genuinely curious. You're asking for their help, not lecturing at them.

### 0:02 — Before/After Demo (3 min)

**Say**:
> "Right now, if you ask Claude about your Valenzuela case, you get... this."

**DO**: Run a generic prompt live:
> "Should Marina Valenzuela pursue a class action against Lakefront Mobility for AI-based hiring discrimination?"

Show the output. It'll be generic, hedge-y, no framework.

**Say**:
> "It's not wrong. But it's not useful. Now watch what happens when we give it a playbook."

**DO**: Load `class-action-triage` skill. Run the Valenzuela facts:
> "Marina Valenzuela, 55, applied for VP of Business Transformation at Lakefront Mobility. LMI uses TalentSift IQ, an AI screening tool that auto-rejects candidates scoring below 70. Marina was rejected within 24 hours. Data shows auto-rejection rates of 78% for women over 40 vs. 49% for men under 40. 31,500 applicants screened in Q1 2025."

Show the structured output — factor assessment, GREEN/YELLOW/RED ratings.

**Say**:
> "Same AI. Same case. Totally different output. The difference? Someone wrote a skill — in Markdown, which is basically formatted text — that told the AI HOW to think about class actions. That's what we're building today."

### 0:05 — Quick Skill Anatomy (3 min)

**DO**: Show `nda-triage` SKILL.md on screen.

**Say**:
> "Every skill is a text file with two parts."

Point to the header:
> "Part one: the header. It tells the AI the skill's name and when to use it."

Point to the body:
> "Part two: the expertise. Checklists. Decision rules. Classification criteria. Output templates."

**Key line** (pause for this):
> "This is simpler than a legal memo. If you can write a memo, you can write a skill."

**Three patterns** (30 sec each, just name them):
1. **Triage**: "Quick decision. GREEN, YELLOW, RED."
2. **Analysis**: "Deep evaluation. Every factor, every checklist."
3. **Calculation**: "Numbers and formulas."

**Transition**:
> "You've seen the anatomy. Now let's see one work live on YOUR case."

---

## PHASE 3: Live Demo (0:08 - 0:15)

### 0:08 — Triage in Action (5 min)

**DO**: Run the Valenzuela case through `class-action-triage` (use the full facts this time if you used abbreviated facts above):

> "Marina Valenzuela, age 55, MBA from University of Chicago Booth, 25 years experience. Applied for VP of Business Transformation at Lakefront Mobility, Inc. LMI uses TalentSift IQ, an AI screening tool from TalentSift Solutions. Any candidate scoring below 70 is auto-rejected without human review. Marina was rejected within 24 hours. Statistics from a former recruiter show: 31,500 applicants screened in Q1 2025, 78% auto-rejection rate for women over 40, 82% for all applicants over 55, vs. 49% for men under 40. A male colleague, age 38, with less experience applied for the same role and got an interview."

Show the output. Walk through it:
> "See how it hits every factor? Scale: 31,500 applicants, GREEN. Uniformity: same algorithm applied to everyone, GREEN. It's applying a framework a lawyer wrote. Consistently. Every time."

### 0:13 — Instructor React (2 min)

**Tee up the instructor**:
> "[Instructor name], you've seen the output. Is this analysis reasonable? What would you add?"

Let the instructor react for 1-2 minutes. They might say:
- "It should flag the disparate impact theory more prominently"
- "The ADEA and Title VII claims need separate analysis"

**Say**:
> "And THAT's the point. [Instructor] just identified something the skill doesn't cover. That's a gap only a lawyer would catch. If we add it to the skill, every future analysis gets better. That's what we're about to do."

**Transition**:
> "Let's build something together. Right now. Using your case."

---

## PHASE 4: We Build Together — Valenzuela Class Definition (0:15 - 0:25) ★ KEY PHASE

### 0:15 — Setup (1 min)

**DO**: Open the `class-action-certification` SKILL.md in a text editor on screen. Scroll to the output template. Point to:
```
### CLASS DEFINITION RECOMMENDATION
[Proposed class definition]
```

**Say**:
> "This skill analyzes all of Rule 23 — numerosity, commonality, typicality, adequacy. But look at this line. When it gets to 'propose a class definition,' there's nothing. No guidance. The AI will just wing it. And you're literally drafting a class definition for Valenzuela right now in your assignment. Let's fix this skill together."

### 0:16 — "Who's in the Valenzuela class?" (3 min)

**Say**:
> "First question: who's in the class? All applicants to LMI? Only those auto-rejected by TalentSift? Only women over 40? Call it out — [Instructor] will make sure I hear you."

**Collect answers from the room** (type them on screen as students call them out). If the room mic is weak, the instructor repeats answers for you.

Expected answers (if they stall, prompt with "Think about what Marina has in common with other applicants"):
- All applicants screened by TalentSift IQ
- All applicants auto-rejected (score < 70)
- Women over 40 who were auto-rejected
- All applicants to director-level and above positions

**Type into the skill as they answer**:

```markdown
## Class Definition Drafting

### Key Questions for Valenzuela
- [ ] **Who's in?** All applicants screened by TalentSift IQ? Only auto-rejected? Only protected class members?
- [ ] **Temporal scope**: Since TalentSift was implemented (late 2024)? Only the period with data (Q1 2025)?
- [ ] **Position scope**: All positions? Or only director/VP-level roles?
- [ ] **Subclasses needed?**: Age discrimination class (ADEA) vs. sex discrimination class (Title VII)?
```

### 0:19 — Temporal Scope + Subclasses (3 min)

**Say**:
> "When does the class start? LMI implemented TalentSift in late 2024. The statistics are from Q1 2025. Marina applied in February 2026. What's the right window?"

Take answers. Type them.

**Say**:
> "Now the hard question: do you need subclasses? Marina has claims for BOTH age and sex discrimination. A 64-year-old man was also auto-rejected. Do you unify them or separate them?"

This will generate real debate. Let it run for 90 seconds.

### 0:22 — Instructor Validation (1 min)

**Tee up**:
> "[Instructor], would this class definition survive a motion to dismiss? What would you tighten?"

Let them answer. Type their refinement.

### 0:23 — The Payoff (2 min)

**DO**: Save the updated skill. Run the Valenzuela facts again.

**Say**:
> "Same case. Same AI. But now..."

Show the output — it now includes a drafted class definition with the temporal bounds, membership criteria, and subclass considerations the students provided.

**Say** (this is the money line):
> "YOUR knowledge just made this tool smarter. That took ten minutes. And every case this skill touches from now on gets that class definition guidance. That's the power of encoding expertise."

**Pause.** Let it land. Then:

> "Now you're going to do this on your own — but focused. Each part of the room tackles one piece of Rule 23(a)."

---

## PHASE 5: You Build — 4-Zone Rule 23(a) Exercise (0:25 - 0:45)

### 0:25 — Task Introduction (3 min)

**Say** (to the instructor):
> "[Instructor], can you share the exercise link and assign zones?"

**Instructor** puts the Google Doc link on the board/projector/LMS and announces zone assignments:
- **Left side** → Zone 1: Numerosity
- **Center-left** → Zone 2: Commonality
- **Center-right** → Zone 3: Typicality
- **Right side** → Zone 4: Adequacy

**Say**:
> "Your turn. You're in groups of three. Each zone tackles ONE Rule 23(a) prerequisite — the one on your section of the Google Doc.
>
> You need three things: (1) allegations guidance — what specific facts should the AI allege for your prerequisite, (2) a strength/weakness checklist — GREEN, YELLOW, RED indicators, and (3) a Valenzuela-specific analysis — how does this case score on your prerequisite.
>
> You have 20 minutes. At the end, we're going to take the best section from each zone, assemble them into one skill, and test it live on the Valenzuela facts. Your work goes into a working tool."

**Say**:
> "If you're stuck, the exercise doc has hints for your specific prerequisite. [Instructor] is walking the room for law questions. I'm watching the Google Doc from here and dropping comments. Let's go."

### 0:28 — Students Work, You Monitor Remotely (7 min)

**Instructor**: Walk the room. Coach groups face-to-face. This is where being in-person matters most. Pay special attention to Zone 2 (Commonality) — it's the hardest post-*Wal-Mart v. Dukes*.

**You**: Open the shared Google Doc. Watch groups write in real-time. Drop quick comments in the margins ("Good — but what specific NUMBER would you allege for numerosity?" or "Think about what common question links ALL class members, not just Marina").

**Look for**: Groups making strong arguments. Note which section from each zone you'll use for the assembly debrief.

**DM the instructor**: "Zone 1, Group B has great numerosity work" or "Zone 3 looks stuck — can you check on them?"

### 0:35 — Micro-Discussion (3 min)

**Instructor** gets the room's attention: "Pens down for two minutes."

**Say** (from screen):
> "Quick check-in. Which prerequisite feels easiest to allege for Valenzuela? Which is hardest?"

**Instructor** calls on 2-3 students from different zones.

> "Did anyone find a fact from the case that does double duty — supports more than one prerequisite?"

Take 1-2 answers. Say:
> "That's exactly what a good skill captures — the connections between factors. Add a note about that in your section."

**Instructor**: "Back to work. Five more minutes."

### 0:38 — Final Writing (7 min)

**Instructor** continues walking the room. **You** continue monitoring the Google Doc.

**You**: Finalize which section from each zone you'll use in the assembly. Copy them into your Claude session so you're ready to paste immediately.

**DM the instructor**: "I'm pulling Zone 1 Group C, Zone 2 Group A, Zone 3 Group D, Zone 4 Group B for the debrief. Anything you'd swap?"

### 0:45 — Pencils Down

**Instructor**: "Time. Let's see what you built."

---

## PHASE 6: Assembly Debrief (0:45 - 0:53)

### 0:45 — The Assembly (5 min)

**Say**:
> "Here's what we're doing. I picked the strongest section from each zone. I'm going to paste all four into the certification skill — numerosity, commonality, typicality, adequacy — and run the Valenzuela case. Let's see if 60 people can build a Rule 23(a) playbook in 20 minutes."

**DO**: Paste the four selected sections into the `class-action-certification` skill. Do this quickly — speed matters more than perfection. Share your screen so students can see their words going into the tool.

**Run the prompt**:
> "Draft the Rule 23(a) class action allegations for Valenzuela v. Lakefront Mobility, Inc. using the case facts provided."

Show the output. Each prerequisite should be addressed using the students' own framework.

**Say**:
> "Look at that. Numerosity — from Zone 1. Commonality — Zone 2. Typicality — Zone 3. Adequacy — Zone 4. The class just built a complete Rule 23(a) playbook."

### 0:50 — Reflection + Takeaway (3 min)

**Quick round** (point to 2-3 students):
> "What surprised you?"
> "Where did your group make a judgment call the AI couldn't make?"

**The takeaway** (say this or your version):
> "60 people, 20 minutes, four zones — and you have a working Rule 23(a) skill for your case. Every legal framework in your head can become a skill like this. The AI handles volume and consistency. YOU provide the judgment it can't generate. That's the division of labor."

**The meta-irony** (if it hasn't come up yet):
> "One more thing. You just used AI to build a tool that analyzes class action complaints about AI discrimination. You're using AI to sue a company for using AI badly. That's not a contradiction — that's the point. AI is just a tool. The question is whether the humans using it apply judgment. TalentSift didn't. You are."

**Hand to instructor**:
> "[Instructor], over to you."

Instructor can assign follow-up: use the class-built skill to assist with the Valenzuela complaint assignment.

---

## BUFFER (0:53 - 1:00)

Use for:
- **Q&A** (most likely)
- **Extended demo**: Show skills composing — triage → certification → valuation
- **Career framing**: "What legal tasks would benefit most from this approach?"
- **Assignment connection**: "How might this change what you draft for the Valenzuela complaint?"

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
- Ask instructor via DM to nudge specific groups ("Zone 2, Group C has a blank doc — can you check on them?")
- Drop a hint as a comment in their Google Doc: "Start here — what NUMBERS from the fact pattern support numerosity?"
- Instructor can pair a stuck group with one that's progressing

### If the instructor pushback goes too far in Phase 3/4
- That's actually good — it models real expert skepticism
- Channel it: "That's exactly the kind of nuance we need to encode. How would you write that as a checklist item?"

### If you run long on Phases 1-3
- Steal from the buffer, not from Phase 4 or 5
- Phase 4 (We Build Together) is non-negotiable — it's the design's core
- Phase 5 can compress to 15 min if needed (skip the micro-discussion)

### Hybrid-specific issues
- **Students talking to each other, not to the screen**: That's fine during the exercise. For Phase 4, the instructor directs: "Tell [your name] what you think — they're typing it live."
- **Low energy directed at the screen**: Instructor is your energy proxy. If the room is flat, have the instructor call on specific students by name.
- **Audio delay/echo**: Ask instructor to mute the room laptop mic when THEY are speaking near it, unmute when students are speaking. Or use a directional mic pointed at the class.

---

## Timing Checkpoints

| Clock | You Should Be At | If Behind |
|-------|-------------------|-----------|
| 0:08 | Starting Phase 3 | Cut one before/after example |
| 0:15 | Starting Phase 4 | Hard boundary — Phase 4 starts here |
| 0:25 | Starting Phase 5 | Don't compress — steal from buffer |
| 0:45 | Starting Phase 6 | Skip one zone's demo if needed |
| 0:53 | Done or in buffer | You're on track |
