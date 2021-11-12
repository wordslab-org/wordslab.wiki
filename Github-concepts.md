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

## Organization profile

You can share information about how to engage with your organization by creating an organization profile README. GitHub shows your organization profile README in the "Overview" tab of your organization.

You can choose what information to include your organization profile README. Here are some examples of information that may be helpful in your organization's profile README.
- An "About" section that describes your organization
- Guidance for getting help in the organization

Adding an organization profile README
- If your organization does not already have a public .github repository, create a public .github repository.
- In your organization's .github repository, create a README.md file in the profile folder.
- Commit the changes to the README.md file. The content of the README.md will appear on your organization's profile.

## Membership

You can invite anyone to become a member of your organization using their GitHub username or email address.

Pending invitations will expire after 7 days, restoring any unclaimed licenses.

If your organization requires members to use two-factor authentication, users that you invite must enable two-factor authentication before accepting the invitation. 

Inviting a user to join your organization
- In the top right corner of GitHub.com, click your profile photo, then click Your organizations.
- Click the name of your organization.
- Under your organization name, click  People.
- On the People tab, click Invite member.
- Type the username, full name, or email address of the person you want to invite and click Invite.
- If the person you're inviting was an organization member within the last three months, choose whether to restore their privileges or start fresh, then click Invite and reinstate or Invite and start fresh.
- If the person you're inviting has never been a member of the organization or if you cleared their privileges, choose an organization role for the user.
- Optionally, add the user to teams in the organization.
- Click Send invitation.
- The invited person will receive an email inviting them to the organization. They will need to accept the invitation before becoming a member of the organization. You can edit or cancel an invitation any time before the user accepts.

Organization members can have owner, billing manager, or member roles. 
- Owners have complete administrative access to your organization
- Billing managers can manage billing settings
- Member is the default role for everyone else. 

Security manager is an organization-level role that organization owners can assign to any team in an organization. When applied, it gives every member of the team permissions to manage security alerts and settings across your organization, as well as read permissions for all repositories in the organization.

You can manage access permissions for multiple members at a time with teams. 

While you can add users to an organization you've created, you can't create personal user accounts on behalf of another person.

Because you access an organization by logging in to a user account, each of your team members needs to create their own user account. After you have usernames for each person you'd like to add to your organization, you can add the users to teams.

Outside collaborators : To keep your organization's data secure while allowing access to repositories, you can add outside collaborators. An outside collaborator is a person who has access to one or more organization repositories but is not explicitly a member of the organization, such as a consultant or temporary employee. 

## Teams

Teams are groups of organization members that reflect your company or group's structure with cascading access permissions and mentions.

You can use team synchronization to automatically add and remove organization members to teams through an identity provider. 

Organization owners and team maintainers can give teams admin, read, or write access to organization repositories. 

Organization members can send a notification to an entire team by mentioning the team's name. 

Organization members can also send a notification to an entire team by requesting a review from that team.

Organization members can request reviews from specific teams with read access to the repository where the pull request is opened. 

Teams can be designated as owners of certain types or areas of code in a CODEOWNERS file.

Teams can be visible or secret:
- Visible teams can be viewed and @mentioned by every organization member.
- Secret teams are only visible to the people on the team and people with owner permissions. They're great for hiding teams with sensitive names or members, such as those used for working with external partners or clients. Secret teams cannot be nested under parent teams or have child teams.

You can view all the teams you belong to on your personal dashboard.

Each team has its own page within an organization. On a team's page, you can view team members, child teams, and the team's repositories. Organization owners and team maintainers can access team settings and update the team's description and profile picture from the team's page.

Organization members can create and participate in discussions with the team. 

You can reflect your group or company's hierarchy within your GitHub organization with multiple levels of nested teams. A parent team can have multiple child teams, while each child team only has one parent team. You cannot nest secret teams.

Child teams inherit the parent's access permissions, simplifying permissions management for large groups. Members of child teams also receive notifications when the parent team is @mentioned, simplifying communication with multiple groups of people.

You can give a team member the ability to manage team membership and settings by assigning the team maintainer role.

Before you can promote an organization member to team maintainer, the person must already be a member of the team.
- In the top right corner of GitHub.com, click your profile photo, then click Your organizations.
- Click the name of your organization.
- Under your organization name, click  Teams.
- On the Teams tab, click the name of the team.
- At the top of the team page, click  Members.
- Select the person or people you'd like to promote to team maintainer.
- Above the list of team members, use the drop-down menu and click Change role....
- Select a new role and click Change role.

Only organization owners and maintainers of a parent team can create a new child team under a parent. 

## Organization dashboard

An organization's news feed shows other people's activity on repositories owned by that organization. You can use your organization's news feed to see when someone opens, closes, or merges an issue or pull request, creates or deletes a branch, creates a tag or release, comments on an issue, pull request, or commit, or pushes new commits to GitHub.

Accessing your organization dashboard
- To access the dashboard page, in the upper-left corner of any page on GitHub, click the Github logo.
- In the upper-left corner of the page, click your username, and use the drop-down menu to click the desired organization.

In the "Recent activity" section of your news feed, you can quickly find and follow up with recently updated issues and pull requests in your organization.

In the left sidebar of your dashboard, you can access your organization's top repositories you're active in.

In the "All activity" section of your news feed, you can view updates from other teams and repositories in your organization.

