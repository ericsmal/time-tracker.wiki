> :information_source: This article is required reading for anyone joining the team. It helps us have a clear common way of working.

## This is a living document

Our way of working is not set in stone. It's a living thing that highly affects our team's morale and productivity. We encourage everybody on the team to continuously evaluate our way of working and suggest improvements when they see them.

## Basics

- All our project management runs through one GitHub project at: https://github.com/users/ericsmal/projects/3
- Tickets will usually be converted to issues on specific repositories. The GitHub project links all of these issues and we manage them from the project.
- We maintain one project wiki to document anything valuable regarding the project, both team process and application related. You can find the wiki here: https://github.com/ericsmal/time-tracker/wiki


## Managing flow and keeping focus

### Statuses

We maintain 5 ticket statuses to distinguish in progress:

- Backlog: requests that have been registered with business value clearly defined. Detailed requirements will follow when the ticket is prioritised.
- Todo: tickets that have been prioritised to work on. They will have detailed requirements.
- In progress: tickets are currently being picked up and have no blockages. Currently the reviewing, testing and releasing phase is included in this state. We may desire more granulation at a later stage.
- Track: tickets that have some external dependency that needs to be resolved in order for the ticket to be further worked on
- Done: the ticket is completed, changes released to production (be it code or documentation or something else), essential knowledge documented, stakeholders informed.

### Views

The project contains a few views:

- Backlog: a list of unprioritised tickets. We use a table view because it allows us to drag the items vertically and create some form of backlog priority without having to manipulate an additional field, such as a Priority field.
- Focus: a list of prioritised tickets filtered by Todo, In progress and Track. The list is ordered by target date at the top.
- Board: a visual view on where tickets are in the flow


## Defining requests for value

- We create a GitHub Project draft item with the business value clearly defined
- Depending on the nature of the ticket we either:
  - Convert it to an issue on the main time-tracker repository when it's a project wide ticket (documentation, process related, etc)
  - Convert it to an issue on a specific code repository (application related)
- We label the ticket with a specific category (enhancement, documentation, etc)
- We limit the amount of information at this stage to just the needed context information. More specific information will be added once the ticket gets prioritised (we do not waste time on things that are not in focus)

## Prioritising tickets

- In the Backlog view we can order our backlog items by dragging them vertically. This helps us prepare tickets that are likely to be prioritised for picking up.
- We try to have 1 or max 2 Todo ticket available at all time. We will monitor the Focus view daily and when we see 1 or 0 Todo tickets, we will decide which ticket from the Backlog has highest priority, complete its requirements and assign it the Todo status.
- The priority on the Focus board is determined by the target date. We can modify that date to also create the right Focus view.

### Defining enough requirements
When a ticket is assigned a Todo status, it should aim to have enough detailed requirements for the person picking up the ticket to complete it. That doesn't mean to say that the requirements can't change. Hindsight will happen, and that is perfectly fine.

We generally want to have the following information defined in advance:
- Business value: how does it help our target audience
- User requirements: how do they need to use it
- Software requirements: what is expected from the software in general terms (functionality, security, availability, performance, etc). We do not expect detailed software implementation plans. These can however be added to the ticket by the person picking it up, and this will help with the reviewing and testing as well.
- A target delivery date
- Any dependencies on other tickets

## Delivering tickets

- We expect actively worked on tickets to have the "In progress" status
- For tickets that require repository code changes we encourage an early PR in draft form so that we can easily track and discuss progress for that ticket
- Any communication about the ticket should generally go through comments on the ticket
- A test plan should be made available on the ticket when ready to review and test
- Valuable knowledge coming from the ticket should be documented in the wiki, and made reference to from within the ticket
- Only when all stakeholders have reviewed and tested the delivered enhancement and the accompanying documentation can the ticket be marked as Done
- Code changes will be done in feature branches with PRs assigned to the ticket
- Code changes will generally be accompanied by automated tests to help continuously establish the correct working of the software

## Value and Work In Progress (WIP)

We want to create value consistently. Value means delivering functionality to production.

We strive to only have 1 ticket on the focus board. One being a ticket that is currently worked on.  and one being a ticket that can be worked on next.

A ticket should realistically not take more than 2 days to complete, including release to production. If we cannot complete within 2 days we split it. We do this because

## Archiving

When a completed ticket hasn't been updated for 4 weeks, we automatically archive it. 

### Team value continuity

One of the traits (or at least goals) of software product teams is that they are highly valuable to business. Any disruption in its performance can have serious business and financial implications. The continuity of team performance therefore is something that should be one of the team's and management's main priorities.

One of the major enemies of team performance is siloing, the habit of isolating, which leaves the team in a vulnerable position. An example of this is the coming and going of team members who during their time develop all sorts of valuable knowledge to help the team. If that knowledge is not shared in the collective, and the respective team members leaves, that knowledge is gone and the value is lost. From a return on investment as well as an onboarding cost perspective a terrible outcome.

We therefore adhere a few principles and practices, to make sure team value is always at a high level:
- We work on tasks with the whole team, one at a time ([mob programming](https://www.youtube.com/watch?v=SHOVVnRB4h0))
- Tasks are not done until essential knowledge is documented
- We always write tests for what we deliver

## To watch out for

The following areas could help improve support for our way of working:

- [GitHub milestones on project level](https://github.com/github/roadmap/issues/276), in the GitHub Roadmap "Future" column
- [GitHub issues on project level](https://github.com/github/roadmap/issues/276), in the GitHub Roadmap "Future" column
- [Draft Pull Requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests), available for GitHub organisation accounts
- [GitHub task lists](https://docs.github.com/en/issues/tracking-your-work-with-issues/about-tasklists), only available for GitHub organisation accounts