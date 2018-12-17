By default, `juliet` assumes all times are in the same Julian Date units (e.g., BJD, MJD, JD, MJD, etc.) --- however, it assumes input photometry is always in `TDB` whereas input radial-velocities are always in `UTC`. Although this is troublesome, this has been made like this as it is customary (at least in the experience of the authors) that RVs are computed in `UTC`, whereas photometry, especially space-based, is computed in `TDB`. However, this can be easily modified inside `juliet` via the flags `-lctimedef` and `-rvtimedef`. 

The concept is simple: when performing a `juliet` run, one feeds these flags the name of the instrument, a dash, 
and the input time definition. Different instruments can be separated by commas. For example, if photometric data is obtained in BJD TDB by TESS, whereas LCOGT gives BJD UTC, one would perform a `juliet` run by doing:

```
python juliet.py -lctimedef TESS-TDB,LCOGT-UTC ...
```

This same logic applies to the `-rvtimedef` flag for radial-velocity instruments. Internally, `juliet` works in `UTC` and thus all outputs are in `UTC`.