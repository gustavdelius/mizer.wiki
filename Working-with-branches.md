
## Development branches

We do all our development work in branches that have been branched off from
the master branch.

When I start working on a feature I start a new branch with a name
suggestive of the feature. For example if I have some improvement of the
documentation to share, I might call the branch *docs* and create it by
issuing
```
git checkout master 
git checkout -b docs
```
Then I push this to github with
```
git push --set-upstream origin docs
```
Then I do my development work and commit frequently.

Note that the current RStudio has a button in the Git panel to do the above automatically.


## Merging into master

Once a feature is developed and tested, we want to merge it into our
master branch. For this we will always want to use a github pull request,
which will then get a code review from the other of us before a merge.
The pull request is easy to create using the github web interface via the
"New pull request" button. However we have to be careful to not create it 
against the upstream master by mistake, because by default github will
produce something like this:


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
