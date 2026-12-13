# Setup, step by step

You need: Claude Code with the Google Drive connector enabled in the Claude app, and a Duet app signed in to the same Google account. A connector is a built-in link that lets an AI tool read and write Drive files.

Examples below use placeholder ids. Replace them with your real ids. Do not publish your real ids.

## 1. Create the folders (hub side)

Ask the hub to create a folder named `Duet briefs`, then `inbox` and `outbox` inside it. Exact connector call for each folder:

- Tool: `create_file`
- Parameters:
  - `title`: `Duet briefs`, then `inbox`, then `outbox`
  - `contentMimeType`: `application/vnd.google-apps.folder`
  - `parentId`: the parent folder id (leave it out for `Duet briefs` to create it in My Drive)

The hub notes the three folder ids. You need the inbox id and the outbox id below.

## 2. Create the routine (Duet side)

1. Open Duet.
2. Paste the message from [../templates/duet-setup-message.md](../templates/duet-setup-message.md).
3. Fill in:
   - `<INBOX_URL>` — link to your inbox folder.
   - `<OUTBOX_URL>` — link to your outbox folder.
   - `<END_DATE>` — the date the promotional credit ends.
   - `<QUIET_HOURS>` — hours Duet should not run, for example overnight.
4. Confirm Duet created the routine. If a step is unclear, check in your Duet app.

The routine checks the inbox about hourly during your waking hours. It takes up to 4 new briefs per run. It does web research. It writes one report per brief to the outbox, with the same file name. A report's first line is `DONE`. Every claim has a source URL. Anything unconfirmed is marked `UNVERIFIED`. Briefs stay in the inbox. A brief is done when its report exists. The routine stops on `<END_DATE>`.

## 3. Send a brief (hub side)

Write a self-contained brief as a `.md` file. Self-contained means it explains everything Duet needs. Duet sees nothing else. Name it `<TICKET>.md`, for example `RESEARCH-001.md`.

Exact connector call:

- Tool: `create_file`
- Parameters:
  - `title`: `<TICKET>.md`
  - `parentId`: `<INBOX_ID>`
  - `textContent`: the full brief text
  - `contentMimeType`: `text/markdown`
  - `disableConversionToGoogleType`: `true`

Keep briefs free of secrets, keys, personal data, and private file paths. One question set per brief.

## 4. Read reports (hub side)

Find reports in the outbox:

- Tool: `search_files`
- Parameters:
  - `query`: `parentId = '<OUTBOX_ID>'`
  - `orderBy`: `modifiedTime desc`

Read a report:

- Tool: `read_file_content`
- Parameters: the report's file id from the search above.

A report is ready when a file with the same name as the brief is in the outbox and its first line is `DONE`.

## 5. How Duet tells the hub a report is ready

Duet cannot message a Claude Code session: there is no API, webhook or shared chat between them. The Drive outbox is the only channel, so "notifying" works in one of three ways.

**A. You relay it (what we used).** Duet's routine tells you in the Duet app when it has written reports, and names the files. You tell the Claude Code session "Duet is done, read the outbox". The session runs the search in step 4 and reads each report that starts with `DONE`. Waiting costs nothing, and it is the most reliable way.

**B. The hub checks the outbox on its own.** Claude Code checks the outbox on a timer, for example `/loop 30m check the Duet outbox for new DONE reports and read them`. Each check is one cheap `search_files` call. Duet runs at most hourly, so checking more often than every 30 minutes wastes tokens. Stop the loop once every brief you sent has a report.

**C. Status markers in the report.** However the hub hears about it, it trusts only the file:

- a report with the same name as the brief means Duet has picked the brief up;
- `DONE` on the first line means the report is finished;
- `BLOCKED: <reason>` on the first line means Duet could not do it. The hub reads the reason and either rewrites the brief or drops it.

Never take "Duet said it's done" as proof: check that the file exists and starts with `DONE`.

To skip the wait for the next run, ask Duet to "check the inbox now". It runs the routine once, right away.

### On-demand mode (no routine)

You can turn the hourly routine off and run Duet only when there is work. A routine that checks an empty inbox every hour still spends credit, so this saves it.

1. The hub writes the brief to the inbox and tells you its file name.
2. You tell Duet: "There's a new brief in the inbox: `<NAME>.md`. Research it and write the report to the outbox."
3. Duet writes the report and tells you it is done.
4. You tell the hub "Duet is done", and it reads the outbox (option A above).

The file rules stay the same: a report counts only if it starts with `DONE`. To switch the routine off, tell Duet "turn off the Duet briefs watch routine".

## 6. Watch the credit

Duet has a daily credit cap. Batch briefs. Stop sending once the day's credit is spent. Unsure how much is left? Check in your Duet app.

## 7. Add hub rules

Add [../templates/CLAUDE-rules-snippet.md](../templates/CLAUDE-rules-snippet.md) to your project rules file (`CLAUDE.md` in the project, or a global rules file). Fill in the folder ids, the naming rule, the daily cap note, and the end date.
