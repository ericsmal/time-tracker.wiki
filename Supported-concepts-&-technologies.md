Please find below a list of front-end engineering principles, practices, patterns and technologies that I aim to support in the Time Tracker Demo app.

## Front-end technologies

### General
- Github Actions for CI/CD
- Typescript to increase integrity and a more productive engineering experience
- Eslint for static checking of our source code
- Jest for test automation

### React
- React 18.2+
- React functional components
- React hooks for component lifecycle management
- Redux for state management
- Material UI as a React Component UI framework
- Axios as HTTP client


## Back-end technologies

### Node.js
- Typescript 4.9+ to increase integrity and a more productive engineering experience
- Express 4+ as API library
- Tsyringe as dependency injection container
- TypeORM as ORM
- Winston for logging
- Jest for automated testing

### PHP
- A framework-less approach
- Slim as a lightweight API library
- PHP DI as dependency injection container
- Doctrine as ORM
- PSR standards
- An OOP approach
- Guzzle as HTTP client
- PDO as multi SQL driver database access library
- Monolog for logging
- PHPUnit for automated testing

## Principles
- Single Responsibility Principle (SRP) - to create purposeful and reusable components and logic
- Interface Segregation Principle (ISP) - to create purposeful interfaces that provide only functionality that the client needs
- Dependency Inversion Principle (DIP) - to allow for highly configurable / adaptable software
- DRY principle - Don't repeat yourself

## Practices
- Test Driven Development - to increase the purpose, documentation and refactorability of the application through a test first approach
- Continuous integration - to increase integrity of the application
- Continuous delivery - to automatically release approved and tested code into the relevant environment
- Version control - to purposefully commit and explain changes to our software, for all to gain knowledge
- Monitor and resolve - to look out for live software malfunctions and quickly fix undesired behaviour
- Document - to store knowledge about important decisions for everybody to access

## Patterns
- Onion (Hexagonal / Clean) architecture - creating adaptable software that is heavily facilitated by the Dependency Inversion Principle
- Strategy pattern - to allow different component behaviour based on different injected classes
- Observer pattern - to allow execution of logic based on events
- Factory pattern - to provide flexibility for executing logic before creating an object