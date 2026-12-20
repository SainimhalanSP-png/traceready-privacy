# TraceReady privacy policy

> TraceReady runs entirely on Atlassian's Forge platform. It reads your Jira and Confluence data only to calculate release readiness, stores a small amount of derived data in Atlassian-hosted app storage, and by itself sends nothing to any server outside Atlassian. If you connect an external MCP client, that client receives the answers you ask it for. There is no tracking, advertising or sale of data.

## What TraceReady is

TraceReady is a Forge app for Jira and Confluence. It checks whether a release is audit-ready by tracing requirements to designs, tests and risks, and it can create linked work items, draft corrective actions (CAPA) and publish an audit pack or a comparison of two releases to Confluence when a user asks it to.

## Data the app reads

- Jira work items in the space you choose: summary, type, labels, status, priority, assignee, fix versions, links and change and resolution dates.
- Jira project details: issue types, link types, priorities and versions.
- Confluence spaces you can see, so you can choose where to publish an audit pack.
- Through Atlassian's Teamwork Graph: development items already linked to your work items (pull requests, commits, branches, builds, deployments, repositories), and the Atlassian teams of the person signing off a release.

Requests made from a user's screen or from Rovo run with that user's own permissions, so the app sees only what that user can see. The optional workflow check, which a Jira admin can add to a transition, reads as the app, so that its answer is complete and the same for everyone. Its message names no linked item. A once-a-day scheduled job records readiness scores for releases that have already been viewed.

## Data the app stores

| Item | Contents | Kept until |
| --- | --- | --- |
| Space settings | Which labels, issue types, link types and priorities define your trace model, the industry, the approval roles and the rules you turned on | Changed or app uninstalled |
| Readiness history | Date, score, counts and the keys of open gaps for a release (up to 120 points) | App uninstalled |
| Change predictions | For a simulated change: the key of the item, the time, the score before and after, the keys of the open gaps, and how it turned out (up to 40 per space) | Replaced by newer ones, sample reset, or app uninstalled |
| Release sign-off | Signer's Atlassian account ID and team names (the signer's name is looked up when shown, not stored), the score, a fingerprint of the release state, the key and title of each gap open at that moment, the approval rules in force, and the reason the signer typed for accepting open gaps | Revoked or app uninstalled |
| Signed evidence | For each work item behind a sign-off: its key, role, links and their types, status in the trace, risk level, and the dates its text last changed and its test passed. Also the space settings that decide what counts. No titles, descriptions or names | Sign-off revoked or replaced, or app uninstalled |
| Published audit packs | For the 10 newest packs of each release: the title, link, Confluence space and version of the page, the time, the score, the evidence fingerprint and the same evidence record as for a sign-off, so the pack can be verified later. The title contains the name of the Jira space and the release | Replaced by newer packs, or app uninstalled |
| Approvals by role | The decision, role, time, score and evidence fingerprint, the person's Atlassian account ID (the name is looked up when shown, not stored) and the comment they typed | Withdrawn or app uninstalled |
| Re-test requests | Key of the test and the requirement, and the time of the change that was reported | App uninstalled |
| Pull request titles | Title, link and state of linked pull requests a user has been shown, kept per user under their Atlassian account ID | 7 days after they were last read, then deleted automatically |

This data is held in Forge app storage, hosted by Atlassian in the data residency region of your site. Apart from the gap titles in a sign-off and the reasons and comments people type, TraceReady does not copy your work item text into its storage.

So that Confluence shows the same result as Jira, a copy of the settings, readiness history, approvals and sign-off is also kept in properties of the Jira space they belong to. Anyone who can view that space can read them. This copy contains work item keys, but no names, team names, work item titles, typed reasons or comments; people appear only as account IDs.

## Content the app creates for you

When a user clicks a fix button, raises a CAPA, creates a change task, asks for a re-test, or publishes an audit pack or a release comparison (or confirms the same action in Rovo or an MCP client), TraceReady creates Jira work items, comments, links, version notes or Confluence pages as that user. If an administrator of the space turns on daily re-test comments, TraceReady writes those as the app. All of that content belongs to your site and is governed by your Atlassian agreements, not by this app.

## Sharing

TraceReady has no servers of its own and makes no calls outside Atlassian. Data is not sold, shared with third parties or used to train models. Rovo and MCP tool calls are processed by Atlassian under Atlassian's terms. When someone connects an external MCP client and signs in, the results of the tools they use, such as work item keys, titles and gaps, are returned to that client. What happens to them there is governed by the terms of that client.

## Closed and changed accounts

About once a week, TraceReady reports the account IDs it stores to Atlassian, as Atlassian's user privacy rules require. If Atlassian answers that an account was closed, TraceReady deletes the pull request titles kept for it and removes its account ID and team names from its sign-offs and approvals, which then show "Former user".

## Logs

Forge keeps short-lived invocation logs that the developer can read for troubleshooting. TraceReady logs error messages and how many releases the daily job checked and accounts it reported, not the content of your work items.

## Removing data

Uninstalling TraceReady from your site removes its app storage under Atlassian's Forge data retention rules. The copies in Jira space properties (names starting with `traceready.`) stay until a Jira administrator deletes them or the space is deleted. Sign-offs can be revoked at any time on the History & sign-off tab, and settings reset on the Settings tab.

## Changes and contact

If this policy changes, the new version will be published on this page. For questions or requests about your data, use the customer support contact shown on TraceReady's installation page.
