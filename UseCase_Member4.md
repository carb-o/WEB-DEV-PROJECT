# Use Case: Set Up My Profile and Support Level

| Field | Value |
| --- | --- |
| Use case ID | UC-04 |
| Feature | Profile and support level (Learning, Guided, Independent) |
| Owner | Member4 |
| System | ThinkFirst (Flask web app) |
| Primary persona | Wei Ming, 24, support level **Independent** |
| Other team personas used here | Darren (UC-01, Guided), Mdm Lim (UC-03, Learning) |
| CRUD entity | `Profile` (linked one-to-one to `User`) |
| Version / date | v0.5 draft, 10 Dec 2026 (guardian is the family admin; delete rules for helpers). v0.4, 9 Dec: rubric review fixes |

> **Draft note:** This is a starting draft. Member4 must review, rewrite in their own words where needed, and record every AI-assisted section in `AI_Usage_Log_Template.md`.

> **Changes on 10 Dec 2026:** the guardian is now the **family admin** for their user. They can unlock the account, send a password reset link to the user's own email and start a delete (10e), but never see the user's private data. Deleting an account now also removes the person's helper links to anyone they help, and those people are told (10d step 5, 10f). The site admin only updates scam rules and sees anonymous stats. Sign-up and log-in screens 4G to 4L and guardian/delete screens 4M to 4O were added in Figma. Password and PIN are now both used (see the next note). Member4 (Angeline): please review and log this in your AI usage log.

> **Changes on 10 Dec 2026, later: password and PIN.** Users have both. The **password** is set at sign-up (Figma 4G) and is used to log in on a new device and to reset the PIN. The 6-digit **PIN** (picture keypad) is set right after sign-up and is used for quick log-in on a device already used, and to confirm risky actions (delete account, change level). Helpers and guardians use the password only. `User` stores `password_hash` and `pin_hash`, both hashed with werkzeug. Changed: step 2, new step 3a, 10c, 10d, 10g, E2, E3, E6, new E9 and E10, BR7, data, routes and the AI prompt. New Figma screens 4P to 4R.

---

## 1. Goal

Let the user create and manage their profile, including name, language, accessibility preferences and support level. The support level changes how strongly ThinkFirst pauses and explains risks across every other feature (UC-01 to UC-03).

## 2. Actors

| Actor | Type | Description |
| --- | --- | --- |
| User (PWID) | Primary | Creates and edits their own profile |
| Setup helper | Secondary | Family member or MINDS staff who may help during first setup |
| Supporter (basic, trusted or guardian) | Secondary | Can **suggest** a support level change; cannot change it directly. A guardian (UC-02) is the **family admin**: can also help set up the account, unlock it, send a password reset link and start a delete (10e), and can change the level directly only for a Learning user. Never sees the user's checks, messages or location |
| Gmail SMTP | Secondary (external, free) | Sends the email verification link, the password reset link and the "you left" notice to supporters |
| Admin (site team) | Secondary | Updates scam rules and sees anonymous counts of users per support level only. Never sees a profile and cannot lock, unlock or manage accounts (UC-02 BR9) |

## 3. Stakeholders and interests

- **User:** wants the app to match their abilities, not treat them like a child.
- **Supporter:** wants enough protection for the user's real needs. A guardian (parent) wants to step in for a Learning-level child without taking away an older user's choice.
- **MINDS:** wants levels that roughly match how they already assess independence.
- **Other team members:** depend on the `support_level` value to adapt their features.

## 4. Support levels

| Setting | Learning | Guided | Independent |
| --- | --- | --- | --- |
| Example persona | Mdm Lim, 45 | Darren, 19; Nurul, 31 | Wei Ming, 24 |
| Explanation style | Picture + voice only | Picture + one sentence, optional voice | Picture + short reasons list |
| Pause on Stop result | No Continue button; asked to contact a helper (if none answers, the warning stays and they are pointed to the 1799 helpline) | 5-second forced pause, then can continue | No forced pause; asks "Are you sure?" once |
| Help button | Always on screen, large, with helper photo | On home and warning screens | On warning screens |
| Help request routing | Auto to priority-1 helper | User picks helper | User picks helper |
| "I'm about to pay someone" button | Large, on home screen | On home screen | In the menu |

These pauses work only inside ThinkFirst (the website and the Telegram bot). ThinkFirst cannot stop the user opening the original link in WhatsApp or another app, so they are nudges, not blocks. For a stronger layer, setup can help turn on Chrome's Enhanced Safe Browsing or a free family DNS filter, which do block known bad sites. App install alerts were removed: a website cannot see which apps are installed.

## 5. Scenario (narrative)

