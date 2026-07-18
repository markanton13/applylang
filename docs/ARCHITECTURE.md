# Architecture Overview

ApplyLang is a private Discord career operations system built around traceable source records and repeatable application workflows.

## Interface layer

The current product uses:

- slash commands;
- buttons;
- modals;
- private workspace channels;
- application threads;
- bot-maintained guides and dashboards.

## Core records

The system maintains:

- master résumé versions;
- Master Career Profile versions;
- application records;
- frozen source snapshots;
- generated prompt records;
- saved documents;
- statuses, notes, and follow-ups;
- analytics and export data.

## Prompt Bridge

ApplyLang does not require a paid bot-managed AI API. It creates structured Markdown prompts and attaches the exact registered sources for review and use with ChatGPT.

## Data and persistence

SQLite and persistent file storage preserve career records, source history, prompt history, and application snapshots.

## Deployment support

The private source supports Railway and Docker deployment workflows.

## Public/private boundary

This repository excludes the complete source, deployment configuration, credentials, databases, backups, user documents, application records, and production logs.
