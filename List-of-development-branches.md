Here we shall describe any new branches we create, their purpose and their status.
* **lines**
    Use method of lines.
* **pkgdown**
    Investigating whether we want to use the pkgdown package to produce html documentation. Unfortunately the mizer vignette is written in LaTeX and thus can not be converted to html.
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
    