# Example
Below we give a full example on how **Phosphorpy** can be used. The example shows most of the functionality and provides an overview what **Phosphorpy** is able to do.

### Start
To start, we have to create a **DataSet**, the central object which provides the interface to the different subsections like the coordinates, magnitudes, ... . There are two ways to do this. The first one is using a file of coordinates and the second one is by starting with a constrained query of a Vizier catalog.<br>
For this example we will use a file with equatorial coordinates ('my_coordinates.fits'). The file doesn't have to be a fits-table, it can be also a csv-file (other formats are not supported at the moment). Our file has two columns, the first is named 'RAJ2000' and the second one 'DEJ2000'. By default the column names are set to 'ra' and 'dec', if the names of the columns are different we have to provide those different column names too.


```python
from Phosphorpy import DataSet
ds = DataSet.load_coordinates('./my_coordinates.fits', 
                              ra_name='ra', dec_name='dec')
```

Now we have a **DataSet** with a set of coordinates. We can plot the positions of the coordinates. First in the equatorial system


```python
ds.plot.equatorial_coordinates()
```


![output_4_0](https://user-images.githubusercontent.com/29750318/68992637-45e0b300-086e-11ea-9787-9e73e25b93f0.png)


or in Galactic coordinates


```python
ds.plot.galactic_coordinates()
```


![output_6_0](https://user-images.githubusercontent.com/29750318/68992640-4c6f2a80-086e-11ea-888a-b123bf190ff4.png)


The coordinate system can do more and we will come back to that later.

## photometric data
We might want more information of objects at the provided coordinates, such as magnitudes. So, we have to get them from catalogs. As is described in [magnitudes](magnitude), we use the Vizier database as source of the data. Vizier contains catalogues of most of the current surveys. <br>
We will use all available survey data: at the moment data is available from the SDSS, Pan-STARRS, KiDS, GALEX, 2MASS, VIKING, UKIDSS, Gaia and WISE surveys. We can give all the survey names in an array or call **load_from_vizier** each time for each survey individually with the respective survey name as input:


```python
surveys = ['SDSS', 'Pan-STARRS', 'KiDS', 'GALEX', 
           '2MASS', 'VIKING', 'UKIDSS', 'Gaia', 'WISE']
ds.load_from_vizier(surveys)
# or alternatively:
#for s in surveys:
  #  ds.load_from_vizier(s)
```

Both versions give the same result. Alternatively, you can give 'all' as input parameter to **load_from_vizier**


```python
#ds.load_from_vizier('all')
```

Another option, if just the optical data are required, you can use the key word 'optical' or if you want the NIR surveys, use 'NIR' (this keyword is not case sensitive).<br>
After the download of the survey information is finished we can take a look at the distribution of the magnitudes (note downloading the survey data can take a while if the list of coordinates is long). In the case of the coordinates, we can go via the **magnitudes** object or direct to the plotting environment.


```python
ds.magnitudes.plot.hist(['u', 'g'])
# or direct
ds.plot.magnitude_hist(['u', 'g'])
```

![output_12_0](https://user-images.githubusercontent.com/29750318/68992642-542ecf00-086e-11ea-89b2-db394370f840.png)



![output_12_0](https://user-images.githubusercontent.com/29750318/68992642-542ecf00-086e-11ea-89b2-db394370f840.png)


### Extinction
Depending on the area on the sky and on the goal of your query it might be necessary to correct the magnitudes for the effect of Galactic extinction. **Phosphorpy** is able to do that with just one call. Based on the InfraRed Science Archive (IRSA) dust map the package extinction is used to compute the extinction correction. <br>
To apply the extinction correction just do


```python
ds.correct_extinction()
```

But keep in mind that the IRSA dust map has a resolution of a few arcminutes and therefore the extinction correction is interpolated to the coordinate of interest. Thus, especially for fields in the Galactic Plane where the extinction may well vary over angular scales less than a few arcminutes, the extinction correction is approximated. Also, it is important to mention that the extinction correction will overwrite the original data of the magnitudes!

### Colors
After obtaining the magnitudes for all objects in our search, the logical next step is to investigate their colors. <br>
**Phosphorpy** has therefore a system to compute the colors. <br>
The easiest way to compute the colors of all downloaded surveys is by calling the colors variable in the following way:


```python
ds.colors
```


Actually, it is not necessary to do this explicitly. **Phosphorpy** will compute the colors on the fly if the command ds.colors is part of a longer command. For example if you want to display a color-color diagram using the 2MASS survey, one can write directly:


```python
ds.colors.plot.color_color('2mass')
```





![output_18_1](https://user-images.githubusercontent.com/29750318/68992643-6446ae80-086e-11ea-9ce8-6c27519cf682.png)


Besides the actual use of colors to identify the object, colors can also be used to detect outliers in the data. An outlier is an object, whose colors are not in or close to the majority of the astrophysical objects (see [outlier detection](outlier-detection) for more details). To let **Phosphorpy** find the outliers you have to call the method **outlier_detection**


```python
ds.colors.outlier_detection('2mass')
ds.colors.plot.color_color('2mass')
```




![output_20_1](https://user-images.githubusercontent.com/29750318/68992644-67da3580-086e-11ea-9e82-4372d879676e.png)


### Flux and SED
Like colors, fluxes can be useful for many purposes. Therefore **Phosphorpy** includes also an automatic system to compute the fluxes of the implemented surveys and as before, it uses a basic plotting environment. <br>
To compute the fluxes, you have to do the same as in the case of colors. Just call:


```python
ds.flux
```



The flux environment has a fitting system. For instance, if we want to fit the data with a 4th order polynomial one types:


```python
ds.flux.fit_polynomial(4)
```




<div>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>a</th>
      <th>b</th>
      <th>c</th>
      <th>d</th>
      <th>e</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td>-2.067629e-33</td>
      <td>2.015757e-28</td>
      <td>-6.196128e-24</td>
      <td>5.993668e-20</td>
      <td>-2.003484e-17</td>
    </tr>
    <tr>
      <td>2</td>
      <td>-4.138011e-33</td>
      <td>3.963189e-28</td>
      <td>-1.172494e-23</td>
      <td>1.000606e-19</td>
      <td>1.361475e-16</td>
    </tr>
    <tr>
      <td>3</td>
      <td>-2.081493e-34</td>
      <td>3.880132e-29</td>
      <td>-2.071190e-24</td>
      <td>3.296035e-20</td>
      <td>2.577493e-17</td>
    </tr>
    <tr>
      <td>4</td>
      <td>-1.176309e-32</td>
      <td>1.159933e-27</td>
      <td>-3.652706e-23</td>
      <td>3.800703e-19</td>
      <td>-4.867637e-16</td>
    </tr>
    <tr>
      <td>5</td>
      <td>-3.356504e-33</td>
      <td>3.177700e-28</td>
      <td>-9.171493e-24</td>
      <td>7.175809e-20</td>
      <td>1.851798e-16</td>
    </tr>
    <tr>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <td>495</td>
      <td>-2.038604e-32</td>
      <td>1.987630e-27</td>
      <td>-6.140033e-23</td>
      <td>6.149330e-19</td>
      <td>-6.648420e-16</td>
    </tr>
    <tr>
      <td>496</td>
      <td>-3.368204e-33</td>
      <td>3.350524e-28</td>
      <td>-1.065340e-23</td>
      <td>1.103056e-19</td>
      <td>-7.988860e-17</td>
    </tr>
    <tr>
      <td>497</td>
      <td>-2.086273e-32</td>
      <td>2.091155e-27</td>
      <td>-6.755090e-23</td>
      <td>7.322413e-19</td>
      <td>-9.765266e-16</td>
    </tr>
    <tr>
      <td>498</td>
      <td>-1.327501e-32</td>
      <td>1.317153e-27</td>
      <td>-4.171642e-23</td>
      <td>4.292070e-19</td>
      <td>-3.027100e-16</td>
    </tr>
    <tr>
      <td>499</td>
      <td>-1.141677e-33</td>
      <td>1.416183e-28</td>
      <td>-6.046936e-24</td>
      <td>9.690600e-20</td>
      <td>-3.300758e-16</td>
    </tr>
  </tbody>
</table>
<p>499 rows x 5 columns</p>
</div>



The results of the fit can be then obtained via


```python
fitting_results = ds.flux.fit
```

The plotting environment of the flux section provides only one plot at the moment. This is a plot of the spectral energy distribution (SED). To plot the SED with the number 4, you have to write


```python
ds.flux.plot.sed(4, x_log=True, y_log=True)
```


![output_28_0](https://user-images.githubusercontent.com/29750318/68992645-6ad52600-086e-11ea-98b3-5e9321f1b2f6.png)


and **Phosphorpy** will create an SED plot with logarithmic x- and y-axis.

### Additional data
Besides the data from the major astronomical catalogs, there are many other catalogues available, which can be useful if they are connected to an existing data set. At the moment **Phosphorpy** is not able to connect many catalogues if they are not available in Vizier (see [external data](additional-data) for details) but three additional data sources are implemented. <br>
The first two external catalogues are those providing images from SDSS and Pan-STARRS. As before, the interface to get the image(s) is simple: one has to call one of two methods to download them. The call to download a single image from SDSS or Pan-STARRS is **images** and the second command to download all images / the images of all coordinates in the input list from SDSS or Pan-STARRS is **all_images** <br>
As inputs the survey name, the id of the coordinates are required (if the method is **images**), and the directory to store the image are required.


```python
ds.images('PS', 4, './images')
# or if all images are wanted
ds.all_images('PS', './images')
```

![output_30_0](https://user-images.githubusercontent.com/29750318/68992648-6f99da00-086e-11ea-90a4-8b9041dd38e7.png)


The other external source of data available is the [Catalina Sky Survey](http://nesssi.cacr.caltech.edu/DataRelease/), which may provide well sampled light curves for selected sources.


```python
ds.light_curves
```




    Number of light curves: 500
    with 148631 entries.



Keep in mind that both queries take much more time to run than the average catalog query. Especially in the case of many sources it can take a while before all the data is downloaded. This has nothing to do with **Phosphorpy**, it is because of server response.

