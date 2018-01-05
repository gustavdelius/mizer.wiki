Here we shall describe any new branches we create, their purpose and their status.

Richard's active branches
* **death**
* **aggregate**
* **growthfit**
* **growthfitnomod**
* **parest**
* **chi_den_sol**
    Copied from chi_d. Where I will add prey switching with exact solution as denominator


Gustav's active branches
* **gustav**
    Gustav's main development branch
* **chi** 
    Implements density dependence in per capita mortality rate
* **background_death**
    Implements size- and species-dependent background death
* **analytic_test**
    Tests the project method against the analytic solution
* **fix_docs**
    Corrections to the documentation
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
    