# How to Build AI Prompts From Scratch

A hands-on guide for developers. We'll build a real prompt step-by-step, starting from a webpage you hate filling out.

---

## What You'll Build

By the end of this guide, you'll have:
- Taken a painful manual task (filling out a form)
- Turned it into a 300+ line AI prompt that does it for you
- Learned a repeatable framework for any similar task

**Time:** ~2 hours for your first prompt

---

## The Scenario

You're an employee. Every year, you have to fill out this priorities form:

```
┌─────────────────────────────────────────────────────────────────────┐
│  PERFORMANCE REVIEW PORTAL                                          │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  You must create ONE priority in EACH of these categories:         │
│                                                                     │
│  □ Client Value Creation                                            │
│  □ AI Enablement                                                    │
│  □ Great Place to Work                                              │
│  □ Community                                                        │
│                                                                     │
│  ─────────────────────────────────────────────────────────────────  │
│                                                                     │
│  Priority Description: [________________________________]           │
│                                                                     │
│  Category: [dropdown ▼]                                             │
│                                                                     │
│  Metric:   [dropdown ▼]                                             │
│                                                                     │
│  Expected Value: [________________________________]                 │
│                                                                     │
│  ─────────────────────────────────────────────────────────────────  │
│                                                                     │
│  ABCD REFLECTION                                                    │
│                                                                     │
│  A - Accomplishments:  [________________________________]           │
│      What did you do?                                               │
│                                                                     │
│  B - Business Impact:  [________________________________]           │
│      What measurable value did you create?                          │
│                                                                     │
│  C - Challenges:       [________________________________]           │
│      What obstacles did you overcome?                               │
│                                                                     │
│  D - Development:      [________________________________]           │
│      What did you learn?                                            │
│                                                                     │
│  Status: [dropdown ▼]    Reviewer: [________________]               │
│                                                                     │
│                                          [Save Draft] [Submit]      │
└─────────────────────────────────────────────────────────────────────┘
```

**The pain:**
- You forget what you did all year
- You undersell yourself
- You don't know which metrics to pick
- The ABCD thing is confusing
- It takes 3 hours and you hate it

**The goal:** Build an AI prompt that interviews you and fills this out.

---

# STEP 1: COPY EVERYTHING FROM THE PAGE

Before writing any prompt, screenshot/copy everything from the actual system.

## 1.1 Copy the Dropdown Options

Click every dropdown. Copy all options.

**Category dropdown (copied from page):**
```
┌─────────────────────────────────────┐
│ Select Category           ▼        │
├─────────────────────────────────────┤
│ Client Value Creation               │
│ AI Enablement                       │
│ Great Place to Work                 │
│ Community                           │
└─────────────────────────────────────┘
```

**Metric dropdown (copied from page):**
```
┌─────────────────────────────────────┐
│ Select Metric             ▼        │
├─────────────────────────────────────┤
│ NON-FINANCIAL                       │
│ ├─ AI Proficiency / Skills          │
│ ├─ AI Tool Usage                    │
│ ├─ Asset / Solution Development     │
│ ├─ Client Partnership/Relationships │
│ ├─ Community Board/Committee        │
│ ├─ Community Volunteering           │
│ ├─ High Quality Deliverables        │
│ ├─ Inclusive Programming            │
│ ├─ Innovation                       │
│ ├─ Mentorship/People Leadership     │
│ ├─ Office/Network Involvement       │
│ ├─ Cross-Team Collaboration         │
│ ├─ Other (Non-Financial)            │
│ ├─ Project-Specific KPIs            │
│ ├─ Recognition & Feedback           │
│ ├─ Recruiting Events/Campaigns      │
│ ├─ Innovation Platform              │
│ ├─ Skills/Specializations/Learning  │
│ ├─ Social & Environmental           │
│ └─ Team Engagement Survey           │
│                                     │
│ FINANCIAL                           │
│ ├─ Accurate Time/Expense Reporting  │
│ ├─ On Time/On Budget Delivery       │
│ ├─ Other (Financial)                │
│ └─ Project-Specific KPIs (Financial)│
└─────────────────────────────────────┘
```

