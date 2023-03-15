# Time Tracker Demo

## About

The Time Tracker Demo is an application that offers simple features to create projects and organise time spent on them. The application consists of several repositories, including front-end and back-end code bases.

All information and code regarding the Time Tracker Demo app is made available under the [Creative Commons Zero v1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/) license, through which any copyright interests are waived and all work is dedicated to the world-wide public domain.

## Desired impact (outcome / mission)

- To help aspiring and established software engineers learn some useful software engineering principles & practices
- To help anyone that potentially wants to collaborate with me understand how I deliver software products
- To have a playground where engineering principles, practices and design patterns can continuously be researched and documented


## Desired deliverables (output / vision)

- Software repositories encouraging at least the basic common engineering principles, practices and design patterns, including but not limited to:
  - SOLID principles
  - Onion (Hexagonal / Clean) architecture
  - Automated testing
  - Code linting
  - Continuous Integration / Continuous Deployment
  - Error handling and logging
- An automatically built production version that can be accessed by anyone to try out
- An automatically built staging environment that can be used by me
- Educational GIT commit messages and PRs
- A public wiki to help understand the thinking and important design decisions behind the project
- A public Github project to manage and make transparent the software engineering process

[Click here for an extensive list](Supported-concepts-&-technologies).

## Application requirements

### User requirements
- I want to register for an account with an email and password
- I want to login with email and password
- I want to reset my password when I forget it
- I want to delete my account
- I want to see an overview of projects I have access to
- I want to create a new project with a name and hourly rate
- I want to edit an existing project
- I want to remove an existing project
- I want to see a breakdown of time spent and money made per time unit on the project detail page
- I want to register time on a project by specifying the description of work, time spent and the date of work
- I want to edit time
- I want to delete time
- I want to see a dashboard with the highest earning project, the project taking the most time, and the most recent added project

### Software requirements
- Functional
  - Authentication API with login
  - Account API with register, change email, change password, delete account
  - Projects API with CRUD functionality on projects
  - Time tracking API with CRUD functionality
  - Reporting API that provides various project reports, such as highest earning projects, projects by time, project earnings by day, and such
- Non-functional
  - Secure credentials persistence
  - Audit logging of all write requests
  - Exceptions logged and an error log ID returned to the user
  - Sub second page loads assuming a modern internet connection

## Way of working

Please read our [Way of working guidelines](Way-of-working) to be able to contribute to the project

## Contact
If you have any suggestions, questions or are interested in a potential collaboration, please get in touch through my contact details below.

- [ ] TODO: Put in contact details when first version of app is available