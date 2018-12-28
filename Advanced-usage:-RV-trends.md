As [explained in the paper](https://arxiv.org/abs/1812.08549), `juliet` can handle linear and quadratic trends in the radial-velocities (RVs). To enable this feature, one must add the parameters that define those trends directly in the _prior file_; the parameters that can be defined are the following:

| Parameter       | Description       |
| -------------   |-------------------|
| `rv_tzero`      | Time at which the trend touches zero radial-velocity | 
| `rv_slope`      | Slope of the radial-velocity trend |
| `rv_quad`       | Quadratic term of the radial-velocity trend |

In practice, given time-stamps `t`, the fitted trend is of the form `(rv_quad)*(t**2) + (rv_slope)*(t) + b`, where `b = -rv_tzero*rv_slope - (rv_tzero**2)*rv_quad`. This means that, if desired, one can fix `rv_tzero` to zero in order to not fit for a zero-point of this quadratic term (e.g., in case one has only one RV instrument and this term is degenerate with the systemic velocity of that instrument). 

If priors are defined in the _prior file_ only for `rv_tzero` and `rv_slope`, it is assumed the user wants a linear trend to be fitted to the RVs. If in addition a prior for `rv_quad` is defined, it is assumed the user wants a quadratic trend to be fitted. If none of these are defined, no additional trend is fitted.
