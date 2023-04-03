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

There are 2 explicit practices within Trunk Based Development that we all have to apply:

#### Running tests before committing

Every engineer has to ingrain into their habits to run all tests prior to committing code. The simplified TBD branching strategy relies heavily on the quality of delivered code directly to the trunk. When committed, the continuous integration process will run and report any failings, but we want to be ahead of this as much as possible and have a trunk branch that is shippable at all times.

Our IDEs can help with running all tests on commit:
- [Webstorm](https://www.jetbrains.com/help/webstorm/performing-tests.html#run-tests-before-commit)


#### Feature Toggles

We want to avoid long living feature branches. Sometimes we have valuable code that isn't complete yet, but is perfectly fine to be added to the main code base, as long as it is deactivated. This is where Feature Toggles come in. They allow us to turn features on and off, and therefore ship code that isn't complete yet.

Within our project we use GitHub environment variables that toggle the feature. The variable will either have an "on" or "off" value. And this variable can be configured per environment.

- [ ] TODO: Explain the specific Feature Toggle setup


### Continuous Integration (CI)

When we commit code to our main branches, we want to be sure our software passes all tests. This level of confidence is vital to keep our delivery speed up and limit the amount of process we need for quality assurance. For this we apply the concept of Continuous Integration in which we automate the build and test routines when pushes are made to our code repositories and get feedback on its performance.

Any errors arising from the CI process should be immediately given priority and fixed in order to keep the software shippable at any time. The software should be fixed on the trunk branch and then pushed through to production via a new release.

For our Continuous Integration process we use GitHub Actions.

- [ ] TODO: Explain the specific GitHub Actions workflows / policies that we are applying.


### Releasing

Our trunk branch should always be in a releasable state. And releasing should be a matter of timing, not a process of freezing, stabilising and maturing so that you can release. When we release we tag the release with a version number according to [semantic versioning](https://semver.org).

We maintain a CHANGELOG.md with every software change that's worth mentioning since the last release.

We maintain a configuration file that contains the versions per deploy environment that may be released.

- [ ] TODO: Explain the specific release procedure, including tagging, config file, etc