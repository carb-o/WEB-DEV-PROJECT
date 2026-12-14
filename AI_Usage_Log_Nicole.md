# AI Collaboration Record: Nicole, UseCase_Nicole.md

**How to use this template:** Each team member keeps their own copy and fills it in **themselves**. Record what really happened, including rejected AI output. Don't let an AI write your evaluations, self-check or peer review. Those parts must be your own judgement. Delete these instruction lines before you submit.

| Field | Your answer |
| --- | --- |
| Student name | Nicole  |
| Admin number | 251291F |
| Feature / use case | UC-02: Choose Trusted Supporters and What They Can See |
| Submission file | UseCase_nicole.md |
| Date range of AI use | 3-13 Dec |

## 1. AI tools used

| Tool (name and version/model) | Access method (web, app, IDE) | What I used it for | Dates used |
| --- | --- | --- | --- |
| Google Gemini  | Web  | Reviewing UC-02 against the Week 9 rubric, drafting supporter account and guardian family-admin updates (v0.4), and refining flows, rules, and routes, | 9-12 Dec |
| Figma  | Web  | Creating and updating Feature 2 laptop web wireframes (2A–2O) and Nurul's user journey | 10-13 Dec |
| Google Docs | Web  | Updating the Member 2 tab and syncing changes with teammates  | 10-13 Dec |
| Google Gemini   | Web  | Cross-checking UC-02 against Project Guidebook v2.5 rubrics, removing leftover big-payment alert fields to match UC-01/UC-04, and checking database/route consistency  | 13 Dec |

## 2. Section-by-section AI involvement

Mark every section of your use case. Use one of: **None** (written fully by me), **Assisted** (AI gave ideas or a draft that I substantially rewrote), **Generated then edited** (AI text kept with my edits), **Generated, kept as-is**.

| Use case section | AI involvement | Tool | What I changed, and why |
| --- | --- | --- | --- |
| Goal | Assisted  | Google Gemini | I came up with the core concept of role-based supporters (basic, trusted, guardian) inspired by CPF's Trusted Contact service and rewrote the entire Goal section in my own words to focus on scam prevention, role-based alert sharing, and user privacy and control.  |
| Actors and stakeholders | Assisted  | Google Gemini  | Rewrote the actor descriptions in my own words (including supporter ThinkFirst accounts and guardian family-admin limits) and updated the Deputy stakeholder note to refer to payment-related help requests.  |
| Scenario | Generated then edited  | Google Gemini | Kept the scenario draft with my edit replacing Kak Aini's "big payments" toggle with "Tell her when I change my level"  |
| Pre/postconditions | Assisted  | Google Gemini  | Rewrote all preconditions and postconditions in my own words to state the 3-supporter limit, email invite requirement, and audit logging clearly.  |
| Main flow | Assisted  | Google Gemini  | Rewrote Steps 1–12 in my own words, removed the big-payment toggle in Step 5, and kept the priority drag order (Step 7) and supporter sign-up/Telegram linking flows.  |
| Alternate flows | Generated then edited  | Google Gemini  | Kept the v0.4 draft and rewrote Row A3 so deputy guidance refers to leaving "Tell them when I tap Ask my helper" turned off instead of big-payment alerts. |
| Exception flows | Generated then edited | Google Gemini  | Reviewed and kept the v0.4 exception table covering guardian boundaries (E6), Telegram-to-email fallback (E8), 24-hour code expiry (E10), and drag-list priority (E11). |
| Business rules | Generated then edited | Google Gemini  | Reviewed and kept BR1–BR13 enforcing opt-in defaults, privacy limits, separate supporter accounts, and GuardianActionLog transparency. |
| Data model | Generated then edited | Google Gemini  | Removed alert_big_payment from ConsentSetting to match UC-01/UC-04 and separated ConsentAudit and GuardianActionLog. |
| Flask routes | Generated then edited | Google Gemini  | Reviewed and kept the v0.4 CRUD, invite, /helping, and guardian family-admin routes. |
| User journey | Generated then edited | Google Gemini & Figma  | Kept Nurul's v0.4 journey table and updated Stage 3 to match the revised consent toggles. |
| Structured AI prompt | Generated then edited | Google Gemini  | Updated the prompt specification to remove big-payment references and include GuardianActionLog, the new guardian/helper routes, and wireframe screens 2A–2O (including 2A-paused, 2B2, and 2B3). |

## 3. Prompt log

Record each significant prompt. Copy the prompt exactly, or attach a screenshot or link.

