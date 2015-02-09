Generally, we should follow the Git model described in [this document](http://nvie.com/posts/a-successful-git-branching-model/). Here are some of the key concepts.

The `develop` branch
--------------------
`develop` should be considered the go-to branch to start work. All changes that people make eventually get merged into develop.

Feature branches
----------------
When working on an issue, create a new branch off of `develop` and name it something relevant to the feature that you're trying to implement. Once you're done working on the issue, mark it with the `needs-review` label. After another team member reviews it, you can merge it into `develop`.

The `master` branch
-------------------
The master branch should only have finished, bug-free code that represents a complete released version. At the end of every sprint, we can tag a commit on `master` to represent the work completed for that iteration. Unlike the model described in the blog post, we will not use release or hotfix branches as they're overkill for a project of this size.

Some helpful commands
---------------------
Start a new feature branch:
```
$ git checkout develop
$ git checkout -b myfeature
```
Merge a feature branch into `develop`:
```
$ git checkout develop
$ git merge --no-ff myfeature
```
Update `master` and tag a release:
```
$ git checkout master
$ git merge --no-ff develop
$ git tag -a iteration-3
```