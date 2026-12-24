# Issue tracker: Jira

Issues, specs, and tickets for this repo live in the Jira project `ADGR`.
Code and pull requests live on GitHub. GitHub Issues is not used.

This repo is public. Keep the Jira site URL and cloud ID out of it, and out of
GitHub. Look the cloud ID up at run time with
`getAccessibleAtlassianResources`, and use the site that holds `ADGR`.

## Tools

- **Atlassian connector** (Atlassian MCP server): every operation below.
- **T3 Code**: `link_issue` with the key, for each issue you file or take on,
  so it shows beside the thread.
- **Without the connector**: use the [T3 fallback](#t3-fallback).

## Operations

- **Read**: `getJiraIssue` with `issueIdOrKey: "ADGR-<n>"` and
  `view: "evidence"`, which includes its links. Read its comments with
  `listJiraIssueComments`.
- **List**: `searchJiraIssuesUsingJql` with
  `project = ADGR AND statusCategory != Done AND labels = "<label>" ORDER BY updated DESC`.
- **Create**: `createJiraIssue` with `projectKey: "ADGR"`, an `issueType` of
  `Task`, `Bug`, `Story`, or `Epic`, a `summary`, a Markdown `description`,
  and the triage label in `labels`.
- **Sub-issue**: `createJiraIssue` with `parent: "ADGR-<n>"`. Under an Epic,
  use `issueType: "Task"`. Under any other type, use `"Subtask"`.
- **Blocked by**: `createJiraIssueLink`, run through `executeWrite`, with
  `linkType: "Blocks"`, `inwardIssue: "<blocker>"`, and
  `outwardIssue: "<blocked>"`. A ticket is unblocked when every blocker is
  `Done`.
- **Claim**: get your account ID from `atlassianUserInfo`, set it with
  `editJiraIssue` and `assignee: {"id": "<accountId>"}`, then move the issue to
  `In Progress` with `transitionJiraIssue`. An issue that has an assignee or is
  `In Progress` is claimed.
- **Comment**: `addOrEditJiraIssueComment` with a Markdown `commentBody`.
- **Label**: read the current labels, then call `editJiraIssue` with
  `fields: [{"id": "labels", "value": [...]}]`, using the strings in
  `triage-labels.md`. The list replaces every existing label, so include the
  ones to keep.
- **Close**: comment the reason, then call `transitionJiraIssue` with
  `targetStatus: {"name": "Done"}`.

## T3 fallback

- **Read, list, comment**: `read_issue`, `list_issues`, `comment_on_issue`.
- **Create**: `create_issue` with `scope: "ADGR"` and the triage label in
  `labels`.
- **Sub-issue and Blocked by**: open the body with `Parent: ADGR-<n>` and
  `Blocked by: ADGR-<n>, ADGR-<m>` lines.
- **Claim**: `set_issue_state` to `In Progress`, then comment who claimed it.
- **Label**: set at creation only. To change one later, comment
  `Triage: <label>` and ask the user to change it in Jira.
- **Close**: comment the reason, then `set_issue_state` to `Done`.

When reading a ticket, check both its Jira links and its body lines for a
parent and blockers.

## Pull requests

- Put the key in the branch name and at the end of the PR title, as in
  `(ADGR-<n>)`.
- Comment the PR's URL on the Jira issue, and close the issue after the PR
  merges.

## Skill actions

- **Publish a spec** (`specs`): comment the spec on its source issue.
- **Publish tickets** (`to-tickets`): create one issue per ticket as a
  sub-issue of the source issue, then add each Blocked by link.
- **Claim a ticket** (`swarm-tickets`): do the steps in Claim.
