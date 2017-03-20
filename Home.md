Welcome to the mizer wiki!

# Development Branches
Here we shall describe any new branches we create, their purpose and their status. 
* **dw**
    Corrected a small error in the definition of dw and dw_full, basis of pull request https://github.com/drfinlayscott/mizer/pull/14
* **lines**
    Use method of lines.
* **vignette** 
    For easily feeding corrections to the vignette back upstream via pull requests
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
    
