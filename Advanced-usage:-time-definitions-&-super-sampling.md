## Time-stamps in transits and radial-velocities

By default, `juliet` assumes all times are in the same Julian Date units (e.g., BJD, MJD, JD, MJD, etc.) --- however, it assumes input photometry is always in `TDB` whereas input radial-velocities are always in `UTC`. Although this is troublesome, this has been made like this as it is customary (at least in the experience of the authors) that RVs are computed in `UTC`, whereas photometry, especially space-based, is computed in `TDB`. However, this can be easily modified inside `juliet` via the flags `-lctimedef` and `-rvtimedef`. 

The concept is simple: when performing a `juliet` run, one feeds these flags the name of the instrument, a dash, 
and the input time definition. Different instruments can be separated by commas. For example, if photometric data is obtained in BJD TDB by TESS, whereas LCOGT gives BJD UTC, one would perform a `juliet` run by doing:

```
python juliet.py -lctimedef TESS-TDB,LCOGT-UTC ...
```

This same logic applies to the `-rvtimedef` flag for radial-velocity instruments. Internally, `juliet` works in `UTC` and thus all outputs are in `UTC`.

## Super-sampling for transit long-cadence observations
`juliet` also support super-sampling of transit lightcurves via `batman` in case they are taken with long-cadence integrations (e.g., like Kepler and TESS 30-minute cadence observations). This is done through the `instrument_supersamp`, `n_supersamp` and `exptime_supersamp` flags, explained in the following table:

| Flag          | What does it define?  | Example usage |
| ------------- |-------------| -----|
| `-instrument_supersamp`      | Instrument(s) (separated by commas when more than one) where supersampling is needed | `python juliet.py ... -instrument_supersamp K2,TESS` |
| `-n_supersamp`      | Number of lightcurve re-samples around each datapoint (separated by commas for each instrument) | `python juliet.py ... -n_supersamp 20,30` |
| `-exptime_supersamp`   | Exposure time of the long-cadence integration (separated by commas for each instrument) | `python juliet.py ... -exptime_supersamp 0.020434,0.020434` |

According to this scheme, if we would like for example to perform a `juliet` run super-sampling the lightcurve for an instrument named `K2` with `20` super-samples of the lightcurve, and assuming an exposure time of `0.020434` days (which is Kepler's effective integration), we would do a `juliet` run with the following additional flags: 

```
python juliet.py ... -instrument_supersamp K2 -n_supersamp 20 -exptime_supersamp 0.020434
```