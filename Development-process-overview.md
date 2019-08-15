## Why we have a process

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

All new and altered code should be tested locally first, to ensure that everything is working as expected and the new and altered code doesn't break the already working functionalities.

#### Information to Include in Pull Request

Pull requests should have a description indicating what does this pull request do in general terms.

Example:  Improve adaptation for NUTS.

* Documentation:  If the pull request is user facing, how is it documented?  Are there examples of how to use the new behavior that users need to know about?  

Example:  added documentation for three new parameters in command, explained behavior in sampler description.  

* Reviewer Suggestions:  Who should look at the pull request for code review?  Barring a need for a specific reviewer, we'll try a round-robin assignment and attempt to balance the quantity of contributed code with the quantity of other code reviewed.

And finally, here's a <a href="https://github.com/stan-dev/stan/pull/430">complete example of a pull request</a> that follows these guidelines.

#### 5.2  Steps for Pull Requests

First, if the pull request is for a feature branch, update branch `develop` and merge it into the current branch.  If the request is for a hotfix branch, no merge is necessary.

    > git pull origin develop
    > git merge --no-ff develop

Second, deal with any conflicts arising from the merge. 

Third, make sure the unit tests pass.  (You might want to skip the model tests and let those get handled by the integration server Jenkins after the pull request is made.)

Fourth, push the result of the merge so that the changes are available to GitHub.

    > git push

Fifth, create the pull request through GitHub.  This involves

* opening <https://github.com/stan-dev/stan> and refreshing the page,

* selecting the feature branch you are working on from the drop-down list, which can be found below the "Clone in ..." row, 

* clicking the "Pull Request" button that pops up underneath feature branch drop-down list, 

* filling in the form, and

* pressing the "Send pull request" button.

Sixth, relax. At this point, you are waiting for

* other developers to carry out an informal code review and

* one of the administrators to kick off Stan's continuous integration server (Jenkins) to verify that all tests pass on Windows.   

_Warning:_ &nbsp; The full model functional tests currently take around 10 hours.

#### 5.3 Pull Requests that Pass Review

If the code passes code review and unit tests, 

* the pull request will be accepted,

* the pulled code will be merged by one of the administrators into the correct location(s) as defined for the gitflow process above, and

* the branch will be deleted.  


#### 5.4 Pull Requests that Don't Pass Review

If the code is not accepted by code review or it fails unit tests, you need to fix the issues (by yourself or by enlisting help).  At this point, you want to first make sure your copy of the feature is up to date (one of the code reviewers may have contributed a patch):

    > git checkout feature/foo
    > git pull origin feature/foo

If you set upstream tracking, the above two steps can be simplified to

    > git pull feature/foo

Fix whatever needs to be fixed.  Others can help at this point because the branch can be pushed to through GitHub.  

Pushing to the working branch will update the pull request with the message used for the commits.  

At this point, you are back to waiting for another code review and round of integration tests. 




### How to Contribute with a Fork of the Repository

If you do not have push permission on `stan-dev`, then you have to fork the repository.
If you have push permission on `stan-dev`, you should clone rather than fork.

If you want others to help you, you will need to give them permissions to push to your forked repository.  Or make them send you pull requests.

First, fork the GitHub stan-dev/stan repository. Done through either the web or the GitHub application.

Add the stan-dev/stan repo as a remote (typically called `upstream`) to your own fork (more on  [syncing github forks](https://help.github.com/articles/syncing-a-fork) with their upstream repos): 

    > git remote add upstream https://github.com/stan-dev/stan.git

After that, development follows the same process as for a clone of the repository until a pull request is needed.  The differences are that on a fork for a feature, you need to

* select the correct base repository, `stan-dev/stan`, and base branch, `develop`, and

* select the correct head repository, `personal-repo/stan`, and head branch, `feature/foo` (where "foo" is replaced with the feature name).

In the unlikely case a hotfix branch is created from a fork, you need to

* select the correct base repository, `stan-dev/stan`, and base branch, `master`, and

* Select the correct head repository, `personal-repo/stan`, and head branch, `hotfix/v3.2.2` (where the version is the appropriate increment).

After the pull request is submitted, the steps for a fork are the same as for a clone.

## 6.  How to create a hotfix branch for the next release

This should be done immediately after we release and then all bug fixes should go into the hotfix branch.  The develop branch is just for *new* features.

Suppose we have just released v2.0.1 so that v2.0.1 is the last tag on master.  The next patch branch will be hotfix/v2.0.2

```
> git checkout master
> git pull
> git checkout -b hotfix/v2.0.2
> git push -u origin hotfix/v2.0.2
```