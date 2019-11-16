# Astrometry
Besides photometric information astrometrical knowledge of a source provides an important diagnostic tool. The importance has increased now Gaia's astrometric information is readily available. <br>
Therefore **Phosphorpy** provides an interface to astrometry data from Gaia. This includes the coordinates, proper motion, parallax information and their associated uncertainties. An additional resource offered by **Phosphorpy** is the computed physical distance following the analysis of [Bailer-Jones et al.](https://iopscience.iop.org/article/10.3847/1538-3881/aacb21).<br>
<br>
A **DataSet** object **ds** must exist and it should contain a set of coordinates. Then we get the astrometric information for the sources involved using
```python
ds.astrometry
```
As before it is not required to make this explicit call, it can be part of a longer call chain. 

Now we can take the total proper motion (<img src="https://latex.codecogs.com/gif.latex?%5Cmu%5E*%20%3D%20%5Csqrt%7B%7B%5Cmu_%5Calpha%5E*%7D%5E2&plus;%7B%5Cmu_%5Cdelta%7D%5E2%7D">):
```python
proper_motion = ds.astrometry.total_proper_motion()
```
or investigate the proper motion in one of the two coordinates only:
```python
proper_motion = ds.astrometry.total_proper_motion('RA')
```

Also, we can take the physical distance from the [Bailer-Jones et al.](https://iopscience.iop.org/article/10.3847/1538-3881/aacb21) catalogue or the distance computed by simply taking <img src="https://latex.codecogs.com/gif.latex?d%20%3D%201/p"></img>. In the example below, the first gives the distance using the [Bailer-Jones et al.](https://iopscience.iop.org/article/10.3847/1538-3881/aacb21) catalogue and the second uses the simple 1 over parallax distance:
```python
bj_distance = ds.astrometry.distance()
parallax_distance = ds.astrometry.distance(kind='simple')
```
Valid keywords are:
<table>
<tr>
<th> keyword </th><th> type </th></tr>

<tr><td>simple  </td><td> <img src="https://latex.codecogs.com/gif.latex?d%20%3D%201/p"></img> </td></tr>
<tr><td>parallax  </td><td> <img src="https://latex.codecogs.com/gif.latex?d%20%3D%201/p"></img> </td></tr>
<tr><td>bailer-jones  </td><td> [Bailer-Jones et al.](https://iopscience.iop.org/article/10.3847/1538-3881/aacb21) </td></tr>
<tr><td>bj  </td><td> [Bailer-Jones et al.](https://iopscience.iop.org/article/10.3847/1538-3881/aacb21) </td></tr>
</table>

For the astrometry section one can select sources on the basis of different astrometric criteria such as proper motion in one of the coordinates, total proper motion, parallax, and distance. The selection criteria have the prefix 'set_' and suffix '_limit', implying that they can be called as follows:
```python
# proper motion limit in RA direction (alternative Dec for the declination)
ds.astrometry.set_proper_motion_limit('RA', -20, -10)
# total proper motion limit
ds.astrometry.set_total_proper_motion_limit(10, 20)
# parallax limit in mas
ds.astrometry.set_parallax_limit(0.2, 1)
# distance limit in kpc
ds.astrometry.set_distance_limit(1, 5)
```

## Plots
The astrometry section has the option to create some basic plots.
For instance, to plot the distribution of the total proper motion
```python
ds.astrometry.plot.proper_motion_hist()
```
<img src='uploads/3e0e4977964c9dba09db9c7e6eca45fd/proper_motion_hist.png'></img><br>
or the parallax distribution
```python
ds.astrometry.plot.parallax_hist()
```
<img src='uploads/f8eeeca15f2a6f4f8e1e5bd59aadd097/parallax_hist.png'></img><br>
In both cases the histograms range from the minimal value to the maximal value and the bin-size is set to auto (see [hist auto bin](https://docs.scipy.org/doc/numpy/reference/generated/numpy.histogram_bin_edges.html#numpy.histogram_bin_edges) for details). Other plots include a plot of parallax vs. the uncertainty in the parallax:
```python
ds.astrometry.plot.parallax()
```
<img src='uploads/f303df2e753371632c0163c6b146f07f/parallax.png'></img><br>
and a proper motion plot with the option to use the total proper motion (i.e. corrected for the 1/Declination effect)
```python
ds.astrometry.plot.proper_motion(cos_correction=True)
```
<img src='/uploads/ebb4d2ac5c2643d88c40505191fae0ed/proper_motion.png'></img><br>
All of these plots have the keyword **path** to pass a path to save the resulting figure on your harddisk.