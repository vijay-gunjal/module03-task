# Jira Sprint Progress Dashboard Requirements

## Purpose

Provide a local dashboard that helps the team see whether its active sprint is on track and what needs attention.

## Scope and audience

- Cover one team's active sprint in Jira project `EPAMTEST`.
- Jira site: `https://jiraeu.epam.com/`.
- The site was confirmed as Jira Data Center/Server, not Jira Cloud.
- The dashboard will run locally in this project. A deployment target beyond local use has not been selected.

## Progress and attention indicators

- Show sprint progress using both issue counts and story points.
- Compare completed story points with the expected progress for the fraction of sprint time elapsed.
- Highlight blocked work, overdue work, pace concerns, and sprint-goal risk.
- Automatically flag sprint-goal risk when completed story points are more than 10% behind expected pace. Treat this as a pace-based proxy; do not attempt to infer goal risk from the sprint-goal text.
- Reflect changes to sprint scope (work added or removed after sprint start).
- Count issues with the exact statuses `Done` and `Closed` as completed.
- Include subtasks only when they have their own estimate.

## Issue list

- Include a filterable issue list beneath the summary.
- The selected issue-list field is story points only.
- **Usability concern:** a points-only list cannot identify or distinguish issues. Confirm whether issue key/title and status may also be shown before implementation.

## Jira integration

- Connect to the Jira Data Center/Server site and read the team's active sprint and issue data.
- Refresh when the dashboard loads and provide a manual refresh action.
- The initial authentication preference was an API token in an environment variable or secret store, never committed to source control. This was selected while the site was believed to be Jira Cloud; verify the supported Data Center authentication method before implementation.

## Open questions

1. What Jira Data Center/Server version is running? This was not confirmed.
2. Which authentication method does this instance support (for example, a personal access token)?
3. Should the issue list remain points-only, or include identifying fields such as issue key/title and status?
4. What exact Jira data or rules identify an issue as blocked, and how should overdue work be determined?
5. How should sprint scope changes affect the expected-pace calculation?
6. Which local framework or run command should be used? Not yet selected.
