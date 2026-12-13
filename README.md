# Use Claude Duet as a research worker for Claude Code, through Google Drive

> Unofficial community method. This is not an Anthropic product page and not an Anthropic product.

## What this is

You use Claude Code as the main worker (the "hub"). Claude Duet does web research jobs for it.

The two sides share files in Google Drive. Duet reads a brief from a Drive folder called `inbox`. It writes a report to a folder called `outbox`. The hub reads the report later.

No Drive for desktop. No scripts. No API keys. Both sides use their Google Drive connector. A connector is a built-in link that lets an AI tool read and write Drive files.

## Why do this

Duet had promotional credit that only Duet can spend. Duet has no API and no CLI. API means a way for programs to call it. CLI means a command-line tool. Duet has neither, so code cannot send it work directly.

Good jobs for Duet:

- Web research.
- Comparisons.
- Licence checks (is this software free to use?).
- Summaries of public docs (public = anyone can read them).

Bad jobs for Duet:

- Installs, builds, or running code on your machine.
- Anything urgent.
- Anything private.

This saves your Claude Code plan and other tools' quota for coding.

## How it works

```text
Hub (Claude Code)
  |
  | writes brief  <TICKET>.md
  v
Drive folder: inbox
  |
  | Duet routine checks about hourly
  v
Duet (research only)
  |
  | writes report, same name, first line DONE
  v
Drive folder: outbox
  |
  | hub searches and reads the report
  v
Hub reviews the report, then acts
```

A brief is done when its report exists in the outbox. Duet leaves the brief in the inbox.

## 5-minute quick start

1. In Claude Code, enable the Google Drive connector in the Claude app.
2. Ask the hub to create the `Duet briefs` folder with `inbox` and `outbox`. See [docs/setup.md](docs/setup.md) for the exact calls. Note both folder ids.
3. Paste the message in [templates/duet-setup-message.md](templates/duet-setup-message.md) into Duet. Fill in the inbox and outbox links, the end date, and your quiet hours.
4. Write one brief with [templates/brief-template.md](templates/brief-template.md). Put it in the inbox as `<TICKET>.md`.
5. Wait for the next Duet run, or ask Duet to check now. The hub reads reports from the outbox.
6. Review every report before you use it. See [docs/review-checklist.md](docs/review-checklist.md).

Add the rules snippet to your project so the hub uses this method on its own: [templates/CLAUDE-rules-snippet.md](templates/CLAUDE-rules-snippet.md).

## Limits

- Duet only researches and writes reports. It does not run local work.
- Duet has a daily credit cap. Batch your briefs. Stop sending once the day's credit is spent.
- Reports are claims, not facts. Check sources before you act.
- Briefs must not contain secrets, keys, personal data, or private file paths.
- The routine stops on the credit end date.

## FAQ

**What if Duet is busy?**
Wait. Duet takes up to 4 new briefs per run, about hourly during your waking hours. Send urgent work to a normal worker instead.

**How to make it check now?**
Ask Duet to check the inbox now, instead of waiting for the next scheduled run.

**How does the hub know a report is ready?**
Duet cannot message Claude Code. Either Duet tells you and you tell the hub, or the hub checks the outbox on a timer. Either way the file decides: a report counts only if it starts with `DONE`. Prefer no routine at all? Use on-demand mode: you tell Duet when a brief is waiting. See [docs/setup.md, step 5](docs/setup.md#5-how-duet-tells-the-hub-a-report-is-ready).

**How to stop it?**
Delete or pause the routine in Duet. The routine also stops on the end date you gave it. You can stop sending briefs at any time.

**What happens after the credit ends?**
The routine stops. The hub falls back to your normal workers. Remove or update the rules snippet in your rules file.

## Files

- [docs/setup.md](docs/setup.md) — step by step, with exact tool calls.
- [docs/review-checklist.md](docs/review-checklist.md) — how the hub checks a report.
- [templates/duet-setup-message.md](templates/duet-setup-message.md) — paste-ready message for Duet.
- [templates/brief-template.md](templates/brief-template.md) — brief template plus two examples.
- [templates/CLAUDE-rules-snippet.md](templates/CLAUDE-rules-snippet.md) — rules for your rules file.

## Licence

MIT. See [LICENSE](LICENSE).
