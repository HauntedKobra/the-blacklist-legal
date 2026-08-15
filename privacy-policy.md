# Privacy Policy — The Blacklist

**Last updated:** 15 August 2026

The Blacklist is a community-driven Discord bot that maintains a database of reported scammers in the Farming and Friends (Roblox) community. This policy explains what data we collect, why, and how we handle it.

---

## What data we collect

### When you use /check, /ch, /evidence, or /ev
We do not store any data about you. These commands query the database and return results without recording who searched.

### When you use /report or /re
We collect:
- Your Discord user ID (to associate the report with a reporter)
- The Roblox username and user ID of the player you are reporting
- The reason you provide for the report
- Any screenshots or video clips you upload as evidence

### When you use /apply
We collect:
- Your Discord user ID
- Your Roblox username and user ID
- Your responses to the application questions (play duration, scam experience, motivation, DM consent)

### When you use /appeal
We collect:
- Your Discord user ID
- Your Roblox username (verified via a profile code challenge)
- The reason you provide for the appeal

### When you use /support
We collect:
- Your Discord user ID
- The subject of your support request
- All messages exchanged within the ticket

### Juror data
If you are accepted as a juror, we store:
- Your Discord user ID
- Your jury tier (jury or senior)
- Your votes on cases (stored anonymously for audit purposes)

---

## How we use your data

- **Reports and evidence** are used solely to review and maintain the scammer database. Evidence is stored in Cloudflare R2 and is only shared with the reporting user and jurors reviewing the case.
- **Application data** is used to assess juror suitability and is only visible to the bot owner.
- **Support ticket messages** are stored for audit purposes and are only visible to Senior Jury members handling the ticket.
- **Votes** are recorded for audit integrity. Juror identities are never disclosed publicly or to other jurors.

We do not sell, share, or provide your data to any third party.

---

## How long we keep your data

- **Blacklist entries** expire automatically based on tier: 1 month (1 report), 3 months (2 reports), or 6 months (3+ reports). The underlying report data is retained after expiry for audit purposes.
- **Evidence files** are retained as long as the associated report exists.
- **Application data** is retained indefinitely for record-keeping.
- **Support ticket messages** are retained indefinitely for audit.
- **Juror records** are retained while the juror is on the roster and after removal for audit.

---

## Data removal

If you would like your data removed, contact the bot owner through the /support command or via the Golden Toilet HQ Discord server. We will action removal requests as promptly as possible, except where data retention is necessary for the integrity of the scammer database (e.g. confirmed reports on your account filed by another user).

---

## Data storage and security

- All database records are stored in Cloudflare D1 (SQLite), hosted in Western Europe.
- Evidence files are stored in Cloudflare R2.
- The bot runs on an Oracle Cloud VPS in the UK (London).
- Access to the database and storage is restricted to the bot owner.

---

## Changes to this policy

We may update this policy from time to time. Changes will be noted by updating the date at the top of this document. Continued use of the bot after changes constitutes acceptance of the updated policy.

---

## Contact

For questions or concerns about this policy, use /support within Discord or reach out through the Golden Toilet HQ Discord server.
