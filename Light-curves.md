**Phosphorpy** provides also an interface to the [Catalina Sky Survey (CSS)](http://nesssi.cacr.caltech.edu/DataRelease/) with its large database of light curves. The light curve are also exended with light cuvres from the [Palomar transient factory (PTF)](https://www.ptf.caltech.edu/) and with light curves from the [Zwicky trasient factory (ZTF)](https://www.ztf.caltech.edu/).

<blockquote class='anything-box'>
<p>CSS and PTF/ZTF bands are different.</p>
</blockquote>

As in the other applications, the interface is designed to make it easy to download the light curves. To download light curves from CSS, after a set of coordinates is given, you can use simply


```python
ds.light_curves
```




    Number of light curves: 10
    with 2624 entries.



This will download all available light curves from CSS and stores them in the current DataSet object.

Also a rudimentary plotting system is implemented and one can show the light curves by


```python
ds.light_curves.plot.plot_light_curve(2)
```


![output_4_0](https://user-images.githubusercontent.com/29750318/68992607-f1d5ce80-086d-11ea-8b18-cfa341e09c95.png)


Multiple light curves in the same plot are also possible 


```python
ds.light_curves.plot.plot_light_curve([2, 3, 4])
```

![output_6_0](https://user-images.githubusercontent.com/29750318/68992611-fac6a000-086d-11ea-9266-e61f5eaf0bf9.png)


### Light curve statistics
As the other sections, the light curve section has a method to get basic statistics 


```python
ds.light_curves.stats()
```




<div>
<table border="1" class="dataframe">
  <thead>
    <tr>
      <th></th>
      <th colspan="6" halign="left">Mag</th>
      <th colspan="4" halign="left">Magerr</th>
      <th>...</th>
      <th colspan="4" halign="left">Decl</th>
      <th colspan="6" halign="left">MJD</th>
    </tr>
    <tr>
      <th></th>
      <th>mean</th>
      <th>median</th>
      <th>std</th>
      <th>amin</th>
      <th>amax</th>
      <th>count</th>
      <th>mean</th>
      <th>median</th>
      <th>std</th>
      <th>amin</th>
      <th>...</th>
      <th>std</th>
      <th>amin</th>
      <th>amax</th>
      <th>count</th>
      <th>mean</th>
      <th>median</th>
      <th>std</th>
      <th>amin</th>
      <th>amax</th>
      <th>count</th>
    </tr>
    <tr>
      <th>InputID</th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
      <th></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>0</td>
      <td>17.905573</td>
      <td>17.890</td>
      <td>0.160522</td>
      <td>17.46</td>
      <td>18.65</td>
      <td>262</td>
      <td>0.212977</td>
      <td>0.20</td>
      <td>0.052940</td>
      <td>0.11</td>
      <td>...</td>
      <td>0.000100</td>
      <td>-24.79371</td>
      <td>-24.79308</td>
      <td>262</td>
      <td>54811.776618</td>
      <td>54809.671510</td>
      <td>794.036850</td>
      <td>53691.72219</td>
      <td>56461.40798</td>
      <td>262</td>
    </tr>
    <tr>
      <td>1</td>
      <td>16.949470</td>
      <td>16.950</td>
      <td>0.074275</td>
      <td>16.71</td>
      <td>17.11</td>
      <td>264</td>
      <td>0.137879</td>
      <td>0.13</td>
      <td>0.031163</td>
      <td>0.09</td>
      <td>...</td>
      <td>0.000060</td>
      <td>-24.73401</td>
      <td>-24.73364</td>
      <td>264</td>
      <td>54808.241029</td>
      <td>54809.671510</td>
      <td>794.096842</td>
      <td>53691.72219</td>
      <td>56461.40798</td>
      <td>264</td>
    </tr>
    <tr>
      <td>2</td>
      <td>17.952776</td>
      <td>17.960</td>
      <td>0.125054</td>
      <td>17.56</td>
      <td>18.35</td>
      <td>263</td>
      <td>0.216844</td>
      <td>0.21</td>
      <td>0.049743</td>
      <td>0.12</td>
      <td>...</td>
      <td>0.000087</td>
      <td>-24.69048</td>
      <td>-24.68985</td>
      <td>263</td>
      <td>54807.517881</td>
      <td>54809.667730</td>
      <td>795.523753</td>
      <td>53691.72219</td>
      <td>56461.40798</td>
      <td>263</td>
    </tr>
    <tr>
      <td>3</td>
      <td>16.324091</td>
      <td>16.330</td>
      <td>0.055837</td>
      <td>15.94</td>
      <td>16.48</td>
      <td>264</td>
      <td>0.108523</td>
      <td>0.11</td>
      <td>0.019414</td>
      <td>0.08</td>
      <td>...</td>
      <td>0.000045</td>
      <td>-24.69071</td>
      <td>-24.69021</td>
      <td>264</td>
      <td>54808.241029</td>
      <td>54809.671510</td>
      <td>794.096842</td>
      <td>53691.72219</td>
      <td>56461.40798</td>
      <td>264</td>
    </tr>
    <tr>
      <td>4</td>
      <td>17.091932</td>
      <td>17.100</td>
      <td>0.084680</td>
      <td>16.76</td>
      <td>17.35</td>
      <td>264</td>
      <td>0.146250</td>
      <td>0.14</td>
      <td>0.033297</td>
      <td>0.09</td>
      <td>...</td>
      <td>0.000057</td>
      <td>-24.60452</td>
      <td>-24.60415</td>
      <td>264</td>
      <td>54808.241029</td>
      <td>54809.671510</td>
      <td>794.096842</td>
      <td>53691.72219</td>
      <td>56461.40798</td>
      <td>264</td>
    </tr>
    <tr>
      <td>5</td>
      <td>17.210684</td>
      <td>17.210</td>
      <td>0.100690</td>
      <td>16.79</td>
      <td>17.51</td>
      <td>263</td>
      <td>0.153384</td>
      <td>0.15</td>
      <td>0.031129</td>
      <td>0.09</td>
      <td>...</td>
      <td>0.000066</td>
      <td>-24.56111</td>
      <td>-24.56062</td>
      <td>263</td>
      <td>54807.517881</td>
      <td>54809.667730</td>
      <td>795.523753</td>
      <td>53691.72219</td>
      <td>56461.40798</td>
      <td>263</td>
    </tr>
    <tr>
      <td>6</td>
      <td>16.686098</td>
      <td>16.685</td>
      <td>0.060287</td>
      <td>16.51</td>
      <td>16.94</td>
      <td>264</td>
      <td>0.123864</td>
      <td>0.12</td>
      <td>0.026826</td>
      <td>0.08</td>
      <td>...</td>
      <td>0.000047</td>
      <td>-24.53528</td>
      <td>-24.53496</td>
      <td>264</td>
      <td>54808.241029</td>
      <td>54809.671510</td>
      <td>794.096842</td>
      <td>53691.72219</td>
      <td>56461.40798</td>
      <td>264</td>
    </tr>
    <tr>
      <td>7</td>
      <td>15.691914</td>
      <td>15.700</td>
      <td>0.048924</td>
      <td>15.54</td>
      <td>15.91</td>
      <td>256</td>
      <td>0.088984</td>
      <td>0.09</td>
      <td>0.013711</td>
      <td>0.07</td>
      <td>...</td>
      <td>0.000042</td>
      <td>-24.53841</td>
      <td>-24.53805</td>
      <td>256</td>
      <td>54816.464315</td>
      <td>54866.553255</td>
      <td>804.964817</td>
      <td>53691.72219</td>
      <td>56461.40798</td>
      <td>256</td>
    </tr>
    <tr>
      <td>8</td>
      <td>17.424462</td>
      <td>17.430</td>
      <td>0.151627</td>
      <td>16.32</td>
      <td>17.89</td>
      <td>260</td>
      <td>0.171308</td>
      <td>0.17</td>
      <td>0.049785</td>
      <td>0.10</td>
      <td>...</td>
      <td>0.000085</td>
      <td>-24.52678</td>
      <td>-24.52593</td>
      <td>260</td>
      <td>54811.175877</td>
      <td>54838.111535</td>
      <td>799.848710</td>
      <td>53691.72219</td>
      <td>56461.40798</td>
      <td>260</td>
    </tr>
    <tr>
      <td>9</td>
      <td>16.185076</td>
      <td>16.190</td>
      <td>0.052785</td>
      <td>16.00</td>
      <td>16.43</td>
      <td>264</td>
      <td>0.103712</td>
      <td>0.10</td>
      <td>0.020522</td>
      <td>0.07</td>
      <td>...</td>
      <td>0.000041</td>
      <td>-24.52030</td>
      <td>-24.52003</td>
      <td>264</td>
      <td>54808.241029</td>
      <td>54809.671510</td>
      <td>794.096842</td>
      <td>53691.72219</td>
      <td>56461.40798</td>
      <td>264</td>
    </tr>
  </tbody>
</table>
<p>10 rows x 30 columns</p>
</div>