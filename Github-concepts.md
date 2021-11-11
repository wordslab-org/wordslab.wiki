# Account

## Types of accounts

**Personal user accounts**

Every person who uses GitHub.com has their own user account, which includes:
- Unlimited public and private repositories with GitHub Free
- Unlimited collaborators with GitHub Free
- Additional features for private repositories with GitHub Pro
- Ability to invite repository collaborators

With Enterprise Managed Users, instead of using your personal account, members of an enterprise with managed users are provisioned accounts using the enterprise's identity provider (IdP). Managed users authenticate using their IdP instead of a GitHub.com username and password.

Managed users can only interact with users, repositories, and organizations that are part of their enterprise. Managed users have read-only access to the rest of GitHub.com. 

**Organization accounts**

Organizations are shared accounts where groups of people can collaborate across many projects at once. 

Owners and administrators can manage member access to the organization's data and projects with sophisticated security and administrative features.

Organizations include:
- Unlimited membership with a variety of roles that grant different levels of access to the organization and its data
- The ability to give members a range of access permissions to your organization's repositories
- Nested teams that reflect your company or group's structure with cascading access permissions and mentions
- The ability for organization owners to view members' two-factor authentication (2FA) status
- The option to require all organization members to use two-factor authentication

You can use organizations for free, with GitHub Free, which includes unlimited collaborators on unlimited public repositories with full features, and unlimited private repositories with limited features.

**Enterprise accounts**

With enterprise accounts, you can centrally manage policy and billing for multiple GitHub.com organizations. 

## Personal dashboard

Your personal dashboard is the first page you'll see when you sign in on GitHub.

To access your personal dashboard once you're signed in, click the Github logo in the upper-left corner of any page on GitHub.

In the "Recent activity" section of your news feed, you can quickly find and follow up with recently updated issues and pull requests you're working on.

Open issues and pull requests appear in the recent activity section when:
- You have opened an issue or pull request.
- Someone has commented on an issue or pull request you opened.
- Your issue or pull request was reopened.
- Your review was requested on a pull request.
- You were assigned to an issue or pull request.
- You referenced an issue or pull request via a commit.
- You commented on an issue or pull request.

In the left sidebar of your dashboard, you can access the top repositories and teams you use.

The list of top repositories is automatically generated, and can include any repository you have interacted with, whether it's owned directly by your account or not.

In the "All activity" section of your news feed, you can view updates from repositories you're subscribed to and people you follow. The "All activity" section shows updates from repositories you watch or have starred, and from users you follow.

You'll see updates in your news feed when a user you follow:
- Stars a repository.
- Follows another user.
- Creates a public repository.
- Opens an issue or pull request with "help wanted" or "good first issue" label on a repository you're watching.
- Pushes commits to a repository you watch.
- Forks a public repository.
- Publishes a new release.

In the "Explore repositories" section on the right side of your dashboard, you can explore recommended repositories in your communities. Recommendations are based on repositories you've starred or visited, the people you follow, and activity within repositories that you have access to

## Personal repository

A repository owned by a user account has two permission levels: the repository owner and collaborators.

You can invite users to become collaborators to your personal repository.
- Ask for the username of the person you're inviting as a collaborator. 
- On GitHub.com, navigate to the main page of the repository.
- Under your repository name, click  Settings.
- In the left sidebar, click Manage access.
- Click Invite a collaborator.
- In the search field, start typing the name of person you want to invite, then click a name in the list of matches.
- Click Add NAME to REPOSITORY.
- The user will receive an email inviting them to the repository. Once they accept your invitation, they will have collaborator access to your repository.

Pending invitations will expire after 7 days, restoring any unclaimed licenses.

When you remove a collaborator from your project, they lose read/write access to your repository. 

If the repository is private and the person has created a fork, then that fork is also deleted.

If you no longer want to be a collaborator on someone else's repository, you can remove yourself
- In the upper-right corner of any page, click your profile photo, then click Settings.
- In the left sidebar, click Repositories.
- Next to the repository you want to leave, click Leave.
- Read the warning carefully, then click "I understand, leave this repository.

We recommend inviting another GitHub user to be your successor, to manage your user owned repositories if you cannot. 

As a successor, they will have permission to:
- Archive your public repositories.
- Transfer your public repositories to their own user owned account.
- Transfer your public repositories to an organization where they can create repositories.

Successors cannot log into your account.

An appointed successor can manage your public repositories after presenting a death certificate then waiting for 7 days or presenting an obituary then waiting for 21 days. 

Repositories owned by user accounts have one owner. Ownership permissions can't be shared with another user account.

Collaborators on a personal repository can pull (read) the contents of the repository and push (write) changes to the repository.

There is only one owner of a user-owned project board; this permission cannot be shared with another user account. 

In addition to the owner, other people can collaborate on project boards. There are three levels of permissions for project board collaborators:
- Read, which gives people permission to view a project board.
- Write, which gives people permission to view a project board, link repositories to a project board, and interact with a project board. 
- Admin, which gives people permission to view a project board, interact with a project board, manage project board settings, and manage other people's access to the project board.

# Organizations

## Membership

Organization members can have owner, billing manager, or member roles. 
- Owners have complete administrative access to your organization
- Billing managers can manage billing settings
- Member is the default role for everyone else. 

You can manage access permissions for multiple members at a time with teams. 

## Organization repository

You can give organization members, outside collaborators, and teams of people different levels of access to repositories owned by an organization by assigning them to roles. 

