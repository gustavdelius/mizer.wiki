## master branch
The master branch holds all those of our features that we believe will be useful for many mizer users and should at some point become part of an official mizer release.

## clean branch
The branch called "clean" is in perfect sync with the official mizer at [[https://github.com/sizespectrum/mizer]]. This is useful when we need to make a clean pull request for a bug fix or similar. We would then create a branch off from clean, develop the bug fix in that branch and then create a pull request to sizespectum/mizer.

## Development branches

We do all our development work in branches that have been branched off from
the master branch.

When I start working on a feature I start a new branch with a name
suggestive of the feature. For example if I have some improvement of the
documentation to share, I might call the branch *docs*.

I have a recent version of RStudio and therefore can create the branch with
a button in the Git panel

[[images/new_branch_button.png]]

Alternatively the branch can be created from the Git console by issuing
```
git checkout master 
git checkout -b docs
git push --set-upstream origin docs
```
but it would really be worthwhile to get an up-to-date version of RStudio instead.

The first change you should commit in the new branch is an update to README.md so that it includes
a new top section that explains what the new branch is for. 

If the branch is to survive for some time, then it should also be added to
the [[List-of-development-branches]] on this wiki.


## Merging into master

Once a feature is developed and tested, we want to merge it into our
master branch. For this we will always want to use a github pull request,
which will then get a code review from the other of us before a merge.
The pull request is easy to create using the github web interface via the
"New pull request" button. However we have to be careful to not create it 
against the upstream master by mistake, because by default github will
produce something like this:

[[images/pull_request_sizespectrum.png]]

You will want to click on the drop-down box saying "sizespectrum/mizer"
and change that to "gustavdelius/mizer". This will then also prompt you
to choose a branch to pull from, giving you finally something like this:

[[images/pull_request_correct.png]]

Before merging into master, the NEWS.md file has to be updated with an 
additional bullet point explaining the change. The README.md file should
be reverted to agree with that in master (the section explaining the
purpose of the branch is no longer needed because the information is now
in NEWS.md.

After the merge into the master branch has taken place, 
the development branch can be deleted. There is a
convenient button on github to delete the branch after merging the pull
request, but I also need to delete the branch separately in my local
repository by issuing
```
git branch -d docs
```
from the shell, where `docs' is the name of the development branch. 
In addition I may want to tell my local repository that the
remote branch has disappeared as well:
```
git remote prune origin
```
Otherwise it will stay in RStudio's list of remote branches.


## Merging into official mizer

The official mizer is in the upstream repository at https://github.com/sizespectrum/mizer.
From time to time we will want to contribute our new features to the official version.
We then go to the github web site and create a pull request from our master branch to 
the upstream master branch.
[[images/pull_request_sizespectrum.png]]

Any such pull request  needs a code review from someone with write
access to sizespectrum/mizer before it can be merged.
For larger features we will request a code review from someone else in
the mizer community. Only for small bug fixes will it be sufficient
for us to do the review between ourselves.

## Merging from upstream

Occasionally the official mizer might get changed by pull requests from other 
sources and then we will want to merge those changes into our master branch.
For that we do
```
git fetch upstream
git checkout master
git merge upstream/master
```
Then we push the merged master branch back to github.

If you get an error when attempting to fetch from upstream then the upstream repository may not yet have been set for your repository. You can check with 
```
git remote -v
```
If that does not list an upstream, then do
```
git remote add upstream https://github.com/sizespectrum/mizer.git
```
and then try the above again.

After merging the upstream changes into our master branch, we may also want to merge them
from our master branch into some of our development branches. For that we just go to the
development branch and do 
```
git merge master
```
