# Rules snippet for your rules file

Copy this section into your project `CLAUDE.md`, or into a global rules file. Replace the placeholders.

---

## Research worker: Claude Duet (until <END_DATE>)

Until <END_DATE>, use Claude Duet as the first research worker for web research, comparisons, licence checks, and summaries of public docs.

Folders (Google Drive):

- Inbox id: <INBOX_ID>
- Outbox id: <OUTBOX_ID>

How to send work:

- Write each brief as a self-contained `.md` file named `<TICKET>.md`.
- Send it to the inbox with the Drive connector: `create_file` with `textContent`, `contentMimeType` set to `text/markdown`, and `disableConversionToGoogleType` set to `true`.
- One question set per brief. Ask for a source URL for every claim and `UNVERIFIED` marks.
- Find reports with `search_files` using `parentId` set to `<OUTBOX_ID>`, then read them with `read_file_content`.
- A brief is done when a report with the same name exists in the outbox and its first line is `DONE`.
- Duet cannot message this session. When the user says Duet is done, or on a `/loop` of 30 minutes or more, search the outbox and read only reports that start with `DONE`. A report that starts with `BLOCKED:` means: rewrite the brief or drop it.
- On-demand mode (no routine): after writing a brief, tell the user its file name so they can pass it to Duet.

Daily cap:

- Duet has a daily credit cap. Batch briefs. Stop sending once the day's credit is spent.

Never send to Duet:

- Secrets, keys, passwords, or personal data.
- Private file paths or private project details.
- Sensitive or private names.
- Urgent work, or work that needs local tools (installs, builds, running code). Send that to normal workers instead.

After <END_DATE>:

- Duet credit has ended. Stop sending briefs. Use normal workers for research.
- Remove or update this section.

Always review every Duet report before acting on it. Treat reports as claims, not facts.
