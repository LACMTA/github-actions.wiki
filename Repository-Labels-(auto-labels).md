[auto-labels](https://github.com/LACMTA/github-actions/tree/main/auto-labels)

Each of our labels have two parts: a category and a value.

The high level categories should stay the same.  Some categories' values should be adjusted depending on the project.

## Categories

* Assignee - Use this category when a repo has assignees who cannot be added as a collaborator because they don't have an account or because they are not part of the organization and it's a private repo.  We are using this to track assignees with issues ported from Jira using the Zapier automation.
* Auto - Use this category if there is an automation tied to this issue.
* Priority - Use this category for issue priority.  If an issue is on hold, this can be used to indicate the issue's priority once that issue is in progress again.
* Project - Some repositories/projects include self-contained subcomponents.  Use this category to tie together issues related to that subcomponent.
* Status - Use this category to indicate the status or progress of the issue.  This category has the most variation since needs will depend on workflows.
* Theme - Use this category to track themes, or areas of work within this project/repository.  For example - content updates, infrastructure issues, UX/UI design work, development, etc.
* Type - This category indicates whether an issue is a bug, a task, a question, etc.

## Use Cases

Repo: [metro-dot-net](https://github.com/LACMTA/metro-dot-net/)

This repository uses labels heavily and is our initial test case to work out labeling needs.  It's used to capture and display information from the contractor's (The Glue's) Jira board.