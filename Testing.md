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

One can add a test by adding a new file in the directory `mrds/inst/tests/`. By convention test filenames start with `test_` and are followed by a useful descriptor, ending in `.R`. 

A simple test consists of running some code then checking the returned object was as expected. To show how the testing works we'll build up something similar to [`test_easy.R`](https://github.com/jlaake/mrds/blob/master/mrds/inst/tests/test_easy.R).

First, as usual load some packages:
```{r}
library(mrds)
library(testthat)
```
we can then load the golf tee data that is shipped with `mrds`:
```{r}
data(book.tee.data)
egdata<-book.tee.data$book.tee.dataframe
```
and then fit a very simple model to the data:
```{r}
result<-ddf(dsmodel = ~cds(key = "hn"),
                data = egdata, method = "ds", meta.data = list(width = 4))
```
Two obvious tests we might want are to check that the abundance estimate is the same as a value that we know to be correct. So we `expect_that` that the value `equals` the one we supplied:
```{r}
expect_that(result$Nhat, equals(231.347,tolerance=1e-6))
```
again this is pretty straight forward. We can supply a tolerance that is appropriate to the quantity we're testing (we might only care that abundance estimates are the same to the nearest whole animal, for example).

Running the above will print nothing to the screen, expect will only talk to you if something goes wrong, e.g.:
```{r}
expect_that(result$Nhat, equals(1,tolerance=1e-6))
Error: result$Nhat not equal to 1
Mean relative difference: 230.347
```

There are two additional tools that can be used to add structure to the tests. The first is `test_that`


context("easy tests: golf tees")
# taken from Laura Marshall's RUnit tests

test_that("golf tee data gives the same results as Distance",{


  #CDS


...
}
```
This can be used as a very simple template. First loading the libraries that we require, we then declare a new context for the test
