Within `juliet`, one can not only fit the data assuming white-gaussian noise; as a matter of fact, one can incorporate Gaussian Processes (GPs) to model both the photometry and the radial-velocities, even sharing hyperparameters between any number of instruments and/or data-type. Below we outline how GPs can be fitted within `juliet` for both the photometry and the radial-velocities, and outline the differences in adding GPs to both datasets, as well as how to join the hyperparameters of the fitted GP.

## Using GPs in the photometry

To use GPs within `juliet` is very simple. First, one must feed to `juliet` a set of external parameters that the GP will use to regress the data onto. This is done via the `-lceparamfile` flag for the photometry, which feeds a file with the external parameters to be used for every instrument. To exemplify a typical file to be fed with the `-lceparamfile` flag, let's suppose we have photometry with LCOGT and TESS, and we want to feed the three external parameters for LCOGT and only one for TESS. The file to be fed to `-lceparamfile` would have the following structure:

    1.0203101    233.130    993.1      LCOGT
    1.103101     233.110    994.1      LCOGT
    1.203101     233.150    995.1      LCOGT
    1.303101     233.170    996.1      LCOGT
    .
    .  
    .
    24523214.0131 .  TESS
    24523214.0142    TESS
    24523214.0151    TESS
    .
    .
    .

As can be seen, files feed via the `-lceparamfile` flag can have different number of columns; this is on purpose as different GPs might use different number of external variables. **One very important detail** is that for a 
given instrument, the row order in the file fed to the `-lceparamfile` has to match the row order for the data of that instrument in the file containing the photometry fed via the `-lcfile` flag.  
