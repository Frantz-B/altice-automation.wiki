## Smoke Test
* smoke test only stories for `Build` releases
* smoke test bug/story for `Patch` releases

## Jira tickets
* verify all tickets have:
  - Relevant PRs associated, that has `merged` status
  - Developer for the repo listed as the `Primary Developer`
  - Proper release version that correlates with current Github tag & milestone
  - Create/Update jira query for Product Manager to find stories released in the current sprint

## Github PRs
* Verify all relevant PRs have:
  - Proper milestone attached, that correlates to the intended Release Tag version
  - Proper label; `bug` for PRs associated with jira bugs *OR* `enhancement` for PRs associated with jira stories

## Github Release Notes
* Generate Github release notes markdown() using created script
* Apply Github release notes markdown() to Github Release Tag version
* Close current milestone that correlates to Released Tag version
* Create new milestone in Github that correlates to next Release Tag version

## Send out Notifications
* Notify project-silo & QA Team:
  - Smoke test Passed
  - Github Release Notes Updated
  - New Milestone Number
* Send slack release notes markdown() to production channel chat
* Send jira_release query in slack to team chat and target Product Manager
* :warning: Send slack release notes markdown() to ad-tag channel chat if Release Tag has a KAT PR

