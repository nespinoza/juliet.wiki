Here we present the scripts to perform [the K2-32 system analysis presented in the paper](https://arxiv.org/abs/1812.08549). The data can be found on the `juliet` [Github Repository under the `tutorial2` folder](https://github.com/nespinoza/juliet/tree/master/tutorial2).

## Full joint-analysis of the K2-32 multi-planet system

For the full analysis, we used the following prior file:

    rho                   Normal            2094,82
    # Physical parameters for K2-32b:
    P_p1                  Normal            8.992,0.001
    t0_p1                 Normal            2456909.92,0.01
    r1_p1                 Uniform           0.0,1.0
    r2_p1                 Uniform           0.0,1.0
    ecc_p1                FIXED             0.0
    omega_p1              FIXED             90.0
    K_p1                  Uniform           0.,100.
    # Physical parameters for K2-32c:
    P_p2                  Normal            20.66,0.01
    t0_p2                 Normal            2456961.41,0.01
    r1_p2                 Uniform           0.0,1.0
    r2_p2                 Uniform           0.0,1.0
    ecc_p2                FIXED             0.0
    omega_p2              FIXED             90.0
    K_p2                  Uniform           0.,100.
    # Physical parameters for K2-32d:
    P_p3                  Normal            31.71,0.01
    t0_p3                 Normal            2456903.79,0.01
    r1_p3                 Uniform           0.0,1.0
    r2_p3                 Uniform           0.0,1.0
    ecc_p3                FIXED             0.0
    omega_p3              FIXED             90.0
    K_p3                  Uniform           0.,100.
    # Photometric priors for K2 photometry (including GP):
    q1_K2                 Uniform           0.0,1.0
    q2_K2                 Uniform           0.0,1.0
    mdilution_K2          FIXED             1.0
    sigma_w_K2            Jeffreys          1.,1000
    mflux_K2              Normal            0.0,0.1
    GP_sigma_K2           Jeffreys          0.1,1e4
    GP_timescale_K2       Jeffreys          0.02,1e5
    GP_rho_K2             Jeffreys          0.02,1e5
    # RV priors:
    mu_HIRES              Normal            0.,10.
    sigma_w_rv_HIRES      Jeffreys          0.01,10.
    mu_HARPS              Normal            0.,10.
    sigma_w_rv_HARPS      Jeffreys          0.01,10.
    mu_PFS                Normal            0.,10.
    sigma_w_rv_PFS        Jeffreys          0.01,10.

The `juliet` run was:

    python juliet.py -lcfile tutorial2/data/K2-32_lc.dat -lceparamfile tutorial2/data/K2-32_lceparams.dat -rvfile tutorial2/data/K2-32_rvs.dat -ldlaw K2-quadratic -lctimedef K2-TDB -instrument_supersamp K2 -n_supersamp 20 -exptime_supersamp 0.020434 --efficient_bp -pl 0. -pu 1.0 -priorfile tutorial2/priors/K2-32_priors.dat -ofolder K2-32_fullcircular -nlive 500 --use_dynesty --dynamic -dynesty_bound single -dynesty_nthreads 10

As with the K2-140 system, we define the supersampling of the K2 photometry. However, in this case we used `dynesty` --- in particular, we used the dynamic nested sampling and the `single` bound method (for details in this latter point, check out Dynesty's [Read The Docs](https://dynesty.readthedocs.io/) webpage).