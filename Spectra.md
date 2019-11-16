**Phosphorpy** has also an interface to search and download spectra from GAMA, SDSS and LAMOST. As for the other interfaces, we keep it simple as possible.

To get all available spectra from all available sources, just write this


```python
ds.spectra
```




    SpectraList with 2 spectra.



and a SpectraList object with the spectra will be returned after all spectra are downloaded. Keep in mind, that this can take a while, specially if the initial DataSet contains a lot of coordinates.

A SpectraList object is the main container for all spectra. It handles the interaction with the single spectra, allows to add and/or merge other spectra or SpectraList objects. To access a individual spectra you can either do this


```python
ds.spectra[0]
```




    (Spectra with wavelength between 3815.926491189337 and 9206.6153750197 with a wavelength resolution of 1.41.,
     2)



which returns the first downloaded spectra and the corresponding ID in the DataSet or you take the spectra by its DataSet ID


```python
ds.spectra.get_by_id(2)
```




    SpectraList with 2 spectra.



which now would return a SpectraList object with all spectra of the target with this ID or None, if no corresponding spectra is available.

### Plotting
As in the other sections the spectra-interface provides a basic plotting system.
For the spectra it is at the moment just a simple plot of the spectra with the option to plot multiple spectra in one figure and to restrict the wavelength-range.


```python
ds.spectra.plot.spectra(2)
```


![output_10_0](uploads/0b7afe29e905e9116ad5db1aa6e42751/output_10_0.png)


The input here is the DataSet ID.

To plot multiple spectra simultaneously, the input must be a list of DataSet ID's


```python
ds.spectra.plot.spectra([2])
```


![output_12_0](uploads/dd30794b21bb8644b673bb8cf559bea8/output_12_0.png)


In the last figure only one spectra is with its features visible. This is because a different unit system of both spectra.

It can be avoid, if the parameter 'normalize' is set to true.


```python
ds.spectra.plot.spectra([2], normalize=True)
```


![output_14_0](uploads/5ad6e32c75f7a6b5a7f054f76a5ed725/output_14_0.png)]