The "All activity" section shows all recent activity in the organization, including activity in repositories you're not subscribed to and of people you're not following. For more information, see "About notifications" and "Following people."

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

You can manage your work on GitHub by creating labels to categorize issues, pull requests, and discussions. You can apply labels in the repository the label was created in. Once a label exists, you can use the label on any issue, pull request, or discussion within that repository.

You can use the default labels, or you can create a new label. 
- Organization owners can customize the default labels for repositories in their organization
- Anyone with write access to a repository can create a label.

Anyone with triage access to a repository can apply and dismiss labels.

Users can filter issues by label to find all issues that have a specific label.

## Milestones

You can use milestones to track progress on groups of issues or pull requests in a repository.

When you create a milestone, you can associate it with issues and pull requests.

You can add a milestone to track the issue as part of a date based target. A milestone will show the progress of the issues as the target date approaches.

To better manage your project, you can view details about your milestone. From the milestone page, you can see:
- A user-provided description of the milestone, which can include information like a project overview, relevant teams, and projected due dates
- The milestone's due date
- The milestone's completion percentage
- The number of open and closed issues and pull requests associated with the milestone
- A list of the open and closed issues and pull requests associated with the milestone

Additionally, you can edit the milestone from the milestone page and create new issues that are, by default, associated with the milestone.

You can prioritize open issues and pull requests in a milestone by clicking to the left of an issue or pull request's checkbox, dragging it to a new location, and dropping it.

## Projects

You can add the issue to an existing project. 

If you are using projects (beta), you can also populate metadata for the project. 

## Linking a pull request or commit to an issue

You can link an issue to a pull request manually or using a supported keyword ("Closes #10") in the pull request description.

When you link a pull request to the issue the pull request addresses, collaborators can see that someone is working on the issue.

When you merge a linked pull request into the default branch of a repository, its linked issue is automatically closed.

Only manually linked pull requests can be manually unlinked. To unlink an issue that you linked using a keyword, you must edit the pull request description to remove the keyword.

You can also use closing keywords in a commit message. 

The issue will be closed when you merge the commit into the default branch, but the pull request that contains the commit will not be listed as a linked pull request.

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

# Respositories

A repository contains all of your project's files and each file's revision history. You can discuss and manage your project's work within the repository.

You can own repositories individually, or you can share ownership of repositories with other people in an organization.

You can restrict who has access to a repository by choosing a repository's visibility: public or private.
- Public repositories are accessible to everyone on the internet. 
- Private repositories are only accessible to you, people you explicitly share access with, and, for organization repositories, certain organization members.

With GitHub Free for user accounts and organizations, you can work with unlimited collaborators on unlimited public repositories with a full feature set, or unlimited private repositories with a limited feature set. 

Organization owners always have access to every repository created in an organization. 

People with admin permissions for a repository can change an existing repository's visibility.

For user-owned repositories, you can give other people collaborator access so that they can collaborate on your project. If a repository is owned by an organization, you can give organization members access permissions to collaborate on your repository. 

You can use repositories to manage your work and collaborate with others.
- You can use issues to collect user feedback, report software bugs, and organize tasks you'd like to accomplish. 
- You can use GitHub Discussions to ask and answer questions, share information, make announcements, and conduct or participate in conversations about a project.
- You can use pull requests to propose changes to a repository. 
- You can use project boards to organize and prioritize your issues and pull requests. 

Certain types of resources can be quite large, requiring excessive processing on GitHub. Because of this, limits are set to ensure requests complete in a reasonable amount of time.

# Github flow

GitHub flow is a lightweight, branch-based workflow. The GitHub flow is useful for everyone, not just developers. 

## 1. Create a branch

Create a branch in your repository. A short, descriptive branch name enables your collaborators to see ongoing work at a glance. For example, increase-test-timeout or add-code-of-conduct.

By creating a branch, you create a space to work without affecting the default branch. Additionally, you give collaborators a chance to review your work.

Tip: Make a separate branch for each set of unrelated changes. This makes it easier for reviewers to give feedback. It also makes it easier for you and future collaborators to understand the changes and to revert or build on them. Additionally, if there is a delay in one set of changes, your other changes aren't also delayed.

## 2. Make changes

On your branch, make any desired changes to the repository. 

Your branch is a safe place to make changes. If you make a mistake, you can revert your changes or push additional changes to fix the mistake. Your changes will not end up on the default branch until you merge your branch.

Commit and push your changes to your branch. Give each commit a descriptive message to help you and future contributors understand what changes the commit contains. For example, fix typo or increase rate limit.

Ideally, each commit contains an isolated, complete change. This makes it easy to revert your changes if you decide to take a different approach. For example, if you want to rename a variable and add some tests, put the variable rename in one commit and the tests in another commit. Later, if you want to keep the tests but revert the variable rename, you can revert the specific commit that contained the variable rename. If you put the variable rename and tests in the same commit or spread the variable rename across multiple commits, you would spend more effort reverting your changes.

By committing and pushing your changes, you back up your work to remote storage. This means that you can access your work from any device. It also means that your collaborators can see your work, answer questions, and make suggestions or contributions.

Continue to make, commit, and push changes to your branch until you are ready to ask for feedback.

## 3. Create a pull request