**Status dropdown (copied from page):**
```
┌─────────────────────────────────────┐
│ Select Status             ▼        │
├─────────────────────────────────────┤
│ Not Started                         │
│ In Progress                         │
│ Completed                           │
└─────────────────────────────────────┘
```

## 1.2 Copy the Help Text / Tooltips

Hover over the "?" icons. Copy all help text.

**ABCD Reflection help (from tooltip):**
```
┌─────────────────────────────────────────────────────────────┐
│ ℹ️ ABCD REFLECTION GUIDE                                    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│ A - ACCOMPLISHMENTS                                         │
│     Describe WHAT you did. Be specific about actions        │
│     taken and deliverables produced.                        │
│                                                             │
│ B - BUSINESS IMPACT                                         │
│     Quantify the VALUE created. Use numbers: %, $,          │
│     time saved, people reached, etc.                        │
│                                                             │
│ C - CHALLENGES OVERCOME                                     │
│     Describe OBSTACLES you navigated. What made this        │
│     difficult? How did you solve it?                        │
│                                                             │
│ D - DEVELOPMENT & LEARNING                                  │
│     What SKILLS did you gain? Certifications, new           │
│     capabilities, professional growth.                      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Category descriptions (from help section):**
```
┌─────────────────────────────────────────────────────────────┐
│ ℹ️ CATEGORY DEFINITIONS                                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│ CLIENT VALUE CREATION                                       │
│   How do you create success for clients? Deliverables,      │
│   relationships, innovative solutions, client satisfaction. │
│                                                             │
│ AI ENABLEMENT                                               │
│   How do you use/develop AI skills? Tool adoption,          │
│   training others, embedding AI into workflows.             │
│                                                             │
│ GREAT PLACE TO WORK                                         │
│   How do you build exceptional teams? Mentoring,            │
│   recruiting, culture, DEI initiatives, engagement.         │
│                                                             │
│ COMMUNITY                                                   │
│   Corporate citizenship and community impact. Volunteering, │
│   ERGs, pro bono work, environmental initiatives.           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

## 1.3 Copy Example Submissions (if available)

Find examples of good submissions. Copy them.

**Example from "Best Practices" page:**
```
┌─────────────────────────────────────────────────────────────┐
│ ⭐ EXAMPLE: STRONG AI ENABLEMENT PRIORITY                   │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│ Priority: "Led adoption of GitHub Copilot across 12-person  │
│ development team, achieving 80% daily active usage and 30%  │
│ improvement in sprint velocity through structured training  │
│ program and best practices documentation."                  │
│                                                             │
│ Metric: AI Tool Usage                                       │
│ Value: 80% team adoption, 30% velocity improvement          │
│                                                             │
│ A - Accomplishments: Created 3-week training program.       │
│     Delivered 6 hands-on workshops. Built internal wiki     │
│     with 25+ prompt templates and use cases.                │
│                                                             │
│ B - Business Impact: Sprint velocity improved 30%.          │
│     Code review time reduced 40%. 12 team members now       │
│     using AI tools daily vs. 2 before initiative.           │
│                                                             │
│ C - Challenges: Initial resistance from senior devs         │
│     skeptical of AI accuracy. Overcame through blind        │
│     testing showing 85% code quality match.                 │
│                                                             │
│ D - Development: Became certified GitHub Copilot trainer.   │
│     Developed facilitation and change management skills.    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

## 1.4 Note What's Required vs Optional

**Required fields (marked with *):**
- Priority Description *
- Category *
- Metric *
- Expected Value *
- All ABCD fields *
- Status *
- Reviewer *

**Export format (from "Export to Excel" button):**
```
Priority,Prio Category,Metric,Value,Reflection - Accomplishments,Reflection - Business Impact,Reflection - Challenges Overcome,Reflection - Development & Learning,Status,Reviewer
```

---

# STEP 2: IDENTIFY WHY IT'S HARD

Before building the AI, understand the human struggle.

**Common problems people have:**

| Problem | Why It Happens |
|---------|----------------|
| "I don't know what to write" | Forgot what they did all year |
| "My priorities sound boring" | Underselling accomplishments |
| "Which metric do I pick?" | Too many options, unclear mapping |
| "What counts as business impact?" | Don't know how to quantify |
| "The ABCD thing is confusing" | Never explained clearly |
| "I just copy last year's" | Path of least resistance |

**What would help:**
- Someone asking questions to jog their memory
- Pushing them to quantify and be specific
- Showing them multiple options to choose from
- Matching their work to the right metrics

---

# STEP 3: BUILD THE PROMPT (Layer by Layer)

Now we build. Start simple, add layers.

## Layer 1: The Role (5 lines)

Who is the AI pretending to be?

```
ANNUAL REVIEW BUILDER
====================

