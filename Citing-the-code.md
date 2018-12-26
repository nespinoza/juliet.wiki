## Citing `juliet`
If using `juliet` for your research, **please cite our paper**:

```
@ARTICLE{juliet,
       author = {{Espinoza}, N{\'e}stor and {Kossakowski}, Diana and {Brahm}, Rafael},
        title = "{Juliet: a versatile modelling tool for transiting and non-transiting exoplanetary systems}",
      journal = {arXiv e-prints},
     keywords = {Astrophysics - Earth and Planetary Astrophysics},
         year = 2018,
        month = Dec,
          eid = {arXiv:1812.08549},
        pages = {arXiv:1812.08549},
archivePrefix = {arXiv},
       eprint = {1812.08549},
 primaryClass = {astro-ph.EP},
       adsurl = {https://ui.adsabs.harvard.edu/\#abs/2018arXiv181208549E},
      adsnote = {Provided by the SAO/NASA Astrophysics Data System}
}

```

## Citing codes used by `juliet`
In addition, and depending on the kind of fits performed on the data, please also cite the corresponding software used by `juliet` to perform the fits:

* **If transit fits were performed**, cite `batman`:
```
@ARTICLE{batman,
       author = {{Kreidberg}, Laura},
        title = "{batman: BAsic Transit Model cAlculatioN in Python}",
      journal = {Publications of the Astronomical Society of the Pacific},
     keywords = {Astrophysics - Earth and Planetary Astrophysics},
         year = 2015,
        month = Nov,
       volume = {127},
        pages = {1161},
          doi = {10.1086/683602},
archivePrefix = {arXiv},
       eprint = {1507.08285},
 primaryClass = {astro-ph.EP},
       adsurl = {https://ui.adsabs.harvard.edu/\#abs/2015PASP..127.1161K},
      adsnote = {Provided by the SAO/NASA Astrophysics Data System}
}
```
* **If radial-velocity fits were performed**, cite `radvel`:
```
@ARTICLE{radvel,
   author = {{Fulton}, B.~J. and {Petigura}, E.~A. and {Blunt}, S. and {Sinukoff}, E.
	},
    title = "{RadVel: The Radial Velocity Modeling Toolkit}",
  journal = {\pasp},
archivePrefix = "arXiv",
   eprint = {1801.01947},
 primaryClass = "astro-ph.IM",
     year = 2018,
    month = apr,
   volume = 130,
   number = 4,
    pages = {044504},
      doi = {10.1088/1538-3873/aaaaa8},
   adsurl = {http://adsabs.harvard.edu/abs/2018PASP..130d4504F},
  adsnote = {Provided by the SAO/NASA Astrophysics Data System}
}
```
* **If GPs were used, cite either `george` and/or `celerite` depending on the used kernel(s)**:
```
@article{george,
    author = {{Ambikasaran}, S. and {Foreman-Mackey}, D. and
              {Greengard}, L. and {Hogg}, D.~W. and {O'Neil}, M.},
     title = "{Fast Direct Methods for Gaussian Processes}",
      year = 2014,
     month = mar,
       url = http://arxiv.org/abs/1403.6015
}

@article{celerite,
    author = {{Foreman-Mackey}, D. and {Agol}, E. and {Angus}, R. and
              {Ambikasaran}, S.},
     title = {Fast and scalable Gaussian process modeling
              with applications to astronomical time series},
      year = {2017},
   journal = {AJ},
    volume = {154},
     pages = {220},
       doi = {10.3847/1538-3881/aa9332},
       url = {https://arxiv.org/abs/1703.09710}
}
```
* **If MultiNest was used to perform the sampling, cite `MultiNest` and `PyMultiNest`**:
```
@ARTICLE{MultiNest,
   author = {{Feroz}, F. and {Hobson}, M.~P. and {Bridges}, M.},
    title = "{MULTINEST: an efficient and robust Bayesian inference tool for cosmology and particle physics}",
  journal = {\mnras},
archivePrefix = "arXiv",
   eprint = {0809.3437},
 keywords = {methods: data analysis , methods: statistical},
     year = 2009,
    month = oct,
   volume = 398,
    pages = {1601-1614},
      doi = {10.1111/j.1365-2966.2009.14548.x},
   adsurl = {http://adsabs.harvard.edu/abs/2009MNRAS.398.1601F},
  adsnote = {Provided by the SAO/NASA Astrophysics Data System}
}

@ARTICLE{PyMultiNest,
   author = {{Buchner}, J. and {Georgakakis}, A. and {Nandra}, K. and {Hsu}, L. and 
	{Rangel}, C. and {Brightman}, M. and {Merloni}, A. and {Salvato}, M. and 
	{Donley}, J. and {Kocevski}, D.},
    title = "{X-ray spectral modelling of the AGN obscuring region in the CDFS: Bayesian model selection and catalogue}",
  journal = {\aap},
archivePrefix = "arXiv",
   eprint = {1402.0004},
 primaryClass = "astro-ph.HE",
 keywords = {accretion, accretion disks, methods: data analysis, methods: statistical, galaxies: nuclei, X-rays: galaxies, galaxies: high-redshift},
     year = 2014,
    month = apr,
   volume = 564,
      eid = {A125},
    pages = {A125},
      doi = {10.1051/0004-6361/201322971},
   adsurl = {http://adsabs.harvard.edu/abs/2014A%26A...564A.125B},
  adsnote = {Provided by the SAO/NASA Astrophysics Data System}
}
```

* Finally, **If `dynesty` was used to perform the sampling**, cite `Speagle (in prep.)`