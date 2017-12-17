We use this wiki to document our development workflow.

## Useful resources:

Package development is described at http://r-pkgs.had.co.nz/

Mizer uses S4 classes. A good introduction is at http://adv-r.had.co.nz/S4.html

Git tutorials at https://www.atlassian.com/git/tutorials

Using C++ with Rcpp http://adv-r.had.co.nz/Rcpp.html

## RStudio tips:

### Use roxygen-style comments
When working in an ordinary R script file, start comment lines 
with #' instead of #, just like the comments in roxygen code documentation.
That way they can be converted into nice html when you press Ctrl-Shift-K
(or hit the "Compile Report" button in the icon bar at the top of the R script
editor). For an example see 
[[this script|https://github.com/gustavdelius/mizer/blob/gustav/inst/analytic_numeric_comparison.R]],
which gets converted into 
[[this html file|https://htmlpreview.github.io/?https://github.com/gustavdelius/mizer/blob/gustav/inst/analytic_numeric_comparison.html]].
For more info see [[http://rmarkdown.rstudio.com/articles_report_from_r_script.html]]

### Use code folding
See [[https://support.rstudio.com/hc/en-us/articles/200484568-Code-Folding-and-Sections]]


