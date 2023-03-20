Based on our experience with GitHub project management, it's handy to understand its advantages and shortcomings for decision making in the future. We'll cover a few topics in this article.

> :construction: : This article is still under construction

## Where did GitHub solve our project management requirements?
- GitHub Issues and Projects are generally very easy to understand and provide enough basic features to register and track progress on tasks
- Once you get used to the keyboard shortcuts it becomes quite speedy to use
- The Project views are a very neat and easy way of organising focus on the project
- GitHub's built in user management and access controls get your team organised quickly
- Github's wiki helps easily document information using the common Markdown language
- Draft PRs are a great way to have code in progress linked to an issue from early on. Only available for GitHub organisation accounts.

## Where did we have to manipulate GitHub to do what we need?
- GitHub doesn't support tasks, so we're using issues to allow for some (automated) workflow for that
- Because GitHub doesn't support general tasks on the project itself, we have to create some general repository that we basically only use for being able to create and track general issues (such as documentation tasks that are related to the project, not a specific repository). A bit too much overhead for something simple as general tasks.
- Like the point above, we also needed a general repository to create a general wiki that spans the entire project

## Where did GitHub fail to solve our requirements?
- It would be nice to have some form of Epic that works across multiple repos. GitHub Milestones are unfortunately repository bound, so you can only create milestones per part of the app. This is undesirable for larger scale applications. It's on GitHub's roadmap marked as "Future", [see this issue](https://github.com/github/roadmap/issues/276).

## How do we feel it compares to other popular tooling on the market such as Jira, Trello, etc?
- A bit more structured than Trello, yet still quite flexible to manipulate
- A nice feeling of simplicity, where Jira can become a little daunting
- Nicely documented, similar to the other popular tooling