Here we shall describe any new branches we create, their purpose and their status.
* **master**
This is the branch that from time to time is merged upstream into the dev branch of [sizespectrum/mizer](https://github.com/sizespectrum/mizer), so should only get features that we want to go into the official version.
* **experimental**
Is kept up to date with the master branch but contains additional stuff that we experimented with that should not go into the official version but that should be preserved for future reference.
* **clean**
An identical copy of upstream master. This is useful when we need to make a clean pull request for a bug fix or similar. We would then create a branch off from clean, develop the bug fix in that branch and then create a pull request to sizespectum/mizer.

Richard's active branches
* **death**
Early work including the background death and building towards the scale invariant model.
* **aggregate**
Developmental code for the scale invariant model, and some write up of the continuous theory
* **growthfit**
Work on estimating parameters to match von Bertalanffy growth curves
* **growthfitnomod**
Work on estimating parameters to match von Bertalanffy growth curves
* **parest**
Earlier work on estimating parameters to match von Bertalanffy growth curves
* **chi_den_sol**
    Copied from chi_d. Where I will add prey switching with exact solution as denominator
* **10pm**
Final touches for preparing the new version of mizer.
* **adsp**
Branch used during the development of the add_species code, when preparing the new version of mizer.
* **newton**
Code using newton raphson and jacobians to study the steady state of the scale invariant model

Gustav's active branches
* **scaling** 
    Gustav's current development branch for improvements to the scaling model
* **shiny**
    For developing shiny apps
* **gustav**
    Gustav's main development branch
* **chi** 
    Implements density dependence in per capita mortality rate
* **pkgdown**
    Investigating whether we want to use the pkgdown package to produce html documentation. Unfortunately the mizer vignette is written in LaTeX and thus can not be converted to html.

Gustav's stale branches
* **work** 
    I used to do my work in here, but it is not currently mergeable with master, mainly because the work branch did the switch to roxygen2 and then Finlay made such changes independently upstream. So currently I work in branches that branch off from master directly. I am keeping the work branch around because several other branches are based on this and by doing the diff between those branches and this work branch I can see which changes are actually new to that branch.
* **axel**
    Multiple resources. Based on work branch.
* **tragedy**
    Investigation how the tragedy of the commons is eased in size-spectrum model. Based on work branch.
* **diffusion**
    Including diffusion term. Based on work branch.
    