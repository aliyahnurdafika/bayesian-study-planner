# Google Calendar Integration

## Overview
This document explains what `calendar_integration.py` does and how to run it. The script connects the project to Google Calendar and creates study-session events based on the action selected through the expected utility calculation.

---

## Requirements

The Google Calendar integration requires a Google Cloud project with the **Google Calendar API enabled**.

The project uses the following Google packages:

- `google-api-python-client`
- `google-auth-httplib2`
- `google-auth-oauthlib`

General project installation instructions are provided in the main `README.md`.

---

## Authentication Files

The Google Calendar integration uses two local files:

```text
credentials.json
token.json
```

`credentials.json` contains the OAuth application credentials, while `token.json` stores the user's authorization token after the first login.

Both files are excluded from Git using `.gitignore` because they contain private authentication information.

---

## Google Cloud Setup

The project uses OAuth 2.0 to authorize access to Google Calendar.

The configuration used for this project is:

- Google Calendar API enabled
- OAuth user type: **External**
- OAuth application status: **Testing**
- OAuth client type: **Desktop App**
- The Google account used for testing is added under **Test users**

---

## `credentials.json`

After creating the Desktop App OAuth client, Google provides a JSON credentials file.

The downloaded file is renamed to `credentials.json`.

It identifies the application to Google's OAuth system.

---

## `token.json`

`token.json` is created automatically after the first successful Google authorization.

It stores the user's authorization information so the application can reuse the authorization without requiring a new login every time the planner runs.

---

## Input

`calendar_integration.py` receives the following values from `study_planner.py` after the recommended action has been selected:

```text
- Recommended action
- Study duration
- Exam date
```

---

## Output

If the selected action requires a study session, the module creates an event in the user's Google Calendar.

The event includes:

```text
- recommended action
- study duration
- exam date
- start and end time
- America/Vancouver time zone
```

Example:

```text
Study Plan: Light Review

Recommended action: Light Review
Study duration: 1 hour(s)
Exam date: 2026-11-10
```

The study session starts one hour after the planner is run.

If the recommended action is `Rest`, no Calendar event is created.

After an event is successfully created, the program prints a link to the Google Calendar event.