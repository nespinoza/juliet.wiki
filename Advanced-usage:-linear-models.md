Currently, on top of [Gaussian Processes (GPs)](https://github.com/nespinoza/juliet/wiki/Advanced-usage:-GPs), `juliet` can also fit for linear models for the photometry. This means that, e.g., polynomials, can be fit along with all the other parameters simultaneously using `juliet`. A linear model is defined in general as a model of the form: 

`theta0*x0 + theta1*x1 + theta2*x2 + ...`

Where the `theta` are the coefficients of this linear model, and the `x` are the variables which one weights with those coefficients (for example, for a polynomial in time `t`, `x0 = t**0`, `x1 = t**1`, `x2 = t**2`, etc.). Within `juliet`, it is assumed this model is additive to the flux. 

## Using linear models in the photometry

To use a linear model for a given instrument in `juliet`, **one has to follow two steps**. The **first step** is to define the variables (the `x0`, `x1`, etc.) in the lightcurve file as additional columns after each instrument. The structure of the lightcurve file would thus look like follows:

    # Time               Relative Flux         Error on Relative Flux           Instrument     x0       x1
    2450000.1001         1.0000053             0.000021                         TESS           0.1      1.2
    2450000.1003         1.0000023             0.000034                         TESS           0.2      1.5
    2450000.1005         1.0000064             0.000024                         TESS           0.4      1.1
    2450000.1007         1.0000052             0.000014                         TESS           0.3      1.3
    .
    .
    . 
    2452324.2001         1.0000074             0.000022                         K2
    2452324.2021         1.0000056             0.000026                         K2
    2452324.2041         1.0000024             0.000027                         K2
    .
    .
    .

In this example, thus, we have defined that a linear model will be used to model the flux measurements of the TESS data only, but we are not imposing any linear modelling on the K2 data. 

The **second step** is to define the priors for the coefficients that will weight those vectors (i.e., the `theta`'s in the definition above). This is done directly in the _prior file_, and follows the convention of naming each coefficient `thetaN_instrument`, where `N` is the numbering of the coefficient (`N=0` being the first column after the instrument definition in the lightcurve file, `N=1` being the second column, etc.) and `instrument` is the name of the instrument. An example _prior file_ for the above dataset would thus have to include a prior for the coefficient `theta0_TESS` and another one for the coefficient `theta1_TESS`, corresponding to the weights to be fitted to the `x0` and `x1` vectors defined in the lightcurve file above. The _prior file_ would thus look like, e.g.,

    .
    .
    .
    theta0_TESS     Uniform     -100,100
    theta1_TESS     Uniform     -100,100
    . 
    . 
    .
