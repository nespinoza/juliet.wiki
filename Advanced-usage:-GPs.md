Within `juliet`, one can not only fit the data assuming white-gaussian noise (or [linear models in the photometry](https://github.com/nespinoza/juliet/wiki/Advanced-usage:-linear-models)); as a matter of fact, one can incorporate Gaussian Processes (GPs) to model both the photometry and the radial-velocities, even sharing hyperparameters between any number of instruments and/or data-type. Below we outline how GPs can be fitted within `juliet` for both the photometry and the radial-velocities, and outline the differences in adding GPs to both datasets, as well as how to join the hyperparameters of the fitted GP.

## Using GPs in the photometry

To use GPs within `juliet` is very simple. First, one must feed to `juliet` a set of external parameters that the GP will use to regress the data onto. This is done via the `-lceparamfile` flag for the photometry, which feeds a file with the external parameters to be used for every instrument. To exemplify a typical file to be fed with the `-lceparamfile` flag, let's suppose we have photometry with LCOGT and TESS, and we want to feed three external parameters for LCOGT and only one for TESS. The file to be fed to `-lceparamfile` would have the following structure:

    1.0203101    233.130    993.1      LCOGT
    1.103101     233.110    994.1      LCOGT
    1.203101     233.150    995.1      LCOGT
    1.303101     233.170    996.1      LCOGT
    .
    .  
    .
    24523214.0131    TESS
    24523214.0142    TESS
    24523214.0151    TESS
    .
    .
    .

As can be seen, files fed via the `-lceparamfile` flag can have different number of columns; this is on purpose as different GPs might use different number of external variables. **One very important detail** is that for a 
given instrument, the row order in the file fed to the `-lceparamfile` has to match the row order for the data of that instrument in the file containing the photometry fed via the `-lcfile` flag.  

## Using GPs in the radial-velocities

To fit GPs to the radial-velocities, one has to feed a very similar file to the one fed to the photometry, but this time using the `-rveparamfile` flag. One important difference, however, is that this file _does not contain the different instruments used in the radial-velocity fit_. This is because here GPs are fitted to the whole RV dataset, considering all the instruments. As such, a typical file fed via the `-rveparamfile` flag would look like:

    24523214.0131
    24523214.0142
    24523214.0151    
    .
    .

In other words, it has to be a one-column file. **One important detail** is that each row of this file has to exactly match each row of the radial-velocity measurements file fed via the `-rvfile` flag.

## Usage & GP Kernels within `juliet`

Within `juliet`, we have implemented several kernels. Below, we list every kernel implemented so far within `juliet`, along with the descriptions of the hyperparameters that can be fitted within our algorithm. Priors for these hyperparameters have to be defined in the _priors file_; once these are defined and external parameters are fed, `juliet` will automatically recognize the kernel the user wants to use.

To use those GP kernels for a given photometric instrument, the user indicates the instrument(s) a given hyperparameter pertains to by adding an underscore and the name of the instrument at the end of the hyperparameter definition in the _priors file_. For example, if the hyperparameter `GP_sigma` wants to be defined for instrument TESS, the parameter needs to be called `GP_sigma_TESS`. A given hyperparameter might be shared by different instruments by repeating this process --- i.e., if t`GP_sigma` wants to be shared with TESS and K2, one can do `GP_sigma_TESS_K2`. Finally, to use a given hyperparameter for the radial-velocities, one must add underscore `rv` to the parameter name. That is, if `GP_sigma` wants to be considered for the radial-velocity dataset, one must do `GP_sigma_rv`. This can be linked, again, with the photometric instruments. For example, if the hyperparameter `Prot` wants to be shared between TESS, K2 and the radial-velocity dataset, one would input the prior for the parameter `Prot_K2_TESS_rv` in the _prior file_.

We now list the kernels implemented so far within `juliet`. More kernels can be implemented upon request and/or via git push to the `juliet` repository.

* **Multi-dimensional squared-exponential kernel**

| Hyperparameters | Description |
| ------------- |-------------  |
| `GP_sigma`    | Amplitude of the GP (in ppm for the photometry, units of measurements for RVs)|
| `GP_alpha0`      | Inverse (squared) length-scale/normalized amplitude of the first external parameter |
| `GP_alpha1`      | Inverse (squared) length-scale/normalized amplitude of the second external parameter|
| ...      | ... |
| `GP_alphan`      | Inverse (squared) length-scale/normalized amplitude of the n+1 external parameter |

* **Exp-sine-squared kernel**

| Hyperparameters | Description |
| ------------- |-------------  |
| `GP_sigma`    | Amplitude of the GP (in ppm for the photometry, units of measurements for RVs)|
| `GP_alpha`    | Inverse (squared) length-scale of the external parameter |
| `GP_Gamma`    | Amplitude of the sine-part of the kernel|
| `GP_Prot`     | Period of the quasi-periodic kernel|

* **Exp-sine-squared kernel**

| Hyperparameters | Description |
| ------------- |-------------  |
| `GP_sigma`    | Amplitude of the GP (in ppm for the photometry, units of measurements for RVs)|
| `GP_alpha`    | Inverse (squared) length-scale of the external parameter |
| `GP_Gamma`    | Amplitude of the sine-part of the kernel|
| `GP_Prot`     | Period of the quasi-periodic GP|

* **`celerite` quasi-periodic kernel**

| Hyperparameters | Description |
| ------------- |-------------  |
| `GP_B`    | Amplitude of the GP (in ppm for the photometry, units of measurements for RVs)|
| `GP_C`    | Additive factor impacting on the amplitude of the GP|
| `GP_L`    | Length-scale of exponential part of the GP |
| `GP_Prot`     | Period of the quasi-periodic GP|

* **`celerite` Simple Harmonic Oscillator (SHO) kernel**

| Hyperparameters | Description |
| -------------  | -------------  |
| `GP_C0`     | Amplitude of the GP (in ppm for the photometry, units of measurements for RVs)|
| `GP_Prot`   | Rotation period of the star |
| `GP_Plife`  | Lifetime of heterogeneities in the star |

* **`celerite` (approximate) Matern kernel**

| Hyperparameters | Description |
| -------------  | -------------  |
| `GP_sigma`     | Amplitude of the GP (in ppm for the photometry, units of measurements for RVs)|
| `GP_rho` | Time/length-scale of the GP|

* **`celerite` exponential kernel**

| Hyperparameters | Description |
| -------------  | -------------  |
| `GP_sigma`     | Amplitude of the GP (in ppm for the photometry, units of measurements for RVs)|
| `GP_timescale` | Time/length-scale of the GP|

* **`celerite` (approximate) Matern multiplied by exponential kernel**

| Hyperparameters | Description |
| -------------  | -------------  |
| `GP_sigma`     | Amplitude of the GP (in ppm for the photometry, units of measurements for RVs)|
| `GP_rho` | Time/length-scale of the Matern part of the GP|
| `GP_timescale` | Time/length-scale of the exponential part of the GP|