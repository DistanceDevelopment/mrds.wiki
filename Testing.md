# How to add a test to mrds.

Unit testing in `mrds` is provided by Hadley Wickham's excellent [`testthat`](http://cran.r-project.org/web/packages/testthat/index.html) package. More information on `testthat` [can be found on github](https://github.com/hadley/devtools/wiki/Testing).

# Testing `mrds`

In `mrds`, tests are stored in `mrds/inst/tests/`. You can run these tests by either running:
```
R CMD CHECK mrds
```
on the command line, or within `R`:
```{r}
library(testthat)
test_package("mrds")
```

# Writing a new test

