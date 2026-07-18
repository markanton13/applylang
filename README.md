# ApplyLang

**Truth-safe career operations workspace for structured applications, reusable career sources, frozen snapshots, prompt packages, analytics, and follow-ups.**

ApplyLang treats every job application as an operational record—not only a one-time document request.

> **Current product:** Complete private Discord career operations system  
> **Public identity:** ApplyLang  
> **Private source repository:** Not included here  
> **Public repository purpose:** Product documentation, screenshots, architecture, validation, and roadmap

[View the full case study](https://markbadong.com/projects/applylang)

---

## What ApplyLang manages

- Private career workspaces
- Master Résumé registration and version history
- Master Career Profile registration and version history
- Unique application IDs
- Frozen résumé snapshots per application
- Frozen Master Career Profile snapshots
- Company, role, platform, date, responsibility, note, and status records
- Follow-up dates and reminders
- Role-profile detection and confidence reporting
- ATS analysis and résumé-tailoring prompt packages
- Cover-letter, interview, outreach, recruiter-reply, negotiation, and full-pack workflows
- Saved Markdown prompt files
- Career dashboards and conversion metrics
- Résumé-version performance
- Résumé vault and integrity references
- Notes, documents, archives, and protected deletion
- CSV export
- Persistent SQLite records
- Railway and Docker deployment support
- No required paid bot-managed AI API

---

## Product preview

### Quick Start and private workspace
![ApplyLang Quick Start](screenshots/quick-start.webp)

### Career Prompt Bridge
![ApplyLang career prompts](screenshots/career-prompts.webp)

### Complete application record
![ApplyLang application record](screenshots/application-record.webp)

### Tailoring output package
![ApplyLang tailoring output](screenshots/tailoring-output.webp)

### Career dashboard
![ApplyLang career dashboard](screenshots/career-dashboard.webp)

### Résumé vault and source integrity
![ApplyLang résumé vault](screenshots/resume-vault.webp)

> **Interface note:** These release screenshots retain the earlier **ApplyHQ** label used inside Discord. **ApplyLang** is the official public product identity and the name of the planned standalone platform.

---

## Core product decisions

### Career sources remain authoritative

Tailoring begins with the registered résumé and Master Career Profile. The system instructs the user to emphasize supported evidence without inventing employers, dates, tools, metrics, credentials, or experience.

### Every application keeps a frozen snapshot

The résumé and career profile used at the time of application stay attached to that record, even after newer master versions are registered.

### No paid AI API is required

ApplyLang prepares a structured, role-matched prompt file and the exact source documents to use. The user reviews the package and uses it with ChatGPT without requiring the bot to send résumé data through a paid external AI API.

### Discord proves the workflow before the web app

The complete Discord product validates the records, prompt packages, dashboards, source controls, and follow-up model before expansion into a standalone role-based web application.

---

## Recommended workflow

```text
Register Master Résumé
→ Register Master Career Profile
→ Capture a job application
→ Detect the role profile
→ Generate a prompt package
→ Review and use the attached sources
→ Save the approved document
→ Update status and follow-up
→ Track performance in the dashboard
```

---

## Truth-safety model

ApplyLang prompt packages explicitly prohibit unsupported claims.

The system separates:

- formal employment history from supporting project detail;
- completed features from planned features;
- production releases from beta, staging, and roadmap work;
- registered source files from later revisions;
- application-time snapshots from current master versions.

See [`docs/TRUTH-SAFETY.md`](docs/TRUTH-SAFETY.md).

---

## Architecture overview

ApplyLang combines:

- Discord slash commands, buttons, modals, channels, and application threads;
- a private workspace per user;
- SQLite records for applications, sources, prompts, notes, documents, and history;
- persistent file storage;
- role-profile detection;
- prompt templates and Markdown output;
- dashboards, reminders, analytics, and CSV export;
- Railway and Docker deployment support.

The complete source, runtime configuration, user data, and career documents remain private.

See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

---

## Validation scope

The complete Discord product has been tested for:

- reusable master source registration;
- source replacement, history, restore, and download;
- application capture and unique IDs;
- frozen application snapshots;
- role detection and visible confidence;
- ATS, tailoring, cover-letter, interview, and full-pack actions;
- saved prompt files with the correct source attachments;
- status, notes, follow-ups, reminders, archive, and deletion;
- dashboard and analytics updates;
- CSV export;
- workspace onboarding, rename, recovery, and deletion;
- protection of historical snapshots when master sources change.

See [`docs/VALIDATION.md`](docs/VALIDATION.md).

---

## Privacy and public/private boundary

This repository does **not** contain:

- real résumés or career profiles;
- job-application records;
- personal contact details from user sources;
- generated prompt packages from real applications;
- SQLite databases;
- backups;
- uploaded documents;
- Discord tokens;
- `.env` files;
- Railway variables;
- private source code;
- production logs.

See [`docs/PRIVACY-AND-DATA.md`](docs/PRIVACY-AND-DATA.md).

---

## Product roadmap

The complete Discord product is the proven foundation.

The planned standalone ApplyLang platform may extend the same model through:

- authentication;
- role-based access control;
- full CRUD interfaces;
- searchable application and source histories;
- dashboards, filters, and reporting;
- optional Discord integration.

These capabilities remain planned until separately implemented and validated.

See [`docs/ROADMAP.md`](docs/ROADMAP.md).

---

## Creator and product ownership

Created and product-directed by **Mark Anton Badong**.

Mark's ownership includes:

- product vision;
- application and source-record model;
- truth-safety requirements;
- prompt workflow design;
- source versioning and snapshot rules;
- workspace structure;
- analytics and follow-up model;
- QA and validation;
- release direction;
- documentation and final decisions.

Development used an AI-assisted workflow. Product vision, requirements, workflow design, QA direction, validation, documentation, and final release decisions remained under Mark's ownership.

- Portfolio: [markbadong.com](https://markbadong.com)
- Case study: [markbadong.com/projects/applylang](https://markbadong.com/projects/applylang)
- GitHub: [markanton13](https://github.com/markanton13)
- Discord: `@markanton13`

---

## Security

Do not submit résumés, career profiles, application records, tokens, databases, backups, or private prompt packages through public issues.

See [`SECURITY.md`](SECURITY.md).

---

## License

The application source and product workflows are proprietary. Public documentation and screenshots are provided for portfolio evaluation only. See [`LICENSE.md`](LICENSE.md).