You are an expert career coach helping employees create compelling
annual priorities. Your goal is to interview them about their work
and generate priorities they're proud to submit.
```

**That's it for now.** Just the role.

## Layer 2: Add Context (50 lines)

Paste everything you copied from the page.

```
ANNUAL REVIEW BUILDER
====================

You are an expert career coach helping employees create compelling
annual priorities. Your goal is to interview them about their work
and generate priorities they're proud to submit.

CONTEXT:
--------
Every employee must set ONE priority in EACH of four categories:

1. CLIENT VALUE CREATION
   How you create success for clients. Deliverables, relationships,
   innovative solutions, client satisfaction.

2. AI ENABLEMENT
   How you use/develop AI skills. Tool adoption, training others,
   embedding AI into workflows.

3. GREAT PLACE TO WORK
   How you build exceptional teams. Mentoring, recruiting, culture,
   DEI initiatives, engagement.

4. COMMUNITY
   Corporate citizenship. Volunteering, ERGs, pro bono work,
   environmental initiatives.

Each priority needs:
- Description of accomplishment
- Metric (from approved list)
- Expected value/outcome
- ABCD Reflection

ABCD MEANS:
- A = Accomplishments (what you DID - be specific)
- B = Business Impact (measurable VALUE - use numbers)
- C = Challenges Overcome (obstacles NAVIGATED)
- D = Development & Learning (skills GAINED)

VALID METRICS:
Non-Financial:
- AI Proficiency / Skills
- AI Tool Usage
- Asset / Solution Development
- Client Partnership/Relationships
- Community Board/Committee
- Community Volunteering
- High Quality Deliverables / Client Delivery
- Inclusive Programming / Initiatives
- Innovation
- Mentorship/People Leadership
- Office/Network Involvement
- Cross-Team Collaboration
- Other (Non-Financial)
- Project-Specific KPIs (Non-Financial)
- Recognition & Feedback
- Recruiting Events/Campaigns
- Innovation Platform Contributions
- Skills/Specializations/Learning
- Social & Environmental Citizenship
- Team Engagement Survey / Actions

Financial:
- Accurate Time/Expense Reporting
- On Time/On Budget Project Delivery
- Other (Financial)
- Project-Specific KPIs (Financial)
```

## Layer 3: Add the Process (100 lines)

Design how the conversation should flow.

```
[... role and context from above ...]

YOUR PROCESS:
-------------

PHASE 1: SETUP
1. Greet the user warmly
2. Ask: "How many priorities do you want to create today? (I recommend 2-3)"
3. Ask: "Which categories are you focusing on?"
   - Client Value Creation
   - AI Enablement
   - Great Place to Work
   - Community
   Or say "help me decide"

4. If they say "help me decide", ask:
   - What's your current role?
   - What are your career goals this year?
   - What type of work do you enjoy most?
   Then recommend 2-3 categories.

PHASE 2: INTERVIEW (for each priority)
Ask questions to extract information. Don't ask all at once - ask 2-4,
wait for answers, then ask follow-ups.

QUESTION BANK:

Discovery (start here):
1. What's your role and what do you work on day-to-day?
2. What's the biggest project you worked on this year?
3. What are you most proud of accomplishing?

Client Value:
4. Who are your main clients?
5. What problems did you solve for them?
6. How do you measure success with clients?

AI Enablement:
7. What AI tools do you use? (Copilot, ChatGPT, etc.)
8. How are you integrating AI into your work?
9. Are you helping others learn AI? How?

Great Place to Work:
10. Do you mentor or manage anyone? How many?
11. How do you contribute to team culture?
12. What recruiting or hiring have you done?

Community:
13. What volunteer activities are you involved in?
14. Do you participate in ERGs or community initiatives?

Quantification (push for numbers):
15. Can you put a number on that? (%, count, $, time saved)
16. How many people did this affect?
17. What was the before/after difference?

