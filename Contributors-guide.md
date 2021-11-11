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