### Prompt 1

  - ****Date:** 3 Dec**
  - ****Tool:** Google Gemini**
  - ****Prompt (verbatim): “**read the problem statement and project guide, i am working on member 2 feature (trusted supporter and consent management, UC-02) with CRUD operations using Flask and SQLite. based on our team draft, how should i structure my roles, privacy rules, and base flows so PWIDs stay in control”**

  - ****Summary of AI output:** Reviewed the problem statement (protecting PWID privacy and independence) and the Flask/SQLite CRUD requirements, and outlined the base structure for UC-02 using three supporter roles (basic, trusted, guardian) inspired by CPF's Trusted Contact service, opt-in alert toggles starting OFF, and SQLite tables for Supporter, ConsentSetting, and ConsentAudit**
  - **Decision:** Modified
  - ****Reason for decision:** The base CRUD and opt-in structure fit the project guide, so I rewrote the Goal, Actors, Pre/Postconditions, and Main Flow in my own words to make sure the language for Nurul was simple, non-judgemental, and clearly showed what helpers "will know" versus "will never see”**
  - ****What I did next:** Rewrote and edited Sections 1–8 of UC-02 in my own words and expanded the supporter account and guardian rules in Prompts 2 and 3**

### Prompt 2

  - ****Date:** 9 Dec**
  - ****Tool:** Google Gemini (Web)**
  - ****Prompt (verbatim): “**every helper should have their own ThinkFirst account when they accept an invite so they can sign up or log in, view a People I help page, and connect Telegram in one place. update my UC-02 actors, main flow, business rules, data model, and routes”**

<!-- end list -->

  - ****Summary of AI output:** Updated the Supporter actor description, Steps 10 and 12 of the main flow, Alternate Flow A1 (for supporters who already have an account), Business Rules BR10–BR11, supporter_user_id on the Supporter table, and routes /helping and /helping/<supporter_id>/leave**
  - **Decision:** Modified
  - ****Reason for decision:** The account-linking logic fit my idea, but I also added a cap of up to 10 users helped per supporter account and a wrong-email warning (Figma 2K) in A1 in case a helper is logged into a different account when opening an invite link**
  - ****What I did next:** Updated UC-02 v0.4 and added Figma screens 2F–2K.**

### Prompt 3

  - ****Date:** 10 Dec**
  - ****Tool:** Google Gemini (Web)**
  - ****Prompt (verbatim):** "For the Guardian role, I want them to act like a family admin who can invite, pause, or remove helpers, unlock the account, or send a PIN reset link—but they should never see private checks or chats. For Learning users it applies right away, while Guided and Independent users must approve it first, and every action shows up in a What Mum changed log."**

  - ****Summary of AI output:** Drafted guardian family-admin permissions in Section 2 and Section 9e, Business Rules BR12–BR13, GuardianActionLog, and the /guardian/<user_id>/helpers, /me/guardian-log, and /me/guardian-requests/<id>/approve routes.**
  - **Decision:** Modified
  - ****Reason for decision:** I wanted to make sure a guardian still cannot change their own role or consent settings (E6) and that PWIDs always see every guardian action in plain language so it never feels like hidden surveillance.**
  - ****What I did next:** Refined BR3, BR12, BR13, and E6, and created Figma screens 2L–2N**

### Prompt 4

  - ****Date:** 11 Dec**
  - ****Tool:** Google Gemini (Web) & Figma**
  - ****Prompt (verbatim):** “Based on my updated UC-02 flows, list out the low-fidelity mobile wireframe screens (390 x 844) I need from 2A to 2N with plain language, picture cards for roles and toggles, and clear mapping to every step and exception flow."**

  - ****Summary of AI output:** Generated a structured screen breakdown (2A–2N) covering the helper list, role cards, all-OFF consent toggles, priority drag order, "will know / will never see" summary, invite/sign-up/Telegram screens, guardian family-admin screens, and error states.**
  - **Decision:** Accepted with layout refinements in figma
  - **Reason for decision:** Having a clear screen-by-screen plan ensured every flow (8.1–8.12, 9a–9e, A1–A7, E1–E11) had a matching screen in our shared Figma prototype.
  - ****What I did next:** Built and refined the 2A–2N screens in Figma with large tap targets and non-judgemental wording.**

### Prompt 5

  - ****Date:** 13 Dec**
  - ****Tool:** Google Gemini (Web)**
  - ****Prompt (verbatim):** “take a look and tell me if anything is missing from my section (member 2, nicole)”**

<!-- end list -->

  - ****Summary of AI output:** Reviewed my rewritten UC-02 draft against the rest of the team document and identified four gaps: GuardianActionLog was missing its own schema line in Section 14, Section 2 referenced (UC-04 10e) instead of (UC-04 10c/10d), old draft changelog notes were still at the top, and alert_big_payment needed to be checked against Jovan's UC-01 updates.**
  - **Decision:** Accepted
  - ****Reason for decision:** Catching the missing GuardianActionLog table and cross-reference mismatch ensured my data model matched my routes and business rules.**
  - ****What I did next:** Separated ConsentAudit and GuardianActionLog in Section 14 and fixed the UC-04 step reference.**

