# Internals: plotting


This document illustrates how plotting is performed in `mrds`. Simply plotting a detection function is relatively straight forward, however when adding covariates and double observer components, this can get complicated.

It's assumed you have some familiarity with `mrds` and a lot of familiarity with R. This is not supposed to be a replacement for the `mrds` documentation, but rather further explanation for those hacking on `mrds`. 

The main point covered here at the moment is how the detection function is evaluated for the plots (i.e. the lines), not any of the other content in the plot.

## Terms of reference

The following will be used below:

 * `detfct` -- refers to the function which will compute the detection function.
 * `left` -- the left truncation point for the data (often 0).
 * `width` -- the right truncation point for the data.


## `plot.ds`

### detection function only (`dsmodel`), no covariates

When there are no covariates, the detection function is simply evaluated over the grid (between left and right truncations).


### detection function only (`dsmodel`), with covariates

When covariates are present, the detection function is evaluated at a series of distances between left and right truncations (say `x <- seq(left,width,100)`). Then for each distance, the detection function is evaluated for each observed covariate combination. Then the detection function values are averaged at each distance, weighted by the fitted probabilities of detection, in (pseudo-)code: 

    # for an x in seq(left,width,100), say
    pdot <- fitted(model)
    detfct.values <- detfct(x,...)
    avg.detfct.val <- sum(detfct.values/pdot)/sum(1/pdot)
    


## `average.line`, `average.line.cond`, `plot_cond`, `plot_uncond`

All of `plot.io`, `plot.io.fi`, `plot.rem`, `plot.rem.fi`, `plot.trial` and `plot.trial.fi` call `plot_cond` when making plots of the conditional detection function, which in turn calls `average.line.cond`. They also each call `plot_uncond` for plots of the unconditional detection function, this in turn calls `average.line`.

*Note that for gamma models (and presumably other models where `g(x)=1` where `x` is not zero), one must set the distance in the predictions in `average.line` to be the apex rather than zero (since this is where detection is assumed to be certain).*


### `average.line.cond`

Calculates the *conditional* detection function lines.

Calls `predict` per distance (over a grid of distances, as above), then calls mean() on the result per distance. This means that for each distance, the detection function is evaluated at all observed covariate combinations. **For `io`, `trial` and `rem` methods, the predictions use the `$mr` part of the model**. It produces a detection function line for each observer for `io`, `io.fi`, `rem` and `rem.fi` methods, but only for the first observer for the `trial` and `trial.fi` methods.

### `average.line` 

Calculates the *unconditional* detection function lines.

As with `average.line.cond`, predictions are made over a grid of distances for each covariate combinations. However, for the unconditional plots, the averages are weighted.

+------------+-----------------+------------+----------+
| Method     | `g0` prediction | `prob.det` | `deltax` |
+============+=================+============+==========+
| `io`       | `model$mr`      |   fitted   | `deltax` | 
+------------+-----------------+------------+----------+
| `io.fi`    | `model`         |  `newdat`  |    1     | 
+------------+-----------------+------------+----------+
| `rem`      | `model$mr`      |   fitted   | `deltax` | 
+------------+-----------------+------------+----------+
| `rem.fi`   | `model`         |  `newdat`  |    1     | 
+------------+-----------------+------------+----------+
| `trial`    | `model$mr$mr`   |   fitted   | `deltax` | 
+------------+-----------------+------------+----------+
| `trial.fi` | `model`         |  `newdat`  |    1     | 
+------------+-----------------+------------+----------+


Depending on observer, computes average values based on observed covariates for a given distance:

 * `obs==1`: `sum(p1*deltax/prob.det)/sum(1/prob.det)`
 * `obs==2`: `sum(p2*deltax/prob.det)/sum(1/prob.det)`
 * `obs==3`: `sum(g0*detfct.pooled.values/prob.det)/sum(1/prob.det)`
 * otherwise: `sum(p1*p2*deltax/prob.det)/sum(1/prob.det)`




