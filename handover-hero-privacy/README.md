# Handover Hero — Privacy Policy

Effective 20 December 2026 · Provided by Kevin Saputra ·
Contact: topibundar.id@gmail.com

Handover Hero is an Atlassian Forge app for Jira. It builds a ranked
shift-handover brief from a Jira project and, only after explicit user
confirmation, creates a follow-up task. This policy explains what data the
app touches.

## Data the app accesses

When a user invokes the app, it reads the following fields of Jira issues
in the project or issue the user named: issue key, summary, status,
assignee display name, priority, last-updated date, due date, and labels.
It requests only the `read:jira-work` and `write:jira-work` scopes.

Every Jira request runs as the invoking user (`api.asUser()`), so the app
can never read or write anything beyond that user's own Jira permissions.

## Data the app creates

Only when the user explicitly confirms the project, summary, and
description, the app creates one follow-up Task in that Jira project with
the label `handover-hero`. It creates nothing else.

## Storage, sharing, and tracking

- The app stores no personal data. It keeps no database, cache, or copies
  of issue content; each brief is computed in memory from the Jira
  response and returned to the user.
- The app sends no data to any third party. It makes no external network
  calls and uses no analytics, advertising, or tracking.
- The app calls no large language model of its own; scoring is
  deterministic code. If you invoke it through Atlassian Rovo or an MCP
  client, your prompt and the returned brief are handled by that product
  under its own terms.
- As a Forge app, it runs on Atlassian's platform; Atlassian may process
  invocation metadata and logs under Atlassian's own privacy policy.

## Retention and deletion

Because the app retains nothing, there is nothing to delete on our side.
Follow-up tasks it created live in your Jira project under your control.
Uninstalling the app from your Jira site ends all access immediately.

## Changes and contact

If this policy changes, the updated version will be published at this URL
with a new effective date. Questions: topibundar.id@gmail.com.
