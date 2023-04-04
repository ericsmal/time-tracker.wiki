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


### Mob programming

We want to be able to deliver quality software at a consistently high velocity. We believe that the practice of [mob programming](https://www.youtube.com/watch?v=SHOVVnRB4h0) is essential in achieving this. Please find our considerations below for choosing this way of collaborating:

- We believe that individuals roughly spend the same amount of total time on one task each as a team would do on all those tasks in sequence. This is due to the time that is needed between individuals on brainstorming, coaching, reviewing and sharing, which is included in the team activity by default.
- In addition to the point above: when multiple people perform various tasks there will be quite a bit of work in progress (WIP), which by definition means the team will be context switching. Context switching can be draining! (How do you honestly feel when you're heavily focused on your task and someone requests your help on a completely different ticket?) By always working together on a single task at a time we save energy across the team.
- Some would argue that software engineering consists of 10% typing and 90% thinking. And we usually desire validation from others about our thinking before we proceed, bouncing ideas of one another. It's therefore natural to have more than 1 person involved in the thinking phase. Actually the more the merrier. And we believe this greatly accelerates the thinking phase, significantly reducing total time needed on tasks.
- We want to consistently deliver high quality software. When we work as a team we can be assured that the best idea is always presented. This could come from the most experienced person for a particular domain, but it could also be a fresh new idea coming from a junior member.
- Working as a team allows for team members to switch on and off. We cannot always contribute from our experience, and that's OK. We can then leave it to others. In that space maybe you'll just lean back and learn, or maybe you'll take a short break. The point being, we have better options of managing our energy through out the day.
- Every developer wants to learn and grow. By always working together we continuously learn from one another and raise our standards.
- By performing tasks together we increase knowledge redundancy. This helps the team to remain performent even when team members are missing.
- An aligned team works faster because there is limited discussion about how code should be written. Working together increases uniformity, which helps with readability and maintainability of code after it was created.
- When working as a team we enhance all of our collaboration and communication skills. We are forced to, even if it's just to make the driver / navigator practice work. The benefits go much further though. By being great communicators we help our team become a safe, balanced, pleasant environment to work in. And we can all develop manager and leadership qualities that help our team move forward and communicate effectively with outside stakeholders.
- Working as a team we are encouraged to align with company goals as a team. Less room for individual interpretation and striving after side goals.
- By only being able to work on one task at a time, we have to prioritise effectively.
- We reduce our work in progress to 1, effectively applying single piece flow, a concept originating from Toyota in its efforts to create a lean production process. Single piece flow reduces waste and risk and increases agility, speed and focus.
  - Example: we reduce wasted time on merge conflicts as we are only dealing with one set of changes at a time
  - Example: we can quickly shift to another task when the task in progress is finished
  - Example: we avoid throwing away large amounts of work when we find out at the end that our assumptions were wrong
- We want to be able to integrate new developers into our team as smoothly as possible. By letting them fully join the team from minute one they quickly learn the ropes, get to interact with everybody to understand team vision and way of working and become productive instantly, because everybody can contribute in some way from their experience.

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