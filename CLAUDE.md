# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project status

This repository has no code yet — it contains only `README.md` and this
file. There is no build system, package manifest, lint config, or test
suite to run. No stack, framework, or architecture has been chosen. When a
task requires a technical decision not covered below (framework, database,
hosting, auth provider, etc.), ask the user rather than assuming. Once real
code and tooling exist, this file should be updated with the actual build/
lint/test commands and the architecture that emerges.

## Product overview

A web app that helps people fill out and submit government (and other
institutional) application forms correctly, without needing to know the
process in advance.

### Core user flow

1. **Intake (chat)** — The user starts from a single text field and
   describes what they want in plain language, e.g. *"I want to apply for a
   trade license in Bangalore."* A chat interface interprets the request,
   asks clarifying questions if needed (location, category, applicant type,
   etc.), and identifies the specific form/process required.
2. **Guided form filling** — The chat hands off to a structured form UI.
   The underlying government/official application form is modeled as a
   backend form schema (fields, types, validation rules, help text). The UI
   renders this schema as text inputs, radio buttons, dropdowns, checkboxes,
   etc., with inline instructions per field so the user fills it quickly and
   without mistakes. Two additional input paths into this step:
   - **Scan/upload an existing paper form** (image/photo) and have it
     parsed into the schema.
   - **Pull the current online version** of the form from the relevant
     government website and convert it into the schema.
3. **Output** — Once filled, the user gets a completed application they can
   preview, download as PDF, or print, ideally formatted to match the
   original official form layout.

### Supporting capability

- An evolving library/backend of the latest official application forms
  across government services, each represented as a structured schema
  (source form → field definitions → validation/help text) that step 2
  is built on. Keeping this library current (tracking form revisions per
  authority/state/department) is a core part of the product, not an
  afterthought.

## Users

General public — anyone applying for something that requires filling out an
official application form (licenses, permits, certificates, registrations,
etc.), starting with municipal/state government services (e.g. Bangalore
license applications) and expected to expand to other services over time.

## Constraints

- **Web app only** for now — no native mobile apps.
- **WCAG compliance is required**, not optional. This affects the whole
  stack: semantic HTML, keyboard navigation, proper labeling of all form
  fields (critical given the product *is* forms), sufficient color contrast,
  screen-reader-friendly chat interface, and accessible error messaging.
  Treat accessibility regressions as bugs, not follow-ups.
- **Data privacy is a first-class concern.** Users will be entering
  personally identifiable information (names, addresses, ID numbers, etc.)
  into forms and possibly uploading scans of official documents. Default to:
  - Minimal data retention — don't persist sensitive form data or uploaded
    scans longer than needed to serve the user.
  - Clear separation between the general "form schema library" (public,
    non-personal) and per-user submissions (personal, sensitive).
  - No sending of user-entered personal data to third-party services
    (including AI/LLM calls) without an explicit, documented reason and
    the minimum data necessary.
  - Encryption in transit and at rest for anything containing personal data.

## Working conventions

- Prefer accessibility- and privacy-safe defaults over convenience when the
  two conflict, and flag the tradeoff to the user rather than silently
  picking one.
- When adding a new government form to the schema library, keep the schema
  data (field definitions) separate from the UI rendering logic, since the
  same schema needs to drive both the online form and the PDF/print output.
- Since the form library will need to stay current with real government
  sources, avoid hardcoding scraped/official content in ways that make it
  hard to update later — keep source-of-truth references (which
  authority/site/version a form schema came from) alongside the schema.
