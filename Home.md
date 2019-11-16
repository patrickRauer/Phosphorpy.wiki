Welcome to the Phosphorpy wiki!

Phosphorpy is a python package to reduce the standard overhead in the case of working with multiple large photometric surveys. It includes downloading additional data from different surveys, masking data, computing colors and fluxes from the magnitudes of the surveys and SED fitting. In addition light curves and spectra from different sources can be accessed in an easy way, too. For a fast exploration of the data a basic graphical presentation for every kind of the provided data is also implement.


## Install
Phosphorpy can be installed via pip:
```
pip install Phosphorpy
```

## Documentation

Getting started:
* [Example study showing phosphorpy functionality](Example) 

Documentation per subpackage _(should this list show all the pages available?)_:
* [Magnitude](Magnitude)
* [Color](Color)
* [Flux](Flux)
* [Astrometry](Astrometry)
* [Other](Other)

## Dependencies
Phosphorpy requires the following third party python packages: 
* armapy
* astropy
* astroquery
* extinction
* matplotlib
* numba
* numpy
* pandas
* request
* scipy
* seaborn
* sklearn

All these packages should be installed automatically if pip is used. Otherwise please follow the instructions of the respective package(s) to install it/them.