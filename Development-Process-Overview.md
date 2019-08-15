## Why We have a Process

We need a process for coordinating a development team. We have multiple goals for our development process:

- Ensure an easy onboarding process:
    - Ensure a quick and easy onboarding process to new developers.
- Ensure the proposed changes are maintainable:
    - designed properly.
    - use a consistent coding style.
    - use best practices conventions (so other people can understand the code.
    - well documented.
- Keep the `master` branch in a working state:
    - passing all units, integrations and functionals tests.
- Make sure the code is understandable:
    - another developer should be able to understand the intent of the code.
    - another developer should have an easy time instantiating the code.
    - the code should be modular enough to be changed without breaking anything.
- Ensure a quick and easy onboarding process to new developers.

### 1. Overview

The development process is based on the git-flow model, with some variations, described by Vincent Driessen in the blog post "[A successful Git branching model](http://nvie.com/posts/a-successful-git-branching-model/ )". The rest of this document details the steps required for developers.  

If you don't read anything else, please remember the following when working on features, bugs, etc.: 

* Never push directly into `master` branch.  

* For working on new features or bugs, you have to create a new branch from `develop` into a branch called `<first-letter-from-your-first-name>-<first-letter-from-your-last-name>/<issue-number>-<some-descriptive-name>` (e.g. <mp/7-create-users-model>), and when the work is done (thoroughly tested and documented), create a pull request back into `develop`.  

### 2. Branches

The git-flow process distinguishes between the permanent branches, managed by an administrator, and the temporary branches where development is actually carried out.

#### 2.1 Permanent Branches

**Develop branch:** The `develop` branch is the current working branch for development integration. We require this branch to pass all unit tests so that all feature branches may branch from it. To enforce the functional state of the development branch, all pushes to it will be mediated by pull request. Before a pull request is merged with the development branch, the units, integrations and functionals tests must pass.

**Testing branch:** The `deploy/testing` branch is the testing branch what we use to an internal purpose also it's used to the client's demos.

**Staging branch:** The `deploy/staging` branch is the client branch. This branch should be always in a working state. After a client's demo is finished and the client is satisfied with the functionalities, the testing branch should be merged into this branch.

**Master branch:** The `master` branch is always at our most recent, production-ready release. Only production-ready releases should be pushed to this branch. This branch should be always in a working state

#### 2.2 Non-Permanent Branches

**Feature branches:** All development work on *new* features or on bugs should go in feature branches. Feature branches branch from `develop` and should be named `<first-letter-from-your-first-name>-<first-letter-from-your-last-name>/<issue-number>-<some-descriptive-name>`.  After development is complete, submit a pull request back to `develop`.

### 5. Pull Requests

All new and altered code should be tested locally first, to ensure that everything is working as expected and it didn't break the already working functionalities.

#### Information to Include in Pull Request

Pull requests should have a description indicating what does the pull request do in general terms.
Also, remember to add the Jira issue number into the Pull Request message.

Example:  [777] Improve payment method for existing users.

Why is this really important:
 * View associated pull requests, commits, and branches from within a Jira ticket.
 * Search for Jira issues based on related GitHub information, such as open pull requests.
 * See the status of development work from within Jira projects.
 * Automatically keep your Jira issue up to date while working in GitHub (through workflow triggers)

Reviewer Suggestions:  who should look at the pull request for code review?  Barring a need for a specific reviewer, we'll try a round-robin assignment and attempt to balance the quantity of contributed code with the quantity of other code reviewed or if you know that someone else has been working on that part of the code, that person would be the first good option.

#### 5.2  Steps for Pull Requests

First, if the pull request is for a feature branch, update branch `develop` and merge it into the current branch.

    > git co develop
    > git pull --rebase origin develop
    > git co <feature-branch>
    > git rebase develop

Second, deal with any conflicts arising from merging the code. 

Third, make sure the unit tests pass.

Fourth, push the result of the merge so that the changes are available to GitHub.

    > git push origin <feature-branch>

Fifth, create the pull request through GitHub.

**Note:** be aware that force-pushing is a highly dangerous and unclean solution when you’re working in a shared repository so don't force push on opened PR's. Force pushing can corrupt your pull request.

#### 5.3 Pull Requests that Pass Review

If the code passes code review and unit tests, 

* the pull request will be accepted,

* the pull request will be merged by one of the people in charge of doing this, and

* the branch will be deleted.  

#### 5.4 Pull Requests that Don't Pass Review

If the code is not accepted by code review or it fails unit tests, you need to fix the issues (by yourself or by enlisting help).

Fix whatever needs to be fixed. Others can help at this point because the branch can be pushed to through GitHub.  

Pushing to the working branch will update the pull request with the message used for the commits.  

At this point, you are back to waiting for another code review and round.