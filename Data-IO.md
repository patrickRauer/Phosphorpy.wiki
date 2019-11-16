The central element of Phosphorpy is working with photometry from multiple surveys. Therefore, Phosphorpy has an interface to [Vizier](http://vizier.u-strasbg.fr/) to combine data from different surveys. The actual interaction is an implementation using [astroquery's](https://astroquery.readthedocs.io/en/latest/) Vizier and XMatch class. 
Because every survey has small differences in the labeling of its data, we restricted the possible surveys to a subset of all available surveys in Vizier. The surveys we offer are: [GALEX](http://www.galex.caltech.edu/), [SDSS DR12](http://cas.sdss.org/dr12/en/home.aspx), [KiDS DR3](http://kids.strw.leidenuniv.nl/), [GAIA DR2](https://gea.esac.esa.int/archive/), [Pan-STARRS DR1](https://panstarrs.stsci.edu/), [VIKING DR2](http://adsabs.harvard.edu/abs/2016yCat.2343....0E), [2MASS](https://irsa.ipac.caltech.edu/Missions/2mass.html), [UKIDSS DR9](http://www.ukidss.org/) and [WISE](https://www.nasa.gov/mission_pages/WISE/main/index.html).

[GAIA DR2](https://gea.esac.esa.int/archive/) is in this context special because Phosphorpy doesn't use the photometry only, it can also use the astrometry.

### Initial DataSet
The **DataSet** object is the central object in Phosphorpy. Nearly every interaction goes through this object. The initializing of a new **DataSet** can be done in three ways. 
In the first way a **DataSet** is created from a set of coordinates with the method **from_coordinates**. To reduce the amount of conversion work for the user, this method allows astropy Tables, astropy SkyCoord, pandas DataFrame and numpy ndarray's as input. 
```python
from Phosphorpy import DataSet
from astropy.coordinates import SkyCoord
from astropy.table import Table
import pandas as pd
import numpy as np

ra = ... # some RA values
dec = ... # some Dec values

# option 1
ds = DataSet.from_coordinates(ra=ra, dec=dec)

# option 2
s = SkyCoord(ra*u.deg, dec*u.deg)
ds = DataSet.from_coordinates(s)

# option 3
tab = Table()
tab['ra'] = ra
tab['dec'] = dec
ds = DataSet.from_coordinates(tab)
# or if the column names are not 'ra' and 'dec', the RA name and Dec name must be given
ds = DataSet.from_coordinates(tab, ra='ra', dec='dec')

# option 4
df = tab.to_pandas()
ds = DataSet.from_coordinates(df)

```
In the second way one provides a list of equatorial coordinates. Here, a file with RA and Dec values for the targets has to be provided. The file can be a fits-table or csv file. By default the names of the columns assumed to be 'ra' and 'dec' but they can be changed.
```python
DataSet.load_coordinates('./my_coordinates.fits', 
                         format='fits', 
                         ra_name='RAJ2000', dec_name='DEJ2000')
```
The second option to initialize a **DataSet** is via a query constraint. This passes the query via astroquery to Vizier and therefore the constraints have the [same style](https://astroquery.readthedocs.io/en/latest/vizier/vizier.html#specifying-keywords-output-columns-and-constraints-on-columns) as in astroquery.<br>
For example, if relatively bright stars (r < 17) below a declination of 5 degrees from SDSS are to be selected one can issue:
```python
DataSet.from_vizier('SDSS', {'rmag': '<17', 
                             'class': 'STAR', 
                             'DE_ICRS': '<5'})
```

### load survey data
If Phosphorpy's DataSet is initialized, it is possible to extend the photometry by data from other surveys.
```python
ds.load_from_vizier('SDSS')
ds.load_from_vizier('2MASS')
```
or as a one liner
```python
ds.load_from_vizier(['SDSS', '2MASS'])
```
Also, it is possible to download all optical or NIR surveys with just one call
```python
ds.load_from_vizier('optical')
# or for NIR
ds.load_from_vizier('nir')
```
'optical' includes SDSS, KiDS, Gaia and Pan-STARRS and 'nir' includes 2MASS, UKIDSS and VIKING.<br>
Of course, if there is no overlap no new columns will be added to the magnitude table.
Finally, if all surveys are needed, then use the key word 'all'
```python
ds.load_from_vizier('all')
```

### Access to the data
Often the data are required but the processing is not implemented. Therefore it is important that access to the data is possible and also not so complicated. **Phosphorpy** uses DataFrames from pandas data storage system because they provide an index system by default, which makes it easier to keep the data well organized. 
To access the data itself, every section has the variable **data** and this will allow to read the data. But be careful, changes on **data** are changes also in **Phosphorpy** because the data are not a copy.

For example, if we have a **DataSet** with astrometry data, then we can get the astrometry data in this way.
```python
astrometry_data = ds.astrometry.data
```

In the case of magnitudes, colors and fluxes, **data** is a list with the data of the different surveys.

### Save data
To save a data set 
```python
ds.write('my_data.fits', format='fits')
```
The other supported file format is **csv**. If a small file size is desired, you can use the format **zip** and a zip file will be created, including all the sub-tables.