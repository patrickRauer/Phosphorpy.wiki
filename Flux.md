# Flux
Phosphorpy provides a system to convert magnitudes to fluxes. Based on the flux zero points from [SVO](http://svo2.cab.inta-csic.es/svo/theory/fps3/index.php) the magnitudes are converted with respect to the used magnitude system (Vega or AB). To extract the necessary values the package **armapy** is used, which provides the opportunity to download filter bandpasses and the general filter information from [SVO](http://svo2.cab.inta-csic.es/svo/theory/fps3/index.php).<br>
To get the fluxes of all filters use:


```python
fluxes = ds.flux.data
```

and the fluxes parameter will contain a pandas DataFrame with the fluxes of the targets in the same order as coordinates or magnitudes. The labeling of the columns will be the same as for the magnitudes.

### Plotting
The flux environment also provides a basic plotting system. In this case one can plot the SED.<br>
For example, if the first SED of the data set should be plotted in a log-log environment


```python
ds.flux.plot.sed(1, x_log=True, y_log=True)
```


![output_6_0](https://user-images.githubusercontent.com/29750318/68992624-221d6d00-086e-11ea-9fad-f673d712ee59.png)



As in all plotting functions there is the option to give a path string to store the resulting graph directly on ones machine.

### Fitting
The flux environment provides a system to fit the SED's. The fitting system has the advantage that it checks automatically if data are missing and fit's only the non NaN values.<br>
At the moment it has two possibilities to fit the SED. The first one is a fit by a polynomial


```python
ds.flux.fit_polynomial(4, error_weighted=True, 
                       x_log=True, y_log=True, 
                       lower_limit=3500, upper_limit=20000)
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
      <td>-46.623054</td>
      <td>733.619297</td>
      <td>-4328.883092</td>
      <td>11351.961849</td>
      <td>-11177.727124</td>
    </tr>
    <tr>
      <td>2</td>
      <td>-41.370800</td>
      <td>651.196488</td>
      <td>-3843.728544</td>
      <td>10082.202070</td>
      <td>-9930.335327</td>
    </tr>
    <tr>
      <td>3</td>
      <td>-41.717332</td>
      <td>658.645777</td>
      <td>-3900.593758</td>
      <td>10268.576531</td>
      <td>-10154.307088</td>
    </tr>
    <tr>
      <td>4</td>
      <td>-31.537566</td>
      <td>501.435547</td>
      <td>-2990.777005</td>
      <td>7929.834929</td>
      <td>-7900.377867</td>
    </tr>
    <tr>
      <td>5</td>
      <td>-37.536985</td>
      <td>591.408458</td>
      <td>-3494.057726</td>
      <td>9173.216647</td>
      <td>-9044.204596</td>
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
      <td>13557</td>
      <td>-36.199599</td>
      <td>570.667527</td>
      <td>-3374.208532</td>
      <td>8867.666862</td>
      <td>-8754.640144</td>
    </tr>
    <tr>
      <td>13558</td>
      <td>-35.324727</td>
      <td>558.530888</td>
      <td>-3312.204648</td>
      <td>8730.078710</td>
      <td>-8643.785576</td>
    </tr>
    <tr>
      <td>13559</td>
      <td>-30.393473</td>
      <td>484.873625</td>
      <td>-2901.170994</td>
      <td>7714.933610</td>
      <td>-7707.423603</td>
    </tr>
    <tr>
      <td>13560</td>
      <td>-38.916592</td>
      <td>611.689858</td>
      <td>-3605.424703</td>
      <td>9444.016989</td>
      <td>-9290.117830</td>
    </tr>
    <tr>
      <td>13561</td>
      <td>-24.311663</td>
      <td>385.814025</td>
      <td>-2296.270627</td>
      <td>6073.646342</td>
      <td>-6038.408832</td>
    </tr>
  </tbody>
</table>
<p>13561 rows x 5 columns</p>
</div>



'4' is the degree of the polynomial, 'error_weighted' means that the inverse error is used as a weight for the fit. 'x_log' and 'y_log' have the same meaning as in the plotting case, and 'upper_limit' and 'lower_limit' are limits for the wavelength coverage. If no [astropy unit](http://docs.astropy.org/en/stable/units/) is given then they are taken as angstrom like in the case above.

The second option to fit the SED is more general. Instead of the usage of already implemented functions, the fitting function is given as a parameter. The style of the function is the same as the function [curve_fit](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.curve_fit.html) of the scipy package requires.


```python
def fit_function(wavelength, *parameters):
    y = np.zeros(len(wavelength))
    for p in parameters:
        y += wavelength*p
    return y

zero_points = [0, 0, 0, 0]
ds.flux.func_fit(fit_function, 
                 error_weighted=True, 
                      x_log=True, y_log=True, 
                      lower_limit=3500, upper_limit=20000,
                      p0=zero_points)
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
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td>-0.732213</td>
      <td>-0.732213</td>
      <td>-0.732213</td>
      <td>-1.946794</td>
    </tr>
    <tr>
      <td>2</td>
      <td>-1.586122</td>
      <td>-1.586122</td>
      <td>-0.703275</td>
      <td>-0.182668</td>
    </tr>
    <tr>
      <td>3</td>
      <td>-0.525108</td>
      <td>-0.884023</td>
      <td>-2.737084</td>
      <td>0.022580</td>
    </tr>
    <tr>
      <td>4</td>
      <td>-1.326313</td>
      <td>-1.326313</td>
      <td>-0.645434</td>
      <td>-0.649124</td>
    </tr>
    <tr>
      <td>5</td>
      <td>-1.936848</td>
      <td>-1.936848</td>
      <td>0.515907</td>
      <td>-0.710470</td>
    </tr>
    <tr>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <td>13557</td>
      <td>-2.069036</td>
      <td>-2.069036</td>
      <td>-0.288950</td>
      <td>0.333608</td>
    </tr>
    <tr>
      <td>13558</td>
      <td>-0.292970</td>
      <td>-0.292970</td>
      <td>-0.506712</td>
      <td>-3.063576</td>
    </tr>
    <tr>
      <td>13559</td>
      <td>-0.177273</td>
      <td>-0.177273</td>
      <td>-1.822169</td>
      <td>-1.774176</td>
    </tr>
    <tr>
      <td>13560</td>
      <td>-1.323851</td>
      <td>-1.323851</td>
      <td>-0.439786</td>
      <td>-0.892992</td>
    </tr>
    <tr>
      <td>13561</td>
      <td>-2.023593</td>
      <td>-2.023593</td>
      <td>-0.076104</td>
      <td>-0.076104</td>
    </tr>
  </tbody>
</table>
<p>13561 rows x 4 columns</p>
</div>



Note, that **func_fit** needs a function to fit with an explicit declaration of parameters or a list with zero-points. Otherwise **Phosphorpy** can not determine the number of parameters and will raise an error.

If the latest results are needed later again, they are can be accessed with


```python
ds.flux.fit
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
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td>-0.732213</td>
      <td>-0.732213</td>
      <td>-0.732213</td>
      <td>-1.946794</td>
    </tr>
    <tr>
      <td>2</td>
      <td>-1.586122</td>
      <td>-1.586122</td>
      <td>-0.703275</td>
      <td>-0.182668</td>
    </tr>
    <tr>
      <td>3</td>
      <td>-0.525108</td>
      <td>-0.884023</td>
      <td>-2.737084</td>
      <td>0.022580</td>
    </tr>
    <tr>
      <td>4</td>
      <td>-1.326313</td>
      <td>-1.326313</td>
      <td>-0.645434</td>
      <td>-0.649124</td>
    </tr>
    <tr>
      <td>5</td>
      <td>-1.936848</td>
      <td>-1.936848</td>
      <td>0.515907</td>
      <td>-0.710470</td>
    </tr>
    <tr>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <td>13557</td>
      <td>-2.069036</td>
      <td>-2.069036</td>
      <td>-0.288950</td>
      <td>0.333608</td>
    </tr>
    <tr>
      <td>13558</td>
      <td>-0.292970</td>
      <td>-0.292970</td>
      <td>-0.506712</td>
      <td>-3.063576</td>
    </tr>
    <tr>
      <td>13559</td>
      <td>-0.177273</td>
      <td>-0.177273</td>
      <td>-1.822169</td>
      <td>-1.774176</td>
    </tr>
    <tr>
      <td>13560</td>
      <td>-1.323851</td>
      <td>-1.323851</td>
      <td>-0.439786</td>
      <td>-0.892992</td>
    </tr>
    <tr>
      <td>13561</td>
      <td>-2.023593</td>
      <td>-2.023593</td>
      <td>-0.076104</td>
      <td>-0.076104</td>
    </tr>
  </tbody>
</table>
<p>13561 rows x 4 columns</p>
</div>



Previous results are not stored.