### Prompt 6

  - ****Date:** 13 Dec**
  - ****Tool:** Google Gemini (Web)**
  - ****Prompt (verbatim):** “we removed the “big payments” so according to that and the rubrics, do i have anything else missing or do i have any irrelevant things about the big payments still included?”**

  - ****Summary of AI output:** Cross-checked UC-02 against Project Guidebook v2.5 (Week 9 Band A criteria) and Jovan's 13 Dec UC-01 update, listing all remaining "big payment" references to remove (Sections 2, 3, 4, 8, 10 A3, 14 ConsentSetting, and 17) and aligning /register and /login routes.**
  - **Decision:** Accepted
  - **Reason for decision:** Removing alert_big_payment keeps UC-02's database schema and toggles 100% consistent with UC-01 and UC-04, where payment-check Stops now trigger standard help requests.
  - ****What I did next:** Removed all "big payment" references across UC-02 and updated Section 17.**

### Prompt 7

  - ****Date:** 13 Dec**
  - ****Tool:** Google Gemini (Web)**
  - ****Prompt (verbatim):** “what about in section 10"**

  - ****Summary of AI output:** Showed how to update Alternate Flow A3 in Section 10 so that when a user with a court-appointed deputy leaves "Tell them when I tap Ask my helper" turned off, the system shows a helpful note explaining that payment-check Stops also send a help request.**
  - **Decision:** Accepted
  - ****Reason for decision:** It matched my opt-in rule (BR1, where toggles start OFF) and aligned deputy alerts with the updated help-request flow.**
  - ****What I did next:** Updated Row A3 in Section 10.**

## 4. Evaluation of AI output

For each issue you found in AI output, record how you checked it.

| # | Section | AI said / produced | Problem found (accuracy, bias, missing case, unsuitable for PWIDs, privacy, not matching brief) | How I verified (source, MINDS input, test, teammate) | Action taken |
| --- | --- | --- | --- | --- | --- |
| 1  | Actors & Main Flow (v0.3 draft) | Initial draft assumed supporters did not create a ThinkFirst account and only interacted via invite links | Missing case / logic gap: Supporters needed their own account to log into a supporter dashboard, manage multiple PWIDs they assist, and leave a support role if needed | Walkthrough of supporter user flows and team integration check  | Redesigned v0.4 so accepting an invite leads to sign-up or log in (supporter_user_id, BR10) and added the People I help page (2J). |
| 2 | Guardian role and Section 9e | Early draft risked giving guardians broad control without distinguishing user support levels | Privacy & PWID independence risk: Allowing guardians to change settings directly for independent adults would feel like surveillance and violate the brief | Checked against Problem Statement criteria 4 & 5 (privacy and levels of independence) | Restricted direct guardian changes to Learning users only, required explicit Yes / No user approval (2M) for Guided and Independent users and logged every action in "What Mum changed" (2N, BR13). |
| 3 | Consent toggles & Section 10 (A3) | Kept "Tell them when ThinkFirst stops a big payment" (alert_big_payment) and an earlier app-install alert | Not matching brief / teammate sync, Web apps cannot detect installed apps, and Jovan (UC01) and Angeline (UC04) removed the separate big payment alert because payment check Stops now send a regular help request | Cross-checked UC01 (13 Dec update) and UC04 (A5) with teammates | Removed both toggles from Section 8, Section 14 (ConsentSetting), and Section 17, and updated A3 to refer to help request alerts. |
| 4 | Section 14 (Data) & Section 17 (Prompt) | AI referenced GuardianActionLog in BR13 and /me/guardian log in Section 15, but omitted GuardianActionLog in Section 14 and left Section 17 on 2A–2L | Internal inconsistency between business rules, database schema, routes, and wireframe list | Manual line by line audit of Sections 12–17 against the Week 9 rubric | Added GuardianActionLog fields to Section 14 and updated Section 17 to list all 2A–2N screens and new routes. |

## 5. Rejected AI suggestions

List at least the most important suggestions you chose **not** to use.

| Suggestion | Why I rejected it |
| --- | --- |
| Phone-wide app-install alert toggle | Rejected because a Flask web app cannot technically detect what apps are installed on a user's phone, so promising this alert would be inaccurate. |
| Separate "big payment" alert toggle (alert_big_payment) | Rejected after syncing with UC01 and UC04, ThinkFirst cannot monitor bank/paynow apps directly and self reported payment check Stops already trigger a standard help request, so a duplicate toggle would confuse PWIDs. |
| Treating Siew Ling as a 5th persona | Rejected to stay consistent with our team's 4 personas (Darren, Nurul, Mdm Lim, Wei Ming) I kept Siew Ling strictly as a supporting character (Darren's mother and guardian). |
| Allowing guardians to edit Guided/Independent settings without asking | Rejected to protect PWID autonomy and avoid family conflict, for Guided and Independent users, guardian changes must wait for the user's explicit Yes approval (2M) and appear in "What Mum changed" (2N). |

