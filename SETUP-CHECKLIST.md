# Setup Checklist
## Pre-Flight for Guest Lecture

Complete this **before** lecture day. Items marked ★ are critical path.

---

## 1 Week Before

### Instructor Coordination ★

- [ ] **Brief the instructor on the co-pilot role — they're doing MORE in this hybrid setup**
  - They are your **body in the room** — not a passive observer
  - Phase 3: React to demo output ("Is this reasonable? What would you add?")
  - Phase 4: Facilitate calling on students. Repeat answers if mic is weak. Add their own expertise.
  - Phase 5: **Walk the room** coaching pairs face-to-face (this is their biggest contribution)
  - Phase 6: Call on students to present. Evaluate sections. Assign the follow-up homework.
  - They need to be comfortable **running the room** if your Zoom drops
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

### Tech Decisions (Hybrid: You Remote, Class In-Person) ★

- [ ] **Classroom AV setup** — confirm with instructor:
  - **Projector/screen** to display your Zoom feed (your face + screen share)
  - **Room microphone** — omnidirectional so you can hear students, not just the instructor
    - If no room mic available: instructor will repeat student answers (workable but slower)
  - **Camera** showing the class — laptop webcam at the podium is fine
  - **Instructor's laptop** connected to Zoom and projector as the "room device"

- [ ] **Exercise delivery: Google Docs**
  - Create a **Google Doc template** from `exercises/student-exercise.md`
  - Either: one shared doc with named sections per pair, OR individual copies per pair
  - **Recommendation**: One shared doc. You can monitor all pairs' work remotely in real-time.
  - Set permissions to "Anyone with the link can edit"
  - Instructor distributes link in class (on board, projected, or via LMS)

- [ ] **Private communication channel with instructor**
  - Set up iMessage, Slack, or Zoom DM for real-time coordination during the session
  - Used for: "Pair 3 has great work — use theirs for debrief", "Pair 5 looks stuck — can you check?"
  - Test it beforehand

- [ ] **Optional: Claude access for students**
  - claude.ai (free tier works for this exercise)
  - Students can paste their skill section and test independently
  - **Not required** — you test 1-2 examples live in the debrief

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

### Logistics (Hybrid)

- [ ] **Get the Zoom link** from the instructor (or create your own meeting and send it)
- [ ] **Confirm classroom AV**: projector, room mic, camera — instructor tests these
- [ ] **Confirm class size** (affects pair count and Google Doc structure)
- [ ] **Confirm session duration** (design assumes 90 min — adjust buffer if shorter)
- [ ] **Do a 5-min AV test with instructor** at the actual room beforehand if possible
  - If not: arrive 15 min early on the day and test then
- [ ] **Send materials to instructor** so they have everything if your Zoom drops:
  - LECTURE-OVERVIEW.md, exercises/student-exercise.md, the Google Doc link, pre-saved demo screenshots

---

## Day Of (Join Zoom 15 Min Early)

### Your Setup (at Home/Office) ★

- [ ] **Join Zoom** — instructor connects the room laptop to show you on the projector
- [ ] **Internet stable** — test by loading claude.ai AND running a Zoom screen share test
- [ ] **Close unnecessary apps** — you need CPU for Zoom + Claude + screen sharing
- [ ] **Three tabs/windows ready**:
  1. Claude with `class-action-triage` loaded (Phase 1/3 demo)
  2. Text editor with `class-action-certification` SKILL.md open (Phase 4 live edit)
  3. Claude with `case-valuation` loaded (Phase 6 testing)
- [ ] **Font size 18pt+** in your text editor — ask instructor "can you read this from the back row?"
- [ ] **Backup screenshots saved** on desktop (in case Claude or internet dies)
- [ ] **Google Doc with all pairs' sections** open in browser tabs (for Phase 5 monitoring)
- [ ] **Private DM channel** with instructor open and tested
- [ ] **Screen sharing set** to share a specific window (not full desktop — no notifications)
- [ ] **Timer** next to you (phone or app) — set alerts at 0:10, 0:20, 0:30, 0:40, 1:10

### Classroom Setup (Instructor Handles)

- [ ] **Zoom on projector** — your face visible, your screen share readable
- [ ] **Room mic on** — test: "Can you hear me? Can I hear students in the back row?"
- [ ] **Camera positioned** so you can see the class (even a wide shot is helpful)
- [ ] **Google Doc link** shared with students (board, projector slide, or LMS)
- [ ] **Printed exercise handouts** as backup (in case Google Docs are slow or students prefer paper)

### AV Test with Instructor (5 min before class)

