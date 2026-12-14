# Peer Review: Nicole

| Field | Answer |
| --- | --- |
| Reviewer | Nicole |
| Use case reviewed | UC-04 Set up my profile and support level (owner: Angeline) |
| Date reviewed | 13/12/2026 |

> Copied word for word from the peer review section of Angeline's AI usage log in the team Google Doc ("ThinkFirst Use Cases (Sample Drafts)"). The author's responses are Angeline's.

| # | Section | Reviewer comment | Author response | Resolved? (Y/N) |
| --- | --- | --- | --- | --- |
| 1 | Section 2 (Actors) & Section 12 (Heading) | Remove the leftover [COMMENT: Consider splitting Guardian into its own row/role...] in Section 2 since Guardian already has its own row, and rename Section 12 from 12. Business rules to 12. Exception flows & Business rules so the E1–E8 table has a clear heading. | Removed the leftover comment in Section 2 and updated the Section 12 heading | Y |
| 2 | Section 14 (Data: Profile) | Clean up the LevelChangeLog line at the bottom of Section 14—currently the User (owned by UC-01/Auth) fields are pasted in the middle of LevelChangeLog, separating LevelChangeLog: from its id, user_id, old_level... columns. | Separated the User note onto its own line so LevelChangeLog and its fields stay together. | Y |
| 3 | Section 15 (Flask routes) & Section 17 (Structured AI prompt) | Align /pay-check in Section 15 with /me/pay-check in Section 17, add the missing /login, /login/pin, and /forgot-password routes to ROUTES in Section 17, and add GuardianActionLog to Section 17's account-deletion cascade list so it matches Section 10c.4. | Updated Section 15 to /me/pay-check and added the login routes and GuardianActionLog to Section 17. | Y |

**Reviewer's overall comment:**

> Really clear and well thought out use case overall. I like how Wei Ming's scenario and the Independent support level keep a respectful adult tone without feeling like a baby app, and splitting the password (for new devices and PIN resets) from the 6digit picture PIN (for quick login and risky actions like account deletion) makes a lot of sense for PWIDs. The 3 picture supported setup questions, the self reported "im about to pay someone" check with Singapore's bank Money Lock guide and the full cascade deletion in 10c are super practical. The integration with my UC-02 rules, especially only notifying supporters when alert_level_change is turned on, keeping guardian permissions scoped to Learning vs Guided/Independent users and logging guardian actions is also very consistent across both documents.
