## Developer guide

### Source code organization

The repo has 3 main branches:

- **master** -> the latest version 0.2.1 of nttt tool that according to Nina is broken. We are not going to touch the branch. It’s there just for the ease of upcoming migration to the proper place

- **stable** -> the currently used version 0.1.0. Until we’re done with all the improvements (or some meaningful part of them) this branch will stay intact. It’s needed as a pointer to our starting point and a quick way to revert in case something gets broken

- **improvements** -> this is the branch we’re going to implement our changes in. After those are implemented and tested we will merge it to *stable*.

### Working on issues

- Pick an issue here: https://raspberrypitranslation.atlassian.net/jira/software/projects/PUB/boards/19
- Create a separate feature branch and implement your changes there
- Create pull request of the feature branch to *improvements* and have someone from the team review and merge it. Remove the feature branch that is no longer needed
