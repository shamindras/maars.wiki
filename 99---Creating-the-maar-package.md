# Setting up the `maar` package

Note: This post is meant as a reference for @ricfog and @shamindras 
on how the `maar` package was setup. If you intend to contribute to
this package, you can safely skip this page.

# `R` commands using the `usethis` package

To setup this `maar` `R` package for the first time, we used the
[fantastic `usethis` `R` package](https://usethis.r-lib.org/). 

We used the following `R` commands locally, once we cloned a blank
`maar` github repo. We then pushed the changes after running these
commands. Note that these commands only needed to be run once, to
setup the `maar` `R` package github repo for the first time.

``` R
# Create the package in the active directory
usethis::create_package(path = here::here())

# Check if package name is available
available::available("maar")

# MIT License
usethis::use_mit_license()

# Use Rmd for README
usethis::use_readme_rmd()
# Update Readme.Rmd with package details, and also credits

# Testing with testthat
usethis::use_testthat()

# Spell Checking
usethis::use_spell_check()

# Use makefile
usethis::use_make()

# Use NEWS.md
usethis::use_news_md()

# Use version
usethis::use_version()

# Run once to configure your package to use pkgdown
usethis::use_pkgdown()

# Run to build the website
pkgdown::build_site()
# 1. Then need to go to Github settings for the maar package i.e.
#    https://github.com/shamindras/maar/settings
# 2. Scroll to Github Pages section and select dropdown and set branch to
#    be "main/(docs)". Then click "Save"

# Add magrittr pipe `%>%`
usethis::use_pipe()
devtools::document() # to ensure it is now a function
```