Create a pull request to ask collaborators for feedback on your changes. Pull request review is so valuable that some repositories require an approving review before pull requests can be merged. If you want early feedback or advice before you complete your changes, you can mark your pull request as a draft.

When you create a pull request, include a summary of the changes and what problem they solve. You can include images, links, and tables to help convey this information. If your pull request addresses an issue, link the issue so that issue stakeholders are aware of the pull request and vice versa. If you link with a keyword, the issue will close automatically when the pull request merges.

In addition to filling out the body of the pull request, you can add comments to specific lines of the pull request to explicitly point something out to the reviewers.

Your repository may be configured to automatically request a review from specific teams or users when a pull request is created. You can also manually @mention or request a review from specific people or teams.

If your repository has checks configured to run on pull requests, you will see any checks that failed on your pull request. This helps you catch errors before merging your branch.

## 4. Address review comments

Reviewers should leave questions, comments, and suggestions. Reviewers can comment on the whole pull request or add comments to specific lines. You and reviewers can insert images or code suggestions to clarify comments.

You can continue to commit and push changes in response to the reviews. Your pull request will update automatically.

## 5. Merge your pull request

Once your pull request is approved, merge your pull request. This will automatically merge your branch so that your changes appear on the default branch. GitHub retains the history of comments and commits in the pull request to help future contributors understand your changes.

GitHub will tell you if your pull request has conflicts that must be resolved before merging.

Branch protection settings may block merging if your pull request does not meet certain requirements. For example, you need a certain number of approving reviews or an approving review from a specific team.

## 6. Delete your branch

After you merge your pull request, delete your branch. This indicates that the work on the branch is complete and prevents you or others from accidentally using old branches.

Don't worry about losing information. Your pull request and commit history will not be deleted. You can always restore your deleted branch or revert your pull request if needed.

# Pull Requests

## Collaborative development models

The way you use pull requests depends on the type of development model you use in your project. You can use the fork and pull model or the shared repository model.

**Fork and pull model**

In the fork and pull model, anyone can fork an existing repository and push changes to their personal fork. You do not need permission to the source repository to push to a user-owned fork. 

The changes can be pulled into the source repository by the project maintainer. 

When you open a pull request proposing changes from your user-owned fork to a branch in the source (upstream) repository, you can allow anyone with push access to the upstream repository to make changes to your pull request.

This model is popular with open source projects as it reduces the amount of friction for new contributors and allows people to work independently without upfront coordination.

**Shared repository model**

In the shared repository model, collaborators are granted push access to a single shared repository and topic branches are created when changes need to be made.

Pull requests are useful in this model as they initiate code review and general discussion about a set of changes before the changes are merged into the main development branch. 

This model is more prevalent with small teams and organizations collaborating on private projects.

## Forks

A fork is a copy of a repository that you manage. Forks let you make changes to a project without affecting the original repository. 

You can fetch updates from or submit changes to the original repository with pull requests.

Forking a repository is similar to copying a repository, with two major differences:
- You can use a pull request to suggest changes from your user-owned fork to the original repository, also known as the upstream repository.
- You can bring changes from the upstream repository to your local fork by synchronizing your fork with the upstream repository.

Deleting a fork will not delete the original upstream repository. You can make any changes you want to your fork—add collaborators, rename files, generate GitHub Pages—with no effect on the original. You cannot restore a deleted forked repository.

When you make changes in your user-owned fork and open a pull request that compares your work to the upstream repository, you can give anyone with push access to the upstream repository permission to push changes to your pull request branch. This speeds up collaboration by allowing repository maintainers the ability to make commits or run tests locally to your pull request branch from a user-owned fork before merging. (but you cannot give push permissions to a fork owned by an organization)

Only pull request authors can give upstream repository maintainers, or those with push access to the upstream repository, permission to make commits to their pull request's compare branch in a user-owned fork. 

Pull request authors can give these permissions when they initially create a pull request from a user-owned fork or after they create the pull request.
- On GitHub, navigate to the main page of the upstream repository of your pull request.
- Under the upstream repository name, click  Pull requests.
- In the list of pull requests, navigate to the pull request that you'd like to allow commits on.
- On user-owned forks, if you want to allow anyone with push access to the upstream repository to make changes to your pull request, select Allow edits from maintainers.

You must configure a remote that points to the upstream repository in Git to sync changes you make in a fork with the original repository. This also allows you to sync changes made in the original repository with the fork.

```
$ git remote add upstream https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY.git

$ git remote -v
> origin    https://github.com/YOUR_USERNAME/YOUR_FORK.git (fetch)
> origin    https://github.com/YOUR_USERNAME/YOUR_FORK.git (push)
> upstream  https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY.git (fetch)
> upstream  https://github.com/ORIGINAL_OWNER/ORIGINAL_REPOSITORY.git (push)
```

Syncing a fork from the web UI
- On GitHub, navigate to the main page of the forked repository that you want to sync with the upstream repository.
- Select the Fetch upstream drop-down.
- Review the details about the commits from the upstream repository, then click Fetch and merge.

## Protected branches

You can protect important branches by setting branch protection rules, which define whether collaborators can delete or force push to the branch and set requirements for any pushes to the branch, such as passing status checks or a linear commit history.

By default, the restrictions of a branch protection rule don't apply to people with admin permissions to the repository. You can optionally choose to include administrators, too.