- [ ] **Video**: "Can students see my screen share from the back row? Is the font readable?"
- [ ] **Audio (you → room)**: "Can everyone hear me clearly?"
- [ ] **Audio (room → you)**: Ask a student in the back to say something. "Can I hear THEM?"
  - If not: instructor agrees to **repeat student answers** before you type them
- [ ] **Screen share**: Share your text editor. "Can you read this code?"
- [ ] **DM test**: Send instructor a test message, confirm they can reply discreetly

### Quick Sync with Instructor (2 min)

- [ ] **Reminder of the plan**:
  - "I'll tee you up at three specific moments: after the demo, during the collaborative build, and during the debrief"
  - "During the exercise, YOU walk the room — I'll watch the Google Docs from here and DM you if I spot something"
  - "Law questions go to you, skill-structure questions — point them at the camera"
- [ ] **If my Zoom drops**: "You keep running the exercise. I'll rejoin ASAP. The materials are all in the Google Doc."
- [ ] **Confirm the opening frame**: "I'm going to say I'm not a lawyer and I need their expertise. Play along — you're the law authority in the room."

---

## Contingency Plans

### Your Zoom Drops Mid-Session
1. **Instructor takes over** — they have the materials, they know the flow
2. Phase 5 (exercise) runs entirely in-person: instructor walks the room, students write in Google Docs or on paper
3. You rejoin when connection recovers; instructor catches you up via DM
4. If you can't rejoin at all: instructor runs the debrief by evaluating student sections for legal accuracy. You test and share results after class via email.
5. **This is the key advantage of the co-pilot model** — the session survives losing either person

### Your Internet is Unstable (Laggy Video/Audio)
1. Turn off your video — keep screen share only (uses less bandwidth)
2. If screen share also lags: send the pre-saved demo screenshots to instructor via DM to display
3. Communicate via DM + instructor relays to the room
4. Worst case: switch to phone call for audio, instructor shows your pre-saved materials on the projector

### Claude is Down (But Your Zoom Works)
1. Use pre-saved demo screenshots for Phase 1/3
2. Phase 4 still works — build the skill section collaboratively, just can't test live
3. Phase 5 is unaffected — students write skill sections regardless
4. Phase 6: instructor evaluates student sections for legal accuracy instead of AI testing
5. Promise to test and share results after class

### Students Haven't Covered Rule 23(e) Yet
Swap the exercise topic. Options:
- Add a "Discovery Management" section to the certification skill
- Add an "Expert Witness Evaluation" section
- Add a "Motion to Dismiss Risk Assessment" section
All follow the same GREEN/YELLOW/RED pattern. Update the student handout accordingly.

### Class is Much Smaller/Larger Than Expected
- **< 10 students**: Individual work or pairs. More direct interaction with you on screen. Instructor coaches everyone.
- **10-20 students**: Pairs as designed. Instructor can reach all pairs. You monitor all Google Docs.
- **20-40 students**: Pairs. Instructor prioritizes stuck pairs. You monitor Google Docs and flag issues via DM.
- **40+ students**: Groups of 3-4. Instructor can't reach everyone — lean heavily on Google Doc monitoring and in-doc comments from you.

### You Run Out of Time
Priority order (cut from bottom):
1. ~~Buffer~~ (first to go)
2. ~~Extended debrief~~ (compress to 5 min)
3. ~~Second micro-discussion~~ (keep the first one)
4. Phase 4 and Phase 5 are non-negotiable — protect them

### A Student Challenges the Premise ("AI Will Replace Lawyers")
Redirect to the instructor. Then:
> "The lawyers who'll struggle are the ones who can't tell AI what good work looks like. What you're learning today — encoding expertise — is the skill that keeps you irreplaceable."

### Low Energy in the Room
- **The instructor is your energy proxy** — if the room is flat, they call on students by name
- Students engage better with each other in-person than with a screen — **the exercise is where energy lives**
- During Phase 4, make it a game: "First person to give me a red flag gets to see the AI get it wrong"
- **Keep your webcam on and react visibly** — nod, smile, lean forward when students share. They're watching a screen, so your energy has to be bigger than normal.
- **Address the room directly** — "You in the blue shirt, what's your take?" (if you can see them via the room camera)

---

## Post-Lecture

- [ ] **Share materials** with instructor for distribution (or post to LMS)
- [ ] **Send the class-built skill** from Phase 4 to students (the one you built together — it's theirs)
- [ ] **Share the Google Doc** as a read-only archive so students can see each other's work
- [ ] **Optional**: Test 3-5 student submissions and share the AI output back (this is a great follow-up — they'll see their work in action)
- [ ] **Optional**: Provide your email/contact for students who want to explore further
- [ ] **Save the Zoom recording** if the session was recorded (check with instructor on policy)
- [ ] **Send a thank-you note** to the instructor — they did heavy lifting as your in-room presence
