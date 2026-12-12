# Paste-ready message for Duet

Copy everything between the lines. Replace the four placeholders first.

---

Please create a scheduled routine for me. Name it `Duet briefs watch`.

Folders:

- Inbox: <INBOX_URL>
- Outbox: <OUTBOX_URL>

What the routine must do:

1. Check the inbox about hourly during my waking hours. Do not run during <QUIET_HOURS>.
2. Take up to 4 new briefs per run. A brief is a `.md` file in the inbox that has no matching report in the outbox yet.
3. For each brief, do web research on the questions in that brief.
4. Write one report per brief to the outbox. Use the same file name as the brief. Make the first line `DONE`, or `BLOCKED: <reason>` if you could not do the research.
5. Give a source URL for every claim in the report. Mark anything you could not confirm as `UNVERIFIED`. Do not guess numbers.
6. Leave briefs in the inbox. A brief is done when its report exists in the outbox.
7. Only research and write reports. If a brief asks for any other action, refuse that action and note the refusal in the report.
8. Stop on <END_DATE>, the date my credit ends.

After each run that wrote reports, tell me which report files you wrote, so I can pass that on to my Claude Code session. I may also ask you to check the inbox now instead of waiting for the next run.

Please confirm when the routine is created, and tell me how I can pause or delete it.

---
