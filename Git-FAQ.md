== How to understand that Git is distributed source control system ==

Let's say that Alice is the developer, she can pull changes/branches from multiple remotes such as GitHub, GitLab, and even another developer Bob. Your first remote will be, but not necessarily, named as <code>origin</code> by default, in fact, you can name it whatever you like.

Legend * green: local copy of a remote branch, not necessary has extactly the same commits as the branch on the remote computer and therefore fetch/pull from remote is needed * red: local branch, you very likely have some more commits during development

[[https://github.com/EbenZhang/gitextensions/blob/Beta/GitFaqImages/DistributedGit.png|alt=Distributed Git]]

* GitHub's Fork mode

GitHub has a fork and pull request mode to encourage developers to contribute even when they don't have permission to commit to the original repository. For example Alice forked <code>GitExtensions</code> on GitHub to her own GitHub account as <code>Alice/GitExtensions</code>, she may set <code>Alice/GitExtensions</code> as the <code>origin</code> and the official <code>GitExtensions/GitExtensions</code> as <code>upstream</code>. Since she doesn't have permission to push to the official repository, she will only push commits to her own <code>Alice/GitExtensions</code>, and then create a pull request from <code>Alice/GitExtensions</code> to <code>GitExtensions/GitExtensions</code> so that the owner can review to merge it.

If Alice wants some changes from Bob who also forked the repository, she can add Bob as another remote and fetch and merge Bob's change.

* When you have permission of the original repository

You can push your branch and create pull request to the original repository directly without creating your fork.

== What is the relationship between Git and GitExtensions ==

GitExtensions is the the GUI wrapper of Git. There are also a lot other Git GUI tools such as TortoiseGit, SourceTree, Gitkraken

== What is the relationship between Git and GitHub ==

GitHub (GitLab, BitBucket...) is a hosting service for projects that uses Git (SVN, ClearCase, SourceSafe...) as the revision control system, whereas git is a tool to manage your source code history

== How to create a new branch ==

See https://git-extensions-documentation.readthedocs.io/en/latest/branches.html#create-branch

[[File:https://git-extensions-documentation.readthedocs.io/en/latest/_images/new_branch.png|frame|none|alt=|caption GitExtensionsCreateBranch]]

Commandline

<pre>git checkout -b &lt;BranchName&gt; [origin/&lt;RemoteBranchName&gt;]
git checkout -b &lt;BranchName&gt; [CommitOrRef]
git branch &lt;BranchName&gt; [CommitOrRef]</pre>
=== Create on top of remote branch instead of local ===

Most of time you'd like to create your branch basing on the remote branch for example <code>origin/master</code>, instead of a local <code>master</code>. A local <code>master</code> branch is only needed when you want to push something directly to the remote <code>master</code>. If commits are meant to be merged through pull requests, you can delete it to avoid inadvertently push to the remote <code>master</code> branch.

=== Fetch before creating ===

Most of time you'd like to fetch the remote branch first before creating your branch, because the <code>origin/master</code> on your PC might not be up to date as the branch on remote server.

=== Fetch &amp; Create in one go ===

In the left branch tree panel, find the remote branch, right click and select the menu <code>Fetch &amp; Checkout</code> if you want to use the same name as the local branch name or <code>Fetch &amp; Create Branch</code> if you want to name it differently.

[[https://github.com/EbenZhang/gitextensions/blob/Beta/GitFaqImages/FetchAndCreate.png|alt=FetchAndCreate.png]]

== How to make a commit ==

There are two steps to commit your changes. First, you decide which files/lines to be in the commit by staging them. Second, you give the commit a message to commit.

[[File:https://git-extensions-documentation.readthedocs.io/en/latest/_images/commit_dialog.png|frame|none|alt=|caption StageAndCommit]]

Note: Unlike other source control management systems, git optimisitically allows you change files without locking it (it cannot as it is a distributed source control management system, it never knows or cares who is changing a file).

=== Logic commit ===

A commit should be * a wrapper for related changes. Fixing different issues should produce separate commits. Otherwise it's hard to review and to understand the intention when someone needs to change the code * in a buildable status as sometimes you or other developers may want to check the commit out (bisect) and build the application to make sure a defect was not introduced by the commit.

In order to make logic commit, you should commit often whenever you can, otherwise it might be hard to split at the end when you finished all the changes. Moreover, committing often can help you get back the changes/commit after you accidentally reset your branch to somewhere or delete some new files.

It's OK to have some Work In Progress commits before you publish your branch, but make sure it's only for yourself and they are cleaned up before going public.

=== How to write a git commit message ===

The commit message has two parts, the subject and the details separating by a empty line. The subject should describe WHAT was the intention of the commit and the details can explain more about the WHY and HOW. GitHub shows the subject as the commit message and the details as three dots, which you can click to see the details.

One bad practice of writing commit subject is to decribe HOW the issue was fixed, despite the fact that the HOW part provides very little extra information than the code change itself that one can easily figure out. Imagine that one day you are troubleshooting or fixing a bug, to make sure you understand the code and won't break something, you most probably will dig into the commit history to figure out why the change was made, but disappointedly, it just says something like <code>Update SQL Script</code>, <code>Review comments fixed</code>, <code>Fix issue Jira#1234</code> (but the team has migrated to use GitHub issues from Jira).

<blockquote>One story goes that Beth wanted to cook a pot roast according to an award-winning pot roast recipe handed down in her husband's family. Her husband, Abdul, said that his mother had taught him to sprinkle it with salt and pepper, cut both ends off, put it in the pan, cover it, and cook it. Beth asked, &quot;Why do you cut both ends off?&quot; Adbul said, &quot;I don't know. I've always done it that way. Let me ask my mother.&quot; He called her, and she said, &quot;I don't know. I've always done it that way. Let me ask your grandmother.&quot; She called his grandmother, who said, &quot;I don't know why you do it that way. I did it that way becuase it was too big to fit in my pan.&quot; – Quoted from &lt;<Code Complete 2nd edition>&gt; Page 53
</blockquote>
==== Git Commit Message Template ====

See examples at https://github.com/torvalds/linux/commits/master

<pre>WHAT was solved/implemented in this commit

More details about the symptoms and the cause of the issue
If you can found out, describe why the original change was made
Describe the reason why this change was made
If there is another alternative, describe why we didn't choose it</pre>
Basically, we focus on the WHAT and WHY parts instead of HOW the bug is fix since we can easily see you <code>Updated the SQL Script</code>.

== How to add only a portion of a file ==

In the commit dialog, you do not have to commit all of the changes of a file. In the diff view on the right, you can select individual lines for your next commit, and press the [S] key or the Stage context menu item to add the lines to the staging area.

You may want to turn the <code>ignore white space</code> options off which can be located at the dock bar on the right top of the diff view when the view is focused.

Commandline:

<pre>git add -i
# or
git add --interactive</pre>
== How to checkout a branch into another folder ==

== What is rewriting history ==

== How to amend the commit message of my last commit ==

== How to compare commits or branches ==

== How to squash last few commits ==

== How to squash commits in middle ==

== How to split one commit into multiple ==
