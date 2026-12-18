# TraceReady for Jira: user guide

TraceReady shows whether a release has complete traceability evidence. It follows the links between your requirements, designs, tests and risks in Jira and lists every gap with a way to fix it.

TraceReady reports facts from Jira. It does not give regulatory, legal, medical or safety advice, and it does not decide whether a product is safe, compliant or may be released. A qualified person makes those decisions.

## Set up

1. Install TraceReady on your Jira site. You need to be a site administrator.
2. Open **Apps → TraceReady** in the Jira sidebar.
3. To try it first, click **Create sample space**. It creates a space called Insulin Pump with 38 work items and some gaps to find. **Remove sample data** deletes those work items again.

## Use it on your own space

1. Give each work item one of these labels: `tr-requirement`, `tr-design`, `tr-test` or `tr-risk`. You can use your own labels or work types instead: a space administrator can map them in the **Settings** tab.
2. Link related work items with **relates to**: design to requirement, test to requirement, risk to the requirement that controls it.
3. Set the fix version, so that each item belongs to a release.
4. A test counts as passed when it is done. Risks with the priority High or Highest count as high risks.

## What you see

| Tab | What it shows |
|---|---|
| Overview | The readiness score, the verdict and every gap, with a button to fix it where possible |
| Trace matrix | Each requirement with its design, tests, risks and code evidence |
| Risks | Each risk and whether its control is verified |
| History & sign-off | How the score changed, and the sign-off of a release |
| Settings | Which labels, work types, links and priorities TraceReady uses |

**Gaps.** TraceReady reports requirements with no test, no design or a test that has not passed, requirements that changed after their test passed, risks with no control, high risks whose control is not verified, and tests that are not linked to a requirement.

**Sign-off.** A release without blocking gaps can be signed off. The sign-off keeps a fingerprint of the evidence and is marked as out of date when the evidence changes. The signer or a space administrator can revoke it.

**On a work item.** Click the **Apps** button and choose **TraceReady trace** to see what the item is linked to and what is missing.

**On a dashboard.** Add the gadget **TraceReady release readiness** and choose a space and a release.

**With Rovo.** If Rovo is on your site, choose the **TraceReady Auditor** agent and ask, for example, "Which traceability gaps are open in release 2.3 of project PUMP?" The agent asks before it changes anything.

## Permissions

| Permission | Why TraceReady needs it |
|---|---|
| View Jira work items, spaces and users | To read work items, links, versions and change history, and to show the name of the person who signed off |
| Create and edit Jira work items | To create missing items, links and draft CAPA work items when you click a button |
| Manage Jira spaces and settings | To create the sample space and its versions, and to check who may change settings |
| App storage | To keep settings, readiness history and sign-offs |
| Report personal data | To tell Atlassian which account IDs are stored, so that closed accounts are erased |
| Teamwork Graph | To show linked pull requests, commits and deployments, and the teams of the person signing off |

TraceReady makes no calls outside Atlassian. See the [privacy policy](https://github.com/SainimhalanSP-png/traceready-privacy).

## Questions

- **"No traceable items yet"**: no work item in this space has the labels or work types from the Settings tab.
- **A requirement says it changed after its test passed**: its summary or description was edited after the test was done. Run the test again and move it to Done again.
- **A space has more than 5,000 matching items**: choose one release.

For help, use the support contact on the Marketplace listing.
