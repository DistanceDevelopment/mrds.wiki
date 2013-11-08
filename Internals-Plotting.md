# Internals: plotting


This document illustrates how plotting is performed in `mrds`. Simply plotting a detection function is relatively straight forward, however when adding covariates and double observer components, this can get complicated.

It's assumed you have some familiarity with `mrds` and a lot of familiarity with R.

## `plot.ds`

### detection function only (`dsmodel`), no covariates

When there are no covariates, the detection function is simply evaluated over the grid (between left and right truncations).


### detection function only (`dsmodel`), with covariates

When covariates are present, the detection function is evaluated at a series of distances between left and right truncations (say `x <- seq(left,width,100)`). Then for each distance, the detection function is evaluated for each observed covariate combination. Then the detection function values are averaged at each distance, weighted by the fitted probabilities of detection, in (pseudo-)code: 

    # for an x in seq(left,width,100), say
    pdot <- fitted(model)
    detfct.values <- detfct(x,...)
    avg.detfct.val <- sum(detfct.values/pdot)/sum(1/pdot)
    


## `plot.io`





