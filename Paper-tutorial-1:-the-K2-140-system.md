Here we present the files and data used to perform the analyses in the paper for the K2-140 system. The data can be found on the `juliet` [Github Repository under the `tutorial1` folder](https://github.com/nespinoza/juliet/tree/master/tutorial1).

## Photometry-only analysis
To perform the photometry-only analysis presented in the paper, we used the following prior file for this system:

    # Physical parameters of the transiting system:
    P_p1                  Normal            6.5693,0.0100
    t0_p1                 Normal            2457588.28380,0.0100
    a_p1                  Uniform           1.0,30.0
    r1_p1                 Uniform           0.0,1.0
    r2_p1                 Uniform           0.0,1.0
    ecc_p1                FIXED             0.0 
    omega_p1              FIXED             90.0
    # Photometric priors for K2 photometry:
    q1_K2                 Uniform           0.0,1.0
    q2_K2                 Uniform           0.0,1.0
    mdilution_K2          FIXED             1.0 
    sigma_w_K2            Jeffreys          1.,500
    mflux_K2              Normal            0.0,0.1
    # Photometric priors for LCOGT photometry:
    q1_LCOGT              Uniform           0.0,1.0
    mdilution_LCOGT       FIXED             1.0 
    sigma_w_LCOGT         Jeffreys          1.,5000
    mflux_LCOGT           Normal            0.0,0.1

The `juliet` call we made was:

    python juliet.py -lcfile tutorial1/data/K2-140_lc.dat -ldlaw K2-quadratic,LCOGT-linear -lctimedef K2-TDB,LCOGT-UTC -instrument_supersamp K2 -n_supersamp 20 -exptime_supersamp 0.020434 --efficient_bp -pl 0. -pu 1. -priorfile tutorial1/priors/K2-140_photonly.dat -ofolder K2-140_circular_phot -nlive 500

Here, the `-lctimedef` defines what the time-stamps are for the instruments. The `-instrument_supersamp` flag defines to which instruments we wish to perform super-sampling, whereas the `-n_supersamp` define the number of super-sampled points and `-exptime_supersamp` the exposure time of the observations.