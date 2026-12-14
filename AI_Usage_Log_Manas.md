# AI Collaboration Record: Manas, UseCase_Manas.md

| Field | Your answer |
| --- | --- |
| Student name | Manas |
| Admin number | 251340Q |
| Feature / use case | UC-03: Help requests & alerts  |
| Submission file | UseCase_Manas.md |
| Date range of AI use | 10-12 Dec |

## 1. AI tools used

| Tool (name and version/model) | Access method (web, app, IDE) | What I used it for | Dates used |
| --- | --- | --- | --- |
| Claude Sonnet 5.5 (Anthropic) | Web: (claude.ai chat) with the Google Docs connector and the Figma connector | Reviewing the team document and project rubric, drafting and refining my UC-03 (Member 3) use case, and generating initial layout drafts (3T to 3X) for Feature 3 wireframes.  | 9,11,12,13 Dec 2026 |
| Figma, edited by Claude through the Figma connector (no Figma AI features used, as far as the project shows) | Web: Figma file "ThinkFirst – Web App Wireframes (Flask)", plus an earlier phone and laptop file | Generating the Feature 3 (help requests & alerts) wireframes and the user journey map, then revising them | 9,11,12,13 Dec 2026 |
| Google Docs, edited by Claude through the Google Docs connector | Web: team doc "ThinkFirst Use Cases" | Structuring the initial draft of UC-03 (v0.3) aligned with the 9 Dec rubric, which I then reviewed and finalized for my section.  | 9,11,12,13 Dec 2026 |

## 2. Section-by-section AI involvement

Mark every section of your use case. Use one of: **None** (written fully by me), **Assisted** (AI gave ideas or a draft that I substantially rewrote), **Generated then edited** (AI text kept with my edits), **Generated, kept as-is**.

