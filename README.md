# TraceReady privacy policy

Effective 18 December 2026

> TraceReady runs entirely on Atlassian's Forge platform. It reads your Jira and Confluence data only to calculate release readiness, stores a small amount of derived data in Atlassian-hosted app storage, and sends nothing to any server outside Atlassian. There is no tracking, advertising or sale of data.

## What TraceReady is

TraceReady is a Forge app for Jira and Confluence. It checks whether a release is audit-ready by tracing requirements to designs, tests and risks, and it can create linked work items, draft corrective actions (CAPA) and publish an audit pack to Confluence when a user asks it to.

## Data the app reads

- Jira work items in the space you choose: summary, type, labels, status, priority, assignee, fix versions, links and change and resolution dates.
- Jira project details: issue types, link types, priorities and versions.
- Confluence spaces you can see, so you can choose where to publish an audit pack.
- Through Atlassian's Teamwork Graph: development items already linked to your work items (pull requests, commits, branches, builds, deployments, repositories), and the Atlassian teams of the person signing off a release.

Requests made from a user's screen or from Rovo run with that user's own permissions, so the app sees only what that user can see. A once-a-day scheduled job records readiness scores for releases that have already been viewed.

## Data the app stores

| Item | Contents | Kept until |
| --- | --- | --- |
| Space settings | Which labels, issue types, link types and priorities define your trace model | Changed or app uninstalled |
| Readiness history | Date, score, counts and the keys of open gaps for a release (up to 120 points) | App uninstalled |
| Release sign-off | Signer's Atlassian account ID and team names (the signer's name is looked up when shown, not stored), the score, a fingerprint of the release state, and the key and title of each gap open at that moment | Revoked or app uninstalled |
| Pull request titles | Title, link and state of linked pull requests a user has been shown, kept per user under their Atlassian account ID | 7 days after they were last read, then deleted automatically |

This data is held in Forge app storage, hosted by Atlassian in the data residency region of your site. Apart from the gap titles in a sign-off, TraceReady does not copy your work item text into its storage.

So that Confluence shows the same result as Jira, a copy of the settings, readiness history and sign-off is also kept in properties of the Jira space they belong to. Anyone who can view that space can read them. This copy contains work item keys, but no names, team names or work item titles; the signer appears only as an account ID.

## Content the app creates for you

When a user clicks a fix button, raises a CAPA or publishes an audit pack (or confirms the same action in Rovo or an MCP client), TraceReady creates Jira work items, links, version notes or Confluence pages as that user. That content belongs to your site and is governed by your Atlassian agreements, not by this app.

## Sharing

TraceReady has no servers of its own and makes no calls outside Atlassian. Data is not sold, shared with third parties or used to train models. Rovo and MCP tool calls are processed by Atlassian under Atlassian's terms.

## Closed and changed accounts

About once a week, TraceReady reports the account IDs it stores to Atlassian, as Atlassian's user privacy rules require. If Atlassian answers that an account was closed, TraceReady deletes the pull request titles kept for it and removes its account ID and team names from its sign-offs, which then show "Former user".

## Logs

Forge keeps short-lived invocation logs that the developer can read for troubleshooting. TraceReady logs error messages and how many releases the daily job checked and accounts it reported, not the content of your work items.

## Removing data

Uninstalling TraceReady from your site removes its app storage under Atlassian's Forge data retention rules. The copies in Jira space properties (names starting with `traceready.`) stay until a Jira administrator deletes them or the space is deleted. Sign-offs can be revoked at any time on the History & sign-off tab, and settings reset on the Settings tab.

## Changes and contact

If this policy changes, the effective date above will be updated. For questions or requests about your data, use the customer support contact shown on TraceReady's installation page.
