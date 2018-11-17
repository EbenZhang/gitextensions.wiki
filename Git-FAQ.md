# What is the relationship between Git and GitExtensions
GitExtensions is the the GUI wrapper of Git. There are also a lot other Git GUI tools such as TortoiseGit, SourceTree, Gitkraken

# What is the relationship between Git and GitHub
GitHub (GitLab, BitBucket...) is a hosting service for projects that uses Git (SVN, ClearCase, SourceSafe...) as the revision control system, where as git is a tool to manage your source code history

# How to create a new branch

See https://git-extensions-documentation.readthedocs.io/en/latest/branches.html#create-branch

![GitExtensionsCreateBranch](https://git-extensions-documentation.readthedocs.io/en/latest/_images/new_branch.png)

Most of time you'd like to create your branch based on the remote branch for example `origin/master`, instead of a local `master`. You don't need the local `master` branch if you always merge commits through pull requests. A local `master` branch needed only when you want to push something directly to the remote `master`.

Most of time you'd like to fetch the remote branch first before creating your branch, because the `origin/master` on your PC might not be up to date as the branch on remote server.

Commandline
```
git checkout -b <BranchName> [origin/<RemoteBranchName>]
git checkout -b <BranchName> [CommitOrRef]
git branch <BranchName> [CommitOrRef]
```

# How to add only a portion of a file

# How to write git commit message

# What is rewriting history

# How to amend the commit message of my last commit

# How to compare commits or branches

# How to squash last few commits

# How to squash commits in middle

# How to split one commit into multiple