From least access to most access, the roles for an organization repository are:
- Read: Recommended for non-code contributors who want to view or discuss your project
- Triage: Recommended for contributors who need to proactively manage issues and pull requests without write access
- Write: Recommended for contributors who actively push to your project
- Maintain: Recommended for project managers who need to manage the repository without access to sensitive or destructive actions
- Admin: Recommended for people who need full access to the project, including sensitive and destructive actions like managing security or deleting a repository

Organization owners can set base permissions that apply to all members of an organization when accessing any of the organization's repositories.

Organization owners can also choose to further limit access to certain settings and actions across the organization.

In addition to managing organization-level settings, organization owners have admin access to every repository owned by the organization. 

[Permissions for each role](https://docs.github.com/en/organizations/managing-access-to-your-organizations-repositories/repository-roles-for-an-organization#permissions-for-each-role)

Organization owners can view people’s access to a repository within an organization.
- On GitHub.com, navigate to the main page of the repository.
- Under your repository name, click  Insights.
- In the left sidebar, click People.

### Individual access

Giving a person access to a repository
- On GitHub.com, navigate to the main page of the repository.
- Under your repository name, click  Settings.
- In the left sidebar, click Manage access.
- To the right of "Manage access", click Invite teams or people.
- In the search field, start typing the name of the person to invite, then click a name in the list of matches.
- Under "Choose a role", select the repository role to assign the person, then click Add NAME to REPOSITORY.

Managing an individual's access to an organization repository
- In the top right corner of GitHub.com, click your profile photo, then click Your organizations.
- Click the name of your organization.
- Under your organization name, click  People.
- Click either Members or Outside collaborators to manage people with different types of access.
- To the right of the name of the person you'd like to manage, use the  drop-down menu, and click Manage.
- On the "Manage access" page, next to the repository, click Manage access.
- Review the person's access to a given repository, such as whether they're a collaborator or have access to the repository via team membership.

When you remove a collaborator from a repository in your organization, the collaborator loses read and write access to the repository. If the repository is private and the collaborator has forked the repository, then their fork is also deleted, but the collaborator will still retain any local clones of your repository.

### Team access

You can give a team access to a repository, remove a team's access to a repository, or change a team's permission level for a repository.

These operations follow the same procedure as for an individual, but selecting the Teams tab of your organization instead of the People tab.

### Outside collaborator

An outside collaborator is a person who isn't explicitly a member of your organization, but who has Read, Write, or Admin permissions to one or more repositories in your organization.

Adding an outside collaborator to a private repository will use one of your organization's paid licenses.

An organization owner can restrict the ability to invite collaborators. 

# Issues 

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

## Task lists
 
It can be helpful to break large issues into smaller tasks, or to track multiple related issues in a single larger issue. 

Add a task list to your issue by prefacing list items with [ ]. 

Reference existing issues by issue number or URL. 

You can use plain text to track tasks that don't have a corresponding issue and convert them to issues later.

## Labels

Add a label to categorize your issue.

Users can filter issues by label to find all issues that have a specific label.

You can use the default labels, or you can create a new label.

## Milestones

You can add a milestone to track the issue as part of a date based target.

A milestone will show the progress of the issues as the target date approaches.

## Projects

You can add the issue to an existing project. 

If you are using projects (beta), you can also populate metadata for the project. 

## Comments

After your issue is created, continue the conversation by adding comments to the issue. 

You can @mention collaborators or teams to draw their attention to a comment. 

To link related issues in the same repository, you can type # followed by part of the issue title and then clicking the issue that you want to link. 

# Projects

A project is a customizable spreadsheet that integrates with your issues and pull requests on GitHub. 

You can customize the layout by filtering, sorting, and grouping your issues and PRs. 

You can also add custom fields to track metadata. 

Your project automatically stays up-to-date with the information on GitHub. When a pull request or issue changes, your project reflects that change. 

This integration also works both ways, so that when you change information about a pull request or issue from your project, the pull request or issue reflects that information.

## Task Metadata

You can use custom fields to add metadata to your tasks. For example, you can track the following metadata:
- a date field to track target ship dates
- a number field to track the complexity of a task
- a single select field to track whether a task is Low, Medium, or High priority
- a text field to add a quick note
- an iteration field to plan work week-by-week

## Project Views

You can view your project as a high density table layout or as a board.

To help you focus on specific aspects of your project, you can group, sort, or filter items.

You can use the project command palette (Ctrl-k) to quickly change views or add fields. The command palette guides you so that you don't need to memorize custom keyboard shortcuts.

## Automating project management tasks

Projects (beta) offers built-in workflows. For example, when an issue is closed, you can automatically set the status to "Done." 

You can also use the GraphQL API and GitHub Actions to automate routine project management tasks. 

# Discussions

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

## Categories

You can categorize discussions to help community members begin conversations in the right place, and to help community members find related discussions. All discussions must be created in a category. 

People with maintain or admin permissions define the categories for a repository. Each category has a format: open-ended discussion, question and answer, or announcement. Each repository can have up to 10 categories.

For discussions with a question/answer format, an individual comment within the discussion can be marked as the discussion's answer. GitHub will automatically recognize community members who contribute the most comments marked as answers to discussions with a question/answer format.

Maintainers can use categories with the announcement format to share information, releases, or events. To keep discussions in these categories focused on important updates, only people with maintain or admin permissions can create new discussions, but anyone can comment and reply.

## Labels

To organize discussions more granularly, you can apply labels. For example, you can use labels to indicate the status of a discussion to make triaging more efficient.

Each repository has one shared set of labels for issues, pull requests, and discussions.