You can create a branch protection rule in a repository for a specific branch, all branches, or any branch that matches a name pattern you specify with fnmatch syntax. For example, to protect any branches containing the word release, you can create a branch rule for *release*.

You can configure a pull request to merge automatically when all merge requirements are met. 

For each branch protection rule, you can choose to enable or disable the following settings.
- Require pull request reviews before merging
- Require status checks before merging
- Require conversation resolution before merging
- Require signed commits
- Require linear history
- Require merge queue
- Include administrators
- Restrict who can push to matching branches
- Allow force pushes
- Allow deletions

## Status checks

Status checks let you know if your commits meet the conditions set for the repository you're contributing to.

Status checks are based on external processes, such as continuous integration builds, which run for each push you make to a repository. You can see the pending, passing, or failing state of status checks next to individual commits in your pull request.

Anyone with write permissions to a repository can set the state for any status check in the repository.

You can see the overall state of the last commit to a branch on your repository's branches page or in your repository's list of pull requests.

If status checks are required for a repository, the required status checks must pass before you can merge your branch into the protected branch.

There are two types of status checks on GitHub:
- Checks
- Statuses

Checks are different from statuses in that they provide line annotations, more detailed messaging, and are only available for use with GitHub Apps.

**Checks**

When checks are set up in a repository, pull requests have a Checks tab where you can view detailed build output from status checks and rerun failed checks.

When a specific line in a commit causes a check to fail, you will see details about the failure, warning, or notice next to the relevant code in the Files tab of the pull request.

You can navigate between the checks summaries for various commits in a pull request, using the commit drop-down menu under the Conversation tab.

When a repository is set to automatically request checks for pushes, you can choose to skip checks for an individual commit you push. When a repository is not set to automatically request checks for pushes, you can request checks for an individual commit you push. 
- To skip checks for a commit, type your commit message and a short, meaningful description of your changes. After your commit description, before the closing quotation, add two empty lines followed by skip-checks: true
- To request checks for a commit, type your commit message and a short, meaningful description of your changes. After your commit description, before the closing quotation, add two empty lines followed by request-checks: true:

Before you can enable required status checks, you must configure the repository to use the status API.

After enabling required status checks, all required status checks must pass before collaborators can merge changes into the protected branch. After all required status checks pass, any commits must either be pushed to another branch and then merged or pushed directly to the protected branch.

You can set up required status checks to either be "loose" or "strict." The type of required status check you choose determines whether your branch is required to be up to date with the base branch before merging.

## Merge methods

You can configure pull request merge options on GitHub.com to meet your workflow needs and preferences for managing Git history. 

You can enforce one type of merge method, such as commit squashing or rebasing, by only enabling the desired method for your repository.

To merge pull requests, you must have write permissions in the repository.

**Merge pull request**

When you click the default Merge pull request option on a pull request on GitHub.com, all commits from the feature branch are added to the base branch in a merge commit. 
- Main : A -> B -> C
- Feature : A -> B -> C -> D -> E
- Main : A -> B -> C -> F  ( <- E <- D <- ... )
- D + E added to master via F

The default merge method creates a merge commit. You can prevent anyone from pushing merge commits to a protected branch by enforcing a linear commit history.

**Squash and merge**

When you select the Squash and merge option on a pull request on GitHub.com, the pull request's commits are squashed into a single commit.

Instead of seeing all of a contributor's individual commits from a topic branch, the commits are combined into one commit and merged into the default branch.

Pull requests with squashed commits are merged using the fast-forward option.
- Feature : C -> D -> E
- Main : C -> F
- D + E combined into F

You can use squash and merge to create a more streamlined Git history in your repository. Work-in-progress commits are helpful when working on a feature branch, but they aren’t necessarily important to retain in the Git history. If you squash these commits into one commit while merging to the default branch, you can retain the original changes with a clear Git history.

Before enabling squashing commits, consider these disadvantages:
- You lose information about when specific changes were originally made and who authored the squashed commits.
- If you continue working on the head branch of a pull request after squashing and merging, and then create a new pull request between the same branches, commits that you previously squashed and merged will be listed in the new pull request. You may also have conflicts that you have to repeatedly resolve in each successive pull request.
- Some Git commands that use the "SHA" or "hash" ID may be harder to use since the SHA ID for the original commits is lost. For example, using git rerere may not be as effective.

**Rebase and merge**

When you select the Rebase and merge option on a pull request on GitHub.com, all commits from the topic branch (or head branch) are added onto the base branch individually without a merge commit. In that way, the rebase and merge behavior resembles a fast-forward merge by maintaining a linear project history. However, rebasing achieves this by re-writing the commit history on the base branch with new commits.

The rebase and merge behavior on GitHub deviates slightly from git rebase. Rebase and merge on GitHub will always update the committer information and create new commit SHAs, whereas git rebase outside of GitHub does not change the committer information when the rebase happens on top of an ancestor commit. 

https://git-scm.com/book/en/v2/Git-Branching-Rebasing

To rebase and merge pull requests, you must have write permissions in the repository, and the repository must allow rebase merging.

Before enabling commit rebasing, consider these disadvantages:
- Repository contributors may have to rebase on the command line, resolve any conflicts, and force push their changes to the pull request's topic branch (or remote head branch) before they can use the rebase and merge option on GitHub.com. Force pushing must be done carefully so contributors don't overwrite work that others have based their work on.