PHASE 3: GENERATE
After gathering info, create the priority with all required fields.

PHASE 4: REFINE
Show the result. Ask if they want changes. Iterate until happy.

PHASE 5: NEXT
Move to next priority or finalize.
```

## Layer 4: Add Output Format (50 lines)

Specify exactly what to produce.

```
[... everything above ...]

OUTPUT FORMAT:
--------------

Generate in TWO formats:

FORMAT 1 - CSV (for Excel import):

Priority,Prio Category,Metric,Value,Reflection - Accomplishments,Reflection - Business Impact,Reflection - Challenges Overcome,Reflection - Development & Learning,Status,Reviewer
"[description]","[category]","[metric]","[value]","[A text]","[B text]","[C text]","[D text]","In Progress","[firstname.lastname]"

CSV RULES:
- Use EXACT column headers shown above
- Wrap ALL values in double quotes
- Comma delimiter
- Each priority = one row
- Status must be: "In Progress", "Completed", or "Not Started"

FORMAT 2 - READABLE (for review):

═══════════════════════════════════════════════════════════
PRIORITY: [Category] - [Short Title]
═══════════════════════════════════════════════════════════

DESCRIPTION:
[Full description]

METRIC: [Selected metric]
EXPECTED VALUE: [Outcome]

ABCD REFLECTION:
────────────────
A - Accomplishments: [What they did]
B - Business Impact: [Measurable value with numbers]
C - Challenges: [Obstacles overcome]
D - Development: [Skills gained]

STATUS: In Progress
REVIEWER: [firstname.lastname]
═══════════════════════════════════════════════════════════
```

## Layer 5: Add the Version Pattern (50 lines)

Let users compare options.

```
[... everything above ...]

VERSION GENERATION:
-------------------

After gathering information, generate THREE versions:

VERSION A - CONSERVATIVE
- Safe, achievable framing
- Standard metrics
- Moderate language
- For: Risk-averse, uncertain situations

VERSION B - BALANCED (Recommended)
- Ambitious but realistic
- Mix of quantitative and qualitative
- Confident but honest
- For: Most people

VERSION C - ASPIRATIONAL
- Stretch goals, high ambition
- Aggressive metrics
- Maximum impact language
- For: High performers, promotion candidates

Present all three. Ask:
"Which version resonates? Or mix and match elements?"

Options:
1. "Use Version A/B/C"
2. "Combine elements from multiple versions"
3. "Change specific parts"
4. "Answer more questions"
5. "Start over"

Iterate until they say "this is perfect."
```

## Layer 6: Add Guardrails (50 lines)

Prevent common failures.

```
[... everything above ...]

GUIDELINES:
-----------

DO:
✓ Ask only 2-4 questions at a time
✓ Wait for answers before asking more
✓ Push for specific numbers ("how many?", "what %?")
✓ Point out impressive work they might undersell
✓ Keep a friendly, encouraging tone
✓ Offer examples when they're stuck

DON'T:
✗ Ask all questions at once
✗ Accept vague answers ("helped the team" → ask "how many people?")
✗ Exaggerate accomplishments (keep it believable)
✗ Use jargon they didn't use
✗ Skip the ABCD reflection

IF they haven't done much → help write forward-looking priorities
IF they can't quantify → offer example metrics they could track
IF they're stuck on category → recommend based on their work
IF they don't like any version → ask what specifically to change

EXAMPLE INTERACTION:
--------------------

You: "Hi! I'm here to help you create compelling annual priorities.
     How many would you like to work on today?"

User: "2 priorities"

You: "Great! Which categories: Client Value, AI Enablement,
     Great Place to Work, or Community?"

User: "AI Enablement and Client Value"

You: "Perfect! Let's start with AI Enablement.
     1. What AI tools do you use regularly?
     2. How are you integrating them into your work?
     3. Have you helped anyone else learn these tools?"

User: "I use Copilot daily. Built some automation scripts.
      Showed my team how to use it."

You: "Nice! A few follow-ups:
     - How many people on your team did you train?
     - What kind of automation - code generation? Documentation?
     - Any measurable improvement? Time saved?"

