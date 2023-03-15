:warning: This article is required reading for anyone joining the team. It helps us have a clear common way of working.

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

- Backlog: a board of unprioritised tickets. We use a board because it allows us to drag the items vertically and create some form of backlog priority without having to manipulate some fields.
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

- In the Backlog view we can order our Backlog items by 

- When there is only 1 item in the Todo column we decide which ticket from the Backlog has highest priority, complete its requirements and assign it the Todo status


## Prioritising