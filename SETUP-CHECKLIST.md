# Setup Checklist
## Pre-Flight for Guest Lecture

Complete this **before** lecture day. Items marked ★ are critical path.

---

## 1 Week Before

### Instructor Coordination ★

- [ ] **Brief the instructor on the co-pilot role — they're doing MORE in this hybrid setup**
  - They are your **body in the room** — not a passive observer
  - Phase 3: React to demo output ("Is this reasonable? What would you add?")
  - Phase 4: Facilitate calling on students. Repeat answers if mic is weak. Add their own expertise. Validate the class definition.
  - Phase 5: **Assign zones by seating location** (left = Zone 1, center-left = Zone 2, etc.). **Walk the room** coaching groups of 3 face-to-face (this is their biggest contribution)
  - Phase 6: Call on students to present. Evaluate the assembled skill. Assign the follow-up.
  - They need to be comfortable **running the room** if your Zoom drops
  - Send them the **Instructor Co-Pilot Guide** section from LECTURE-OVERVIEW.md

- [ ] **Confirm the follow-up assignment** with instructor
  - Recommended: use the class-built Rule 23(a) skill to assist with Valenzuela complaint, write 1-paragraph reflection
  - Instructor needs to own this — you're a guest, can't grade or enforce

- [ ] **Confirm students' background**
  - Have they studied Rule 23? (YES — confirmed)
  - Have they studied fairness hearings / Rule 23(e)? (NO — exercise focuses on Rule 23(a) instead)
  - Are they working on Valenzuela v. LMI? (YES — currently drafting class action complaints)
  - What's their comfort with technology? (Determines exercise setup)

- [ ] **Ask instructor to prepare 1-2 talking points**
  - "What do students usually get wrong about class definitions?"
  - "What's a common Rule 23(a) mistake in student drafts?"

### Tech Decisions (Hybrid: You Remote, Class In-Person) ★

- [ ] **Classroom AV setup** — confirm with instructor:
  - **Projector/screen** to display your Zoom feed (your face + screen share)
  - **Room microphone** — omnidirectional so you can hear students, not just the instructor
    - If no room mic available: instructor will repeat student answers (workable but slower)
  - **Camera** showing the class — laptop webcam at the podium is fine
  - **Instructor's laptop** connected to Zoom and projector as the "room device"

- [ ] **Exercise delivery: Google Docs**
  - Create a **shared Google Doc** with 4 zone sections from `exercises/student-exercise.md`
  - Structure:
    ```
    ## Zone 1: Numerosity
    ### Group 1A: [names]
    [their work]
    ### Group 1B: [names]
    [their work]
    ### Group 1C: [names]
    [their work]
    ### Group 1D: [names]
    [their work]
    ### Group 1E: [names]
    [their work]

    ## Zone 2: Commonality
    ### Group 2A: [names]
    ...

    ## Zone 3: Typicality
    ...

    ## Zone 4: Adequacy
    ...
    ```
  - ~5 groups per zone, ~20 groups total (60 students ÷ 3 = 20 groups)
  - Set permissions to "Anyone with the link can edit"
  - Instructor distributes link in class (on board, projected, or via LMS)
  - **You monitor all 20 group sections remotely** — manageable in one doc

- [ ] **Private communication channel with instructor**
  - Set up iMessage, Slack, or Zoom DM for real-time coordination during the session
  - Used for: "Zone 1 Group B has great work — use theirs for debrief", "Zone 3 looks stuck — can you check?"
  - Test it beforehand

- [ ] **Optional: Claude access for students**
  - Students do NOT use Claude during the exercise — guest lecturer tests live in debrief
  - claude.ai (free tier) optional for after class if they want to test independently

---

## 2-3 Days Before

### Materials Preparation

- [ ] **Create shared Google Doc** from `exercises/student-exercise.md`
  - Include the template, hints, and key facts for all 4 zones
  - Add group headers for each zone (~5 groups per zone, labeled A-E)
  - Test the link — make sure "anyone with link can edit" works
  - Consider including the Valenzuela fact pattern quick reference at the top of each zone section

- [ ] **Prepare the "before/after" demo**
  - Run the generic Valenzuela prompt WITHOUT a skill and save the output as a screenshot (backup)
  - Run the same case WITH `class-action-triage` and save the output as a screenshot

- [ ] **Pre-load Claude sessions**
  - Session 1: `class-action-triage` skill loaded, ready for Phase 1+2/3 demo
  - Session 2: `class-action-certification` skill open in text editor, ready for Phase 4 live edit
  - Session 3: `class-action-certification` skill loaded, ready for Phase 6 assembly/testing

- [ ] **Test the full demo flow once**
  - Run the Valenzuela facts through triage → get output → edit certification skill → re-run → see updated output
  - **Test via screen share** — make sure text is readable at Zoom resolution
  - Time yourself — the demo portions should take about 5-7 min total

- [ ] **Prepare a "links to paste in chat" note** (have this ready to copy-paste):
  ```
  Exercise template: [Google Doc link]
  Valenzuela fact pattern: [link if students need it]
  Student Guide: [link]
  ```

### Logistics (Hybrid)