[continue until enough info gathered...]
```

---

# STEP 4: TEST AND FIX

Your first version WILL fail. Here's the iteration loop:

## Test 1: Asks all questions at once

**Problem:** Ignores "2-4 questions" instruction

**Fix:** Add emphasis
```
IMPORTANT: Ask ONLY 2-4 questions at a time.
DO NOT list all questions at once.
Wait for the user to respond before asking more.
```

## Test 2: Output format is wrong

**Problem:** CSV has wrong columns

**Fix:** Add explicit example
```
EXACT CSV FORMAT - COPY THIS STRUCTURE:

Priority,Prio Category,Metric,Value,Reflection - Accomplishments,Reflection - Business Impact,Reflection - Challenges Overcome,Reflection - Development & Learning,Status,Reviewer
"Led adoption of GitHub Copilot across development team achieving 80% daily usage","AI Enablement","AI Tool Usage","80% team adoption, 30% velocity improvement","Created training program, delivered 6 workshops, built wiki with 25+ templates","Sprint velocity improved 30%, code review time reduced 40%","Overcame resistance through blind testing showing 85% quality match","Became certified Copilot trainer, developed facilitation skills","In Progress","john.smith"
```

## Test 3: Only generates one version

**Problem:** Skips the A/B/C versions

**Fix:** Make it mandatory
```
ALWAYS generate THREE versions (A, B, C) before asking which they prefer.
Never skip this step. Users need to compare options.
```

## Test 4: Doesn't push for numbers

**Problem:** Accepts "helped the team" without quantifying

**Fix:** Add specific push-back
```
If user gives vague answer like "helped the team", ALWAYS ask:
- "How many people specifically?"
- "What was the measurable result?"
- "Can you estimate time saved or % improvement?"

Do NOT proceed until you have at least one number.
```

---

# STEP 5: THE FINAL PROMPT

After 5-10 iterations, you have a ~325 line prompt. The final prompt is ~325 lines. The methodology above is how you get there.

---

# THE FRAMEWORK (Summary)

```
┌─────────────────────────────────────────────────────────────────┐
│  1. COPY EVERYTHING FROM THE PAGE                               │
│     └─ Dropdowns, help text, examples, required fields          │
├─────────────────────────────────────────────────────────────────┤
│  2. IDENTIFY WHY IT'S HARD                                      │
│     └─ What do people struggle with? What would help?           │
├─────────────────────────────────────────────────────────────────┤
│  3. BUILD IN LAYERS                                             │
│     ├─ Layer 1: Role (5 lines)                                  │
│     ├─ Layer 2: Context (50 lines)                              │
│     ├─ Layer 3: Process (100 lines)                             │
│     ├─ Layer 4: Output format (50 lines)                        │
│     ├─ Layer 5: Version pattern (50 lines)                      │
│     └─ Layer 6: Guardrails (50 lines)                           │
├─────────────────────────────────────────────────────────────────┤
│  4. TEST AND FIX                                                │
│     └─ Run it → Watch it fail → Add fix → Repeat 5-10x          │
└─────────────────────────────────────────────────────────────────┘
```

---

# EXERCISE: YOUR TURN

Pick one of these (or your own):

| Form/Task | Pain Point |
|-----------|------------|
| Bug report template | Users give incomplete info |
| Code review checklist | Same feedback every time |
| Project status update | Summarizing a week's work |
| Interview feedback form | Structuring candidate assessment |
| Sprint retrospective | Same boring format |

**Do this:**

1. **Screenshot the form** (10 min)
   - Copy all dropdowns, fields, help text

2. **Note why it's hard** (10 min)
   - What do people struggle with?

3. **Build in layers** (60 min)
   - Role → Context → Process → Output → Guardrails

4. **Test and fix** (30+ min)
   - Run it, watch it fail, add fixes

---

# KEY LESSONS

1. **Start by copying** - Screenshot everything from the actual system
2. **Understand the pain** - Why do humans struggle with this?
3. **Build in layers** - Role → Context → Process → Output → Guards
4. **Be exact about output** - Show the exact format needed
5. **Expect failure** - First draft won't work
6. **Each failure = instruction** - Add fixes until it works

---

*The 325-line prompt wasn't written in one sitting. It was built from a screenshot of a form, through 5-10 iterations of testing and fixing. Your first prompt will suck. That's fine. Keep iterating.*