## 6. Self-check

Tick each item only after you have checked it yourself, and add a short note.

  - ~~~~Every actor in my flows appears in the Actors table. Note: Verified all 8 actors (User, Supporter, Guardian, Setup helper, Gmail SMTP, Telegram Bot API, Deputy, Admin) in Section 2 match Sections 8–11.~~~~
  - ~~~~Every alternate and exception flow refers to a real step in the main flow. Note: checked all A1–A7 and E1–E11 step references against Section 8 (1–12) and Section 9 (9a–9e).~~~~
  - ~~~~Pre/postconditions are testable. Note: confirmed login state, active helper count (less than 3), email format, and database records (Supporter, ConsentSetting, ConsentAudit, GuardianActionLog) can be tested directly.~~~~
  - ~~~~Wording for PWIDs is simple and non-judgemental. Note: rewrote Sections 1 to 8 in plain language with picture cards and explicit "will know" and "will never see" summaries.~~~~
  - ~~~~Privacy rules match the team's consent model (UC-02). Note: enforced opt in defaults (BR1), zero access to private chats/photos/location (BR2) and full guardian transparency (BR12–BR13).~~~~
  - ~~~~My data fields and routes match what teammates' features expect. Note: Removed alert_big_payment to match UC01/UC04, aligned /register and /login and ensured helper priority feeds UC03 escalation.~~~~
  - ~~~~Facts and statistics I quote are checked against a real source. Note: Checked our CPF Trusted Contact design inspiration and verified our Business Needs Need 4 case against The Star (1 Mar 2025), noting the Singapore PWID data gap for MINDS validation.~~~~
  - ~~~~I can explain every part of this use case without the AI. Note: I designed the core role/consent logic, rewrote Sections 1 to 8 in my own words and reviewed every database table, route, and Figma screen.~~~~

**Self-reflection (3-5 sentences, my own words):** What did AI help with most? Where was it wrong or weak? What would I do differently?

I did the design of this project around the privacy and independence of PWID. Using AI mainly helped me structure everything around my ideas better. It was also very helpful in spotting cross checking the features if there was any mismatched or missing. However, AI could not judge real world PWID boundaries, so I had to manually review and rewrite with my judgement. What I would do differently is log my prompts right after each work session as I used multiple chats and it was hard and took a lot of time to find all towards the end.

## 7. Peer review

To be filled in by a teammate who reviewed this use case.

| Field | Answer |
| --- | --- |
| Reviewer name | Angeline |
| Date reviewed | 13/12/26 |

| # | Section | Reviewer comment | Author response | Resolved? (Y/N) |
| --- | --- | --- | --- | --- |
| 1 | Section 2 (Actors: Guardian) | Update the cross-reference '(UC-04 10e)' to match the actual account deletion step in UC-04 (10c/10d) | Updated the cross-reference in Section 2 (Guardian) to (UC-04 10c) to match the account deletion step. | Y |
| 2 | Section 12 (BR13) & Section 14 (Data) | GuardianActionLog is mentioned in BR13 and used by /me/guardian-log, so add its table fields to Section 14 | Added the full GuardianActionLog table schema and fields to Section 14 (Data). | Y |
| 3 | Section 15 & Section 17 (Structured AI prompt)   | Add the new guardian helper/request routes (/guardian/<user_id>/helpers, /me/guardian-log) to the ROUTES: line in Section 17 so it matches Section 15. | Added /guardian/<user_id>/helpers, /me/guardian-log, and the guardian request approval/decline routes to ROUTES in Section 17 | Y |

**Reviewer's overall comment:** It is a super solid and thorough use case overall. Her role table (showing basic, trusted and guardian), section 5-9 are all written clearly and easy to understand. The cross-links with UC-03 priority escalation and my UC-04 support levels are very clear and respectful of PWID privacy. In sections 9a, 9e, BR8 and BR13, letting the PWID preview supporter screens and see every guardian action in plain words would make them feel real trust and not feel like surveillance or that they are being babied.This is good as PWID would still feel independent and able to have freedom using their phones. Her edge cases (falling back to email if Telegram is blocked E8) are also really well thought out.

## 8. Declaration

I confirm that this record honestly describes how I used AI tools for this submission, and that the evaluations, self-check and reflection above are my own.

Signature: Nicole Date: 13/12/2026
