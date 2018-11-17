## How to understand that Git is distributed source control system

Let's say that Alice is the developer, she can pull changes/branches from multiple remotes such as GitHub, GitLab, and even another developer Bob. Your first remote will be, but not necessarily, named as `origin` by default, in fact, you can name it whatever you like. 

Legend
 * green: local copy of a remote branch, not necessary has extactly the same commits as the branch on the remote computer and therefore fetch/pull from remote is needed
 * red: local branch, you very likely have some more commits during development

[[https://github.com/EbenZhang/gitextensions/blob/Beta/GitFaqImages/DistributedGit.png|alt=Distributed Git]]

* GitHub's Fork mode

GitHub has a fork and pull request mode to encourage developers to contribute even when they don't have permission to commit to the original repository. For example Alice forked `GitExtensions` on GitHub to her own GitHub account as `Alice/GitExtensions`, she may set `Alice/GitExtensions` as the `origin` and the official `GitExtensions/GitExtensions` as `upstream`. Since she doesn't have permission to push to the official repository, she will only push commits to her own `Alice/GitExtensions`, and then create a pull request from `Alice/GitExtensions` to `GitExtensions/GitExtensions` so that the owner can review to merge it.

If Alice wants some changes from Bob who also forked the repository, she can add Bob as another remote and fetch and merge Bob's change.

* When you have permission of the original repository

You can push your branch and create pull request to the original repository directly without creating your fork.

## What is the relationship between Git and GitExtensions

GitExtensions is the the GUI wrapper of Git. There are also a lot other Git GUI tools such as TortoiseGit, SourceTree, Gitkraken

## What is the relationship between Git and GitHub

GitHub (GitLab, BitBucket...) is a hosting service for projects that uses Git (SVN, ClearCase, SourceSafe...) as the revision control system, whereas git is a tool to manage your source code history

## How to create a new branch

See https://git-extensions-documentation.readthedocs.io/en/latest/branches.html#create-branch

![GitExtensionsCreateBranch](https://git-extensions-documentation.readthedocs.io/en/latest/_images/new_branch.png)

Commandline
```
git checkout -b <BranchName> [origin/<RemoteBranchName>]
git checkout -b <BranchName> [CommitOrRef]
git branch <BranchName> [CommitOrRef]
```

### Create on top of remote branch instead of local

Most of time you'd like to create your branch basing on the remote branch for example `origin/master`, instead of a local `master`. A local `master` branch is only needed when you want to push something directly to the remote `master`. If commits are meant to be merged through pull requests, you can delete it to avoid inadvertently push to the remote `master` branch.

### Fetch before creating

Most of time you'd like to fetch the remote branch first before creating your branch, because the `origin/master` on your PC might not be up to date as the branch on remote server.

### Fetch & Create in one go

In the left branch tree panel, find the remote branch, right click and select the menu `Fetch & Checkout` if you want to use the same name as the local branch name or `Fetch & Create Branch` if you want to name it differently.

[[https://github.com/EbenZhang/gitextensions/blob/Beta/GitFaqImages/FetchAndCreate.png|alt=FetchAndCreate.png]]

## How to commit

There are two steps to commit your changes. First, you decide which files/lines to be in the commit by staging them. Second, you give the commit a message to commit.

![StageAndCommit](https://git-extensions-documentation.readthedocs.io/en/latest/_images/commit_dialog.png)

Note: Unlike other source control management systems, git optimisitically allows you change files without locking it (it can't because it's designed to work distributely).

## How to add only a portion of a file

## How to write git commit message

## What is rewriting history

## How to amend the commit message of my last commit

## How to compare commits or branches

## How to squash last few commits

## How to squash commits in middle

## How to split one commit into multiple
