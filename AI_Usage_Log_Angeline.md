# AI Collaboration Record: Angeline, UseCase_Angeline.md

**How to use this template:** Each team member keeps their own copy and fills it in **themselves**. Record what really happened, including rejected AI output. Don't let an AI write your evaluations, self-check or peer review. Those parts must be your own judgement. Delete these instruction lines before you submit.

| Field | Your answer |
| --- | --- |
| Student name | Angeline Sim |
| Admin number | 262355N |
| Feature / use case | e.g. UC-04: Profile & level |
| Submission file | UseCase_<Name>.md |
| Date range of AI use | 9-12 Dec |

## 1. AI tools used

| Tool (name and version/model) | Access method (web, app, IDE) | What I used it for | Dates used |
| --- | --- | --- | --- |
| Google Gemini (Gemini 4 Hydrogen)  | WEB | Feature breakdown, CRUD planning, Flask/OOP architecture ideas, and use case structuring  | 9, 10, 12 Dec |
|   |   |   |   |

## 2. Section-by-section AI involvement

Mark every section of your use case. Use one of: **None** (written fully by me), **Assisted** (AI gave ideas or a draft that I substantially rewrote), **Generated then edited** (AI text kept with my edits), **Generated, kept as-is**.

| Use case section | AI involvement | Tool | What I changed, and why |
| --- | --- | --- | --- |
| Goal | Assisted | Google Gemini (Gemini 4 Hydrogen) | AI rewrote the 3 support level descriptions to match our personas, fixed "Independent" to say "No forced pause" to match Section 4, and split the password/PIN rules into clear bullets.  |
| Actors and stakeholders | None | Me | Written by me based on the team’s personas and UC-02 roles |
| Scenario | Generated then edited | Google Gemini (Gemini 4 Hydrogen) | Adjusted the story to fit Wei Ming's persona, the 3 picture questions, and Singapore's bank Money Lock guide so it feels realistic and respectful.  |
| Pre/postconditions | Assisted | Google Gemini (Gemini 4 Hydrogen) | Removed a leftover drafting note about where hashes are stored and clarified that account registration (User) happens before profile setup (Profile).  |
| Main flow | Generated then edited | Google Gemini (Gemini 4 Hydrogen) | I renumbered the steps as the were some duplicate update sections, I merged the previous 10b and 10c and standardized the routes from profile to me. I also removed any leftover AI draft tags. |
| Alternate flows | Generated then edited | Google Gemini (Gemini 4 Hydrogen) | I merged the previous flows as there were multiple and see which fits better, resulting to A6 and A7 which was added (Interrupted setup and Telegram) into the table. I also updated step numbers so every row will point to the main flow. |
| Exception flows | Generated then edited | Google Gemini (Gemini 4 Hydrogen) | I fixed E6 so that the PIN resets only use the user's password or verified email (never a helper/supporter, per UC-02 BR3) and aligned step numbers.  |
| Business rules | Generated, kept-as-is | Google Gemini (Gemini 4 Hydrogen) | Added Singapore PDPA privacy rules (BR5) and guardian permission limits (BR1) to match our teammate's UC-02 consent rules.  |
| Data model | Generated, kept-as-is | Google Gemini (Gemini 4 Hydrogen) | Added pay_check_on, LevelChangeLog, and clarified which security fields belong on User (UC-01/Auth) versus Profile.  |
| Flask routes | Generated and kept-as-is | Google Gemini (Gemini 4 Hydrogen) | Standardized all user profile routes under /me/* and checked that every CRUD operation has a matching route.  |
| User journey | None | - | Written fully by me based on Wei Ming's persona and our Figma user flow frames.  |
| Structured AI prompt | Generated, kept-as-is | Google Gemini (Gemini 4 Hydrogen) | Updated the FLOWS (1–10, A1–A7) and PIN reset constraints so the prompt matches the final version of my use case.  |

## 3. Prompt log

### Prompt 1

  - ****Date: 12 Dec****
  - ****Tool: Google Gemini****
  - ****Prompt (verbatim):** "need help with my web development project, Each project team to consist of 4 to 5 students. Each student is responsible for developing at least one feature. Each feature must include core functions (Create, Retrieve, Update, Delete — CRUD operations). Teams can come up with basic features such as, but not limited to: • Link/Message Safety Check Management • Trusted Supporter & Consent Management • Help Request / Alert Management • Profile & Support Level Management (PWID/Supporter) • Learning Content / Scam Awareness Management..."**

  - ****Summary of AI output:** Suggested dividing features across 4 to 5 students using Flask Blueprints, OOP model classes, SQLite tables, and additional features like search/filter and Excel export.**
  - **Decision:** Accepted / **Modified** / Rejected
  - ****Reason for decision:** The blueprint and OOP structure fits the brief but i narrowed it down to my part which is profile and support level management and skipped the Excel export that did not fit PWID users.**
  - ****What I did next:** Aligned my part (profile and support level) with my teammates’ use cases**

### Prompt 2

**Prompt 2 ():**

  - ****Date:****12 Dec 2026****
  - ****Tool:****Google Gemini****
  - ****Prompt (verbatim):** "im js gna ask u to help me section by section if u think that i should change anyt or write anyt by myself that u think is pretty simple lmk ill do it n i can use as my ai logs. help me with this section is there anyt i can improve to fit the rubrics better?"**

  - ****Summary of AI output:***Asked AI to review my UC-04 sections (Support Levels, Main/Alternate/Exception flows, Data Model, and Routes) against the rubric and check step numbering***
  - **Decision:** Accepted / **Modified** / Rejected
  - ****Reason for decision:** The table layout and step/route fixes made my use case clearer, but I adjusted the wording myself so it matched our Figma screens and UC-02 consent rules.**
  - ****What I did next:** Updated my Google Doc with the corrected routes and step numbers**

4. Evaluation of AI output

For each issue you found in AI output, record how you checked it.

| # | Section | AI said / produced | Problem found (accuracy, bias, missing case, unsuitable for PWIDs, privacy, not matching brief) | How I verified (source, MINDS input, test, teammate) | Action taken |
| --- | --- | --- | --- | --- | --- |
| 1 | **PWID suitability** | AI initially suggested external APIs (like VirusTotal) and generic app features  | Too complex for PWIDs and websites cannot see installed apps or bank apps | Project brief & MINDS/Singapore context | Removed app-install alerts and used self-reported checks + Money Lock guides instead.   |
| 2 | **Security rules** |  An earlier draft mentioned resetting a PIN in person with a setup helper (E6)  | Conflicted with UC-02 BR3 (supporters/helpers cannot reset a user's PIN | Teammate's UC-02 rules | Changed E6 so PIN resets only happen via the user's password or verified email link.   |
| 3 | **Formatting**  | AI left draft labels like (Your Custom Addition) and mismatched route names (/profile/* vs /me/*) | Did not match Section 15 Flask routes  | Manual cross-check of Sections 10–15 | Deleted draft tags and standardized all routes to /me/*.   |

## 5. Rejected AI suggestions

List at least the most important suggestions you chose **not** to use.

| Suggestion | Why I rejected it |
| --- | --- |
| Third-party URL scanning APIs (VirusTotal / Safe Browsing) |  Too technical for UC-04 (belongs more to UC-01) and doesn't fit PWID accessibility needs  |
| *Phone-wide app install monitoring*  | Rejected because a Flask web app cannot technically detect what apps are installed on a user's phone.   |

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

The AI helped with generating the ideas the most, helping me with checking my work and catching mismatched steps and routes in my document. It was weak when it came to empathizing with the PWDs as I had to change up what the app should say to still make them feel independent and not as a child. Next time, I would try to make sure that I have backup prompt logs in a document so i dont lose my chat history and while doing my work, I would make sure to do the AI usage log on the side to save more time.

## 7. Peer review

To be filled in by a teammate who reviewed this use case.

| Field | Answer |
| --- | --- |
| Reviewer name | Nicole  |
| Date reviewed | 13/12/2026 |

| # | Section | Reviewer comment | Author response | Resolved? (Y/N) |
| --- | --- | --- | --- | --- |
| 1 | Section 2 (Actors) & Section 12 (Heading) | Remove the leftover [COMMENT: Consider splitting Guardian into its own row/role...] in Section 2 since Guardian already has its own row, and rename Section 12 from 12. Business rules to 12. Exception flows & Business rules so the E1–E8 table has a clear heading. | Removed the leftover comment in Section 2 and updated the Section 12 heading  | Y |
| 2 | Section 14 (Data: Profile) | Clean up the LevelChangeLog line at the bottom of Section 14—currently the User (owned by UC-01/Auth) fields are pasted in the middle of LevelChangeLog, separating LevelChangeLog: from its id, user_id, old_level... columns. | Separated the User note onto its own line so LevelChangeLog and its fields stay together.  | Y |
| 3 | Section 15 (Flask routes) & Section 17 (Structured AI prompt) | Align /pay-check in Section 15 with /me/pay-check in Section 17, add the missing /login, /login/pin, and /forgot-password routes to ROUTES in Section 17, and add GuardianActionLog to Section 17's account-deletion cascade list so it matches Section 10c.4. | Updated Section 15 to /me/pay-check and added the login routes and GuardianActionLog to Section 17.  | Y |

**Reviewer's overall comment:** Really clear and well thought out use case overall. I like how Wei Ming's scenario and the Independent support level keep a respectful adult tone without feeling like a baby app, and splitting the password (for new devices and PIN resets) from the 6digit picture PIN (for quick login and risky actions like account deletion) makes a lot of sense for PWIDs. The 3 picture supported setup questions, the self reported "im about to pay someone" check with Singapore's bank Money Lock guide and the full cascade deletion in 10c are super practical. The integration with my UC-02 rules, especially only notifying supporters when alert_level_change is turned on, keeping guardian permissions scoped to Learning vs Guided/Independent users and logging guardian actions is also very consistent across both documents.

## 8. Declaration

I confirm that this record honestly describes how I used AI tools for this submission, and that the evaluations, self-check and reflection above are my own.

Signature: Angeline Sim Date: 13/12/26
