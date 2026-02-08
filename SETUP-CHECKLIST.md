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

### Tech Decisions (Zoom Delivery) ★

- [ ] **Exercise delivery: Google Docs** (the only practical option for Zoom)
  - Create a **Google Doc template** from `exercises/student-exercise.md`
  - Either: one shared doc with named sections per pair, OR individual copies per pair
  - **Recommendation**: One shared doc. You can peek at all pairs' work without joining breakout rooms.
  - Set permissions to "Anyone with the link can edit"

- [ ] **Breakout room plan**
  - Ask instructor for class roster OR use Zoom's automatic pairing
  - Pre-assign rooms if you have the roster; otherwise auto-assign into pairs
  - Make sure both you and instructor are co-hosts (needed to move freely between rooms)

- [ ] **Optional: Claude access for students**
  - claude.ai (free tier works for this exercise)
  - Students can paste their skill section into the system prompt and test independently
  - **Not required** — you test 1-2 examples live in the debrief
  - If you want students testing, share a brief "how to test your skill" note in chat

---

## 2-3 Days Before

### Materials Preparation

- [ ] **Create shared Google Doc** from `exercises/student-exercise.md`
  - Include the template, hints, and test scenario
  - Add a section header for each pair (e.g., "Pair 1: [names]", "Pair 2: [names]")
  - Or create individual copies — one per pair
  - Test the link — make sure "anyone with link can edit" works

- [ ] **Prepare the "before/after" demo**
  - Run the generic prompt WITHOUT a skill and save the output as a screenshot (backup if internet fails)
  - Run the same case WITH `class-action-triage` and save the output as a screenshot

- [ ] **Pre-load Claude sessions**
  - Session 1: `class-action-triage` skill loaded, ready for Phase 1/3 demo
  - Session 2: `class-action-certification` skill open in text editor, ready for Phase 4 live edit
  - Session 3: `case-valuation` skill loaded, ready for Phase 6 student testing

- [ ] **Test the full demo flow once**
  - Run the pharma case through triage → get output → edit certification skill → re-run → see updated output
  - **Test via screen share** — make sure text is readable at Zoom resolution
  - Time yourself — the demo portions should take about 7-8 min total

- [ ] **Prepare a "links to paste in chat" note** (have this ready to copy-paste):
  ```
  Exercise template: [Google Doc link]
  Example skill (triage): [link to raw SKILL.md on GitHub or in shared drive]
  Student Guide: [link]
  ```

### Logistics (Zoom)

- [ ] **Get the Zoom link** from the instructor (or create your own meeting)
- [ ] **Confirm you'll be host or co-host** — ask instructor to set this up before the session
- [ ] **Confirm class size** (affects breakout room count — 1 room per pair)
- [ ] **Confirm session duration** (design assumes 90 min — adjust buffer if shorter)
- [ ] **Test Zoom screen sharing** — can you share a specific window (not full desktop)?
  - Share only the text editor / Claude window, NOT your full screen (avoids showing notifications, other tabs)

---

## Day Of (Join Zoom 15 Min Early)

### Tech Setup ★

- [ ] **Join Zoom** — confirm you're host or co-host
- [ ] **Internet stable** — test by loading claude.ai AND running a Zoom screen share test
- [ ] **Close unnecessary apps** — you need CPU for Zoom + Claude + screen sharing
- [ ] **Three tabs/windows ready**:
  1. Claude with `class-action-triage` loaded (Phase 1/3 demo)
  2. Text editor with `class-action-certification` SKILL.md open (Phase 4 live edit)
  3. Claude with `case-valuation` loaded (Phase 6 testing)
- [ ] **Font size 18pt+** in your text editor — test by sharing screen and checking readability
- [ ] **Backup screenshots saved** on desktop (in case Claude or internet dies)
- [ ] **Google Doc exercise link** copied to clipboard, ready to paste in chat

### Zoom Setup

- [ ] **Breakout rooms created** (pairs — manual or automatic)
- [ ] **Chat enabled** for all participants
- [ ] **Screen sharing set** to share a specific window (not full desktop)
- [ ] **Timer visible** to you (phone next to laptop, or a timer app)
  - Set alerts at 0:10, 0:20, 0:30, 0:40, 1:10
- [ ] **Gallery view** for Phase 4 (so you can see students reacting during collaborative build)

### Instructor Sync on Zoom (5 min before students join)

- [ ] **Quick reminder of the plan**:
  - "I'll tee you up at three specific moments: after the demo, during the collaborative build, and during the debrief"
  - "During the exercise, you rotate through breakout rooms I'm not in. Also keep an eye on Zoom chat."
  - "Law questions go to you, skill-structure questions come to me"
- [ ] **Confirm they're co-host** and can move freely between breakout rooms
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
- **< 10 students**: Skip breakout rooms, everyone works in main room with a partner. More direct interaction.
- **10-20 students**: Pairs in breakout rooms as designed. You and instructor can visit all rooms.
- **20-40 students**: Pairs in breakout rooms. You can only visit ~half the rooms. Lean on Google Docs to monitor progress remotely.
- **40+ students**: Groups of 3-4 per breakout room. Have instructor help monitor Google Docs and evaluate.

### You Run Out of Time
Priority order (cut from bottom):
1. ~~Buffer~~ (first to go)
2. ~~Extended debrief~~ (compress to 5 min)
3. ~~Second micro-discussion~~ (keep the first one)
4. Phase 4 and Phase 5 are non-negotiable — protect them

### A Student Challenges the Premise ("AI Will Replace Lawyers")
Redirect to the instructor. Then:
> "The lawyers who'll struggle are the ones who can't tell AI what good work looks like. What you're learning today — encoding expertise — is the skill that keeps you irreplaceable."

### Zoom Fatigue / Low Energy
- **Use chat aggressively** — "Drop your answer in chat" is lower-friction than unmuting
- **Call on students by name** — "Maria, what factors did your pair choose?" (prevents hiding behind muted cameras)
- **The breakout rooms ARE the energy** — small-group work is where engagement happens on Zoom
- **Keep your webcam on and react visibly** — nod, smile, lean in when students share

---

## Post-Lecture

- [ ] **Share materials** with instructor for distribution (or post to LMS)
- [ ] **Send the class-built skill** from Phase 4 to students (the one you built together — it's theirs)
- [ ] **Share the Google Doc** as a read-only archive so students can see each other's work
- [ ] **Optional**: Offer to test 3-5 student submissions and share the AI output back
- [ ] **Optional**: Provide your email/contact for students who want to explore further
- [ ] **Save the Zoom recording** if the session was recorded (check with instructor on policy)
