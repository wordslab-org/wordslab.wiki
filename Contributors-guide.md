# Github project workflow

## Github concepts

### Projects

A project is a customizable spreadsheet that integrates with your issues and pull requests on GitHub. 

You can customize the layout by filtering, sorting, and grouping your issues and PRs. 

You can also add custom fields to track metadata. 

Your project automatically stays up-to-date with the information on GitHub. When a pull request or issue changes, your project reflects that change. 

This integration also works both ways, so that when you change information about a pull request or issue from your project, the pull request or issue reflects that information.

#### Task Metadata

You can use custom fields to add metadata to your tasks. For example, you can track the following metadata:
- a date field to track target ship dates
- a number field to track the complexity of a task
- a single select field to track whether a task is Low, Medium, or High priority
- a text field to add a quick note
- an iteration field to plan work week-by-week

#### Project Views

You can view your project as a high density table layout or as a board.

To help you focus on specific aspects of your project, you can group, sort, or filter items.

You can use the project command palette (Ctrl-k) to quickly change views or add fields. The command palette guides you so that you don't need to memorize custom keyboard shortcuts.

#### Automating project management tasks

Projects (beta) offers built-in workflows. For example, when an issue is closed, you can automatically set the status to "Done." 

You can also use the GraphQL API and GitHub Actions to automate routine project management tasks. 

### Issues 

Use GitHub Issues to track ideas, feedback, tasks, or bugs for work on GitHub.

You can use issues for a wide range of purposes :
- Tracking ideas
- Collecting feedback
- Planning tasks
- Reporting bugs

To stay updated on the most recent comments in an issue, you can subscribe to an issue to receive notifications about the latest comments. To quickly find links to recently updated issues you're subscribed to, visit your dashboard.

To help contributors open meaningful issues that provide the information that you need, you can use issue forms and issue templates.

You can @mention collaborators who have access to your repository in an issue to draw their attention to a comment.

To link related issues in the same repository, you can type # followed by part of the issue title and then clicking the issue that you want to link.

To communicate responsibility, you can assign issues. 

If you find yourself frequently typing the same comment, you can use saved replies. 

To track issues as part of a larger issue, you can use task lists.

To categorize related issues, you can use labels and milestones.

#### Task lists
 
It can be helpful to break large issues into smaller tasks, or to track multiple related issues in a single larger issue. 

Add a task list to your issue by prefacing list items with [ ]. 

Reference existing issues by issue number or URL. 

You can use plain text to track tasks that don't have a corresponding issue and convert them to issues later.

#### Labels

Add a label to categorize your issue.

Users can filter issues by label to find all issues that have a specific label.

You can use the default labels, or you can create a new label.

#### Milestones

You can add a milestone to track the issue as part of a date based target.

A milestone will show the progress of the issues as the target date approaches.

#### Projects

You can add the issue to an existing project. 

If you are using projects (beta), you can also populate metadata for the project. 

#### Comments

After your issue is created, continue the conversation by adding comments to the issue. 

You can @mention collaborators or teams to draw their attention to a comment. 

To link related issues in the same repository, you can type # followed by part of the issue title and then clicking the issue that you want to link. 

### Discussions

You can use GitHub Discussions to ask and answer questions, share information, make announcements, and conduct or participate in conversations about a project. 

## Releases Versioning

Semantic versioning : major.minor.build.
- major : new concepts
- minor : new features
- build : bug fixes and small improvements

Versions will be named 0.x until the first version of the platform is ready for production.

Tags to describe the status of a release (major.minor) : 
- dev : in active development, use at your own risk
- preview : feature complete and ready to be tested
- latest : latest stable version
- supported : older version still supported for bug fixes
- deprecated : older version with no support

## Project Boards

One project board per release, named "wordslab v$(maj).$(min)", and using the template "Automated Kanban".
