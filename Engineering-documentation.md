## Setup

> :construction: This page is under construction

### Create React App with Typescript template

This project was initialised using Create React App with a Typescript template:

```sh
npx create-react-app . --template typescript
```

### Typescript config


### Linting

### Prettier


## Engineering practices

To continuously deliver quality software at high velocity we apply various engineering practices.

### Test Driven Development

We want to write simple, purposeful code that is maintainable and expandable. We want to have the trust that that code keeps performing well when more changes are made to the software. We also want our software to have documentation that will help fellow engineers understand how our software behaves so that they feel confident to contribute.

With Test Driven Development we are encouraged to think about what we are delivering before we start delivering. Writing tests before we code increases purpose and keeps complexity of code limited to what is functionally required. This in turn improves maintainability. By automating our tests we can run them at any time and establish trust that we have shippable software when tests pass. It also encourages us  to make changes and actually improves our development speed despite the extra overhead of tests. And finally our tests, when written purposefully (this cannot be underestimated), form a great source of documentation in which software functionality is described and use cases shown on how the software behaves.

[More on Test Driven Development](https://en.wikipedia.org/wiki/Test-driven_development).


### Trunk Based Development

We want to have a simple development cycle that still allows for sufficient quality assurance. We have adopted the concept of Trunk Based Development, which simplifies the branching structure we work with and encourages well tested code. There is 1 main branch we all contribute towards, and that is the "trunk" branch. We can commit straight to this branch (especially in small teams) or via short lived feature branches that are merged via Pull Requests. The Pull Requests then serve the function of documentation and do not require a formal review.

More information on trunk based development can be found here: https://trunkbaseddevelopment.com

One of the practices every engineer has to ingrain into their habits is to run all tests prior to committing code. The simplified TBD branching strategy relies heavily on the quality of delivered code. Committed code should be shippable at all times.

Documentation on achieving this in our IDEs:
- [Webstorm](https://www.jetbrains.com/help/webstorm/performing-tests.html#run-tests-before-commit)


### Continuous Integration (CI)

When we commit code to our main branches, we want to be sure our software passes all tests. This level of confidence is vital to keep our delivery speed up and limit the amount of process we need for quality assurance. For this we apply the concept of Continuous Integration in which we automate the build and test routines when pushes are made to our code repositories and get feedback on its performance.

Any errors arising from the CI process should be immediately given priority and fixed in order to keep the software shippable at any time. The software should be fixed on the trunk branch and then pushed through to production via a new release.

For our Continuous Integration process we use GitHub Actions.

- [ ] TODO: Explain the specific GitHub Actions workflows / policies that we are applying.


### Team value continuity

One of the traits (or at least goals) of software product teams is that they are highly valuable to business. Any disruption in its performance can have serious business and financial implications. The continuity of team performance therefore is something that should be one of the team's and management's main priorities.

One of the major enemies of team performance is siloing, the habit of isolating, which leaves the team in a vulnerable position. An example of this is the coming and going of team members who during their time develop all sorts of valuable knowledge to help the team. If that knowledge is not shared in the collective, and the respective team members leaves, that knowledge is gone and the value is lost. From a return on investment as well as an onboarding cost perspective a terrible outcome.

We therefore adhere a few principles and practices, to make sure team value is always at a high level:
- We work on tasks with the whole team, one at a time ([mob programming](https://www.youtube.com/watch?v=SHOVVnRB4h0))
- Tasks are not done until essential knowledge is documented
- We always write tests for what we deliver