- [ ] **Get the Zoom link** from the instructor (or create your own meeting and send it)
- [ ] **Confirm classroom AV**: projector, room mic, camera — instructor tests these
- [ ] **Confirm class size**: 60 students → 20 groups of 3 → 5 groups per zone
- [ ] **Confirm session duration**: 60 min
- [ ] **Confirm room layout supports 4 zones**: left, center-left, center-right, right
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
  1. Claude with `class-action-triage` loaded (Phase 1+2/3 demo)
  2. Text editor with `class-action-certification` SKILL.md open (Phase 4 live edit)
  3. Claude with `class-action-certification` loaded (Phase 6 assembly/testing)
- [ ] **Valenzuela fact pattern** open for quick reference
- [ ] **Font size 18pt+** in your text editor — ask instructor "can you read this from the back row?"
- [ ] **Backup screenshots saved** on desktop (in case Claude or internet dies)
- [ ] **Google Doc** open in browser (for Phase 5 monitoring — one doc, 4 zone sections)
- [ ] **Private DM channel** with instructor open and tested
- [ ] **Screen sharing set** to share a specific window (not full desktop — no notifications)
- [ ] **Timer** next to you (phone or app) — set alerts at 0:08, 0:15, 0:25, 0:45, 0:53

### Classroom Setup (Instructor Handles)

- [ ] **Zoom on projector** — your face visible, your screen share readable
- [ ] **Room mic on** — test: "Can you hear me? Can I hear students in the back row?"
- [ ] **Camera positioned** so you can see the class (even a wide shot is helpful)
- [ ] **Google Doc link** shared with students (board, projector slide, or LMS)
- [ ] **Zone assignments prepared** — left = Numerosity, center-left = Commonality, center-right = Typicality, right = Adequacy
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
  - "During the exercise, YOU assign zones by seating and walk the room — I'll watch the Google Doc from here and DM you if I spot something"
  - "Law questions go to you, skill-structure questions — point them at the camera"
- [ ] **Zone assignment plan**: "Left side is Numerosity, center-left Commonality, center-right Typicality, right side Adequacy. You'll announce this when Phase 5 starts."
- [ ] **If my Zoom drops**: "You keep running the exercise. I'll rejoin ASAP. The materials are all in the Google Doc."
- [ ] **Confirm the opening frame**: "I'm going to say I'm not a lawyer and I need their expertise. Play along — you're the law authority in the room."

---

## Timing Checkpoints (60-Min Version)

| Clock | Should Be At | If Behind |
|-------|-------------|-----------|
| 0:08 | Starting Phase 3 | Cut one before/after example |
| 0:15 | Starting Phase 4 | Hard boundary — Phase 4 starts here |
| 0:25 | Starting Phase 5 | Don't compress — steal from buffer |
| 0:45 | Starting Phase 6 | Skip one zone's demo if needed |
| 0:53 | Done or in buffer | On track |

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
1. Use pre-saved demo screenshots for Phase 1+2/3
2. Phase 4 still works — build the skill section collaboratively, just can't test live
3. Phase 5 is unaffected — students write skill sections regardless
4. Phase 6: instructor evaluates student sections for legal accuracy instead of AI testing
5. Promise to test and share results after class

### Class is Larger/Smaller Than 60
- **< 40 students**: Groups of 2 instead of 3. Fewer groups per zone. More direct interaction.
- **40-60 students**: Groups of 3 as designed. 4-5 groups per zone.
- **60-80 students**: Groups of 4. Still 4-5 groups per zone. Instructor prioritizes stuck groups.
- **80+ students**: Groups of 4-5. Consider having TAs help walk the room.

### You Run Out of Time
Priority order (cut from bottom):
1. ~~Buffer~~ (first to go)
2. ~~Extended debrief~~ (compress to 3 min)
3. ~~Micro-discussion~~ (skip it, keep working)
4. Phase 4 and Phase 5 are non-negotiable — protect them

### A Student Challenges the Premise ("AI Will Replace Lawyers")
Redirect to the instructor. Then:
> "The lawyers who'll struggle are the ones who can't tell AI what good work looks like. What you're learning today — encoding expertise — is the skill that keeps you irreplaceable."

### Low Energy in the Room
- **The instructor is your energy proxy** — if the room is flat, they call on students by name
- Students engage better with each other in-person than with a screen — **the exercise is where energy lives**
- During Phase 4, make it specific to their assignment: "This directly helps your complaint draft"
- **Keep your webcam on and react visibly** — nod, smile, lean forward when students share

---

## Post-Lecture

- [ ] **Share materials** with instructor for distribution (or post to LMS)
- [ ] **Share the assembled Rule 23(a) skill** from Phase 6 with students — it's theirs, and it helps with their assignment
- [ ] **Share the Google Doc** as a read-only archive so students can see each other's work
- [ ] **Optional**: Test 3-5 student submissions and share the AI output back
- [ ] **Optional**: Provide your email/contact for students who want to explore further
- [ ] **Save the Zoom recording** if the session was recorded (check with instructor on policy)
- [ ] **Send a thank-you note** to the instructor — they did heavy lifting as your in-room presence
