# Try TraceReady

**See what one edit would break before you press Save.**

A requirement has a test, and the test is green. Then somebody edits the requirement. The green tick is still there, but it no longer proves anything. TraceReady finds that in Jira, and shows what the next edit would break before anyone makes it.

It is for teams that must prove every requirement was designed, tested and covered against risk: medical devices, cars, aircraft.

## Try it in 5 minutes

You need an Atlassian Cloud site with Jira and Confluence, and you must be its administrator. Open the installation link, choose your site, leave both products ticked and click **Install**.

1. In Jira, open **Apps → TraceReady** and click **Create sample space**. After about a minute you have an insulin pump project with 38 work items.
2. Look at **Release 2.3**: **80/100, Not audit-ready**. Open **Trace matrix** and click **Why?** next to "Pump suspends delivery when glucose < 70". You see the rule, the two dates and the link behind the answer.
3. Choose **Release 2.2**: **100/100**. Open **History & sign-off** and sign it off.
4. Open **Change impact**, pick "Occlusion alarm sounds within 30 min of a blocked line" and click **Simulate change**. You see **100 → 71**. Nothing has changed in Jira yet.
5. Now edit the description of that requirement in Jira, save, and click **Refresh** in TraceReady. The score is **71**, and the page says **It happened as predicted**. Your sign-off names the requirement that changed.

Prefer a tour? **Start guided audit** takes you through the main story in five steps. **Remove sample data** deletes the sample work items again.

## What you see

| Tab | What it shows |
|---|---|
| Overview | The score, the verdict and every gap, with a button to fix it where possible |
| Trace matrix | Each requirement with its design, tests, risks and linked code, and **Why?** for each answer |
| Risks | Each risk and whether its control is verified |
| Change impact | Tests to run again, risks exposed, the score before and after, a graph, and whether earlier predictions came true |
| Compare releases | Gaps that are new, carried over, closed or back |
| History & sign-off | How the score changed, approvals by role, the sign-off and what changed since |
| Audit pack | Publish the proof as a Confluence page, and verify later that it still holds |
| Settings | Which labels, work types, links and priorities count, your industry and the approval rules |

Also in TraceReady:
- **On a work item:** click the **Apps** button and choose **TraceReady trace**.
- **On a dashboard:** add the gadget **TraceReady release readiness**.
- **In Confluence:** type `/TraceReady` to add a live readiness card to a page.
- **In Rovo:** choose the **TraceReady Auditor** agent and ask "Is release 2.3 of project PUMP audit-ready?" It asks before it changes anything.
- **In a workflow (optional):** a Jira administrator can add the **TraceReady evidence check** to a transition. A requirement or risk then cannot move on while its test evidence is missing or out of date.

## Use it on your own space

1. Give each work item one label: `tr-requirement`, `tr-design`, `tr-test` or `tr-risk`. Or map your own labels or work types in **Settings**.
2. Link related items with **relates to**: design to requirement, test to requirement, risk to the requirement that controls it.
3. Set the fix version, so that each item belongs to a release.
4. Give high risks the priority **High** or **Highest**.

## How it decides

The score is calculated by fixed rules. There is no AI in it.

- Every linked test must have passed, not only one.
- A test must have passed after the requirement and the test itself were last edited.
- A test closed as rejected, cancelled or not run is not a pass.
- Every risk needs a control, and every control of a high risk must be verified.
- A release with blocking gaps cannot be signed off.

TraceReady reports facts from Jira. It does not give regulatory, legal, medical or safety advice, and it does not certify anything. A qualified person makes those decisions.

## Your data

TraceReady runs on Atlassian Forge, has no servers of its own, and by itself sends nothing outside Atlassian. If you connect an external MCP client, that client receives the answers you ask it for. See the [privacy policy](README.md).

## Questions

- **"No traceable items yet":** no work item in this space has the labels or work types from the Settings tab.
- **A requirement says it changed after its test passed:** its summary or description was edited after the test was done. Run the test again and move it to Done again.
- **A space has more than 5,000 matching items:** TraceReady says so instead of showing a score it cannot stand behind.
