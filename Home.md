We use this wiki to document our development workflow.

# Useful resources

Package development is described at http://r-pkgs.had.co.nz/

Mizer uses S4 classes. A good introduction is at http://adv-r.had.co.nz/S4.html

Git tutorials at https://www.atlassian.com/git/tutorials

Using C++ with Rcpp http://adv-r.had.co.nz/Rcpp.html


# Working with branches

## Master branch

We keep the master branch in sync with the master branch at
https://github.com/sizespectrum/mizer. Whenever a pull request
is merged into that official master branch, we do:
```
git fetch upstream
git checkout master
git merge upstream/master
```
Then we push the merged master branch back to github.
At https://github.com/gustavdelius/mizer it will now say: "This branch is even with sizespectrum:master".

If you get an error when attempting to fetch from upstream then the upstream repository may not yet have been set for your repository. You can check with 
```
git remote -v
```
If that does not list an upstream, then do
```
git remote add upstream https://github.com/sizespectrum/mizer.git
```
and then try the above again.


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

## Merging into official mizer

When the feature is complete, documented
and tested I go to the github web site and create a pull
request from that branch to the upstream master branch.

Any such pull request  needs a code review from someone with write
access to sizespectrum/mizer before it can be merged.
For larger features we will request a code review from someone else in
the mizer community. Only for small bug fixes will it be sufficient
for us to do the review between ourselves.

After the merge into the official mizer code has taken place, 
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


## List of development branches
Here we shall describe any new branches we create, their purpose and their status. 
* **lines**
    Use method of lines.
* **work** 
    I used to do my work in here, but it is not currently mergeable with master, mainly because the work branch did the switch to roxygen2 and then Finlay made such changes independently upstream. So currently I work in branches that branch off from master directly. I am keeping the work branch around because several other branches are based on this and by doing the diff between those branches and this work branch I can see which changes are actually new to that branch.
* **fft** 
    Speeding up mizer by using fast Fourier transform for the convolution integrals
* **axel**
    Multiple resources. Based on work branch.
* **tragedy**
    Investigation how the tragedy of the commons is eased in size-spectrum model. Based on work branch.
* **diffusion**
    Including diffusion term. Based on work branch.
    