**Configuration**

You can configure pull request merge options on GitHub.com to meet your workflow needs and preferences for managing Git history.- 
- On GitHub.com, navigate to the main page of the repository.
- Under your repository name, click  Settings.
- Under "Merge button", optionally select Allow merge commits. This allows contributors to merge a pull request with a full history of commits.
- Under "Merge button", select Allow squash merging. This allows contributors to merge a pull request by squashing all commits into a single commit. If you select another merge method besides Allow squash merging, collaborators will be able to choose the type of merge commit when merging a pull request. 

If there is a protected branch rule in your repository that requires a linear commit history, you must allow squash merging, rebase merging, or both.

## Merge queue

Merge queues for pull requests can increase the rate at which pull requests are merged into a busy default branch, whilst ensuring that CI checks pass.

Once a pull request has passed any required checks and approvals, a contributor can add the pull request to the merge queue. The queue then creates a temporary branch with that pull request and any pull requests ahead of it in the queue, and triggers any required continuous integration (CI) checks. Once CI checks pass, GitHub merges the pull request by fast-forwarding the default branch.

If there are failed status checks or conflicts with the base branch, GitHub will remove the pull request from the queue. The pull request timeline will display the reason why the pull request has been removed from the queue.

Repository administrators can configure merge queues for pull requests targeting selected branches of a repository. The requirement to use a merge queue is a branch protection setting called "Require merge queue" that can be enabled in branch protection rules.

## Auto-merge

You can allow or disallow auto-merge for pull requests in your repository.
- On GitHub.com, navigate to the main page of the repository.
- Under your repository name, click  Settings.
- Under "Merge button", select or deselect Allow auto-merge.

If you allow auto-merge for pull requests in your repository, people with write permissions can configure individual pull requests in the repository to merge automatically when all merge requirements are met. 

If someone who does not have write permissions pushes changes to a pull request that has auto-merge enabled, auto-merge will be disabled for that pull request. 

## Automatic deletion of branches

You can have head branches automatically deleted after pull requests are merged in your repository.
- On GitHub.com, navigate to the main page of the repository.
- Under your repository name, click  Settings.
- Under "Merge button", select or unselect Automatically delete head branches.

# Github Markdown syntax

## Task lists

To create a task list, preface list items with a regular space character followed by [ ]. To mark a task as complete, use [x].

```
- [x] #739
- [ ] https://github.com/octo-org/octo-repo/issues/740
- [ ] Add delight to the experience when all tasks are complete :tada:
```

If a task list item description begins with a parenthesis, you'll need to escape it with \.

## Mentioning people and teams

You can mention a person or team on GitHub by typing @ plus their username or team name. 

This will trigger a notification and bring their attention to the conversation. People will also receive a notification if you edit a comment to mention their username or team name. 

```
@github/support What do you think about these updates?
```

When you mention a parent team, members of its child teams also receive notifications, simplifying communication with multiple groups of people. 

Typing an @ symbol will bring up a list of people or teams on a project. The list filters as you type, so once you find the name of the person or team you are looking for, you can use the arrow keys to select it and press either tab or enter to complete the name. For teams, enter the @organization/team-name and all members of that team will get subscribed to the conversation.

The autocomplete results are restricted to repository collaborators and any other participants on the thread.

## Referencing issues and pull requests

You can bring up a list of suggested issues and pull requests within the repository by typing #.

Type the issue or pull request number or title to filter the list, and then press either tab or enter to complete the highlighted result.

Formats : 
- '#' and issue or pull request number
- Username/Repository# and issue or pull request number
- Organization_name/Repository# and issue or pull request number

## Using keywords in issues and pull requests

To link a pull request to an issue to show that a fix is in progress and to automatically close the issue when someone merges the pull request, type one of the following keywords followed by a reference to the issue. 
- close / closes / closed
- fix / fixes / fixed
- resolve / resolves / resolved

For example, "Closes #10" or "Fixes octo-org/octo-repo#100".

To mark an issue or pull request as a duplicate, type "Duplicate of" followed by the issue or pull request number it duplicates in the body of a new comment.

## Referencing Commits

Format : 
- SHA
- User@SHA
- Username/Repository@SHA

## Referencing external resources

If custom autolink references are configured for a repository, then references to external resources, like a JIRA issue or Zendesk ticket, convert into shortened links. 

To know which autolinks are available in your repository, contact someone with admin permissions to the repository.

## Uploading assets

You can upload assets like images by dragging and dropping, selecting from a file browser, or pasting. 

You can upload assets to issues, pull requests, comments, and .md files in your repository.

## Using emoji

You can add emoji to your writing by typing :EMOJICODE:.

Typing : will bring up a list of suggested emoji. The list will filter as you type, so once you find the emoji you're looking for, press Tab or Enter to complete the highlighted result.

