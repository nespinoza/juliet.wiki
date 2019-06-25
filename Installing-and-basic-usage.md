# Prerequisites

`juliet` is at essence a (python) wrapper and, as such, needs you to install several libraries before using it. The non-standard libraries that need to be installed in order for `juliet` to work properly are:

* `batman` for transit modelling (https://github.com/lkreidberg/batman).
* `radvel` for radial-velocity modelling (http://radvel.readthedocs.io/en/latest/).
* `george` for some Gaussian Process (GP) kernels used within `juliet` (https://github.com/dfm/george).
* `celerite` for some other GP kernels used within `juliet` (https://github.com/dfm/celerite).
* `pymultinest` for (Importance) Nested Sampling (https://github.com/JohannesBuchner/PyMultiNest).
* `dynesty` for Nested and Dynamic Nested Sampling (https://github.com/joshspeagle/dynesty).
* `astropy` for time-conversions (http://www.astropy.org).

# Basic usage and structure of `juliet`

`juliet` has been written in order to be as _pain-free_ to use as possible, yet, be versatile enough for you, the user, to try different settings depending on your taste and problem at hand. Because of this, `juliet` performs posterior sampling on a given dataset given three user-inputs: 

1. A **set of flags** which define different optional arguments to be fed to `juliet` in order to adapt the code to the problem at hand and feed the data 
2. A so-called **prior file**, which the user has to create in order to feed the priors of the parameters to be sampled to `juliet`.
3. A **dataset** which, as will be seen below and as we will also see in the tutorials, can be composed of relative fluxes, radial-velocity measurements, external parameters and all of the above. 

### `juliet` outputs
Given the above inputs, a `juliet` run will write, after convergence, different publication-quality plots showing the fits to the data, along with the posterior quantiles of the fitted parameters on a file called `posteriors.dat` and a `pickle` file (extension `.pkl`) that contains a dictionary with not only the posterior samples, but also an estimate of the bayesian evidence, `lnZ`, and the associated error, `lnZerr`, of the current model. To explore 
this pickle file is easy --- simply do:
```
import pickle
posteriors = pickle.load(open('posteriors.pkl','rb'))
```
and the `posteriors` variable will have all the information on the posterior samples. `posteriors['lnZ']` gives 
the natural log of the evidence, whereas `posteriors['lnZerr']` gives the error on this estimate. `posteriors['posterior_samples']` has a dictionary with the posterior samples from all the fitted parameters. The name of the posterior pickle might vary --- for MultiNest runs it is `posteriors.pkl`. For `dynesty` runs, it will be either `_dynesty_DNS_posteriors.pkl` for Dynamic Nested Sampling runs and `_dynesty_NS_posteriors.pkl` for Nested Sampling runs.

### 1. Flags within `juliet`

A typical `juliet` run can be started by running: `python juliet.py --flag1 -flag2 value ...`. An up-to-date list of flags can be found [here](https://github.com/nespinoza/juliet/blob/master/FLAGS.md). For its most basic usage, the main flags to be fed to `juliet` are the ones that define the location of the **lightcurve file** (see Section 3 below), the location of the **radial-velocity file** (see Section 3 below) and the location of the **prior file** (see Section 2 below). The table below presents these flags along with descriptions of the files they feed to `juliet`, and usage examples.

| Flag          | Feeds location of       | Example usage |
| ------------- |-------------| -----|
| `-lcfile`      | File containing the photometry (lightcurve) | `python juliet.py -lcfile /yourpath/lcdata.dat` |
| `-rvfile`      | File containing the radial-velocity measurements | `python juliet.py -rvfile /yourpath/rvdata.dat` |
| `-priorfile`   | File defining the priors for the parameters to be fitted | `python juliet.py -priorfile /yourpath/priorfile.dat` |

Of course, when running `juliet` one can combine flags. For example, for a fit that includes photometry and radial-velocities, using the example above one would do: 
```
python juliet.py -lcfile /your/path/to/lighcurve/lcdata.dat -rvfile /your/path/to/rvs/rvdata.dat -priorfile /your/path/to/priors/priorfile.dat
```
For practical uses, read the examples within this tutorial.

### 2. Prior file
At the core of `juliet` is the _prior file_: a file the user has to create to feed the priors of the parameters to be fitted by `juliet`. A typical structure of a _prior file_ looks like this:

      # Parameter    Prior type      Prior hyperparameters
      P_p1           Normal          3.0,0.1
      t0_p1          Normal          2450000,2460000
      r1_p1          Uniform         0,1
      r2_p1          Uniform         0,1
      a              FIXED           10
      . 
      .
      .

This prior file is fundamental within `juliet` because it defines several instances, such as the number of exoplanets being fitted, what type of Gaussian Process one is going to fit to the data, for which 
instruments, which parameters are to be jointly constrained, etc. There are two types of parameters within 
`juliet` that have to be specified within a given _prior file_: (1) **planetary parameters**, which are priors for parameters that define physical properties of a given planetary system and (2) **instrument parameters**, which define priors for properties of a given instrument. Both can be combined. 

#### 2.1 Planetary parameters
The planetary parameters are the ones that define the physical properties of the system under study. The table below presents all the (basic) possible parameters that can be fed to `juliet`.

| Parameter name | Description |
| ------------- |------------- | 
| `P_p1` | The planetary period of the planet under study (days). |
| `t0_p1`     | The time-of-transit center of the planet under study (days). |
|     `p_p1`      | Planet-to-star radius ratio (Rp/Rs).|
|     `b_p1`      | Impact parameter of the orbit.|
|     `a_p1`      | Scaled semi-major axis of the orbit (a/R*).|
|     `ecc_p1`    | Eccentricity of the orbit.|
|     `omega_p1`  | Argument of periastron passage of the orbit (in degrees).|
|     `K_p1`      | Semi-major amplitude of the orbit of the planet (same units as radial-velocity data).|
    
Here, the `_p1` part of the parameter names in the _prior file_ define the planet to which these properties pertain. In this way, several planetary systems can be fitted simultaneously by defining the same parameters for different planets, e.g., `P_p2`, `P_p3`, etc. Importantly, in the structure of the _prior file_, the planets have 
to be numbered with increased periods. That means that within `juliet`, `P_p1 < P_p2 < P_p3 ... < P_pn`. When fitting for transit data, **all of the above but `K` have to be defined** for each planet. When fitting radial-velocities, **only `P, t0, ecc, omega` and `K` have to be defined**. When fitting both, **all of these have to be defined**. 

Although these are the basic planetary priors used within `juliet`, the code allows to perform three more advanced and efficient parametrizations:
* **The first is the one proposed by [Espinoza (2018)](http://iopscience.iop.org/article/10.3847/2515-5172/aaef38/meta)**, in which instead of fitting for `p` and `b`, one fits for the parameters `r1` and `r2` which, if sampled with uniform priors between 0 and 1, are able to allow only physically plausible values for `p` and `b` (i.e., `b < 1 + p`). This parametrization needs one to define the smallest planet-to-star radius ratio to be considered, `pl` and the maximum planet-to-star radius ratio to be considered, `pu`. For a coarse search, one could set `pl` to zero and `pu` to 1. To use this parametrization within `juliet`, one has to (1) define the priors for `r1` and `r2` in the _priors file_ and (2) define the values of `pl` and `pu` via the flags `-pl` and `-pu` (if not defined, they are assumed to be `0` and `1`, respectively). In this way, if a `juliet` run wants to be made using this parametrization, setting `pl` to 0 and `pu` to one, one would do `python juliet.py -pl 0 -pu 1`. 

* **The second parametrization** allowed by `juliet` is to define a prior for the stellar density, `rho` (in kg/m^3) instead of the scaled semi-major axis of the planets, `a`. This is useful because setting this for a system, using Kepler's third law one can recover `a` for each planet using only the period, `P`, which is a mandatory parameter for any `juliet` run. In this way, instead of fitting for `a` for different planetary systems, a single value of `rho` can be defined for the system.

* **The third parametrization** has to do with the eccentricity and the argument of periastron. `juliet` allows either to (1) fit for them directly (via the `ecc` and `omega` parameters), (2) to fit for the parameters `esinomega` = `ecc*sin(omega*180/pi)` and `ecosomega` = `ecc*cos(omega*180/pi)` or (3) to fit for the parameters `sesinomega` = `sqrt(ecc)*sin(omega*180/pi)` and `secosomega` = `sqrt(ecc)*cos(omega*180/pi)`. The latter two are typically defined between -1 and 1, and within `juliet` it is always ensured that the eccentricity is smaller than 1.

#### 2.2 Instrument parameters
**The instrument parameters** define instrument-specific parameters to be fitted within `juliet`. For a photometric instrument called `PI` (e.g. `PI` can be `TESS`, `K2`, `LCOGT`, etc. --- **any instrument name is permitted by `juliet` as long as it does not contain underscores**) and a radial-velocity instrument called `RVI` (e.g., `RVI` can be `HARPS`, `FEROS`, `CORALIE`, etc.), the table below presents all the possible instruments that can be fitted with `juliet`.

| Parameter name | Description |
| ------------- |------------- | 
|    `mdilution_PI` |       The dilution factor for photometric instrument `PI`. |
|    `mflux_PI` |           The offset relative flux for photometric instrument `PI`.|
|    `sigma_w_PI` |         The jitter (in parts-per-million) added in quadrature to photometric instrument `PI`.|
|    `q1_PI` |              Limb-darkening parametrization for photometric instrument `PI`.|
|    `q2_PI` |              Limb-darkening parametrization for photometric instrument `PI`.|
|    `mu_RVI` |             Systemic radial-velocity for radial-velocity instrument `RVI` (same units as data).|
|    `sigma_w_rv_RVI` |     Jitter added in quadrature to radial-velocity instrument `RVI` (same units as data).|

Here, `q1` and `q2` are the limb-darkening parametrizations of [Kipping (2013)](https://ui.adsabs.harvard.edu/#abs/arXiv:1308.0009) for two-parameter limb-darkening laws for all laws except for the logarithmic, where they correspond to the transformations in [Espinoza & Jordan (2016)](http://adsabs.harvard.edu/abs/2016MNRAS.457.3573E). If the linear law is to be used, the user has to only define `q1` which will be interpreted directly as the limb-darkening coefficient of the linear law. For `juliet` analyses only using photometry, `mdilution, mflux, sigma_w, q1` and `q2` have to defined. For analyses only using radial-velocity measurements, `mu` and `sigma_w_rv` have to be defined. All must be defined in the case of joint fits. 

By default, the limb-darkening law assumed in the fits for all instruments is the quadratic law. However, one can define different limb-darkening laws for different instruments using the `-ldlaw` flag, giving to this flag the instrument-dash the law for all instruments separated by commas. For example, if one wants to use the quadratic law for TESS photometry, logarithmic for K2 photometry and linear for LCOGT photometry, one would do `-ldlaw TESS-quadratic,K2-logarithmic,LCOGT-linear`. Limb-darkening coefficients can also be linked between instruments. Suppose you wish to have common limb-darkening coefficients between instruments `PI1` and `PI2`; then one would define the limb-darkening parametrization in the prior file (see below) as, e.g., `q1_PI1_PI2`. The code would automatically recognize they will have a common limb-darkening coefficient.

#### 2.3 Prior distributions
As already mentioned in the introduction of this section, for a `juliet` run to be started, a _prior file_ needs to be written by the user. This file not only includes the parameters to be fitted but also their prior distributions, along with their hyperparameters. Currently, `juliet` supports the following prior distributions to be defined for the parameters:

| Distribution  | Description |
| ------------- |------------- | 
| `Uniform`     | A uniform distribution defined between a lower and upper limit.|
| `Normal`     |                 A normal distribution defined by its mean and standard-deviation.
| `TruncatedNormal`     |           A normal distribution defined by its mean and standard-deviation, along with a lower and upper limit defining its support.
| `Jeffreys`     |                  A log-uniform distribution defined between a lower and upper limit.
| `Beta`     |                      A beta distribution having support between 0 and 1, defined by its alpha and beta shape parameters.

Further distributions can be made available for `juliet` upon request, as they are extremely easy to implement. If a parameter wants to be fixed to a known value, then the prior distribution can be set to `FIXED` in a _prior file_.

#### 2.4 Writing a prior file
As explained above, a _prior file_ is at the core of `juliet` and defines the parameters to be fitted, along with the planetary systems present in a given model. The _prior file_ must be a plain text file with the following structure, in which we have assumed a toy model in which transits are observed for planet `p1` in TESS and K2, whereas radial-velocities for both, planet `p1` and `p2`, are observed with HARPS radial-velocity follow-up:

    # Parameter           Prior             Hyperparameters of the prior
    #
    # First, for planet 1 including transits and RVs:
    P_p1                  Normal            6.0,1.0
    t0_p1                 FIXED             2450000.
    a_p1                  Jeffreys          0.1,100
    b_p1                  FIXED             0.0 
    p_p1                  TruncatedNormal   0.1,0.05,0.0,1.0
    sesinomega_p1         Uniform           -1,1
    secosomega_p1         Uniform           -1,1
    K_p1                  Uniform           0.0,100.
    # Planet 2, which we assume does not transit:
    P_p2                  Normal            10,0.1
    t0_p2                 Normal            2459999.,1.0
    ecc_p2                FIXED             0.0
    omega_p2              FIXED             90.0
    K_p2                  Uniform           0.0,100.
    # Priors for photometric instrumental variables for TESS photometry:
    q1_TESS               Uniform           0,1
    q2_TESS               Uniform           0,1
    sigma_w_TESS          FIXED             0.0
    # Priors for photometric instrumental variables for K2 photometry:
    q1_K2                 Uniform           0,1
    q2_K2                 Uniform           0,1
    sigma_w_K2            Jeffreys          0.01,1000
    # Priors for RV instrument HARPS:
    mu_HARPS              Normal            0.0,100.
    sigma_w_rv_HARPS      Jeffreys          0.01,100.       
 
As can be seen, the _prior file_ contains in its first column the definition of the planetary and instrumental parameters for each planet/instrument in the system. The second column contains the prior assumed for a given value. Finally, the third column indicates the hyperparameters of the selected priors separated by commas: for `Uniform` and `Jeffreys` priors, these indicate the lower and upper limits. For `Normal` priors, these define the mean and standard-deviation of the prior. For a `TruncatedNormal` prior, the first two parameters define the mean and standard-deviation of the normal distribution, whereas the last two parameters define the support of the distribution. Finally, for a `Beta` distribution these define the alpha and beta shape-parameters.

### 3. Datasets

As presented in Section 1, one can feed data to `juliet` with a set of flags. However, the structure of the files containing this data has to follow a particular structure.

**The file containing the photometry** has to contain all the available photometry for a system for all the instruments. The structure of the file is as follows:

    # Time               Relative Flux         Error on Relative Flux           Instrument
    2450000.1001         1.0000053             0.000021                         TESS
    2450000.1003         1.0000023             0.000034                         TESS
    2450000.1005         1.0000064             0.000024                         TESS
    2450000.1007         1.0000052             0.000014                         TESS
    .
    .
    . 
    2452324.2001         1.0000074             0.000022                         K2
    2452324.2021         1.0000056             0.000026                         K2
    2452324.2041         1.0000024             0.000027                         K2
    .
    .
    .

For the **radial-velocity file**, the file has to contain all the available radial-velocity for a system for 
every instrument, in a very similar structure as for the file containing the photometry, with the only differences that in the second and third columns one feeds the radial-velocity and corresponding error of a given instrument, e.g., this file is of the form:

    # Time               Radial-velocity         Error on Radial-velocity           Instrument
    2450000.1001         10.5                    0.2                                HARPS
    2450000.1003         10.2                    0.4                                HARPS
    2450000.1005         10.3                    1.0                                HARPS
    2450000.1007         10.7                    0.1                                HARPS
    .
    .
    . 
    2452324.2001         11.3                    0.3                                FEROS
    2452324.2021         11.6                    0.3                                FEROS
    2452324.2041         11.5                    0.3                                FEROS
    .
    .
    .

For plotting, `juliet` always assumes the radial-velocity data is given in meters per second; this is controlled by the `-rvunits` flag, which is set by default to `ms` (i.e., `-rvunits ms`). However, if input data is given in kilometers per second, for a correct plotting of the data at the end of a `juliet` run one can change this by doing `-rvunits kms`.