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
3. A **dataset** which, as we will see in the tutorials, can be composed of relative fluxes, radial-velocity measurements, external parameters and all of the above. 

Given these, a `juliet` run will write, after convergence, different publication-quality plots showing the fits to the data, along with the posterior quantiles of the fitted parameters and a `pickle` file that contains not only the posterior samples, but also an estimate of the bayesian evidence, `lnZ`, and the associated error, `lnZerr`, of the current model. We outline in the tutorials what this output pickle file looks like and what can you do with it. Below we give a comprehensive definition of each of those user-inputs.

### 1. Flags within `juliet`
A typical `juliet` run can be started by running:
`python juliet.py --flag1 -flag2 value ...`. An up-to-date list of flags can be found [here](https://github.com/nespinoza/juliet/blob/master/FLAGS.md). For practical uses, read the examples within this tutorial.

### 2. Prior file
Priors for the parameters to be fitted are fed to `juliet` via a so-called "prior file", which has a 
structure similar to this:

      # Parameter    Prior type      Prior hyperparameters
      P_p1           Normal          3.0,0.1
      t0_p1          Normal          2450000,2460000
      r1_p1          Uniform         0,1
      r2_p1          Uniform         0,1
      . 
      .
      .

This prior file is fundamental within `juliet` because it defines several instances, such as the number of exoplanets being fitted, what type of Gaussian Process one is going to fit to the data, for which 
instruments, which parameters are to be jointly constrained, etc. There are two types of parameters within 
`juliet` that have to be specified within a given _prior file_: (1) **planetary parameters**, which are priors for parameters that define physical properties of a given planetary system and (2) **instrument parameters**, which define priors for properties of a given instrument. Both can be combined. 

#### 2.1 Planetary parameters
**The (basic) planetary parameters** can be:

    # Name     Description
    P_p1       The planetary period of the planet under study (days).
    t0_p1      The time-of-transit center of the planet under study (days).
    p_p1       Planet-to-star radius ratio (Rp/Rs).
    b_p1       Impact parameter of the orbit.
    a_p1       Scaled semi-major axis of the orbit (a/R*).
    ecc_p1     Eccentricity of the orbit.
    omega_p1   Argument of periastron passage of the orbit (in degrees).
    K_p1       Semi-major amplitude of the orbit of the planet (same units as radial-velocity data).
    
Here, the `_p1` part of the parameter names in the _prior file_ define the planet to which these properties pertain. In this way, several planetary systems can be fitted simultaneously by defining the same parameters for different planets, e.g., `P_p2`, `P_p3`, etc. Importantly, in the structure of the _prior file_, the planets have 
to be numbered with increased periods. That means that within `juliet`, `P_p1 < P_p2 < P_p3 ... < P_pn`. When fitting for transit data, **all of the above but `K` have to be defined** for each planet. When fitting radial-velocities, **only `P, t0, ecc, omega` and `K` have to be defined**. When fitting both, **all of these have to be defined**. 

Although these are the basic planetary priors used within `juliet`, the code allows to perform two more advanced and efficient parametrizations. The first is the one proposed by [Espinoza (2018)](http://iopscience.iop.org/article/10.3847/2515-5172/aaef38/meta), in which instead of fitting for `p` and `b`, one fits for the parameters `r1` and `r2` which, if sampled with uniform priors between 0 and 1, are able to allow only physically plausible values for `p` and `b` (i.e., `p < 1 + b`). This parametrization needs one to define the smallest planet-to-star radius ratio to be considered, `pl` and the maximum planet-to-star radius ratio to be considered, `pu`. For a coarse search, one could set `pl` to zero and `pu` to 1. To use this parametrization within `juliet`, one has to (1) define the priors for `r1` and `r2` in the _priors file_ and (2) use the flags `--efficient_bp`, and define the values of `pl` and `pu` via the flags `-pl` and `-pl`. In this way, if a `juliet` run wants to be made using this parametrization, setting `pl` to 0 and `pu` to one, one would do `python juliet.py --efficient_bp -pl 0 -pu 1`. 

The second parametrization allowed by `juliet` is to define a prior for the stellar density, `rho` instead of the scaled semi-major axis of the planets, `a`. This is useful because setting this for a system, using Kepler's third law one can recover `a` for each planet using only the period, `P`, which is a mandatory parameter for any `juliet` run. In this way, instead of fitting for `a` for different planetary systems, a single value of `rho` can be defined for the system.

#### 2.2 Instrument parameters
**The instrument parameters** for a photometric instrument called `PI` (e.g. `PI` can be `TESS`, `K2`, `LCOGT`, etc.) and a radial-velocity instrument called `RVI` (e.g., `RVI` can be `HARPS`, `FEROS`, `CORALIE`, etc.) are:

    # Name             Description
    mdilution_PI       The dilution factor for photometric instrument PI.
    mflux_PI           The offset relative flux for photometric instrument PI.
    sigma_w_PI         The jitter (in parts-per-million) added in quadrature to photometric instrument PI.
    q1_PI              Limb-darkening parametrization for photometric instrument PI.
    q2_PI              Limb-darkening parametrization for photometric instrument PI.
    mu_RVI             Systemic radial-velocity for radial-velocity instrument RVI (same units as data).
    sigma_w_rv_RVI     Jitter added in quadrature to radial-velocity instrument RVI (same units as data).

Here, `q1` and `q2` are the limb-darkening parametrizations of [Kipping (2013)](https://ui.adsabs.harvard.edu/#abs/arXiv:1308.0009) for two-parameter laws. If the linear law is to be used, the user has to only define `q1` which will be interpreted directly as the limb-darkening coefficient of the linear law. For `juliet` analyses only using photometry, `mdilution, mflux, sigma_w, q1` and `q2` have to defined. For analyses only using radial-velocity measurements, `mu` and `sigma_w_rv` have to be defined. All must be defined in the case of joint fits. 