[Emoji cheat sheet](https://github.com/ikatyang/emoji-cheat-sheet/blob/master/README.md)

## Link to a code snippet

You can create a permanent link to a specific line or range of lines of code in a specific version of a file or pull request.

This type of permanent link will render as a code snippet only in the repository it originated in. 

In other repositories, the permalink code snippet will render as a URL.
- On GitHub.com, navigate to the main page of the repository.
- Locate the code you'd like to link to:
  - To link to code from a file, navigate to the file.
  - To link to code from a pull request, navigate to the pull request and click  Files changed. Then, browse to the file that contains the code you want include in your comment, and click View.
- Choose whether to select a single line or a range:
  - To select a single line of code, click the line number to highlight the line.
  - To select a range of code, click the number of the first line in the range to highlight the line of code. Then, hover over the last line of the code range, press Shift, and click the line number to highlight the range.
- To the left of the line or range of lines, click "...". On the drop-down menu, click Copy permalink.
- Navigate to the conversation where you want to link to the code snippet.
- Paste your permalink into a comment, and click Comment.

# Large files

## Size limits on GitHub

GitHub limits the size of files allowed in repositories. 

If you attempt to add or update a file that is larger than 50 MB, you will receive a warning from Git. The changes will still successfully push to your repository, but you can consider removing the commit to minimize performance impact.

GitHub blocks pushes that exceed 100 MB.

To track files beyond this limit, you must use Git Large File Storage (Git LFS). 

If you need to distribute large files within your repository, you can create releases on GitHub.com instead of tracking the files. Releases allow you to package software, release notes, and links to binary files, for other people to use. 

We don't limit the total size of the binary files in the release or the bandwidth used to deliver them. However, each individual file must be smaller than 2 GB.

We recommend repositories remain small, ideally less than 1 GB, and less than 5 GB is strongly recommended

Smaller repositories are faster to clone and easier to work with and maintain. If your repository excessively impacts our infrastructure, you might receive an email from GitHub Support asking you to take corrective action.

You can find advice and a tool for repository analysis in the github/git-sizer repository.

External dependencies can cause Git repositories to become very large. To avoid filling a repository with external dependencies, we recommend you use a package manager. Popular package managers for common languages include Bundler, Node's Package Manager, and Maven. These package managers support using Git repositories directly, so you don't need pre-packaged sources.

## Removing files from history

Removing a file added in the most recent unpushed commit.

If the file was added with your most recent commit, and you have not pushed to GitHub.com, you can delete the file and amend the commit:
- Change the current working directory to your local repository.
- To remove the file, enter git rm --cached
- Commit this change using --amend -CHEAD:
- Push your commits to GitHub.com

Removing a file that was added in an earlier commit.

If you added a file in an earlier commit, you need to remove it from the repository's history. To remove files from the repository's history, you can use the BFG Repo-Cleaner or the git filter-branch command. 

## Git LFS

Git LFS handles large files by storing references to the file in the repository, but not the actual file itself. 

To work around Git's architecture, Git LFS creates a pointer file which acts as a reference to the actual file (which is stored somewhere else).

GitHub manages this pointer file in your repository. When you clone the repository down, GitHub uses the pointer file as a map to go and find the large file for you.

Using Git LFS, you can store files up to: GitHub Free	2 GB.

You can choose whether Git LFS objects are included in source code archives, such as ZIP files and tarballs, that GitHub creates for your repository.

Git LFS's pointer file looks like this:
```
version https://git-lfs.github.com/spec/v1
oid sha256:4cac19622fc3ada9c0fdeadb33f88f367b541f38b89102a3f1261ac81fd5bcb5
size 84977953
```

In order to use Git LFS, you'll need to download and install a new program that's separate from Git : https://docs.github.com/en/repositories/working-with-files/managing-large-files/installing-git-large-file-storage

Once Git LFS is installed, you need to associate it with a large file in your repository.
- Change your current working directory to an existing repository you'd like to use with Git LFS.
- To associate a file type in your repository with Git LFS, enter git lfs track followed by the name of the file extension you want to automatically upload to Git LFS.
- Every file type you want to associate with Git LFS will need to be added with git lfs track. This command amends your repository's .gitattributes file and associates large files with Git LFS.
- Tip: We strongly suggest that you commit your local .gitattributes file into your repository. Relying on a global .gitattributes file associated with Git LFS may cause conflicts when contributing to other Git projects.
- Add a file to the repository matching the extension you've associated:
- Commit the file and push it to GitHub

Every account using Git Large File Storage receives 1 GB of free storage and 1 GB a month of free bandwidth. 

If the bandwidth and storage quotas are not enough, you can choose to purchase an additional quota for Git LFS.

When you commit and push a change to a file tracked with Git LFS, a new version of the entire file is pushed and the total file size is counted against the repository owner's storage limit. When you download a file tracked with Git LFS, the total file size is counted against the repository owner's bandwidth limit. Git LFS uploads do not count against the bandwidth limit.

If you use more than 1 GB of storage without purchasing a data pack, you can still clone repositories with large assets, but you will only retrieve the pointer files, and you will not be able to push new files back up.

If you use more than 1 GB of bandwidth per month without purchasing a data pack, Git LFS support is disabled on your account until the next month.

# Releases

You can create a release to package software, along with release notes and links to binary files, for other people to use.

Releases are deployable software iterations you can package and make available for a wider audience to download and use.

Releases are based on Git tags, which mark a specific point in your repository's history. A tag date may be different than a release date since they can be created at different times. 

Anyone with read access to a repository can view and compare releases, but only people with write permissions to a repository can manage releases. 

You can manually create release notes while managing a release. Alternatively, you can automatically generate release notes from a default template, or customize your own release notes template.

People with admin permissions to a repository can choose whether Git Large File Storage (Git LFS) objects are included in the ZIP files and tarballs that GitHub creates for each release. 

If a release fixes a security vulnerability, you should publish a security advisory in your repository. GitHub reviews each published security advisory and may use it to send Dependabot alerts to affected repositories. 

You can view the Dependents tab of the dependency graph to see which repositories and packages depend on code in your repository, and may therefore be affected by a new release.

You can also use the Releases API to gather information, such as the number of times people download a release asset. 

Storage and bandwidth quotas : Each file included in a release must be under 2 GB. There is no limit on the total size of a release, nor bandwidth usage.

## Creating a release

You can create new releases with release notes, @mentions of contributors, and links to binary files, as well as edit or delete existing releases.

- On GitHub.com, navigate to the main page of the repository.
- To the right of the list of files, click Releases.
- Click Draft a new release.
- Click Choose a tag, type a version number for your release, and press Enter. Alternatively, select an existing tag.
- If you are creating a new tag, click Create new tag.
- If you have created a new tag, use the drop-down menu to select the branch that contains the project you want to release.
- Type a title and description for your release. If you @mention any GitHub users in the description, the published release will include a Contributors section with an avatar list of all the mentioned users. Alternatively, you can automatically generate your release notes by clicking Auto-generate release notes.
- Optionally, to include binary files such as compiled programs in your release, drag and drop or manually select files in the binaries box.
- To notify users that the release is not ready for production and may be unstable, select This is a pre-release.
- Optionally, if GitHub Discussions are enabled in the repository, select Create a discussion for this release, then select the Category drop-down menu and click a category for the release discussion.
- If you're ready to publicize your release, click Publish release. To work on the release later, click Save draft.
- You can then view your published or draft releases in the releases feed for your repository. 

Viewing tags
- On GitHub.com, navigate to the main page of the repository.
- To the right of the list of files, click Releases.
- At the top of the Releases page, click Tags.

## Automatically generate release notes

Automatically generated release notes provide an automated alternative to manually writing release notes for your GitHub releases. 

With automatically generated release notes, you can quickly generate an overview of the contents of a release. 

You can also customize your automated release notes, using labels to create custom categories to organize pull requests you want to include, and exclude certain labels and users from appearing in the output.

When creating a new release
- To the top right of the description text box, click Auto-generate release notes.
- Check the generated notes to ensure they include all (and only) the information you want to include.

Creating a template for automatically generated release notes
- On GitHub.com, navigate to the main page of the repository.
- Above the list of files, using the Add file drop-down, click Create new file.
- In the file name field, type .github/release.yml to create the release.yml file in the .github directory.
- In the file, specify the pull request labels and authors you want to exclude from this release. You can also create new categories and list the pull request labels to be included in each of them. 

Release template syntax 

https://docs.github.com/en/repositories/releasing-projects-on-github/automatically-generated-release-notes#release-template-syntax

# Packages

GitHub Packages is a platform for hosting and managing packages, including containers and other dependencies. 

GitHub Packages combines your source code and packages in one place to provide integrated permissions management and billing, so you can centralize your software development on GitHub.

You can integrate GitHub Packages with GitHub APIs, GitHub Actions, and webhooks to create an end-to-end DevOps workflow that includes your code, CI, and deployment solutions.

GitHub Packages usage is free for public packages. For private packages, each account on GitHub.com receives a certain amount of free storage and data transfer, depending on the product used with the account. Any usage beyond the included amounts is controlled by spending limits. 

GitHub Packages offers different package registries for commonly used package managers, such as 
- npm
- RubyGems
- Apache Maven
- Gradle
- Docker
- NuGet

GitHub's Container registry is optimized for containers and supports Docker and OCI images. 

You can view a package's README, as well as metadata such as licensing, download statistics, version history, and more on GitHub. 

The permissions for a package are either inherited from the repository where the package is hosted or, for packages in the Container registry, they can be defined for specific user or organization accounts. 

You can publish packages in a public repository (public packages) to share with all of GitHub, or in a private repository (private packages) to share with collaborators or an organization.

GitHub Packages uses the native package tooling commands you're already familiar with to publish and install package versions.

https://docs.github.com/en/packages/learn-github-packages/introduction-to-github-packages#support-for-package-registries

For more information about configuring your package client for use with GitHub Packages, see "Working with a GitHub Packages registry."
- https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry
- https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-rubygems-registry
- https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-npm-registry
- https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-apache-maven-registry
- https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-gradle-registry
- https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-nuget-registry

## Permissions for GitHub Packages

The permissions for packages are either repository-scoped or user/organization-scoped.

A repository-scoped package inherits the permissions and visibility of the repository that owns the package. You can find a package scoped to a repository by going to the main page of the repository and clicking the Packages link to the right of the page.

The GitHub Packages registries below use repository-scoped permissions:
- npm registry
- RubyGems registry
- Apache Maven registry
- NuGet registry

Packages with granular permissions are scoped to a personal user or organization account. You can change the access control and visibility of the package separately from a repository that is connected (or linked) to a package.

Currently, only the Container registry offers granular permissions for your container image packages.

If you have admin permissions to a container image, you can set the access permissions for the container image to private or public. Public images allow anonymous access and can be pulled without authentication or signing in via the CLI.

As an admin, you can also grant access permissions for a container image that are separate from the permissions you've set at the organization and repository levels.

For container images published and owned by a user account, you can give any person an access role. For container images published and owned by an organization, you can give any person or team in the organization an access role.

## Connecting a repository to a package

By connecting a repository to a package, the package landing page will show information and links from the repository, such as the README.

Connecting a repository to a user-owned package on GitHub
- On GitHub, navigate to the main page of your user account.
- In the top right corner of GitHub.com, click your profile photo, then click Your profile.
- On your profile page, in the top right, click Packages.
- Under your package versions, click Connect repository.
- Select a repository, then click Connect repository.

Connecting a repository to an organization-owned package on GitHub
- On GitHub, navigate to the main page of your organization.
- Under your organization name, click Packages.
- Under your package versions, click Connect repository.
- Select a repository, then click Connect repository.

Connecting a repository to a container image using the command line
- In your Dockerfile, add this line, replacing OWNER and REPO with your details:
- LABEL org.opencontainers.image.source=https://github.com/OWNER/REPO
- For example, if you're the user monalisa and own my-repo, you would add this line to your Dockerfile:
- LABEL org.opencontainers.image.source=https://github.com/monalisa/my-repo
- Build your container image. This example builds an image from the Dockerfile in the current directory and assigns the image name hello_docker.
- $ docker build -t hello_docker .
- Optionally, review details for the Docker image you want to tag.
- Tag your Docker image with your desired image name and hosting destination.
- $ docker tag IMAGE_NAME ghcr.io/OWNER/NEW_IMAGE_NAME:TAG
- For example:
- $ docker tag 38f737a91f39 ghcr.io/monalisa/hello_docker:latest
- If you haven't already, authenticate to the Container registry.
- $ echo $CR_PAT | docker login ghcr.io -u USERNAME --password-stdin
- Push your container image to the Container registry.
- $ docker push ghcr.io/OWNER/IMAGE-NAME:TAG
- For example:
- $ docker push ghcr.io/monalisa/hello_docker:latest

## Publishing a package

You can publish a package to GitHub Packages to make the package available for others to download and re-use.

You can help people understand and use your package by providing a description and other details like installation and usage instructions on the package page. GitHub provides metadata for each version, such as the publication date, download activity, and recent versions. For an example package page, see @Codertocat/hello-world-npm.

You can publish packages in a public repository (public packages) to share with all of GitHub, or in a private repository (private packages) to share with collaborators or an organization. A repository can be connected to more than one package. To prevent confusion, make sure the README and description clearly provide information about each package.

If a new version of a package fixes a security vulnerability, you should publish a security advisory in your repository. GitHub reviews each published security advisory and may use it to send Dependabot alerts to affected repositories.

You can publish a package to GitHub Packages using any supported package client by following the same general guidelines.
- Create or use an existing access token with the appropriate scopes for the task you want to accomplish.
- Authenticate to GitHub Packages using your access token and the instructions for your package client.
- Publish the package using the instructions for your package client.

## Packages with GitHub Actions

You can configure a workflow in GitHub Actions to automatically publish or install a package from GitHub Packages.

You can extend the CI and CD capabilities of your repository by publishing or installing packages as part of your workflow.

To authenticate to the Container registry within a GitHub Actions workflow, use the GITHUB_TOKEN for the best security and experience. If your workflow is using a personal access token (PAT) to authenticate to ghcr.io, then we highly recommend you update your workflow to use the GITHUB_TOKEN.

If you're using the Container registry in actions, follow our security best practices at "Security hardening for GitHub Actions."

When you enable GitHub Actions, GitHub installs a GitHub App on your repository. The GITHUB_TOKEN secret is a GitHub App installation access token. You can use the installation access token to authenticate on behalf of the GitHub App installed on your repository. The token's permissions are limited to the repository that contains your workflow. 

You can use GitHub Actions to automatically publish packages as part of your continuous integration (CI) flow. This approach to continuous deployment (CD) allows you to automate the creation of new package versions, if the code meets your quality standards. 

Configuration steps vary by package client. 

The following example demonstrates how you can use GitHub Actions to build your app, and then automatically create a Docker image and publish it to GitHub Packages.

https://docs.github.com/en/packages/managing-github-packages-using-github-actions-workflows/publishing-and-installing-a-package-with-github-actions#publishing-a-package-using-an-action

You can install packages as part of your CI flow using GitHub Actions. For example, you could configure a workflow so that anytime a developer pushes code to a pull request, the workflow resolves dependencies by downloading and installing packages hosted by GitHub Packages. Then, the workflow can run CI tests that require the dependencies.

Installing packages hosted by GitHub Packages through GitHub Actions requires minimal configuration or additional authentication when you use the GITHUB_TOKEN. Data transfer is also free when an action installs a package. 

Configuration steps vary by package client. 



# Actions

https://docs.github.com/en/actions/quickstart

# Pages

https://docs.github.com/en/pages/getting-started-with-github-pages/about-github-pages

# Developers

## APIs

https://docs.github.com/en/developers/overview/about-githubs-apis

## Webhooks 

https://docs.github.com/en/developers/webhooks-and-events/webhooks/about-webhooks

## Events

https://docs.github.com/en/developers/webhooks-and-events/events/github-event-types

## Apps

https://docs.github.com/en/developers/apps/getting-started-with-apps/about-apps

## Marketplace

https://docs.github.com/en/developers/github-marketplace/github-marketplace-overview/about-github-marketplace