| Use case section | AI involvement | Tool | What I changed, and why |
| --- | --- | --- | --- |
| Goal | Generated then edited | Claude | Focused the goal on letting Darren ask Siew Ling for help without typing (using 4 picture choices) and keeping him in control of his request with clear, simple status updates  |
| Actors and stakeholders | Generated then edited | Claude | Defined Darren (requester), Siew Ling (primary supporter, Helper #1), Ms Tan (next helper, Helper #2), and external channels/services (Telegram Bot API, Gmail SMTP backup, and the 1799 ScamShield Helpline) added after teacher feedback.  |
| Scenario | Generated then edited | Claude | Framed the scenario around Darren asking for help when unsure about a message using 4 picture choices (3A), Siew Ling seeing and handling the request (3E-3F) via quick replies ("Don't tap the link", "Don't send any money", "I'll call you"), simple status wording (New / I'm on it / Sorted), and a non-shaming cancel pop-up (3D: "That's okay! Siew Ling will be told you are safe.").  |
| Pre/postconditions | Generated then edited | Claude | Added preconditions requiring Darren to have an allowed supporter linked from Feature 2 (or directed to 3S "No supporter yet" to add one) and supporter phone alerts configured in 3H ("How should we reach you?" via Telegram /start code and backup email), plus postconditions recording request status/outcome.  |
| Main flow | Generated then edited | Claude | Updated the flow so Darren initiates (3A) or edits (3C) his request, supporter receives a Telegram alert (3I) with "I'll call you" (3J) / "Can't now" (3K) actions, updates status/quick reply on the supporter dashboard (3E-3F), and closes the request (3G) once sorted.  On 13 Dec, after a second review, I changed step 4 so the attach toggle is off by default, even when launched from a warning. |
| Alternate flows | Generated then edited | Claude | Added shame-free Cancel (3D), editing a request (3C), pre-filled requests from Feature 1 checks (3O), single active request view (3P), Learning-level auto-routing to first helper (3Q), Telegram bot chat request/status flows (3M-3N, 3R), and calm/collaborative states (3T "Someone is rushing me", 3X "Do it together", 3V "Next-day check-in", 3W "Helper nudge").  On 13 Dec I added A7 (asking for help in the Telegram bot and staying in the chat) and noted in A5 that attach is off by default. |
| Exception flows | Generated then edited | Claude | Added teacher-feedback escalation rules (3L): Gmail SMTP backup if Telegram fails (3H), automatic escalation at 10 min to Helper #2 (Ms Tan handover screen 3U), checking Helper #3 at 20 min, and instructing Darren to call 1799 ScamShield Helpline if nobody answers by 30 min.  On 13 Dec I added E10: if a user deletes a check that a help request points to, the request is kept and the link is cleared. |
| Business rules | Generated then edited | Claude | Kept notifications on free tiers (Telegram Bot API + Gmail SMTP, no SMS), enforced privacy by showing supporters only what Darren consented to share (never Darren's raw messages, noted on 3E & 3I), and limited Darren to one active request (3P).  On 13 Dec I added to BR2 that the attach toggle is off by default, even from a warning. |
| Data model | Generated then edited | Claude | Mapped out the help_requests SQLite table (id, user_id, reason, voice_note_path, safety_check_id, attach_consent, status, outcome, supporter_note, quick_reply, handled_by, timestamps) and added the notifications table (channel, status, sent_at, responded_at) after teacher feedback.  On 13 Dec I noted that safety_check_id is set to NULL when a check is deleted and that attach_consent is off by default. |
| Flask routes | Generated then edited | Claude | Structured CRUD routes (GET /help/new, POST /help, GET /help/, GET /help//edit, GET /helper/requests, GET /helper/requests/, /ack, /reply, /cancel, /handle) plus Telegram webhook (POST /telegram/webhook) and email token routes (GET /n//ack and /decline).  |
| User journey | Generated then edited | Claude (text) and Figma via Claude (map) | Aligned the end-to-end journey across all screens 3A-3X, connecting web CRUD (3A-3G), notification settings & escalation (3H-3L), Telegram bot screens (3M-3N), cross-feature links (3O-3S), and pressure/handover/check-in screens (3T-3X).  |
| Structured AI prompt | Generated then edited | Claude | Updated the prompt specifications to include all 24 screens (3A-3X), the 4 picture choices, privacy disclaimers, free-tier Telegram/Gmail notification rules, and the 10/20/30-minute escalation timeline.  On 13 Dec I added that attach is off by default. |

## 3. Prompt log

Record each significant prompt. Copy the prompt exactly, or attach a screenshot or link.

### Prompt 1

  - ****Date:** 3 Dec 2026**
  - ****Tool:** Claude (claude.ai project)**
  - ****Prompt (verbatim):****
  - ****Summary of AI output:** Reviewed the problem statement and project guide, and suggested building Feature 3 around a simple request-and-response loop where Darren asks a trusted supporter for help using picture choices instead of typing, paired with basic status tracking and SQLite CRUD routes.**
  - ****Decision:** Accepted**
  - ****Reason for decision:** Matched the project guide's Flask/SQLite requirements and kept the core flow accessible for PWIDs without overcomplicating the starting point.**
  - ****What I did next:****

### Prompt 2

  - ****Date:** 9 Dec 2026**
  - ****Tool:** Claude, Figma through Claude**
  - ****Prompt (verbatim):****
  - ****Summary of AI output:** Generated the initial Feature 3 web screens (3A–3G) with 4 picture choices, simple status labels, supporter dashboard views, and a standard cancel confirmation pop-up.**
  - ****Decision:** Modified**
  - ****Reason for decision:** The initial component spacing felt cramped and messy for PWIDs, and the cancel message needed warmer, non-shaming wording so Darren isn't punished for false alarms.**
  - ****What I did next:** Adjusted the spacing and layout hierarchy in Figma, and updated the cancel pop-up (3D) to say "That's okay! Siew Ling will be told you are safe."**

### Prompt 3

  - **Date:** 12 Dec 2026
  - **Tool:** Claude (claude.ai project)
  - **Prompt (verbatim):**
  - **Summary of AI output:** Proposed phone alerts via Telegram and email/SMS plus escalation steps when a helper does not reply quickly.
  - **Decision:** Modified (rejected SMS and switching away from email backup)
  - **Reason for decision:** SMS costs money and breaks our free-tier rule, and the team decided to keep email as the consistent backup channel alongside Telegram while ensuring raw messages are never exposed.
  - **What I did next:** Built screens 3H–3L ("How should we reach you?", Telegram alert views, and the 10-min Helper #2 / 20-min Helper #3 / 30-min 1799 ScamShield Helpline escalation rule).

### Prompt 4

  - **Date:** 12 Dec 2026
  - **Tool:** Claude (claude.ai project)
  - **Prompt (verbatim):**
  - **Summary of AI output:** Outlined options to let supporters edit/delete requests or auto-close unanswered requests after a set time.
  - **Decision:** Rejected
  - **Reason for decision:** Darren should stay in control of his own request CRUD, and auto-closing unanswered requests risks leaving him unsupported during a scam.
  - **What I did next:** Kept create/edit/cancel under Darren's flow and used the 10/20/30-minute escalation flow to 1799 instead.

### Prompt 5

  - ****Date: 12 Dec 2026****
  - ****Tool: Claude, Figma through Claude****
  - ****Prompt (verbatim):****
  - ****Summary of AI output: Created cross-feature screens for pre-filling from a safety check (3O), single active request view (3P), Learning-level auto-routing to the first helper (3Q), and no supporter linked (3S).****
  - ****Decision: Accepted****
  - ****Reason for decision: Covered missing entry and empty states cleanly without letting Darren submit when no supporter is linked or juggle multiple active requests at once.****
  - ****What I did next: Added screens 3O–3S into the Feature 3 Figma canvas and linked them to the request and chat flows.****

### Prompt 6

  - **Date:** 12 Dec 2026
  - **Tool:** Claude, Figma through Claude
  - **Prompt (verbatim):**
  - **Summary of AI output:** Generated screens 3T–3X covering "Someone is rushing me" (3T), handover to the next helper (3U), "Do it together" (3X), "Next-day check-in" (3V), and "Helper nudge" (3W).
  - **Decision:** Modified
  - **Reason for decision:** Screen 3U initially showed Siew Ling in the top bar instead of the next helper, Ms Tan, which contradicted the handover text and flow.
  - **What I did next:** Changed the top bar on screen 3U to show Ms Tan and verified the handover state across the flow.

### Prompt 7

  - **Date:** 12 Dec 2026
  - **Tool:** Claude (claude.ai project)
  - **Prompt (verbatim):**
  - **Summary of AI output:** Generated Telegram bot screens 3M ("Ask for help in the bot"), 3N ("Help status in the bot"), and 3R ("My help request in chat").
  - **Decision:** Modified
  - **Reason for decision:** Needed the bot buttons, quick replies, and cancel/status actions to match the 4 picture choices and single active request rules on the web app.
  - **What I did next:** Aligned screens 3M, 3N, and 3R with the web request flow and status updates.

### Prompt 8

  - **Date:** 12 Dec 2026
  - **Tool:** Claude, Google Docs through Claude
  - **Prompt (verbatim):**
  - **Summary of AI output:** Drafted the section-by-section AI involvement entries covering Goal, Actors, Scenario, Pre/postconditions, Main/Alternate/Exception flows, Business rules, Data model, Flask routes, User journey, and Structured AI prompt.
  - **Decision:** Accepted
  - **Reason for decision:** Accurately captured the Feature 3 design notes, CRUD/webhook routes, SQLite tables, and screen updates across all sections.
  - **What I did next:** Pasted the completed entries into Section 2 of the AI log.

## 4. Evaluation of AI output

For each issue you found in AI output, record how you checked it.

| # | Section | AI said / produced | Problem found (accuracy, bias, missing case, unsuitable for PWIDs, privacy, not matching brief) | How I verified (source, MINDS input, test, teammate) | Action taken |
| --- | --- | --- | --- | --- | --- |
| 1 | Figma wireframes | Generated initial layout elements tightly packed together with messy alignment across the screen.  | **Usability / layout clutter:** The spacing felt too cramped and messy, making the screen hard to read and navigate.  | Reviewed the wireframe visually in Figma and checked the spacing between components against a clean mobile layout.  | Manually adjusted the spacing, reorganized the components into a cleaner hierarchy, and decluttered the screen so it is easier to follow.  |
| 2 | Handover screen (3U)  | Built screen 3U with Siew Ling shown as the logged-in user in the top bar.  | **Accuracy / logic mismatch:** Contradicted the screen text and user flow, which is meant for the next helper, Ms Tan.  | Checked the screen copy and user flow against the intended handover state.  | Updated the top bar in Figma to show Ms Tan and aligned the screen state with the flow.  |
| 3 | Notification and escalation flow (3H–3L)  | Initial draft relied only on the web dashboard without phone alerts, backup channels, or escalation rules if a helper missed a request.  | Missing case / privacy & usability: Supporters are not on the web dashboard 24/7, and alerts needed to reach their phones quickly while still keeping Darren's raw messages private.  | Reviewed teacher feedback and checked free-tier messaging limits with teammates.  | Added Telegram Bot API as the primary phone alert (3H–3I) with Gmail SMTP backup, enforced privacy disclaimers on alerts, and built the 10/20/30-minute escalation timeline to Ms Tan and 1799 (3L)  |
| 4 | Cancel request pop-up (3D)  | Generated a standard confirmation pop-up with plain, robotic cancel wording.   | Unsuitable for PWIDs / tone: Standard cancel prompts can make users feel guilty or anxious about raising a false alarm.  | Reviewed the user journey against PWID accessibility and emotional reassurance needs.  | Rewrote the pop-up message to be warm and non-shaming ("That's okay! Siew Ling will be told you are safe.") so Darren feels comfortable cancelling false alarms.  |
| 5 | Calm & collaborative screens (3T, 3X)  | Initial screens focused only on submitting and tracking requests asynchronously without real-time support during high-pressure moments.  | Missing case / usability: Users being rushed by scammers need an immediate screen to show or use while waiting, plus a guided step-by-step view when solving the issue together with a helper.  | Checked the flow against real-world scam pressure scenarios and rubric requirements.  | Added screen 3T ("Someone is rushing me" with a clear "Please wait. I need to ask my helper first." card) and screen 3X ("Do it together" step checklist synced with Siew Ling).  |
| 6 | Cross-feature entry & empty states (3O, 3S)  | Assumed users always start from the main Feature 3 form with a supporter already linked.  | Missing case / logic gap: Users coming from a Feature 1 STOP result had to re-enter details, and new users without a supporter linked had no clear next step.  | Tested the end-to-end navigation across Features 1, 2, and 3 in Figma.  | Added screen 3O to auto-fill reason and notes from Feature 1 checks, and screen 3S ("No supporter yet") to disable the form and guide Darren to add a supporter first  |
| 7 | Attach default (step 4, A5, BR2, data model) | The UC-03 draft turned attach on by default when a request started from a Stop warning. | Privacy: it could share the full message or voice note. UC-01 and UC-02 limit sharing to the link and reason unless the user chooses more. | A second AI review (my friend's Claude Pro) compared UC-03 with UC-01, UC-02 and UC-04; Claude then re-read step 4, A5, BR2 and the data model to confirm the wording. | Attach is now off by default everywhere UC-03 mentions it. The link and reason still go to trusted helpers (13 Dec). |
| 8 | Deleted checks (data model, new E10) | safety_check_id was a nullable FK with no rule for what happens when the check is deleted. | Missing case: a help request could point to a check that no longer exists. | The second review, then Claude read the UC-03 data model and exception table to confirm there was no rule for this. | Added E10: the request is kept, the link is cleared (safety_check_id set to NULL) and the alert shows "This check was deleted". Jovan needs to add the matching rule in UC-01. |
| 9 | Main flow (bot users) | The main flow only covered the website. | Missing case: UC-01 alternate flow A3 and the Figma user journey (touchpoints 1O and 3B) say bot users stay in the Telegram chat. | The second review, then Claude read the Figma user journey map and the UC-01 and UC-03 tabs. | Added A7 (asking for help in the Telegram bot and staying in the chat). |
| 10 | Cross-feature gaps (webhook route, phone numbers, voice notes) | The draft relied on one shared bot route, a phone number for the Call button, and Telegram voice notes that always play. | Missing cases: /telegram/webhook is used by UC-01, UC-02 and UC-03 with no owner; UC-02 and UC-04 make phone numbers optional but the Call button needs one; Telegram sendVoice accepts only OGG with OPUS, MP3 or M4A. | Claude searched the UC-01, UC-02, UC-03 and UC-04 tabs and the Telegram Bot API documentation. | Noted, not changed in UC-03 yet. To raise with the team. |

## 5. Rejected AI suggestions

List at least the most important suggestions you chose **not** to use.

| Suggestion | Why I rejected it |
| --- | --- |
| **Picture and voice replies**  | **Privacy and complexity:** Adding media uploads introduces moderation and privacy risks for users, while text-based quick replies keep the interface faster and less cluttered.  |
| **Blurred screenshots**  | **Low user value:** During flow testing, blurred previews added visual noise without helping users verify their actions. Clear confirmation states worked better  |
| **Automated AI scam replies sent directly to Darren without helper review**  | **Safety and human-in-the-loop focus:** Feature 3 is specifically meant to connect Darren with a trusted human supporter (Siew Ling or Ms Tan) for personal reassurance, rather than letting an AI answer on its own.  |
| **Auto-closing help requests after a set timer when no reply is sent**  | **Safety and duty of care:** Simply timing out and closing an unanswered request would leave Darren stranded during a potential scam, so we built the 10/20/30-minute escalation flow to the next helper and the 1799 helpline instead (3L).  |

## 6. Self-check

Tick each item only after you have checked it yourself, and add a short note.

  - ~~~~Every actor in my flows appears in the Actors table. Note:~~~~
  - ~~~~Every alternate and exception flow refers to a real step in the main flow. Note:~~~~
  - ~~~~Pre/postconditions are testable. Note:~~~~
  - ~~~~Wording for PWIDs is simple and non-judgemental. Note:~~~~
  - ~~~~Privacy rules match the team's consent model (UC-02). Note:~~~~
  - ~~~~My data fields and routes match what teammates' features expect. Note:~~~~
  - ~~~~Facts and statistics I quote are checked against a real source. Note:~~~~
  - ~~~~I can explain every part of this use case without the AI. Note:~~~~

**Self-reflection (3-5 sentences, my own words):** What did AI help with most? Where was it wrong or weak? What would I do differently?

AI helped most by quickly reading the other features and generating connected ideas and wireframes across screens 3A–3X. However, it made several mistakes, it initially placed screens in the wrong section, accidentally deleted two frames it didn't create, and had small UI and logic bugs like cramped spacing and showing Siew Ling instead of Ms Tan on screen 3U. I also had to reject its suggestions for paid SMS alerts and switching away from email to stay within our free-tier limits and team workflow. Next time, I would ask AI to show the ending output before editing Figma directly, back up existing frames first, and check every screen's logic before accepting the output.

## 7. Peer review

To be filled in by a teammate who reviewed this use case.

| Field | Answer |
| --- | --- |
| Reviewer name | Jovan |
| Date reviewed | 14/12/2026 |

| # | Section | Reviewer comment | Author response | Resolved? (Y/N) |
| --- | --- | --- | --- | --- |
| 1 | Member 3 tab (UC-03) — Version & Privacy  | The Member 3 tab is still marked v0.3 draft (with "Member3: please review..." at the top) and uses CallStep / feeling instead of the newer HelpStep / CheckIn tables, helper accounts (9f/9g), routes for 3T–3X, and the Section 18 Figma screen map. Please update it to v0.5 while keeping your 13 Dec fixes (attach toggle OFF by default even from a warning, and the deleted-check exception E10 setting safety_check_id to NULL), and clean up the empty rows in the Data and Routes tables.  | Updated the Member 3 tab to v0.5, removed the old draft header, switched table references to HelpStep and CheckIn, added helper accounts (9f/9g), 3T–3X routes, and the Section 18 screen map while keeping the 13 Dec attach-toggle and E10 (safety_check_id to NULL) fixes, and cleared empty rows in the Data and Routes tables.  | Y |
| 2 | Personas & route names (UC-03, AI log, Figma 3A–3X)  | UC-03's primary persona is Mdm Lim (Learning) with her cousin, but sections 9c-2, 9f, Section 16, your AI Usage Log, and the Figma screens still mix in Darren, Siew Ling, Ms Tan, and /helper/... routes. Please standardise everything to Mdm Lim, her cousin, her second helper, and /supporter/... routes.  | Standardised the persona and helper references across UC-03 (9c-2, 9f, Section 16), the AI Usage Log, and Figma (3A–3X) to Mdm Lim, her cousin, and her second helper, and updated routes to /supporter/....  | Y |
| 3 | Section 9, 11 & 14 (Routes, edge cases & numbering)  | (a) 9d step 3 allows users to delete closed requests, so add a POST /help/<id>/delete route to Sections 14 and 16. (b) Since Supporter.phone is optional in UC-02, add a fallback for when a helper has no phone number saved (hide the tel: Call button and show 1799 instead). (c) Move 9e back before 9f, and add HelpStep and CheckIn to the FEATURE: line in Section 16. (d) Optional but helpful for the guidebook: add a brief Python classes section (e.g. AlertChannel with TelegramChannel / EmailChannel).  | Added POST /help/<id>/delete to Sections 14 and 16 for 9d step 3, added the missing-phone fallback hiding tel: and showing 1799, reordered 9e before 9f, included HelpStep and CheckIn on the Section 16 FEATURE: line, and added a brief Python classes note (such as AlertChannel and TelegramChannel).  | Y |
| 4 | Figma Feature 3 (Design notes & Prototype flows)  | (a) Remove the outdated "Next: test if supporters want SMS..." bullet in Design notes since we don't use SMS, and add HelpStep, CheckIn, and the 3T–3X routes (matching HelpRequest/Notification naming). (b) Remove the extra Figma flow starting points on 3D, 3H, 3O, 3P, 3T, and 3U (Flow 1 / duplicate Feature 3 · Help... badges) so the team file stays one clean clickable flow for Week 9.  | Removed the outdated SMS note in Design notes, added HelpStep, CheckIn, and 3T–3X route names (HelpRequest/Notification style), and removed the extra flow starting points on 3D, 3H, 3O, 3P, 3T, and 3U so there is one clean Week 9 clickable flow.  | Y |

**Reviewer's overall comment:**

Very empathetic and well-thought-out design for Mdm Lim — the one-tap Help button with face photo, calm non-shaming cancel wording, preset quick replies, 10/20/30-minute escalation to 1799, and high-pressure flows (3T Someone is rushing me, 3U hand-over, 3X Do it together, 3V/3W next-day check-in) fit PWID needs really well. Good critical review in your AI log too (catching the 3U Ms Tan mismatch, rejecting paid SMS and auto-closing requests, and catching the attach-default privacy issue). Before Week 9 submission, please update the Member 3 tab to one clean version with your 13 Dec fixes kept, standardise personas/routes to Mdm Lim & /supporter/... across the doc and Figma, add the missing delete route and no-phone fallback, and complete Section 6 of your AI log.

## 8. Declaration

I confirm that this record honestly describes how I used AI tools for this submission, and that the evaluations, self-check and reflection above are my own.

Signature: Batchu Sai Manas Krishna  Date: 13 December 2026