Wei Ming installs ThinkFirst after a job scam talk at work. He registers, picks English, and answers three quick picture questions about how he uses his phone. ThinkFirst suggests **Guided**. He thinks that is too strict and switches to **Independent**; ThinkFirst explains in one sentence what changes and lets him decide. Two months later his mother, a supporter, taps "Suggest a different level" after he nearly paid a fake seller. Wei Ming sees her suggestion, reads why, and chooses to stay Independent but turn on the "I'm about to pay someone" check, and lets ThinkFirst walk him through turning on his bank's Money Lock.

## 6. Preconditions

1. For create: the user has opened ThinkFirst and has no account yet, or has an account with no profile.
2. For read, update, delete: the user is logged in.

## 7. Postconditions

**Success:**
1. A `Profile` record exists with a valid `support_level`, language and preferences.
2. Other features read the new settings on the next page load.
3. Support level changes are logged with who changed it and when.

**Failure:**
1. The previous profile values remain unchanged.

## 8. Trigger

New user taps **Get started**, or existing user taps **Me** on the home screen.

## 9. Main flow (Create: first-time setup)

1. User taps **Get started**.
2. System asks for a nickname, an email address (verified by a link), an optional phone number (used only for the supporter's Call button, not verified, since SMS checks cost money), and a password (at least 8 letters or numbers, with a **Show** button) (Figma 4G).
3. User enters details. System validates and creates the `User`, storing only `password_hash` (werkzeug `generate_password_hash`).
3a. System asks the user to set a 6-digit PIN on a picture keypad, then type it again (Figma 4P). It stores only `pin_hash`. The PIN is for quick log-in on this device and for confirming risky actions.
4. System asks for language (English, 中文, Bahasa Melayu, தமிழ்) with flag-free text buttons and voice preview.
5. System asks three picture questions:
   - "Do you pay for things on your phone by yourself?" (yes / sometimes / no)
   - "Do you read long messages?" (yes / a little / no)
   - "Do you want someone to help check things for you?" (often / sometimes / rarely)
6. System suggests a support level from the answers and shows what it means using the Section 4 table in pictures. Each answer scores 0, 1 or 2 (2 is the most independent answer). A total of 0 to 2 suggests Learning, 3 to 4 Guided, and 5 to 6 Independent. MINDS can adjust these cut-offs.
7. User accepts or picks a different level.
8. System asks accessibility preferences: text size (normal / large / extra large), voice on/off, high contrast on/off.
9. System saves the `Profile` and logs the initial level. It offers "Link my Telegram" (the same one-time code flow as UC-02) and a picture guide to turning on the bank's Money Lock and transfer limit, both skippable. It then moves to "Add a helper" (UC-02), which the user may skip.

## 10. Other CRUD flows

### 10a. Read: view my profile
1. User taps **Me**.
2. System shows nickname, language, support level with a one-line description, and accessibility settings.

### 10b. Update: edit details or preferences
1. User taps **Edit** on any section.
2. User changes values; system validates and saves immediately with a "Saved" tick.

### 10c. Update: change support level
1. User taps **Change my level**.
2. System shows the three levels side by side with the current one highlighted.
3. User picks a new level.
4. System shows "Here's what will change:" listing two or three differences in plain words.
5. User confirms. System saves, logs the change and notifies only supporters whose UC-02 consent has "Tell them when I change my level" (`alert_level_change`) turned on. It is off by default. The message reads "Wei Ming changed his level to Independent."

### 10d. Delete: delete my account
1. User taps **Delete my account**.
2. System explains in plain words: "All your checks, helpers and help requests will be deleted. Your helpers will be told you left."
3. User enters their PIN to confirm (helpers, who have no PIN, enter their password).
4. System revokes any Gmail token, then deletes the profile and cascades deletion to SafetyCheck, GmailConnection, Supporter, ConsentSetting, ConsentAudit, HelpRequest, Notification and LevelChangeLog records. Nothing is kept in anonymised form. Supporters receive a neutral notice.
5. If the person is also a helper for anyone else (any `Supporter` record with their `supporter_user_id`), those records are deleted too, and each of those users is told "Ms Tan is no longer your helper. You can add another helper." (Figma 4O). If they were someone's guardian, that user is also asked to choose a new guardian. So deleting removes both sides of the account (BR4).

### 10g. Log in with PIN or password
1. On a device the user has used before (remembered by a secure cookie for 30 days), the log-in page shows their nickname and the picture PIN keypad (Figma 4Q). The user taps their 6-digit PIN.
2. On a new device, or after the cookie expires, the user logs in with email and password (Figma 4J). After that, PIN log-in works on that device.
3. **Forgot PIN:** the user taps **Forgot PIN? Use your password**, enters their password, then sets a new PIN (Figma 4R). No email is needed.
4. **Forgot password:** the user uses the email reset link (Figma 4L). Their PIN keeps working.
5. Helpers and guardians do not have a PIN; they always use email and password.

### 10e. Guardian helps with the account (family admin)
1. Guardian logs in, opens **People I help**, picks the user and taps **Help with account** (Figma 4M).
2. **Unlock:** if the account is locked after 5 wrong log-ins (E6), the guardian taps **Unlock now**. The user is told on their next visit.
3. **Reset password:** the guardian taps **Send reset link**. The link goes only to the user's own verified email; the guardian never sees or sets the password.
4. **Delete:** the guardian taps **Ask to delete**. For a Learning user, the guardian confirms with the user present and the user taps the final **Yes**. For a Guided or Independent user, the user gets "Mum asked to delete your account" and must confirm with their own password; **No** cancels it.
5. Every action is logged in `GuardianActionLog` and shown to the user in **What Mum changed** (UC-02 BR13).

### 10f. A helper deletes their own account
1. A helper (with no ThinkFirst account of their own as a user) taps **Delete my account** under **My account** and confirms with their password (Figma 4N).
2. System deletes their `User`, all their `Supporter` records and their Telegram link.
3. Each person they helped is told "Ms Tan is no longer your helper. You can add another helper." If the helper was the user's guardian, the user is asked to choose a new guardian. If that user has no helpers left, the Help button shows the 1799 ScamShield Helpline until a new helper is added.

## 11. Alternate flows

| ID | At step | Condition | Flow |
| --- | --- | --- | --- |
| A1 | 5 | User skips the questions | Default to **Guided**, show "You can change this any time in Me" |
| A2 | 7 | User picks a less protective level than suggested | Allow it; show one sentence on what changes, no warning tone |
| A3 | 10c | A supporter suggests a level change | User sees a card "Mum suggests Guided because: [reason]". User can **Accept**, **Not now** or **Talk to Mum** (opens call). Only the user's choice changes the level |
| A4 | 9 | Setup helper is present | **Helper is with me** mode shows longer explanations and a "Hand the phone back" screen before the PIN step |
| A5 | 10c | User picks Independent but wants one extra safeguard | System offers optional extra safeguards, e.g. the "I'm about to pay someone" button. ThinkFirst cannot see bank or PayNow apps, so this check is self-reported: the user taps it, answers three picture questions (Do you know them in person? Did they contact you first? Are they rushing you?), and any risky answer shows Stop and, if the user consented in UC-02, alerts a helper. Setup also points to the bank's own Money Lock and new-payee cooling period |

## 12. Exception flows

| ID | At step | Exception | Handling |
| --- | --- | --- | --- |
| E1 | 3 | Email already registered | Show "This email already has an account. Log in instead?" |
| E2 | 3, 3a | Password shorter than 8 characters, or PIN too simple (e.g. 123456, 000000) or the two PINs don't match | Show "Too short. Use at least 8 letters or numbers." or "Pick a harder PIN" with picture examples, or "The two PINs are different. Try again." |
| E3 | 10c, 10d | Wrong PIN when confirming a delete or a level change | Allow 3 attempts, then lock that action for 15 minutes and offer **Use my password instead** |
| E4 | 10c | Basic or trusted supporter, or a guardian of a Guided or Independent user, tries to change level directly | Return 403; only suggestions are allowed |
| E5 | 9 | Save fails | Keep entered values on screen, show "Something went wrong. Try again." |
| E6 | 10g | 5 wrong PIN or password logins | Lock login for 15 minutes. Offer **Forgot PIN? Use your password** (sets a new PIN) or **Forgot password?** (email reset link). Basic and trusted supporters cannot reset it. The guardian can unlock the account or send a reset link to the user's own email (10e) |
| E7 | 2 | Email verification link expired (after 24 hours) or never clicked | Account works for setup, but helpers can't be invited until verified. Home shows "Check your email" with **Send again** |
| E8 | 4 | Voice preview can't play (no sound or browser blocks audio) | Show the language names as text with a speaker icon greyed out; setup continues |
| E9 | 10g | User forgets both PIN and password | Use the email password reset link, then set a new PIN. If they can't reach their email, the guardian can send the reset link again (10e) |
| E10 | 10g | PIN log-in tried on a new device | PIN keypad is not shown; ask for email and password first |

## 13. Business rules

- BR1: The user can always change their own support level. Basic and trusted supporters can only suggest. A guardian can change it directly only while the user is at Learning; the user is shown a picture card about the change and can see it in their history.
- BR2: The suggested level is a recommendation; the user always has the final choice (respect for independence, brief criterion 4).
- BR3: `support_level` must be one of `learning`, `guided`, `independent`; other features must handle all three.
- BR4: Account deletion is permanent and cascades to all owned records, on both sides: the person's own data as a user, and every `Supporter` link where they are a helper. Everyone affected is told.
- BR7: Every user has a password and a 6-digit PIN; helpers and guardians have a password only. Both are stored only as werkzeug hashes (`password_hash`, `pin_hash`), never in plain text, and nobody (helper, guardian or admin) can see them. The password unlocks a new device and resets the PIN; the PIN is for quick log-in on a known device and to confirm risky actions.
- BR6: The guardian manages the account, not the person: they can unlock, send a reset link and start a delete, but never see checks, messages, emails, links or location, and every action is shown to the user (UC-02 BR12, BR13).
- BR5: No diagnosis or disability details are collected; the profile stores preferences only. The support level may still count as sensitive personal data under the PDPA, so it is stored only as a preference, shared with supporters only through the user's consent settings, and deleted with the account.

## 14. Data (Profile)

| Field | Type | Notes |
| --- | --- | --- |
| id | int, PK | |
| user_id | int, FK → User, unique | One-to-one |
| nickname | varchar(30) | |
| language | enum | en, zh, ms, ta |
| support_level | enum | learning, guided, independent |
| suggested_level | enum, nullable | From setup questions |
| text_size | enum | normal, large, xlarge |
| voice_on | bool | |
| high_contrast | bool | |
| pay_check_on | bool | Shows the "I'm about to pay someone" button |
| created_at / updated_at | datetime | |

**User** (shared with UC-02): id, email, email_verified, first_name, last_name, date_of_birth, password_hash, pin_hash (nullable; empty for helper-only accounts), failed_logins, locked_until, created_at.

**LevelChangeLog**: id, user_id, old_level, new_level, changed_by (user or guardian), suggested_by_supporter_id (nullable), changed_at.

## 15. Flask routes

| Method | Route | Purpose |
| --- | --- | --- |
| GET/POST | `/register` | Create account |
| GET/POST | `/setup/language`, `/setup/questions`, `/setup/level`, `/setup/access` | Setup steps |
| GET | `/me` | View profile |
| GET/POST | `/me/edit` | Edit details and preferences |
| GET/POST | `/me/level` | Change support level |
| POST | `/me/delete` | Delete account (also removes helper links, 10d step 5 and 10f) |
| GET | `/guardian/<user_id>/account` | Guardian's Help with account page (10e) |
| POST | `/guardian/<user_id>/unlock` | Guardian unlocks the account |
| POST | `/guardian/<user_id>/reset-link` | Guardian sends a reset link to the user's email |
| POST | `/guardian/<user_id>/delete-request` | Guardian asks to delete; the user confirms |
| GET/POST | `/me/pay-check` | "I'm about to pay someone" check |
| GET/POST | `/signup` and `/login` | Create account with password; log in with email and password (Figma 4G, 4J) |
| GET/POST | `/setup/pin` | Set the 6-digit PIN right after sign-up (Figma 4P) |
| POST | `/login/pin` | Quick log-in with PIN on a known device (Figma 4Q) |
| GET/POST | `/forgot-pin` | Enter password, then set a new PIN (Figma 4R) |
| GET/POST | `/forgot-password` | Send and use an email password reset link (Figma 4L) |
| POST | `/supporter/suggest-level/<user_id>` | Supporter suggests a level |

## 16. User journey (Wei Ming, Independent)

| Stage | Wei Ming does | He thinks / feels | ThinkFirst does | Opportunity |
| --- | --- | --- | --- | --- |
| 1. Sign up | Registers after a work talk | "Hope this isn't a baby app" | Short sign-up with a password, then a picture PIN for quick log-in | Respectful tone from screen one |
| 2. Questions | Answers three picture questions | Fine, quick | Suggests Guided | Questions about habits, not disability |
| 3. Choose | Switches to Independent | "I decide" | Explains changes in one line, no warning | Respecting his choice keeps him using it |
| 4. Nudge | Sees Mum's suggestion after a near-miss | Annoyed, then thoughtful | Shows reason, offers options | Suggestion, not override, avoids conflict |
| 5. Adjust | Stays Independent, turns on the "I'm about to pay someone" check and his bank's Money Lock | In control and safer | Saves toggle, logs change | Fine-grained toggles bridge levels |
| 6. Pay check (A5) | Before paying a "seller", taps "I'm about to pay someone" and answers 3 picture questions | Slightly impatient | Shows Stop because the seller contacted him first and is rushing him | Protective friction at the payment moment, without seeing his bank app |
| Alt: Skips questions (A1) | Taps Skip at the picture questions | Wants to finish fast | Sets Guided, says "You can change this any time in Me" | No forced quiz; a safe default |

## 17. Structured AI prompt version

```text
ROLE: You are helping build a Flask web app called ThinkFirst for persons with intellectual disabilities (PWIDs) in Singapore.
FEATURE: UC-04 Profile and support level (CRUD on Profile, plus LevelChangeLog).
USER: Wei Ming, 24, support level "Independent". Works full-time, reads well, dislikes feeling babysat.
GOAL: Register, pick language and accessibility settings, get a suggested support level from 3 picture questions, choose any level, change it later, delete the account.
SUPPORT LEVELS: learning (picture+voice, must ask helper on Stop), guided (picture+1 sentence, 5-second pause), independent (short reasons list, "Are you sure?" once).
CONSTRAINTS:
- The user can change their level any time. Basic and trusted supporters only suggest with a reason. A guardian can change it directly only for a Learning user (route in UC-02: /guardian/<user_id>/level).
- Never collect diagnosis or disability details.
- ThinkFirst cannot see bank apps, app installs or the user's other chats. Stop screens are nudges inside ThinkFirst only.
- Email is required and verified by link; phone is optional and unverified.
- Users have a password (set at sign-up; new-device log-in and PIN reset) and a 6-digit picture PIN (set after sign-up; quick log-in on a known device and to confirm delete or level change). Helpers and guardians use the password only. Store password_hash and pin_hash with werkzeug. Forgot PIN: enter password, set a new PIN. Forgot password: email reset link. Lock for 15 minutes after 5 wrong log-ins.
- Account delete needs PIN, revokes the Gmail token and cascades to SafetyCheck, GmailConnection, Supporter, ConsentSetting, ConsentAudit, HelpRequest, Notification, LevelChangeLog. It also deletes every Supporter record where the person is a helper and tells those users.
- The guardian is the family admin: unlock, send a reset link to the user's email, ask to delete (Learning: with the user present; Guided/Independent: the user confirms). Never sees private data. Every action is logged and shown to the user.
- Languages: en, zh, ms, ta.
- Level-change notices go only to supporters with UC-02 consent alert_level_change on (default off).
- Email verification link expires after 24 hours; helpers can't be invited until the email is verified.
DATA MODEL: Profile(id, user_id, nickname, language, support_level, suggested_level, text_size, voice_on, high_contrast, pay_check_on, created_at, updated_at); LevelChangeLog(id, user_id, old_level, new_level, changed_by, suggested_by_supporter_id, changed_at).
ROUTES: GET|POST /signup, GET|POST /login, GET|POST /setup/pin, POST /login/pin, GET|POST /forgot-pin, GET|POST /forgot-password, /setup/*, GET /me, GET|POST /me/edit, GET|POST /me/level, POST /me/delete, GET|POST /me/pay-check, POST /supporter/suggest-level/<user_id>, GET /guardian/<user_id>/account, POST /guardian/<user_id>/unlock, POST /guardian/<user_id>/reset-link, POST /guardian/<user_id>/delete-request.
FLOWS: Follow main flow 1-9, sections 10a-10g, alternate flows A1-A5 and exception flows E1-E10 from this document.
OUTPUT WANTED: Low-fidelity mobile wireframes (390 x 844), one screen per step, labelled 4A, 4B, and so on: (1) Get started; (2) sign-up with password, then Set your PIN on a picture keypad, PIN log-in and Forgot PIN; (3) language choice with voice preview; (4) the three picture questions; (5) suggested level with the three levels shown as pictures; (6) accessibility settings (text size, voice, high contrast); (7) Link my Telegram and the Money Lock guide (skippable); (8) Me profile page; (9) Change my level with "Here's what will change"; (10) a supporter's suggestion card with Accept / Not now / Talk to Mum; (11) the "I'm about to pay someone" check with 3 picture questions and its Stop result; (12) Delete my account with PIN; (13) error screens for E1, E2, E3, E6 and E7. Use a respectful adult tone (no cartoons for Independent), pictures beside every choice, and large tap targets. After the screens, list which step or flow ID each screen covers.
```

## 18. Open questions for MINDS (15 Jan)

- How does MINDS describe independence levels, and do our three levels map onto them?
- Are the three setup questions appropriate, or would MINDS suggest different ones?
- Can every Learning user give an email address, or should PIN resets go to the setup helper's email?
