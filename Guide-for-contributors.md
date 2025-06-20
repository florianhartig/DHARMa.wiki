# Style guide


* Function and Variable naming
  * Use meaningful names
  * Function and variable names in lowerCamelCase
  * Get interfaces start with get ...

* Help
  * Help should be written in American English 
  * Parameter descriptions should in lower case



# Git workflow

I consider the main git branch the development branch, and the CRAN releases the release branch, i.e. I don't have an extra release / dev branch on this repo. 

Thus, the usual workflow for a feature should be:

1) create feature branch
2) implement feature
3) update
4) create PR, for more complicate issues ask for code review
5) merge with main (dev) branch

If a feature branch relates to an issue, I prefer to have the issue number in name of the branch (see existing branches)

# Checks for CRAN Update

To prepare for a CRAN update, check first that all issues associated with this update are closed, and/or decide to push those to the next release.

Then, update version/date info, and make sure there are no issues 

* Local checks
* GH Actions, all OS
* https://cran.r-project.org/web/checks/check_results_DHARMa.html
* All R versions on https://win-builder.r-project.org/upload.aspx
