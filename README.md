# AI Skills for Legal Practice — Guest Lecture

A 60-minute guest lecture teaching law students to build plain-English AI "skills" for class action litigation — using *Valenzuela v. Lakefront Mobility, Inc.*, an AI hiring discrimination case students are actively working on.

**Format**: Hybrid — guest lecturer remote via Zoom (projected on classroom screen), instructor and 60 students in-person.

---

## For Students

Start here: **[STUDENT-GUIDE.md](STUDENT-GUIDE.md)**

This guide explains what skills are, how they work, and gives you the template for today's exercise. During the lecture, you'll also receive a Google Doc link for the hands-on exercise.

### What You'll Do Today

| Phase | You | Time |
|-------|-----|------|
| Watch | See AI fail without a skill, then succeed with one (using Valenzuela facts) | 8 min |
| Watch | Live demo — AI applies a triage skill to your case | 7 min |
| **Build together** | Draft a Valenzuela class definition — watch it become a working tool | 10 min |
| **Build your own** | Groups of 3 build Rule 23(a) allegations (one prerequisite per zone) | 20 min |
| Share | Best work from each zone assembled into one skill and tested live | 8 min |

### What You'll Need
- A laptop or tablet (to access the shared Google Doc)
- Your knowledge of Rule 23 and the Valenzuela fact pattern
- That's it — no software to install, no code to write

---

## For the Instructor (Co-Pilot)

Start here: **[LECTURE-OVERVIEW.md](LECTURE-OVERVIEW.md)** — see the "Instructor Co-Pilot Guide" section.

Your role is bigger than a typical guest lecture host. You're the **in-room presence** for a remote guest lecturer — the law expert who validates student contributions, coaches groups during the exercise, and keeps the room engaged.

### Your Key Moments

| Phase | What You Do |
|-------|-------------|
| **Phase 3** (Demo) | React to AI output on Valenzuela: "That's reasonable, but I'd add..." |
| **Phase 4** (We Build) | Validate the class definition. Add "what students usually get wrong." |
| **Phase 5** (Exercise) | **Assign zones by seating.** Walk the room coaching groups of 3. Pick best work per zone. |
| **Phase 6** (Debrief) | Evaluate the assembled Rule 23(a) skill for legal accuracy. |

### Before the Lecture
1. Read the [Instructor Co-Pilot Guide](LECTURE-OVERVIEW.md#instructor-co-pilot-guide) in LECTURE-OVERVIEW.md
2. Review the [Setup Checklist](SETUP-CHECKLIST.md) — especially the AV requirements and zone layout
3. Prepare 1-2 talking points: "What do students usually get wrong about class definitions / Rule 23(a)?"
4. Set up a private text channel (iMessage/Slack) with the guest lecturer for real-time coordination

### If Zoom Drops
You can run the session on your own. The exercise doesn't depend on AI — students write skill sections in Google Docs. You evaluate their legal accuracy. The guest lecturer tests their work after class and shares results.

---

## For the Guest Lecturer

Start here: **[FACILITATOR-RUNSHEET.md](FACILITATOR-RUNSHEET.md)** — your minute-by-minute script.

| Document | Purpose |
|----------|---------|
| [FACILITATOR-RUNSHEET.md](FACILITATOR-RUNSHEET.md) | Minute-by-minute talking points, transitions, emergency procedures |
| [LECTURE-OVERVIEW.md](LECTURE-OVERVIEW.md) | Full session design, timing, instructor coordination |
| [SETUP-CHECKLIST.md](SETUP-CHECKLIST.md) | Pre-flight: AV, materials, instructor coordination, contingencies |

---

## All Materials

```
legal-ai/
├── README.md                        ← You are here
├── LECTURE-OVERVIEW.md              ← Session design + instructor co-pilot guide
├── FACILITATOR-RUNSHEET.md          ← Minute-by-minute script
├── SETUP-CHECKLIST.md               ← Pre-flight checklist
├── STUDENT-GUIDE.md                 ← Student reference + templates
│
├── exercises/
│   ├── we-build-together.md         ← Phase 4: Valenzuela class definition build
│   ├── student-exercise.md          ← Phase 5: 4-zone Rule 23(a) exercise
│   └── valenzuela-v-lmi-fact-pattern.md  ← Case fact pattern
│
├── example-skills/                  ← Pre-built skills for demos
│   ├── class-action-triage/SKILL.md
│   ├── class-action-certification/SKILL.md
│   └── case-valuation/SKILL.md
│
└── reference-skills/                ← Simple examples for teaching
    ├── nda-triage/SKILL.md
    └── legal-risk-assessment/SKILL.md
```

---

## The Core Idea

AI is powerful but generic. It doesn't have your legal expertise — your checklists, frameworks, and judgment calls. A "skill" is how you encode that expertise into a tool the AI can use. Skills are written in plain English (Markdown), not code.

**The guest lecturer** knows AI but not law. **You** know law but not AI. Today you'll prove that legal expertise is the scarce ingredient.

**The meta-irony**: The Valenzuela case is about AI bias in hiring. Students are using AI to build a tool to analyze that very complaint. That's the point — AI is just a tool. The question is whether the humans using it apply judgment.
