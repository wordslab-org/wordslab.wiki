# Github project workflow

## Github concepts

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

### Discussions

With GitHub Discussions, the community for your project can create and participate in conversations within the project's repository. 

You can enable or disable GitHub Discussions for a repository. 
- On GitHub.com, navigate to the main page of the repository.
- Under your repository name, click  Settings.
- Under "Features", select Discussions.

Discussions empower a project's maintainers, contributors, and visitors to gather and accomplish the following goals in a central location, without third-party tools.
- Share announcements and information, gather feedback, plan, and make decisions
- Ask questions, discuss and answer the questions, and mark the discussions as answered
- Foster an inviting atmosphere for visitors and contributors to discuss goals, development, administration, and workflows

If a repository administrator or project maintainer enables GitHub Discussions for a repository, anyone who visits the repository can create and participate in discussions for the repository. 

Repository administrators and project maintainers can manage discussions and discussion categories in a repository, and pin discussions to increase the visibility of the discussion. 

Moderators and collaborators can mark comments as answers, lock discussions, and convert issues to discussions.

You can organize discussions with categories and labels.

#### Categories

You can categorize discussions to help community members begin conversations in the right place, and to help community members find related discussions. All discussions must be created in a category. 

People with maintain or admin permissions define the categories for a repository. Each category has a format: open-ended discussion, question and answer, or announcement. Each repository can have up to 10 categories.

For discussions with a question/answer format, an individual comment within the discussion can be marked as the discussion's answer. GitHub will automatically recognize community members who contribute the most comments marked as answers to discussions with a question/answer format.

Maintainers can use categories with the announcement format to share information, releases, or events. To keep discussions in these categories focused on important updates, only people with maintain or admin permissions can create new discussions, but anyone can comment and reply.

#### Labels

To organize discussions more granularly, you can apply labels. For example, you can use labels to indicate the status of a discussion to make triaging more efficient.

Each repository has one shared set of labels for issues, pull requests, and discussions.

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
