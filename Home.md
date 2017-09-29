## Getting Started
Welcome to the Coursemology2 wiki! This wiki is intended help contributors get started to contributing on Coursemology. 

Please take a look at the [Getting Started](https://github.com/Coursemology/coursemology2/wiki/Getting-Started-on-Coursemology2) to understand a little more about Coursemology2. 

## Contributing Guidelines
### Where do I start?
 - Before starting on any development work, please read the [contributing guidelines](https://github.com/Coursemology/coursemology2/blob/master/CONTRIBUTING.md) to understand the conventions adopted by the team.
 - You can find things to work on in on our [issues page](https://github.com/Coursemology/coursemology2/issues). If you wish to pick up an existing issue, do sound off (as other members might be working on that issue).
 - If you are unsure of your proposed implementation, clarifications can be done there (or by adding a Pull Request for opinions).

### How do I submit my Contribution?
We adopt a [_pull request model_](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow) for Coursemology2. Please adhere to the following best practices:
 - Smaller PRs are preferred, for easier reviewing (~3 min, ~300 lines excluding specs)
 - For new features, split into smaller PRs (eg. split via models, controllers and views). You can implement it in logical blocks. State what else is to be done in subsequent pull requests so that the reviewer is aware when reviewing.
 - Follow conventions for [good commits](http://jacopretorius.net/2013/07/whats-in-a-good-commit.html) and [good commit messages](https://robots.thoughtbot.com/5-useful-tips-for-a-better-commit-message). 
 - Fixes to pull requests should be in the original commit (instead of a separate commit).

### Code Style
 - Code styles are predefined in the RubyMine/IntelliJ project files. Also, the [Rails Community Style Guide](https://github.com/bbatsov/ruby-style-guide) covers majority of the styles that we use.
 - Our frontend code style follows Airbnb's [JavaScript](https://github.com/airbnb/javascript) and [React](https://github.com/airbnb/javascript/tree/master/react) style guide. Run `yarn lint` in the client folder and fix all issues before making a pull request.

### Contributing Guides and Conventions
If you are working on Rails and/or React parts of the codebase, it is suggested that you read this first: 
 - [Contributing on Rails](https://github.com/Coursemology/coursemology2/wiki/Contributing-on-Rails)
 - [Contributing on React](https://github.com/Coursemology/coursemology2/wiki/Contributing-on-React)